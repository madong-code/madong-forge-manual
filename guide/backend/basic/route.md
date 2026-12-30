# 4.9 路由与分发

路由体系由 `backend/bootstrap/app.go` 的 `APIPrefix: "/adminapi"` 与 `app.Bare(...)` 共同起点，按 `install` → `api` → `admin` 的顺序注册包；应用根目录只保留薄门面文件（`apps/admin/routes.go`、`apps/api/routes.go`），所有域路由表按业务归档到 `apps/<app>/routes/`，再通过显式路由、编译期插件路由与生成式通配分发表覆盖共用契约前端及 PHP 前台接口集合。

## 启动装配

```go
// backend/bootstrap/app.go
func Options() laravel.Options {
	config.Load()
	shared.RegisterTranslations()
	ApplyPluginExtensions()
	return laravel.Options{
		Packages: []laravel.Package{
			install.New(), api.New(), admin.New(),
		},
		Routes: laravel.Routes{APIPrefix: "/adminapi", Health: "/up"},
		Drivers: []db.Driver{mysql.Driver, postgres.Driver, sqlite.Driver},
	}
}
```

- `backend/apps/admin/admin.go` 的 `Register` 调用 `app.API(API)` 与 `app.Web(Web)`；`backend/apps/api/api.go` 的 `Register` 调用 `app.Bare(FrontendAPI)` 挂载无 `/adminapi` 前缀的 `/api/*` 前台接口，保留 `API` 为兼容空实现（原 `/adminapi/web/*` 已迁至 `apps/admin`）；`backend/apps/install/install.go` 注册安装向导路由。

## 路由归档范式

每个应用均遵循「薄门面 + `routes/` 按域拆分」：

| 应用 | 门面文件 | 归档目录 | 职责 |
| --- | --- | --- | --- |
| `admin` | `apps/admin/routes.go` → `approutes.Mount(route, cfg)` | `apps/admin/routes/` | `mount.go`、`dispatch_table.go`、`plugin_mount.go`、`auth.go`、`system.go`、`config.go`、`dict.go`、`files.go`、`system_misc.go`、`terminal.go`、`web.go`、`meta.go`、`routes_meta.json` |
| `api` | `apps/api/routes.go` → `approutes.Mount(route)` | `apps/api/routes/` | `registry.go`、`dispatch.go`、`auth.go`、`member.go`、`site.go`、`system.go`、`upload.go` |
| 插件 | `plugin/<key>/register.go` | `internal/routes/` | 按 `admin.go`、`api.go`、`doc.go` 拆分 `Admin()` / `API()` |

`admin` 的 91 条权限码元数据由 `backend/scripts/gen_routes_meta.go` 扫描 `apps/admin/routes/*.go` 生成 `routes_meta.json`；`api` 的 81 条 `/api/*` 端点按域注册于 `registry.go` 的 `init()`：`registerAuthRoutes()` 36、`registerMemberRoutes()` 21、`registerSiteRoutes()` 8、`registerSystemRoutes()` 10、`registerUploadRoutes()` 6，并由 `backend/tests/feature/frontend_api_test.go` 校验方法、路径、匿名/JWT 标记与路径参数优先级。

## admin：显式分组与通配分发

`backend/apps/admin/routes/mount.go` 的 `Mount` 按优先级注册：

| 分组 | 典型路径 | 中间件 |
| --- | --- | --- |
| 探测与测试 | `/version`、`/echo` | 无 / `JWTAuth` |
| 匿名登录面 | `/auth/get-captcha-open-flag`、`/auth/captcha`、`/auth/send-sms`、`/auth/login`、`/auth/logout`、`/auth/auth/public-key`、`/auth/third-party/login`、`/auth/site-info`、`/site/mode`、`/auth/tenant-mode` | 无 |
| 令牌刷新 | `GET\|POST /system/auth/refresh-token` | 无（自带 refresh token 校验） |
| 匿名配置读取 | `/system/config/{kind}/{key}` | 无 |
| 匿名附件 URL | `POST /system/files/access-urls` | 无 |
| 个人中心 | `/auth/profile`、`/auth/profile/password`、`/auth/profile/avatar`、`/auth/profile/sessions`、`/auth/profile/sessions/{jti}`、`/auth/profile/{id}/update-preferences` | `JWTAuth` + `OperateLog` |
| 系统管理 | `/system/auth/*`、`/system/admin/*`、`/system/role/*`、`/system/menu/*`、`/system/dept/*`、`/system/post/*`、`/system/dict/*`、`/system/dict-item/*`、`/system/config/*`、`/system/files/*`、`/system/recycle/*`、`/system/rule*` | `JWTAuth` + `OperateLog` + 每条路由的 `Permission{Codes:...}` |
| SSE 长连接 | `/plugin/{rest...}`、`/terminal`、`/terminal/{rest...}`、末尾 `/{rest...}` | `JWTAuth` + `OperateLog`，且 `.Timeout(0)` |

`Router.Middleware` 返回派生路由器而不是原地修改，因此需要把带中间件的路由器传给 `Group`；静态路径段（如 `/system/dict/options/by-type`、`/system/files/download-by-id/{id}`）注册在 `{id}` 通配之前。

`/auth/tenant-mode` 刻意返回 404，让单租户登录页按前端约定识别「标准模式」，避免 401 触发登录页刷新循环。

`dispatch_table.go` 由生成脚本维护，包含 `domainTargets` 表（约 150 条），每条记录含 `method`、`segments []string`、`perm`、`handler`：

```go
type routeTarget struct {
	method   string
	segments []string
	perm     string
	handler  web.Handler
}
```

`Mount` 末尾注册 `Match(..., "/{rest...}", Dispatch).Timeout(0)`，并另行挂载 `/web/{rest...}` → `WebDispatch` 承载从 `apps/api` 迁出的 `/adminapi/web/*` 站点配置端点。`Dispatch` 按方法、段数、字面量与 `{param}` 占位符匹配；命中后通过 `r.SetPathValue(name, value)` 注入路径参数，若 `perm != ""` 且不为 `"ANON"` 则调用 `middleware.Permission{Codes: []string{target.perm}}`，最后执行 `target.handler(r)`；未命中返回 `envelope.FailMsg("接口不存在")`。该表覆盖 `content/message/*`、`content/notepad/*`、`content/review/*`、`devtools/lang/*`、`member/*`、`ops/*`、`logs/operate/{id}` 等域，避免 Go `ServeMux` 中重叠资源路径的冲突。

## api：PHP 前台 /api/* 分发

`backend/apps/api/routes/dispatch.go` 的 `Mount` 先注册 `GroupPublicAPI` 插件路由（如 `/api/ai/*`，ServeMux 精确路由优先于通配），再挂载 `middleware.OperateLog{}` + `Match(..., "/api/{rest...}", Dispatch).Timeout(0)`。

`Dispatch` 按 `matchParts` 匹配 `domainTargets`（静态段优先于 `{param}`），注入路径参数并依据 `anon` 标记应用 `apimw.MemberJWT{Anon: best.anon}`：8 条需会员 JWT（`jwt.ClientAPI = "api"`，支持 `Bearer` 与 `?token=`），其余 73 条匿名放行；`api.FrontendRoutes()` / `api.MatchFrontendRoute()` 暴露给契约测试。服务层复用 `apps/admin/services/files` 的上传能力（`handlers.UploadMultipart` 通过 `r.BindInto(&in)` 读取 `ParseInput` 缓存的 `*web.Upload`，避免 `OperateLog` 消费 body 后 `FormFile` 读不到文件）。

> 注意：`dispatch_table.go` 与插件 `dispatch.go` 为生成文件，手工修改会在重新生成时丢失；新增端点应更新生成源并重新生成。

## 插件路由挂载

`backend/apps/admin/routes/plugin_mount.go` 的 `registerPluginMount` 遍历 `coreplugin.RoutesFor(coreplugin.GroupAdmin)`，在兜底路由之前注册编译期插件路由，并对每条 handler 手工包裹 `JWTAuth` → `Permission` → `OperateLog`；`backend/apps/api/routes/dispatch.go` 的 `registerPublicPluginRoutes` 承担 `GroupPublicAPI` 的等价职责，`GroupAPI` 仍由 `apps/admin` 的 `/adminapi/web/*` 承载。

> 注意：ServeMux 的精确路由优先于通配符；插件路由必须在 `/{rest...}` 兜底之前注册，否则会被兜底分发吞掉。示例插件的路由见 `backend/plugin/demo/internal/routes/admin.go` 与 `api.go`。

## web.go：SPA 与 /upload/*

`backend/apps/admin/web.go` 的 `Web` 注册非 API 路由：

| 路径 | 处理 |
| --- | --- |
| `GET /` | `{"app":"madong-admin","mode":"api"}` |
| `GET /admin`、`GET /admin/{path...}` | `shared.SPAHandler(public/admin, "/admin")`，缺失路径回退 `index.html`，支持 `.gz` 预压缩 |
| `GET /_app.config.js`、`GET /js/{path...}`、`GET /css/{path...}` | `shared.AssetDirHandler(adminDir)`，服务根相对前端构建资源 |
| `GET /upload/{path...}` | `uploadHandler(base, storageRoot)`，仅 GET/HEAD，路径穿越检查、`sys_upload` 回退、可执行扩展名过滤 |
| `GET /logo`、`/logo.png`、`/favicon.ico` | `shared.AssetHandler`，回退安装向导自带图标 |
| `OPTIONS {path...}` | `corsPreflight` |
| Fallback | `web.Abort(http.StatusNotFound)` |

`uploadHandler` 的扩展名排除表默认包含 `php`、`html`、`htm`、`jsp`、`asp`、`aspx`、`exe`、`bat`、`sh`、`cmd`、`js`，可由 `sys_config` 中 `code=upload` 的 `exclude` 列表覆盖；存储根目录为 `backend/storage/app/public`（见 [5.6 文件上传](../advanced/upload.md)）。

## 相关章节

- [4.7 认证与权限](permission.md)：路由分组中的 JWT 与权限码校验。
- [4.8 中间件](middleware.md)：中间件栈、全局网关限流与 CORS 路径。
- [5.4 Web 终端](../advanced/terminal.md)：`.Timeout(0)` 的长连接分发示例。
