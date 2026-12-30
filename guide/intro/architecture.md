# 1.3 整体架构

本节说明 `backend` 的启动装配顺序、应用的四层边界与依赖方向，以及插件如何在编译期注册进宿主应用；这些约束由 `backend/scripts/check.sh` 自动校验。

## 启动装配

`backend/main.go` 调用 `laravel.Run(bootstrap.Options())`。`backend/bootstrap/app.go` 的 `Options()` 按以下顺序构造 `laravel.Options`：

```go
config.Load()
shared.RegisterTranslations()
ApplyPluginExtensions()

return laravel.Options{
	Packages: []laravel.Package{
		install.New(),
		api.New(),
		admin.New(),
	},
	Routes: laravel.Routes{
		APIPrefix: "/adminapi",
		Health:    "/up",
	},
	Drivers: []db.Driver{mysql.Driver},
}
```

| 步骤 | 函数 | 作用 |
| --- | --- | --- |
| 1 | `config.Load()` | 解析内嵌 `config/app.json`、`config.local.json` 与 `MADONG_*` 环境变量 |
| 2 | `shared.RegisterTranslations()` | 注册 `apps/shared/lang` 下的 `app.shared.*` 翻译包 |
| 3 | `ApplyPluginExtensions()` | 应用编译期插件的枚举、翻译与命令注册 |
| 4 | `Packages` | 按 `install.New()` → `api.New()` → `admin.New()` 顺序安装三个 `laravel.Package` |
| 5 | `Routes` | 统一 API 前缀 `/adminapi`，健康检查 `/up` |
| 6 | `Drivers` | 注册 `mysql.Driver`、`postgres.Driver`、`sqlite.Driver`，由 `DATABASE_URL` scheme 选择 |

`install` 与 `api` 先于 `admin` 注册，原因是 `admin` 的路由末尾包含 `/adminapi/{rest...}` 兜底分组；先注册安装与前台路由可避免被兜底吞掉。

三个包各自通过 `laravel.Registrar` 挂载自身能力：

| 包 | 文件 | 挂载内容 |
| --- | --- | --- |
| `install` | `backend/apps/install/install.go` | `API(API)`、`Web(Web)`、`RegisterAppTranslations("install", installLang)` |
| `api` | `backend/apps/api/api.go` | `API(API)`、`Views("api", apiViews)`、`RegisterAppTranslations("api", apiLang)` |
| `admin` | `backend/apps/admin/admin.go` | `API`、`Web`、中间件、`Views("admin", adminViews)`、`RegisterAppTranslations("admin", adminLang)`、迁移、种子、监听器、任务、服务、命令与调度 |

`admin.New()` 还把 `commands.Commands()` 与 `commands.Schedule` 挂到 `laravel.Registrar`，因此命令中心本身没有 HTTP 层。

## 四层架构

每个应用内部遵循同一套四层边界（见 `backend/AGENTS.md`、`backend/README.md` 与 `backend/scripts/check.sh`）：

```text
第 1 层 入口层
  bootstrap/app.go
  apps/<app>/routes.go, web.go, dispatch.go, plugin_routes.go
  apps/shared/middleware/
        |
        v
第 2 层 表现层
  apps/<app>/handlers/<resource>/
  请求解析、入参校验、envelope 响应；不导入 go.laravel.com/db，不调用 db.Table
        |
        v
第 3 层 应用 / 领域层
  apps/<app>/services/<domain>/
  业务编排、db.Table / models / database 查询；不导入 go.laravel.com/web 或 handlers/
  （commands/、jobs/、listeners/ 作为平行入口直接调用 services/）
        |
        v
第 4 层 数据与基础设施层
  apps/shared/models/, apps/shared/enum/, database/, core/, config/, lang/
```

依赖方向严格向下，`backend/scripts/check.sh` 的断言包括：

| 检查对象 | 禁止依赖 | 校验说明 |
| --- | --- | --- |
| `core/` | `madong/apps/`、`madong/apps/shared` | `core` 是框架基础设施，绝不依赖应用代码 |
| `apps/*/services/` | `madong/apps/*/handlers`、`go.laravel.com/web` | 服务层不接触 HTTP 与表现层 |
| `apps/*/handlers/` | `go.laravel.com/db`、`db.Table(` | 表现层不直接访问数据库 |
| `apps/shared/models/`、`apps/shared/enum/` | handlers、`go.laravel.com/web` | 模型与枚举为纯数据构件 |
| `apps/commands/` | `madong/apps/admin/` | 命令中心不依赖应用模块 |
| `plugin/*/internal/handlers/` | `go.laravel.com/db` | 插件表现层遵循同样边界 |
| `plugin/*/internal/services/` | `go.laravel.com/web` | 插件服务层遵循同样边界 |

> 提示：项目中不存在 `dao/` 或应用级 `schema/` 目录；查询归 `services/`，请求解析归 `handlers/`，迁移与表结构归根目录 `database/`。

## core 不依赖 apps

`backend/core/` 是可被应用与插件共同复用的基础设施集合，仅允许依赖标准库与第三方模块：

| 包 | 职责 |
| --- | --- |
| `core/contract` | 共享契约 |
| `core/crud` | 通用 CRUD 动作与 `Options[T]`、`WriteOptions` |
| `core/foundation/captcha` | 验证码 |
| `core/foundation/enums` | 枚举目录与选项 |
| `core/foundation/envelope` | 统一响应封装与长整数转字符串 |
| `core/foundation/jwt` | JWT 签名、校验、会话与黑名单 |
| `core/foundation/query` | 查询参数解析与过滤结构 |
| `core/foundation/rsa` | RSA 加解密 |
| `core/foundation/snowflake` | 雪花 ID 生成 |
| `core/foundation/sse` | SSE 事件帧与 `Writer` |
| `core/foundation/tree` | 树形结构组装 |
| `core/lang` | 语言检测、翻译包注册与解析 |
| `core/plugin` | 插件扩展注册、模式检测、市场协议与生命周期 |
| `core/templates` | 模板资源 |

## 插件编译期注册

Windows 无法 `dlopen` Go 插件，因此内置插件采用编译期注册：

```text
plugin/<key>/register.go  (init() 调用 core/plugin.Register*Routes / RegisterEnums / RegisterTranslations / RegisterMorphMaps / RegisterCommands)
        |
        v
scripts/gen_plugin_imports.sh 生成 bootstrap/plugin_imports.go
  import _ "madong/plugin/<key>"  +  coreplugin.MarkBaked("<key>")
        |
        v
bootstrap.ApplyPluginExtensions() 调用 plugin.Collected()
  morph.Configure / morph.Register / enum.Register / lang.RegisterPluginTranslation / commands.RegisterPlugin
        |
        v
apps/admin/routes/plugin_mount.go 与 apps/api/routes/dispatch.go 在兜底路由前挂载插件路由
```

- 插件 Go 代码位于 `plugin/<key>/internal/`，Go 的 `internal` 规则使宿主与其他插件无法直接导入；跨插件交互通过 `core/plugin` 注册或共享表完成。
- 插件路由可声明 `Group`（`core/plugin.GroupAdmin` / `core/plugin.GroupAPI` / `core/plugin.GroupPublicAPI`）与 `Permission`，`registerPluginMount` 会依次套用 `JWTAuth`、`Permission`（非空时）、`OperateLog`。
- 插件模式由 `core/plugin/mode.go` 的 `Paths.Mode()` 决定：`auto` 时检测同级 `template/admin` 与 `template/web` 是否存在，决定 `source` 或 `binary`。

详见 [2.2 架构概览](../getting-started/architecture.md) 与 [1.5 核心特性](./features.md)。
