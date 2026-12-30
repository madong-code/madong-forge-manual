# 1.4 目录结构

本节给出 `backend/` 的完整目录树与逐项说明，路径均以项目根目录为起点；目录划分遵循 `backend/AGENTS.md` 与 `backend/README.md` 的约定。

## 根目录概览

```text
backend/
├── .agents/skills/          # 面向 AI / 开发者的框架技能文档
├── .air.toml                # Air 热重载配置
├── .env                     # 框架运行配置（DB/JWT/LOG/CACHE/REDIS）
├── .gitattributes
├── .gitignore
├── AGENTS.md                # 分层、命令与编码约定
├── README.md                # 构建、运行与接口契约摘要
├── apps/                    # 应用包（install / api / admin / commands / shared）
├── bootstrap/               # 启动装配与编译期插件导入
├── config/                  # 项目级内嵌默认配置与覆盖加载
├── core/                    # 不依赖 apps 的框架基础设施
├── database/                # 框架应用的迁移、种子、Schema dump 与工厂
├── go.mod
├── go.sum
├── go.work
├── lang/                    # 框架级回退语言包
├── main.go                  # laravel.Run(bootstrap.Options())
├── plugin/                  # 插件模块与内置插件示例
├── public/                  # 静态资源与 SPA 构建产物
├── scripts/                 # 开发、校验、构建与插件导入生成脚本
├── storage/                 # 可写运行时目录（install.lock 安装完成标记位于此）
└── tests/                   # 特性测试与黄金基线
```

## 应用与启动目录

```text
backend/apps/
├── admin/
│   ├── admin.go, routes.go, web.go
│   ├── routes/                  # 按域归档：mount.go, dispatch_table.go, routes_meta.json, plugin_mount.go 等
│   ├── handlers/<resource>/     # 表现层，按资源分包
│   ├── services/<domain>/       # 应用/领域层，持有 db.Table 查询
│   ├── jobs/, listeners/, events/
│   ├── views/, lang/            # go:embed 视图与 zh_CN/en 语言包
├── api/
│   ├── api.go, routes.go
│   ├── routes/                  # registry.go, dispatch.go, auth.go, member.go, site.go, system.go, upload.go
│   ├── middleware/member.go     # 前台会员 JWT
│   ├── handlers/<domain>/, services/<domain>/   # PHP 前台 /api/*（81 条）
│   ├── views/, lang/
├── install/
│   ├── install.go, routes.go, web.go
│   ├── handlers/install/        # agreement / config / install / meta
│   ├── services/install/        # 环境检测、SSE 安装流、.env 与 storage/install.lock
│   └── lang/
├── commands/
│   ├── commands.go, schedule.go
│   ├── registry/                # CLI 与进程内目标共享注册表
│   ├── internal/cmdutil/        # 分组共享小工具
│   ├── config/, make/, metadata/, maintenance/, plugin/
│   │                            # 按功能分组，各组 init() 自注册
├── shared/
│   ├── shared.go, current_user.go, static.go
│   ├── models/, enum/, middleware/, morph/, lang/
└── (无 dao/、无应用级 schema/)

backend/bootstrap/
├── app.go                   # Options() 装配三个 Package 与路由/驱动
├── plugin.go                # ApplyPluginExtensions()
└── plugin_imports.go        # 由 scripts/gen_plugin_imports.sh 生成，勿手工编辑
```

| 路径 | 说明 |
| --- | --- |
| `backend/apps/admin/` | 管理端主应用，注册 `/adminapi/*` 业务路由、`/admin` SPA、`/upload/*` 与全局中间件 |
| `backend/apps/api/` | PHP 前台 `/api/*` 应用（81 条端点，含会员 JWT），原 `/adminapi/web/*` 已迁至 `apps/admin` |
| `backend/apps/install/` | 安装向导应用，匿名探针、配置校验、SSE 安装与 `/install` 静态 SPA |
| `backend/apps/commands/` | 纯命令中心 facade 与 crontab 调度；HTTP 终端层位于 `apps/admin/handlers/devtools/terminal` 与 `apps/admin/services/devtools/terminal` |
| `backend/apps/shared/` | 公共行模型、枚举、中间件、静态 SPA 辅助、当前用户访问器与共享翻译 |
| `backend/bootstrap/` | 应用引导与编译期插件扩展应用 |

## 基础设施目录

```text
backend/core/
├── contract/
├── crud/                    # crud.go, formats.go
├── foundation/
│   ├── captcha/, enums/, envelope/, jwt/, query/
│   ├── rsa/, snowflake/, sse/, tree/
├── lang/                    # lang.go, register.go, messages.go, lang_test.go
├── plugin/                  # engine.go, extensions.go, registry.go, remote.go,
│                            # manifest.go, mode.go, paths.go, migrations.go 等
└── templates/

backend/config/
├── app.json                 # //go:embed *.json 内嵌默认配置
├── install.json             # install.env 环境识别与防误写入、install.download 下载配置
├── review.json              # 内置审核多态映射与字段映射
├── mcp.json                 # MCP 端点与鉴权配置
├── config.go                # Load / LoadFrom / Get / Abs / ProjectPath / applyEnv
└── config_test.go

backend/database/
├── factories/
├── migrations/              # 9 个基线迁移与 migrations.go 注册表
├── schema/                  # schema.go 嵌入 schema:dump 产物
└── seeders/                 # admin/configs/dicts/menus/levels 与 data/
```

| 路径 | 说明 |
| --- | --- |
| `backend/core/` | 框架基础设施，严格不依赖 `madong/apps/`，含通用 CRUD、JWT、SSE、国际化与插件引擎 |
| `backend/config/` | 项目级路径配置三层覆盖；框架 DB/JWT/LOG 配置仍在 `.env` |
| `backend/database/` | 框架应用数据库；`migrations.All` 9 个基线迁移，`seeders.All` 6 个种子；插件数据库放在 `plugin/<key>/` |
| `backend/lang/` | 框架级回退语言包：`lang/zh_CN/{common,menu,messages,plugin}.json`、`lang/en/{common,envelope,menu,messages}.json` 与 `lang/lang.go` |

## 插件、静态资源、脚本与测试

```text
backend/plugin/
├── go.mod, go.sum           # madong/plugin 模块
└── demo/
    ├── register.go          # 编译期扩展注册入口
    ├── config/, resource/, public/
    └── internal/            # handlers/{admin,api}/, services/, models/, routes/, enum/, lang/

backend/public/
├── admin/                   # _app.config.js, index.html, css/, js/, favicon.ico, logo.png
├── install/                 # config.json, index.html, assets/, favicon.ico, logo.png
├── favicon.ico
└── logo.png

backend/storage/
├── app/private/
├── app/public/              # 本地上传文件默认根目录
├── framework/sessions/
├── logs/
└── plugin/                  # 插件运行时状态：backup/, temp/, trash/, dependency-usage.json

backend/scripts/
├── build-binary.sh          # 构建自包含发布二进制并烘焙插件前端资源
├── check.sh                 # gofmt / gen_plugin_imports --check / vet / build / test / 边界检查
├── dev.sh                   # 生成插件导入后运行 Air 热重载
└── gen_plugin_imports.sh    # 扫描插件并生成 bootstrap/plugin_imports.go

backend/tests/
├── tests.go
├── feature/                 # api/auth/command/domains/infra/install/plugin/seed/system/terminal 等特性测试
└── fixtures/golden/         # dict_enum_options.json, get_responses.json, route_contract.json

backend/.agents/skills/
├── auth-and-authorization/
├── database-and-models/
├── inertia-frontend/
├── queues-and-workflows/
├── testing-laravel-go-apps/
├── upgrading-laravel-go/
├── validation-and-input/
└── writing-laravel-go-apps/
```

| 路径 | 说明 |
| --- | --- |
| `backend/plugin/` | 独立 Go module `madong/plugin`，内置示例插件 `demo` 演示路由、枚举、翻译与命令注册 |
| `backend/public/` | 静态文件根：`admin` 与 `install` 两套 SPA 以及站点 Logo/favicon |
| `backend/storage/` | 运行时可写数据；上传文件与插件运行时状态均以这里为根，避免污染源码目录 |
| `backend/scripts/` | 开发入口、质量门禁与发布构建脚本 |
| `backend/tests/` | 特性测试与黄金响应/路由契约基线 |
| `backend/.agents/skills/` | 与 `go.laravel.com v0.3.0` 配套的 8 份开发技能说明 |

> 提示：完整的四层依赖规则见 [2.2 架构概览](../getting-started/architecture.md)，模块职责与关键文件见 [2.3 模块结构](../getting-started/structure.md)。
