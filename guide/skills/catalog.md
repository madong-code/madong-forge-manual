# 9.2 目录与索引

本节逐一列出 `backend/.agents/skills` 下的 8 个技能包，条目来自 `backend/AGENTS.md` 的「Skills」清单与各目录的 `SKILL.md` frontmatter（`name`、`description`）。

## 目录结构

```text
backend/.agents/skills/
├── writing-laravel-go-apps/
│   ├── SKILL.md
│   └── scripts/docs-path.sh
├── database-and-models/SKILL.md
├── validation-and-input/SKILL.md
├── auth-and-authorization/SKILL.md
├── queues-and-workflows/SKILL.md
├── testing-laravel-go-apps/SKILL.md
├── inertia-frontend/SKILL.md
└── upgrading-laravel-go/SKILL.md
```

只有 `writing-laravel-go-apps` 附带可执行脚本 `scripts/docs-path.sh`，其余技能包均只包含 `SKILL.md`。

## 技能总表

| 技能名称 | 用途（来自 `backend/AGENTS.md` 与 `SKILL.md`） | 典型触发场景 |
| --- | --- | --- |
| `writing-laravel-go-apps` | 定位版本匹配的框架文档，规范应用结构、资源型处理器、Action 函数与 Go 风格 | 新增功能、路由、处理器、服务、命令或任何后端应用代码 |
| `database-and-models` | 模型、关系、查询、forward-only 迁移、schema 构造器与 factories | 创建或修改 `models/`、`database/migrations/`、编写查询与工厂 |
| `validation-and-input` | 类型化请求体（`r.Validate`）、查询结构体（`r.Query`）、`validation.For` 规则与自定义规则 | 定义输入/查询结构体、PATCH 部分更新、编写自定义校验规则 |
| `auth-and-authorization` | 会话/请求认证、`models.CurrentUser`、`auth.Ability` 策略与权限检查 | 登录、登出、受保护路由、策略、邮箱验证、密码重置 |
| `queues-and-workflows` | 队列任务、持久化工作流、事件、监听器与定时任务 | 添加 job、workflow、event、listener 或调度任务 |
| `testing-laravel-go-apps` | 编写 HTTP 功能测试、数据库/factory/seeder 准备、子系统 fake、直接测试任务与调度逻辑 | 新增或修改 `tests/` 下的测试 |
| `inertia-frontend` | Inertia v3 + React + TypeScript 页面、表单、共享 props 与 Vite Plus 资源 | 修改 `resources/js/`、`resources/css/`、`resources/views/` 或 Inertia 响应 |
| `upgrading-laravel-go` | 升级 `go.laravel.com` 到最新/指定版本，按 `<docs>/upgrade.md` 应用变更并验证构建与测试 | 升级、更新或 bump `go.laravel.com` |

## 各技能要点

### writing-laravel-go-apps

- 通过 `.agents/skills/writing-laravel-go-apps/scripts/docs-path.sh` 定位已安装 `go.laravel.com` 的 `docs/` 目录，从 `<docs>/documentation.md` 或专题文档入手。
- 处理器按资源分包并坚持标准 CRUD 动作（`Index`、`Create`、`Store`、`Show`、`Edit`、`Update`、`Destroy`）；非标准操作拆为子资源包，而不是在原处理器里加自定义动词。
- 处理器保持精简：读取类型化输入、授权、委托 `actions/` 或 `services/`、返回 `*web.Response`；时间统一用 `date.Now(ctx)`。
- 本仓库在 `backend/AGENTS.md` 中将这一习惯落实为四层架构：入口、表现层、应用/领域层、数据与基础设施层。

### database-and-models

- 模型是放在 `models/` 的普通 Go 结构体，不嵌入基类；可空列用指针字段，有数据库默认值的列加 `db:",default"`。
- 关系通过 `model:"belongs_to"`、`model:"has_many"` 等标签声明，**不会懒加载**，必须用 `.With(...)` 或 `model.Related`。
- 迁移为 forward-only，没有 `down` 函数或回滚命令；手写的迁移必须登记到 `database/migrations/migrations.go` 的 `migrations.All` 才会执行。

### validation-and-input

- 请求体与查询串严格分离：`r.Validate[T]()`、`r.Bind[T]()` 只读请求体；`r.Query[T]()`、`r.QueryInto(&filters)` 只读查询串；不存在 `r.Input`、`r.String`、`r.File`。
- 规则定义在指针接收者的 `Rules() validation.Rules` 中，使用 `validation.For`；不要把模型结构体直接作为 `r.Validate[models.Post]()` 的目标，避免批量赋值。
- 金额与精确小数使用 `numeric.Decimal`，不要用 `float64`。

### auth-and-authorization

- 用户模型实现 `auth.Authenticatable`，密码与 `RememberToken` 字段必须带 `json:"-"`。
- 认证不等于授权，校验也不等于授权；受保护操作要显式检查权限策略（`auth.Authorize`），跨租户隔离场景优先返回 `404` 而非 `403`。
- 本仓库的后台实际使用 `JWTAuth` 与 `Permission` 中间件，而非该技能示例中的 `auth.Session` 模式，见 [11.2 后端问题](../faq/backend.md)。

### queues-and-workflows

- Laravel for Go 不做文件自动发现：job 要登记到 `jobs.All`，workflow 到 `workflows.All`，listener 到 `listeners.All`，command 到 `commands.All`。
- job 结构体只携带可序列化字段或 ID，模型字段使用 `queue:"model"` 标签；数据库队列/工作流需注册 `queue.CreateTables` / `workflow.CreateTables`。
- 本仓库 `backend/apps/admin/jobs/jobs.go` 与 `backend/apps/admin/listeners/listeners.go` 目前为空切片，属于预留状态，见 [11.2 后端问题](../faq/backend.md)。

### testing-laravel-go-apps

- 优先写 HTTP 功能测试（`client.Get`、`client.Post`、`client.PostJSON` 等），用 `queuetest.New`、`mailtest.New` 等 fake 隔离副作用，测试真实行为而不是框架内部。
- 保持 `laraveltest.RefreshDatabase` 开启，不硬编码自增 ID；job、listener 和调度逻辑在独立测试文件中直接调用。
- 本地回归测试集中在 `backend/tests/feature/`（被 `.gitignore` 忽略，不随主仓库提交）；主仓库仅保留框架测试基线 `backend/tests/tests.go` 与 `backend/tests/fixtures/golden/` 接口契约快照，插件测试归属 `backend/plugin/<key>/tests/`。

### inertia-frontend

- 描述 Inertia v3 + React + TypeScript + Tailwind v4 的页面、表单、`<Link>`、`<Form>`、共享 props 与 `npm run types:check` / `npm run check` / `npm run build` 验证命令。
- `backend/AGENTS.md` 也收录了前端检查命令，但 `madong-admin-go` 的前端源码在共用契约前端 `template/admin`，生产静态包位于 `backend/public/admin`，详见 [10.3 前端静态资源](../deploy/frontend.md)。

### upgrading-laravel-go

- 先记录当前版本，再按需升级 `go.laravel.com`（若 `go.mod` 使用本地 `replace` 则不要盲目 `go get`），随后运行 `docs-path.sh` 读取**新版本**的 `<docs>/upgrade.md`。
- 按版本从旧到新依次应用变更，最后执行 `gofmt -w .`、`go vet ./...`、`go test ./...`、`go run . route:list`。
- 本仓库自身的升级约定见 [12.2 升级指南](../changelog/upgrade.md)。

## 相关阅读

- [9.1 Skills 是什么](index.md)
- [9.3 使用方式](usage.md)
- [9.4 编写自定义 Skill](authoring.md)
