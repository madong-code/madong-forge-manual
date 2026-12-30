# 2.2 架构概览

本节从开发约束角度说明 `backend` 的四层边界、依赖方向和禁止导入规则，规则来源为 `backend/AGENTS.md`、`backend/README.md` 与 `backend/scripts/check.sh`。

## 应用分组与四层边界

`backend` 采用应用分组（application-grouped）的四层架构，单租户，没有 `apps/platform`：

```text
入口层        apps/<app>/routes.go, web.go, dispatch.go, plugin_routes.go
              apps/shared/middleware/
                    |
                    v
表现层        apps/<app>/handlers/<resource>/
                    |
                    v
应用/领域层   apps/<app>/services/<domain>/
              (commands/、jobs/、listeners/ 平行入口直接调用 services/)
                    |
                    v
数据/基础设施 apps/shared/models/, apps/shared/enum/, database/, core/, config/, lang/
```

| 层 | 允许做的事 | 明确禁止 |
| --- | --- | --- |
| 入口层 | 注册 API/Web 路由、全局与分组中间件、静态 SPA、兜底分发 | 直接编写业务逻辑与数据库查询 |
| 表现层 | `r.BindInto` / 参数解析、调用 `services/`、`envelope.Success*` 等响应封装 | 导入 `go.laravel.com/db`，调用 `db.Table` |
| 应用/领域层 | 业务编排、`db.Table` / `models` / `database` 查询、调用其他服务 | 导入 `go.laravel.com/web`、任何 `handlers/` 包 |
| 数据/基础设施层 | 行模型、枚举、迁移、种子、Schema dump、框架构件 | 依赖应用代码（`core/` 尤其禁止导入 `apps/`） |

> 提示：`backend/AGENTS.md` 明确「There is no `dao/` or `schema/` directory」：services 拥有自己的查询，handlers 拥有请求解析，根 `database/` 存放框架迁移、种子与 Schema dump。

## 依赖方向与自动校验

依赖方向为**单向向下**：入口 → 表现 → 应用/领域 → 数据与基础设施。`backend/scripts/check.sh` 的 `assert_no_import` / `assert_no_regex` 对非测试 `.go` 文件执行以下断言：

| 校验规则 | 禁止的依赖 / 写法 |
| --- | --- |
| `core` must not import apps | `core/` 内导入 `madong/apps/`、`madong/apps/shared` |
| service must not import any handlers | `apps/*/services/` 内导入 `madong/apps/[a-z]+/handlers` |
| service must not import web | `apps/*/services/` 内导入 `go.laravel.com/web` |
| handlers must not import db | `apps/*/handlers/` 内导入 `go.laravel.com/db` |
| handlers must not call `db.Table` | `apps/*/handlers/` 内出现 `db.Table(` |
| model must not import handlers / web | `apps/shared/models/` 内导入 handlers 或 `go.laravel.com/web` |
| enum must not import handlers | `apps/shared/enum/` 内导入 handlers |
| commands must not import admin | `apps/commands/` 内导入 `madong/apps/admin/` |
| plugin handlers / services 边界 | `plugin/*/internal/handlers/` 不导入 `go.laravel.com/db`；`plugin/*/internal/services/` 不导入 `go.laravel.com/web` |
| 插件 `internal` 边界 | 插件不得导入其他插件包，宿主代码（`bootstrap`、`apps`、`core`、`config`、`database`）不得导入 `madong/plugin/*/internal/` |

同时 `check.sh` 要求存在 `go.work`、`plugin/go.mod`、`bootstrap/plugin_imports.go`，并执行 `gofmt`、`gen_plugin_imports.sh --check`、`go vet`、`go build`、`go test`。

## 启动与包注册顺序

`backend/bootstrap/app.go` 的 `Options()` 是唯一装配点：

```go
config.Load()
shared.RegisterTranslations()
ApplyPluginExtensions()

Packages: []laravel.Package{install.New(), api.New(), admin.New()}
Routes:   laravel.Routes{APIPrefix: "/adminapi", Health: "/up"}
Drivers:  []db.Driver{mysql.Driver}
```

| 顺序 | 包 | 为什么在此位置 |
| --- | --- | --- |
| 1 | `install.New()` | 安装向导在未初始化系统上也必须可访问 |
| 2 | `api.New()` | `app.Bare(FrontendAPI)` 挂载 PHP 前台 `/api/*`（81 条端点，含 8 条会员 JWT） |
| 3 | `admin.New()` | 末尾的 `/adminapi/{rest...}` 兜底分组承载其余管理端接口 |

`admin.New()` 额外挂载 `commands.Commands()`、`commands.Schedule`、迁移、种子、监听器、任务与服务；命令中心本身不暴露 HTTP 路由，Web 终端 HTTP 层位于 `apps/admin/handlers/devtools/terminal` 与 `apps/admin/services/devtools/terminal`。

## 插件边界

插件 Go 代码放在 `plugin/<key>/internal/` 下，遵循与宿主相同的四层边界（如 `internal/handlers/{admin,api}/`、`internal/services/`、`internal/models/`、`internal/routes/`、`internal/enum/`、`internal/lang/`）。由于 Go 的 `internal` 规则限制跨包导入，插件之间以及宿主与插件之间只能通过 `core/plugin` 的编译期注册（路由、命令、枚举、翻译、事件）或共享数据库表交互。

`bootstrap/plugin_imports.go` 由 `scripts/gen_plugin_imports.sh` 生成，包含 `_ "madong/plugin/<key>"` 与 `coreplugin.MarkBaked("<key>")`；`bootstrap.ApplyPluginExtensions()` 调用 `plugin.Collected()` 将枚举、翻译与命令应用到宿主。

> 注意：不要手工编辑 `bootstrap/plugin_imports.go`；新增或移除内置插件后重新运行 `bash scripts/gen_plugin_imports.sh`。

更详细的插件与启动说明见 [1.3 整体架构](../intro/architecture.md)，各模块职责见 [2.3 模块结构](./structure.md)。
