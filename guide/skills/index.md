# 9.1 Skills 是什么

本节介绍 `backend/.agents/skills` 下的 AI 协作技能包（Skill Pack）及其与 `madong-admin-go` 后端开发的关系，帮助开发者理解「框架文档、技能约定、本仓库源码」三者的分工。

## 定位

`backend/.agents/skills/` 是随后端仓库一起维护的一组面向 AI 编码助手的 Markdown 技能说明，每个技能目录包含一个 `SKILL.md`，通过 YAML frontmatter 声明 `name` 与 `description`，正文给出某一领域的约定、常见陷阱与示例。

`backend/AGENTS.md` 的「Skills」章节明确要求：处理对应领域工作时，加载 `.agents/skills/` 下相关技能。当前共 8 个技能包，目录与索引见 [9.2 目录与索引](catalog.md)。

## 与后端开发的关系

| 层次 | 来源 | 作用 | 权威性 |
| --- | --- | --- | --- |
| 框架 API 事实 | `go.laravel.com` 模块自带的 `docs/*.md` | 查询 `go.laravel.com` 当前版本的真实函数签名与行为 | 框架 API 的最终依据 |
| 通用开发约定 | `backend/.agents/skills/<name>/SKILL.md` | 指导 AI 按 Laravel for Go 的惯用法写路由、处理器、模型、验证、测试等 | 通用约定与示例 |
| 项目专属事实 | `backend/AGENTS.md` 与 `backend/**` 源码 | 决定本仓库的分层、目录、命令、配置与契约 | 后端实践的最高依据 |

这三层存在明确的优先级：`backend/AGENTS.md` 与源码描述的是 `madong-admin-go` 的实际实现，技能包中的通用示例（例如 `models/`、`resources/js/`、`inertia.Render` 等）来自 Laravel for Go 骨架，不可直接照搬到本仓库。

> 提示：本仓库是单租户应用（`backend/AGENTS.md` 明确指出不存在 `platform` 或租户层），也没有 `dao/`、`schema/` 目录；服务层负责查询，处理器层负责请求解析与 `envelope` 响应。

> 注意：`backend/AGENTS.md` 明确要求「先查已安装版本的框架文档，不要凭经验猜测 `go.laravel.com` API」。`madong-admin-go` 已有明确架构约束，技能包中的通用示例不可直接照搬；技能包中最基础的 `writing-laravel-go-apps` 即为此提供文档定位脚本，详见 [9.3 使用方式](usage.md)。

## 技能包能解决什么问题

- 让 AI 编码助手在添加路由、模型、迁移、验证规则、测试时遵循统一的目录与命名习惯。
- 提前规避通用骨架与 `madong-admin-go` 的差异，例如没有 `r.Input` / `r.String` 这类无类型输入助手、迁移是 forward-only、后台任务必须显式注册。
- 在升级 `go.laravel.com` 时提供按版本顺序阅读 `<docs>/upgrade.md` 的标准流程。

## 边界与不足

- 技能包**不是**可执行的后端代码，也不参与 `go build` 或运行时。
- 技能包中的部分示例面向通用的 Inertia + React 骨架；`madong-admin-go` 后台使用的是共用契约前端 `template/admin`（Vue Vben Admin），后台静态资源在 `backend/public/admin`，因此 `inertia-frontend` 主要作为框架侧约定参考，不能据此假定本仓库存在 `resources/js/`。
- 仓库当前没有 `CHANGELOG` 文件；MCP 服务端点已实现，配置与扩展方式见 [6.1 MCP 工具现状](../backend/mcp/index.md) 与 [12.1 版本记录](../changelog/index.md)。

如需扩展团队自己的技能，参见 [9.4 编写自定义 Skill](authoring.md)。
