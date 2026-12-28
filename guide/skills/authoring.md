# 9.4 编写自定义 Skill

本节说明 `backend/.agents/skills` 下自定义技能的 `SKILL.md` 约定、frontmatter 字段、目录组织方式，以及如何把 Madong 项目专属后端规则沉淀为团队可复用的技能。

## 何时需要自定义 Skill

当团队反复向 AI 编码助手重复同一类项目约束时，适合新增或扩充技能文件，例如：

- `/adminapi` 新增接口必须登记权限码并同步 `backend/tests/fixtures/golden/route_contract.json` 契约。
- 插件代码只能放在 `backend/plugin/<key>/internal/`，跨插件交互走 `core/plugin` 注册。
- 后台响应必须使用 `backend/core/foundation/envelope`，不得直接返回裸 JSON。

> 提示：先检查现有 8 个技能是否已覆盖该主题（见 [9.2 目录与索引](catalog.md)），避免维护两份相互冲突的约定。

## SKILL.md 约定

每个技能目录至少包含一个 `SKILL.md`，采用 Markdown + YAML frontmatter 格式。以 `backend/.agents/skills/validation-and-input/SKILL.md` 为例：

```markdown
---
name: validation-and-input
description: Validates request bodies, query strings, forms, uploads, and custom rules in Laravel for Go. Use when defining input or query structs, validating requests, handling PATCH updates, or writing custom validation rules.
---

# Validation & Typed Request Input

Consult `<docs>/validation.md` and `<docs>/requests.md` (locate via `.agents/skills/writing-laravel-go-apps/scripts/docs-path.sh`) for the full rule catalog, nested/list validation, custom messages, and custom rule APIs.

## Core Rules & Footguns

- ...
```

字段与结构约定：

| 部分 | 要求 | 说明 |
| --- | --- | --- |
| `name` | 必填，与目录名一致 | 使用 `kebab-case`，例如 `database-and-models` |
| `description` | 必填，一句话 | 说明技能能力及「Use when ...」触发场景，便于助手按场景匹配 |
| 一级标题 | 紧跟 frontmatter | 人类可读的技能标题 |
| 正文 | 用 `##` 分层 | 以清单、表格、短代码块给出可执行约定、常见陷阱与验证命令 |
| 文档定位 | 涉及框架 API 时 | 引用 `.agents/skills/writing-laravel-go-apps/scripts/docs-path.sh`，不要内嵌猜测的 API 签名 |

## 目录结构示例

```text
backend/.agents/skills/
├── writing-laravel-go-apps/
│   ├── SKILL.md
│   └── scripts/docs-path.sh
├── database-and-models/SKILL.md
├── ...
└── madong-admin-api/            # 自定义技能示例
    ├── SKILL.md
    └── scripts/                 # 可选：辅助脚本，仅当确有必要
```

辅助脚本不是必需的：现有 8 个技能中只有 `writing-laravel-go-apps` 提供 `scripts/docs-path.sh`。自定义技能应尽量只新增 `SKILL.md`。

> 注意：`backend/.agents/skills` 属于 `backend/` 目录。本项目要求不随意改动 `backend/**` 源码；若只是想记录团队约定，可先在本手册所属的文档或团队规范中讨论，确认后再向技能目录提交变更。

## 补充项目专属后端规则

推荐在项目专属 `SKILL.md` 中固定以下事实，并全部给出真实源码路径（相对 `D:\Work\go`）：

| 规则领域 | 应写明的真实约束 | 依据 |
| --- | --- | --- |
| 分层边界 | 处理器层不导入 `go.laravel.com/db`、不调用 `db.Table`；服务层不导入 `go.laravel.com/web` 或任何 handlers；`core/` 不导入 `apps/` | `backend/AGENTS.md`、`backend/scripts/check.sh` |
| 目录布局 | `apps/{admin,api,install,commands,shared}/`；框架迁移/种子在根 `database/`，插件数据库在 `plugin/<key>/`；无 `dao/`、`schema/`、`apps/platform/` | `backend/AGENTS.md`、`backend/scripts/check.sh` |
| 插件边界 | Go 代码在 `plugin/<key>/internal/`，静态导入由 `backend/bootstrap/plugin_imports.go` 生成；Windows 不能 `dlopen` Go plugin，采用编译期注册 | `backend/core/plugin/extensions.go`、`backend/scripts/gen_plugin_imports.sh` |
| 配置层级 | `config/*.json` 嵌入默认值 → `config.local.json` → `MADONG_*` 环境变量；框架 DB/JWT/LOG 仍在 `.env` | `backend/config/config.go` |
| 响应契约 | 成功 `{"code":0,"msg":"...","data":...}`，失败 `code:-1` 或 401/403；超过 15 位数字转字符串 | `backend/core/foundation/envelope/envelope.go` |
| 命令与调度 | 命令中心在 `backend/apps/commands/`（共享注册表 `registry/`）；`Schedule` 读取 `sys_crontab`，`singleton=1` 时调用 `WithoutOverlapping()` | `backend/apps/commands/schedule.go` |

自定义技能示例骨架（仅示意格式，路径与命令均来自上述源码）：

```markdown
---
name: madong-admin-api
description: Adds /adminapi handlers, permission codes and route contract updates for the Madong Admin Go port. Use when adding or changing admin endpoints.
---

# Madong Admin API Conventions

Read `backend/AGENTS.md`, `backend/apps/admin/routes.go` and sibling handlers before editing.

## Route & Envelope

- Register routes under `/adminapi` in `backend/apps/admin/routes.go`; attach `middleware.JWTAuth{}` and `middleware.Permission{Codes: ...}` where required.
- Return `envelope.Success` / `envelope.Fail` / `envelope.List` from `backend/core/foundation/envelope`; never call `db.Table` from handlers.

## Verification

```sh
cd backend
bash scripts/check.sh
```
```

## 校验清单

新增或修改技能后，建议逐项确认：

1. `name` 与目录名一致，`description` 写清触发场景。
2. 所有命令、路径、符号都能在 `backend/` 源码中找到，不臆造 API。
3. 涉及框架 API 的内容指向版本匹配的 `<docs>`，而不是凭经验猜测。
4. 与 `backend/AGENTS.md`、`backend/scripts/check.sh` 无冲突。
5. 若新增了辅助脚本，在 `backend/AGENTS.md` 的「Skills」清单中同步说明其用途。

## 相关阅读

- [9.1 Skills 是什么](index.md)
- [9.2 目录与索引](catalog.md)
- [9.3 使用方式](usage.md)
