# 4.1 基础功能总览

本节说明 madong-admin-go 的基础能力边界与实现约定：从请求进入 `bootstrap/app.go` 到控制器、服务层、模型与枚举的完整链路，以及查询协议、响应封装、认证权限、中间件、路由、通用 CRUD、缓存与日志的具体做法。

## 四层边界

`backend/AGENTS.md` 将每个应用（admin / api / install）按四层组织，单租户架构，不存在 `platform` 或租户层；也没有 `dao/` 或 `schema/` 目录，服务层直接拥有查询，控制器直接拥有请求解析。

| 层 | 位置 | 职责 | 禁止事项 |
| --- | --- | --- | --- |
| 入口层 | `backend/apps/admin/routes.go`、`backend/apps/admin/web.go`、`backend/apps/admin/dispatch.go`、`backend/apps/shared/middleware/` | 路由挂载、全局中间件、通配分发、静态 SPA 与 `/upload/*` | 不承载业务逻辑 |
| 表现层 | `backend/apps/admin/handlers/<resource>/` | 请求绑定、内联校验、调用服务层、`envelope` 响应 | 不导入 `go.laravel.com/db`，不调用 `db.Table` |
| 应用/领域层 | `backend/apps/admin/services/<domain>/` | 业务编排与数据库查询（`db.Table` / `models` / `database`） | 不导入 `go.laravel.com/web` 或 `handlers/` |
| 数据与基础设施层 | `backend/apps/shared/models/`、`backend/apps/shared/enum/`、根 `backend/database/`、`backend/core/`、`backend/config/`、`backend/lang/` | 行结构体、枚举目录、迁移与填充、基础组件与配置 | `core/` 不导入任何应用包 |

`commands/`、`jobs/`、`listeners/` 是与 HTTP 并列的入口，直接调用 `services/`；`backend/apps/commands` 是纯命令中心，不含 HTTP 层。`backend/bootstrap/app.go` 的 `Options()` 依次安装 `install.New()`、`api.New()`、`admin.New()` 三个 `laravel.Package`，设置 `APIPrefix: "/adminapi"`、`Health: "/up"`，并注册 `mysql.Driver`。

```text
请求 -> /adminapi/* (APIPrefix)
  -> 全局 Lang + HandleCORS
  -> 路由分组 JWTAuth / OperateLog / Permission
  -> handlers/<resource>/ (r.BindInto / r.PathValue / envelope)
  -> services/<domain>/ (db.Table / models / cache)
  -> MySQL / cache 表 / storage
```

## 基础能力清单与章节链接

| 章节 | 主题 | 核心源码 |
| --- | --- | --- |
| [4.2 控制器](controller.md) | 标准 CRUD 动作、请求绑定、envelope 响应 | `backend/apps/admin/handlers/admin/admin.go` |
| [4.3 服务层](service.md) | 业务编排、`Services` 容器与 `From(ctx)` | `backend/apps/admin/services/services.go` |
| [4.4 模型与枚举](model.md) | `models` 行结构体、`Timestamp`、枚举注册表与目录 | `backend/apps/shared/models/`、`backend/apps/shared/enum/registry.go` |
| [4.5 参数校验](validate.md) | `r.BindInto`、typed rules、内联校验、服务层正则 | `backend/apps/admin/handlers/auth/login_request.go` |
| [4.6 查询协议与响应封装](schema.md) | `query.Parse` 过滤协议、`envelope` 业务码 | `backend/core/foundation/query/query.go`、`backend/core/foundation/envelope/envelope.go` |
| [4.7 认证与权限](permission.md) | JWT 双令牌、权限码链路、RSA 与验证码 | `backend/core/foundation/jwt/`、`backend/apps/shared/middleware/auth.go` |
| [4.8 中间件](middleware.md) | 全局 Lang/CORS、JWTAuth、OperateLog、演示环境 Playground | `backend/apps/shared/middleware/middleware.go` |
| [4.9 路由与分发](route.md) | 路由分组、生成式通配分发、SPA 与上传 | `backend/apps/admin/routes.go`、`backend/apps/admin/dispatch.go` |
| [4.10 通用 CRUD](crud.md) | `Options[T]`、`InputFilter`、四种输出格式与树 | `backend/core/crud/crud.go`、`backend/core/foundation/tree/tree.go` |
| [4.11 缓存](cache.md) | `CACHE_STORE=database`、`cache` 表、`cache:clear` | `backend/.env`、`backend/apps/commands/maintenance/maintenance.go` |
| [4.12 日志](log.md) | 操作日志、登录日志、ops 查询与 `sys_crontab_log` | `backend/apps/shared/middleware/operatelog.go` |

> 提示：本节的「查询协议与响应封装」对应源码中的 `core/foundation/query` 与 `core/foundation/envelope`；项目没有独立的 `dao/` 或 `schema/` 目录，相关职责由服务层与 `core/crud` 承担。

## 进阶主题

高级能力（命令中心、定时任务、Web 终端、SSE、文件上传、站内消息、队列现状、运维监控）见 [5.1 高级功能总览](../advanced/index.md)。
