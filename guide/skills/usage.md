# 9.3 使用方式

本节说明如何在 AI 编码助手中按场景加载 `backend/.agents/skills` 下的技能，如何使用 `docs-path.sh` 定位与当前 `go.laravel.com` 版本匹配的框架文档，以及为什么后端实践必须以本仓库源码为准。

## 按场景加载技能

在 AI 编码助手中开始任务时，根据改动范围显式指定要参考的技能目录（例如「参考 `backend/.agents/skills/database-and-models/SKILL.md` 新增迁移」），或直接引用 `backend/AGENTS.md` 的「Skills」清单让助手按场景选取。

| 工作场景 | 建议加载的技能 | 同时必读的本仓库文件 |
| --- | --- | --- |
| 新增 `/adminapi` 接口、路由、处理器 | `writing-laravel-go-apps` | `backend/AGENTS.md`、`backend/apps/admin/routes.go`、同目录邻近处理器 |
| 新增模型或数据库迁移 | `database-and-models` | `backend/database/migrations/migrations.go`、`backend/apps/shared/models/` |
| 编写请求输入与校验 | `validation-and-input` | `backend/apps/admin/handlers/<resource>/` 同层文件 |
| 登录、JWT、权限码 | `auth-and-authorization` | `backend/apps/shared/middleware/auth.go`、`backend/core/foundation/jwt/` |
| 调度任务、队列、事件 | `queues-and-workflows` | `backend/apps/commands/schedule.go`、`backend/apps/admin/jobs/jobs.go` |
| 编写或修复功能测试 | `testing-laravel-go-apps` | `backend/tests/feature/`、`backend/tests/fixtures/golden/` |
| 前端页面或 Inertia 约定 | `inertia-frontend` | `backend/apps/admin/web.go`、`backend/public/admin/` |
| 升级 `go.laravel.com` | `upgrading-laravel-go` | `backend/go.mod`、`backend/go.work` |

> 提示：无论加载哪个技能，都应先查看相邻文件（sibling files）并沿用现有模式；`backend/AGENTS.md` 明确要求「检查同级文件后再添加新代码，不要引入第二种做法」。

## 定位版本匹配的框架文档

`backend/.agents/skills/writing-laravel-go-apps/scripts/docs-path.sh` 只有一行有效命令：

```sh
go list -m -f '{{.Dir}}/docs' go.laravel.com
```

在 `backend/` 目录下执行（脚本依赖当前目录能找到 `go.mod`）：

```bash
cd backend
bash .agents/skills/writing-laravel-go-apps/scripts/docs-path.sh
```

输出为已安装 `go.laravel.com` 模块内的 `docs` 绝对路径，例如：

```text
C:\Users\...\go\pkg\mod\go.laravel.com@v0.3.0\docs
```

> 提示：若本机 `go` 不在 `PATH`，可按 `backend/README.md` 的说明先设置 `GOROOT=/d/Work/go/.tools/go PATH=/d/Work/go/.tools/go/bin:$PATH`；`backend/scripts/build-binary.sh` 与 `backend/scripts/gen_plugin_imports.sh` 也会自动回退到 `../.tools/go/bin`。

拿到 `<docs>` 后，先读 `<docs>/documentation.md` 的总目录，再按需打开具体指南。`writing-laravel-go-apps/SKILL.md` 给出的主题映射如下：

| 主题 | 指南文件 |
| --- | --- |
| 应用布局、配置、服务、上下文 | `structure.md`、`configuration.md`、`services.md`、`context.md` |
| 路由、处理器、中间件、请求、响应 | `routing.md`、`handlers.md`、`middleware.md`、`requests.md`、`responses.md`、`urls.md` |
| 校验与错误 | `validation.md`、`errors.md` |
| 模型、关系、工厂、查询、迁移 | `models.md`、`model-relationships.md`、`factories.md`、`queries.md`、`migrations.md`、`pagination.md` |
| 认证、授权、验证、密码 | `authentication.md`、`authorization.md`、`verification.md`、`passwords.md` |
| 队列、事件、邮件、通知、调度、工作流 | `queues.md`、`events.md`、`mail.md`、`notifications.md`、`scheduling.md`、`workflows.md` |
| 缓存、会话、文件、HTTP 客户端、限流 | `cache.md`、`session.md`、`filesystem.md`、`http-client.md`、`rate-limiting.md` |
| Inertia、视图、元数据、Vite | `inertia.md`、`views.md`、`head.md`、`vite.md` |
| 时间、字符串、控制台命令 | `time.md`、`strings.md`、`console.md` |
| 测试 | `testing.md` |

升级框架时，同样使用该脚本定位**新版本**的 `<docs>/upgrade.md`，步骤见 [12.2 升级指南](../changelog/upgrade.md)。

## 后端实践以本仓库源码为准

技能包描述的是 Laravel for Go 通用骨架的约定，而 `madong-forge` 已有明确架构约束，技能包中的通用示例不可直接照搬。两者的关键差异如下：

| 关注点 | 技能包通用示例 | 本仓库真实实现 |
| --- | --- | --- |
| 应用结构 | `models/`、`actions/`、`routes/web.go`、`resources/js/` 等骨架目录 | `backend/AGENTS.md` 的四层结构：`apps/{admin,api,install,commands,shared}/`、`core/`、`config/`、`database/`；无 `dao/`、`schema/` |
| 认证方式 | `auth.Session[models.User]{}`、策略函数 | 后台无状态 API，使用 `Authorization: Bearer <jwt>`（SSE 用 `?token=`），见 `backend/apps/shared/middleware/auth.go` |
| 权限实现 | `auth.Ability[models.User]` 策略 | `Permission` 中间件比对 `sys_role_menu → sys_menu.code` 权限码，缓存 5 分钟，见 `backend/apps/admin/services/admin/auth.go` |
| 响应格式 | `web.JSON(...)` / `inertia.Render(...)` | `backend/core/foundation/envelope/envelope.go` 统一 `{"code":0,"msg":"...","data":...}`，超过 15 位的数字序列化为字符串 |
| 前端来源 | `resources/js/` + Inertia + React + Vite Plus | 共用契约前端 `template/admin`（Vue Vben Admin），构建产物放在 `backend/public/admin` |
| 队列 / 事件 | job、workflow、listener 注册清单 | `backend/apps/admin/jobs/jobs.go` 与 `backend/apps/admin/listeners/listeners.go` 目前为空切片，仅预留结构 |

> 注意：不要把技能包示例代码中的 `app/models`、`app/actions`、`inertia.Render` 等当作本仓库已存在的包或 API。新增代码前先核对 `backend/AGENTS.md` 与同层源码；如与技能冲突，以本仓库源码与 `backend/scripts/check.sh` 的依赖边界校验为准。

## 验证改动

编写完成后，按 `backend/AGENTS.md` 与 `backend/scripts/check.sh` 执行校验：

```bash
cd backend
bash scripts/check.sh
```

该脚本依次检查 `gofmt`、`bootstrap/plugin_imports.go` 是否最新、`go vet`、`go build`、`go test`、分层依赖边界与目录布局。

## 相关阅读

- [9.1 Skills 是什么](index.md)
- [9.2 目录与索引](catalog.md)
- [9.4 编写自定义 Skill](authoring.md)
