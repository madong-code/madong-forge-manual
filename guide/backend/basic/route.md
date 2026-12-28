# 4.9 路由与分发

路由体系由 `backend/bootstrap/app.go` 的 `APIPrefix: "/adminapi"` 统一起点，按 `install` → `api` → `admin` 的顺序注册包，再通过显式路由、编译期插件路由与生成式通配分发表覆盖 315 个 PHP 端点契约。

## 启动装配

```go
// backend/bootstrap/app.go
func Options() laravel.Options {
	config.Load()
	shared.RegisterTranslations()
	ApplyPluginExtensions()
	return laravel.Options{
		Packages: []laravel.Package{install.New(), api.New(), admin.New()},
		Routes: laravel.Routes{APIPrefix: "/adminapi", Health: "/up"},
		Drivers: []db.Driver{mysql.Driver},
	}
}
```

`backend/apps/admin/admin.go` 的 `Register` 分别调用 `app.API(API)` 与 `app.Web(Web)`；`backend/apps/api/api.go` 注册 `/web/*` 前台站点 API，`backend/apps/install/install.go` 注册安装向导路由。

## routes.go：匿名与 JWT 分组

`backend/apps/admin/routes.go` 的 `API(route *routing.Router, cfg *config.Config)` 按优先级注册：

| 分组 | 典型路径 | 中间件 |
| --- | --- | --- |
| 探测与测试 | `/version`、`/echo` | 无 / `JWTAuth` |
| 匿名登录面 | `/auth/get-captcha-open-flag`、`/auth/captcha`、`/auth/send-sms`、`/auth/login`、`/auth/logout`、`/auth/auth/public-key`、`/auth/third-party/login`、`/auth/site-info`、`/site/mode`、`/auth/tenant-mode` | 无 |
| 令牌刷新 | `GET|POST /system/auth/refresh-token` | 无（自带 refresh token 校验） |
| 匿名配置读取 | `/system/config/{kind}/{key}` | 无 |
| 匿名附件 URL | `POST /system/files/access-urls` | 无 |
| 个人中心 | `/auth/profile`、`/auth/profile/password`、`/auth/profile/avatar`、`/auth/profile/sessions`、`/auth/profile/sessions/{jti}`、`/auth/profile/{id}/update-preferences` | `JWTAuth` + `OperateLog` |
| 系统管理 | `/system/auth/*`、`/system/admin/*`、`/system/role/*`、`/system/menu/*`、`/system/dept/*`、`/system/post/*`、`/system/dict/*`、`/system/dict-item/*`、`/system/config/*`、`/system/files/*`、`/system/recycle/*`、`/system/rule*` | `JWTAuth` + `OperateLog` + 每条路由的 `Permission{Codes:...}` |
| SSE 长连接 | `/plugin/{rest...}`、`/terminal`、`/terminal/{rest...}`、末尾 `/{rest...}` | `JWTAuth` + `OperateLog`，且 `.Timeout(0)` |

`Router.Middleware` 返回派生路由器而不是原地修改，因此需要把带中间件的路由器传给 `Group`；静态路径段（如 `/system/dict/options/by-type`、`/system/files/download-by-id/{id}`）注册在 `{id}` 通配之前。

`/auth/tenant-mode` 刻意返回 404，让单租户登录页按前端约定识别「标准模式」，避免 401 触发登录页刷新循环。

## dispatch.go：生成式通配分发

`backend/apps/admin/dispatch.go` 由 `.qoder/gen_dispatch.php` 生成，包含 `domainTargets` 表（约 150 条），每条记录含 `method`、`segments []string`、`perm`、`handler`：

```go
type routeTarget struct {
	method   string
	segments []string
	perm     string
	handler  web.Handler
}
```

`routes.go` 在末尾注册 `Match([]string{"GET","POST","PUT","DELETE"}, "/{rest...}", Dispatch).Timeout(0)`。`Dispatch` 按方法、段数、字面量与 `{param}` 占位符匹配；命中后通过 `r.SetPathValue(name, value)` 注入路径参数，若 `perm != ""` 且不为 `"ANON"` 则调用 `middleware.Permission{Codes: []string{target.perm}}`，最后执行 `target.handler(r)`；未命中返回 `envelope.FailMsg("接口不存在")`。

该表覆盖 `content/message/*`、`content/notepad/*`、`content/review/*`、`devtools/lang/*`、`member/*`、`ops/*`、`logs/operate/{id}` 等域，避免 Go `ServeMux` 中重叠资源路径的冲突。

`backend/apps/api/dispatch.go` 采用相同模式，挂载在 `/web/{rest...}`（`backend/apps/api/routes.go`），`domainTargets` 覆盖 `web/site-config`、`web/site-config/third-party`、`web/link`、`web/menu` 等前台站点端点，权限码为 `web:site:*`、`web:link:*`、`web:menu:*`。

> 注意：`dispatch.go` 与 `terminal/dispatch.go` 均为生成文件，手工修改会在重新生成时丢失；新增端点应更新生成源并重新生成。

## plugin_routes.go 与 apps/api/dispatch.go

`backend/apps/admin/plugin_routes.go` 的 `registerPluginRoutes` 遍历 `coreplugin.RoutesFor(coreplugin.GroupAdmin)`，在 `routes.go` 的末尾通配之前注册编译期插件路由，并对每条 handler 手工包裹 `JWTAuth` → `Permission` → `OperateLog`；`backend/apps/api/plugin_routes.go` 承担 `GroupAPI` 的等价职责。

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

- [4.7 认证与权限](permission.md)：路由分组中的JWT与权限码校验。
- [4.8 中间件](middleware.md)：中间件栈与 CORS 路径。
- [5.4 Web 终端](../advanced/terminal.md)：`.Timeout(0)` 的长连接分发示例。
