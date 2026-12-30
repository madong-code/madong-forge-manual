# 4.8 中间件

中间件分全局与路由分组两层：`backend/apps/shared/middleware/middleware.go` 注册全局 `Lang`、`RateLimiter`、`Playground` 并替换框架 `HandleCORS`；`auth.go`、`operatelog.go`、`lang.go` 由 `backend/apps/admin/routes.go` 按路由组挂载，`MemberJWT` 由 `backend/apps/api/routes/dispatch.go` 对前台 `/api/*` 挂载。

## 全局栈：Lang、RateLimiter、Playground 与 HandleCORS

`middleware.Register(m *laravel.Middleware, cfg *config.Config)` 由 `backend/apps/admin/admin.go` 的 `Register` 调用：

```go
// backend/apps/shared/middleware/middleware.go
func Register(m *laravel.Middleware, cfg *config.Config) {
	m.Global = append(m.Global, Lang{}, RateLimiter{}, Playground{})
	// MCP 客户端使用 API Key 或 Bearer JWT，豁免 CSRF 校验
	m.Replace(middleware.ValidateCSRFToken{
		Except: []string{strings.Trim(appconfig.Get().MCP.Endpoint, "/")},
	})
	m.Replace(middleware.HandleCORS{
		Paths:            []string{"adminapi/*", "api/*", "upload/*", "install/*", "mcp", "mcp/*"},
		AllowedOrigins:   []string{"*"},
		AllowedMethods:   []string{"GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"},
		AllowedHeaders:   []string{"Authorization", "Content-Type", "Accept-Language", "X-Tenant-Id", "X-Requested-With", "X-Mcp-Api-Key", "X-Visitor-Id"},
		ExposedHeaders:   []string{"Authorization"},
		AllowCredentials: false,
		MaxAge:           time.Hour,
	})
}
```

| 项 | 配置 |
| --- | --- |
| 全局中间件 | `Lang`（语言检测与 msg 本地化）→ `RateLimiter`（网关限流/限访）→ `Playground`（演示环境拦截，默认关闭） |
| CORS 路径 | `adminapi/*`、`api/*`、`upload/*`、`install/*`、`mcp`、`mcp/*` |
| 允许来源 | `*`；`AllowCredentials: false` |
| 允许方法 | `GET`、`POST`、`PUT`、`PATCH`、`DELETE`、`OPTIONS` |
| 允许请求头 | `Authorization`、`Content-Type`、`Accept-Language`、`X-Tenant-Id`、`X-Requested-With`、`X-Mcp-Api-Key`、`X-Visitor-Id` |
| 暴露响应头 | `Authorization`；`MaxAge: 1h` |
| CSRF 豁免 | 按 `mcp.endpoint` 动态排除 `/mcp`，详见 [6.2 配置与鉴权](../mcp/configuration.md) |

`RateLimiter` 消费 `sys_rate_restrictions` 与 `sys_rate_limiter`，命中限访/超限返回 403，规则 CRUD 后通过 `InvalidateGatewayRules()` 失效缓存；详情见 [5.9 性能与运维监控](../advanced/performance.md)。

`backend/apps/admin/web.go` 另提供 `route.Options("{path...}", corsPreflight)`，保证全局 CORS 列表之外的 OPTIONS 预检不落入 404 兜底。

## playground.go：演示环境保护

`apps/shared/middleware/playground.go` 提供演示环境保护，配置来自 `backend/config/playground.json`（内嵌默认、`config.local.json` 覆盖、`PLAYGROUND_ENABLE` / `MADONG_PLAYGROUND_ENABLE` 环境变量，后者优先）。

- **默认关闭**：`.env` 未配置或为 `false` 时直接放行全部请求；演示环境在 `.env` 写 `PLAYGROUND_ENABLE=true` 开启。
- **拦截规则**：`methods`（默认 `PUT`/`POST`/`DELETE`）命中 `routes`（菜单、字典、回收站、系统配置、定时任务、限流、插件市场/开发、Web 终端、AI 模型/知识库/流程/专家等），或命中 `route_methods` 指定的方法时拒绝执行。返回 `{"code":-1,"msg":"演示环境,不支持当前操作"}`（文案取 `message`）。
- **按路由收窄**：`/system/admin`、`/system/role`、`/system/dept`、`/system/post` 仅在 `route_methods` 中拦 `DELETE`，新增与编辑保持可用，避免演示数据误删；`GET /adminapi/terminal`、插件 `install`/`uninstall`/`dependencies/install` 等 SSE 操作拦 `GET`，命中时返回 `Content-Type: text/event-stream; charset=utf-8` 的 `event: error` 帧（`Accept: text/event-stream`、`/terminal` 路径或 `sse`/`stream` 参数均判定为 SSE）。
- **豁免与顺序**：`bypass_uids` 默认 `[1]`（内置超级管理员）；中间件先校验令牌（`Bearer` 或 `?token=`）解析用户 ID，未登录或令牌无效时不拦截，交由下游 `JWTAuth` 返回 401，避免把认证失败误报成演示限制。
- 因为它是全局中间件，`Playground` 在 `JWTAuth` 之前运行；靠内置的令牌校验与 bypass 判断维持「认证通过后再拦截」的语义。

## lang.go：语言检测与消息本地化

`Lang.Handle` 在认证与权限检查之前执行：

1. 通过 `corelang.DetectLocale(r)` 从 `Accept-Language` 解析 locale，写入 `corelang.WithLocale(r.Context(), locale)`。
2. 调用下游 `next`，对 `application/json` 响应中的 `msg` 字段做本地化替换。
3. 默认 locale 或找不到译文时，响应体保持字节级不变；`core/lang/` 与 `apps/<app>/lang/` 分别提供框架兜底与各应用翻译包。

## auth.go：JWTAuth 与 Permission

详见 [4.7 认证与权限](permission.md)。要点：`JWTAuth` 读取 `Bearer` 令牌或 `?token=` 参数并验证；`Permission{Codes, Any}` 校验权限码（超管放行，缓存 `perm_codes_{id}` 5 分钟），失败返回 401 或 403。

## member.go：前台会员 JWT

`backend/apps/api/middleware/member.go` 的 `MemberJWT{Anon bool}` 服务 `/api/*` 前台的 81 条端点：`Anon=false` 的 8 条需会员 JWT，其余匿名放行；同样支持 `Authorization: Bearer <token>` 与 `?token=`，使用 `jwt.ClientAPI = "api"` 的独立签发/校验客户端。由 `backend/apps/api/routes/dispatch.go` 在 `/api/{rest...}` 分发时按路由表 `anon` 标记挂载。

## operatelog.go：操作日志

`OperateLog` 在 `next(r)` 之后运行，仅记录 `POST`、`PUT`、`DELETE`、`PATCH` 请求到 `sys_operate_log`：

| 字段 | 取值 |
| --- | --- |
| `id` | `snowflake.Next()` |
| `name` / `class_name` | `r.URL.Path`（分别截断 50 / 500 字符） |
| `app` | `"admin"` |
| `ip` / `browser` | `r.IP()`、`r.UserAgent()`（各截断 255） |
| `url` / `action` / `method` | `r.URL.RequestURI()`、`METHOD + " " + path`、`r.Method` |
| `param` / `result` | JSON 请求体与响应体，各截断 4000 字符 |
| `user_name` | 由 `jwt.UserID` 查 `sys_admin.user_name` |
| `created_at` / `updated_at` | `time.Now().Unix()` |

写入是 best-effort：`_ = db.Table("sys_operate_log").Insert(...)`，存储异常不会改变 API 响应。

## 路由分组挂载方式

`backend/apps/admin/routes.go` 中 `Router.Middleware` 返回带中间件的作用域路由器，再调用 `Group`：

```go
route.Middleware(middleware.JWTAuth{}, middleware.OperateLog{}).Group(func(route *routing.Router) {
	route.Get("/system/admin", admin.Index).
		Middleware(middleware.Permission{Codes: []string{"system:admin:list"}})
	// ...
})
```

匿名端点（登录、验证码、公钥、刷新令牌、`/system/files/access-urls`、`/system/config/{kind}/{key}` 等）注册在 JWT 分组之外；`backend/apps/admin/routes/dispatch_table.go` 的 `Dispatch` 在通配分发命中后再按目标表执行 `Permission{Codes: []string{target.perm}}`；`backend/apps/admin/routes/plugin_mount.go` 为编译期插件路由手工串联 `JWTAuth` → `Permission` → `OperateLog`。

> 注意：日志中间件位于 `JWTAuth` 之后，因此未通过认证的登录请求不会被 `OperateLog` 记入 `sys_operate_log`；登录成败记录在 `sys_login_log` 中。

## 相关章节

- [4.7 认证与权限](permission.md)：JWTAuth 与 Permission 的细节。
- [4.9 路由与分发](route.md)：各分组的挂载顺序。
- [4.12 日志](log.md)：日志查询与相关表。
