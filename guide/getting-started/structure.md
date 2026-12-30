# 2.3 模块结构

本节逐一说明 `apps/admin`、`apps/api`、`apps/install`、`apps/commands`、`apps/shared`、`database` 与 `plugin` 的职责划分及关键文件，便于快速定位要修改的代码。

## apps/admin

管理端主应用，实现 `/adminapi/*` 业务接口与 `/admin`、`/upload/*` 等静态服务。

| 关键文件 / 目录 | 职责 |
| --- | --- |
| `backend/apps/admin/admin.go` | `Admin` 实现 `laravel.Package`；`Register` 挂载 API、Web、中间件、视图、翻译、迁移、种子、监听器、任务、服务、命令与调度 |
| `backend/apps/admin/routes.go` | 薄门面，转调 `approutes.Mount(route, cfg)` |
| `backend/apps/admin/routes/` | 按域归档的路由表与生成元数据：`mount.go`、`dispatch_table.go`、`routes_meta.json`（91 条权限元数据）、`plugin_mount.go`、`auth.go`、`system.go`、`config.go`、`dict.go`、`files.go`、`system_misc.go`、`terminal.go`、`web.go`、`meta.go` |
| `backend/apps/admin/web.go` | `/` JSON 探针、`/admin` SPA、`/_app.config.js`、`/js/*`、`/css/*`、`/upload/*` 文件访问、Logo/favicon 与 CORS 预检 |
| `backend/apps/admin/routes/plugin_mount.go` | `registerPluginMount` 在兜底路由前挂载 `core/plugin` 的 `GroupAdmin` 编译期插件路由 |
| `backend/apps/admin/handlers/<resource>/` | 资源化表现层，标准动作为 `Index`/`Show`/`Create`/`Store`/`Edit`/`Update`/`Destroy` |
| `backend/apps/admin/services/<domain>/` | 业务编排与 `db.Table` 查询，如 `services/admin`、`services/web`、`services/devtools/terminal` |
| `backend/apps/admin/jobs/`、`listeners/`、`events/` | 队列任务、事件监听器与事件定义，通过 `jobs.All`、`listeners.All` 注册 |
| `backend/apps/admin/views/`、`lang/` | `//go:embed` 视图与 `lang/{zh_CN,en}/messages.json`，注册到 `app.admin.*` |

## apps/api

PHP 前台 `/api/*` 应用，通过 `app.Bare(FrontendAPI)` 挂载无 `/adminapi` 前缀的 81 条前台接口；原 `/adminapi/web/*` 已迁至 `apps/admin`。

| 关键文件 / 目录 | 职责 |
| --- | --- |
| `backend/apps/api/api.go` | `Frontend` 实现 `laravel.Package`；注册 `app.Bare(FrontendAPI)` 与 `app.Services(svcapi.Build(...))`，保留 `API` 兼容空实现 |
| `backend/apps/api/routes.go` | 薄门面，转调 `approutes.Mount(route)`，暴露 `FrontendRoutes()` / `MatchFrontendRoute()` |
| `backend/apps/api/routes/` | `registry.go` 按域注册 auth(36)、member(21)、site(8)、system(10)、upload(6) 共 81 条端点；`dispatch.go` 挂载 `/api/{rest...}` 分发与 `GroupPublicAPI` 插件路由 |
| `backend/apps/api/middleware/member.go` | `MemberJWT{Anon bool}` 前台会员 JWT（`jwt.ClientAPI = "api"`），8 条需登录、其余匿名 |
| `backend/apps/api/handlers/`、`services/` | 前台接口的表现层与服务层，上传复用 `apps/admin/services/files` |
| `backend/apps/api/lang/` | `lang/{zh_CN,en}/messages.json` |

## apps/install

安装向导应用，由匿名 JSON 探针与 SSE 安装流组成。

| 关键文件 / 目录 | 职责 |
| --- | --- |
| `backend/apps/install/install.go` | `Installer` 实现 `laravel.Package`；注册 `API(API)`、`Web(Web)` 与 `app.install.*` 翻译 |
| `backend/apps/install/routes.go` | 注册 `/adminapi/install/*` 匿名接口，`/install` 与 `/install` SSE 路由带 `.Timeout(0)` |
| `backend/apps/install/web.go` | 以 `shared.SPAHandler` 提供 `backend/public/install` 的 `/install`、`/install/*` 静态 SPA |
| `backend/apps/install/handlers/install/` | `agreement.go`、`config.go`（`TestDatabase`/`ValidateConfig`）、`install.go`（SSE `bridge`）、`meta.go`（`Mode`/`Edition`/`Framework`） |
| `backend/apps/install/services/install/` | `install.go` 6 阶段 SSE 流程、`driver.go` 多引擎（MySQL/PostgreSQL/SQLite）分派与建库、`env.go` `.env` 生成与 `DATABASE_URL`、`config.go` 参数校验、`agreement.go` 只读环境检查、`install_queries.go` 目标库连接与迁移、`doc.go` `basePath()` 锚定与 `storage/install.lock` 安装锁 |

详见 [3.5 安装向导](../install/wizard.md)。

## apps/commands

纯命令中心，不含 HTTP 路由。

| 关键文件 / 目录 | 职责 |
| --- | --- |
| `backend/apps/commands/commands.go` | facade 文件，按功能分组导入 `config`、`maintenance`、`make`、`metadata`、`plugin`，并别名导出 `registry` 的 `Register`、`RegisterCLI`、`RegisterCommand`、`RegisterPlugin`、`Commands`、`ExecuteTarget` 等 |
| `backend/apps/commands/schedule.go` | 框架 `schedule.Schedule` 入口；秒级动态调度实际由 `apps/admin/services/ops/scheduler.go` 的 `StartCrontabScheduler` 提供 |
| `backend/apps/commands/registry/` | 共享注册表（CLI 与进程内白名单目标，应用与插件均可注册） |
| `backend/apps/commands/internal/cmdutil/` | 命令分组共享小工具 |
| `backend/apps/commands/config/`、`make/`、`metadata/`、`maintenance/`、`plugin/` | 各组 `init()` 自注册到 `registry`；对应 `madong:*`、`make:*`、`madong-plugin:*` 等命令 |

> 提示：终端 HTTP 层不在 `apps/commands/`，而是 `apps/admin/handlers/devtools/terminal` 与 `apps/admin/services/devtools/terminal` 的 Golden 锁定固定 argv 白名单。

## apps/shared

跨应用公共构件。

| 关键文件 / 目录 | 职责 |
| --- | --- |
| `backend/apps/shared/shared.go` | `//go:embed lang` 与 `RegisterTranslations()`，注册 `app.shared.*` 翻译 |
| `backend/apps/shared/current_user.go` | 当前登录用户访问器 |
| `backend/apps/shared/static.go` | `SPAHandler`、`AssetHandler`、`AssetDirHandler`、`SafeRelative`、`IsInside`、`IsRegularFile` 等静态资源辅助 |
| `backend/apps/shared/middleware/` | `middleware.go` 全局栈（`Lang{}` + `RateLimiter{}` + CORS）、`ratelimiter.go` 网关限流/限访、`auth.go`（`JWTAuth`、`Permission`）、`operatelog.go`（`OperateLog`）、`lang.go`（`Lang`） |
| `backend/apps/shared/morph/` | 审核多态别名与字段映射注册表（`morph.go`），对应 PHP `MorphMapBootstrap` + `ReviewFieldMapper` |
| `backend/apps/shared/models/` | 共享数据库行模型，单表对应一个 `sys_*.go` 文件 |
| `backend/apps/shared/enum/` | 共享枚举与 `enum.Register` / `RegisterAlias` 注册表 |
| `backend/apps/shared/lang/` | `lang/{zh_CN,en}/messages.json` |

## database

框架应用的数据库定义，与插件自带数据库分离。

| 路径 | 职责 |
| --- | --- |
| `backend/database/migrations/migrations.go` | `All` 注册表，列出 9 个 `0000_01_01_*` 基线迁移；名称以 `0000` 开头确保后续 `YYYY_MM_DD_*` 更新迁移排在其后 |
| `backend/database/migrations/0000_01_01_000000_create_users_table.go` | `users` 表与 `session.CreateTable` |
| `backend/database/migrations/0000_01_01_000001_create_cache_table.go` | `cache.CreateTables` |
| `backend/database/migrations/0000_01_01_000002_create_jobs_table.go` | `queue.CreateTables` |
| `backend/database/migrations/0000_01_01_000003_create_system_tables.go` | 系统核心/便签/插件/消息表（37 张） |
| `backend/database/migrations/0000_01_01_000004_create_member_tables.go` | 会员相关表（12 张） |
| `backend/database/migrations/0000_01_01_000005_create_generate_tables.go` | 代码生成相关表（2 张） |
| `backend/database/migrations/0000_01_01_000006_create_web_tables.go` | 前台站点表（3 张） |
| `backend/database/migrations/0000_01_01_000007_create_review_tables.go` | 内容审核表（3 张） |
| `backend/database/migrations/0000_01_01_000008_create_frontend_member_tables.go` | `member_address`（1 张）与 `member_sign.is_resign` 补签列 |
| `backend/database/seeders/seeders.go` | `All` 按 `admin`、`configs`、`dicts`、`admin_menus`、`web_menus`、`member_levels` 顺序注册 |
| `backend/database/seeders/data/` | 种子 JSON 数据与 `data.go` 内嵌加载 |
| `backend/database/schema/schema.go` | `//go:embed *` 嵌入 `schema:dump` 产物，支持二进制模式从 dump 建库 |
| `backend/database/factories/` | 测试数据工厂 |

业务基线为 `000003`–`000008` 共 58 张表；`000000`–`000002` 另创建框架表（`users`、`sessions`、`cache`、`cache_locks`、`jobs`、`failed_jobs`）。详见 [2.5 数据库操作](./database.md)。

## plugin

独立 Go module `madong/plugin`（`backend/plugin/go.mod`），由 `backend/go.work` 纳入工作区。

| 关键文件 / 目录 | 职责 |
| --- | --- |
| `backend/plugin/go.mod`、`go.sum` | 插件模块定义 |
| `backend/plugin/demo/register.go` | 示例插件 `init()` 注册 Admin/API 路由、枚举、翻译、审核多态 `demo_note` 与 `demo:notes-count` 命令 |
| `backend/plugin/demo/internal/` | 插件内部 `handlers/{admin,api}/`、`services/`、`models/`、`routes/`、`enum/`、`lang/` |
| `backend/plugin/demo/config/`、`resource/`、`public/` | 插件清单、前端资源模板与静态资源 |
| `backend/bootstrap/plugin_imports.go` | 生成的插件导入与 `MarkBaked` 声明 |
| `backend/core/plugin/` | 插件引擎、模式检测、市场协议、生命周期与数据库迁移 |

> 注意：内置插件的迁移与数据库保存在 `plugin/<key>/` 内，框架迁移与种子统一在根 `database/`；运行时可写状态在 `backend/storage/plugin/`。
