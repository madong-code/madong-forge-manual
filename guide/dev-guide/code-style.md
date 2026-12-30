# 8.4 编码规范与架构边界

`backend/AGENTS.md` 定义分层与命名约定，`backend/scripts/check.sh` 将其固化为可执行的质量门禁。两者共同保证「核心不依赖应用、表现层不碰数据库、领域层不碰 HTTP、命令中心不依赖后台应用」。

## 强制导入边界（scripts/check.sh）

`assert_no_import` 与 `assert_no_regex` 在排除 `*_test.go` 后扫描 `*.go`：

| 范围 | 禁止导入 / 调用 | 门禁说明 |
| --- | --- | --- |
| `backend/core/` | `madong/apps/`、`madong/apps/shared` | `core must not import apps`、`core must not import shared` |
| `backend/apps/*/services/` | `madong/apps/[a-z]+/handlers`、`go.laravel.com/web` | `service must not import any handlers`、`service must not import web` |
| `backend/apps/*/handlers/` | `go.laravel.com/db`、`db.Table(` | `handlers must not import db`、`handlers must not call db.Table` |
| `backend/apps/shared/models/` | `madong/apps/[a-z]+/handlers`、`go.laravel.com/web` | 模型保持纯数据与构建块 |
| `backend/apps/shared/enum/` | `madong/apps/[a-z]+/handlers` | 枚举保持纯数据 |
| `backend/apps/commands/` | `madong/apps/admin/` | `commands must not import admin` |
| `backend/plugin/*/internal/handlers/` | `go.laravel.com/db` | 插件表现层边界 |
| `backend/plugin/*/internal/services/` | `go.laravel.com/web` | 插件领域层边界 |
| 跨插件 / 宿主导入 | `madong/plugin/{other}/...`、`madong/plugin/[^"]+/internal/` | 插件不得导入其他插件，宿主不得导入插件 `internal/` |

> 提示：命令中心通过 `backend/apps/commands/registry/registry.go` 与各分组 `init()` 解耦；应用与插件命令都注册进该共享注册表，避免形成对 `apps/admin` 的反向依赖。

## 目录布局检查

`backend/scripts/check.sh` 还校验：

- 必备文件：`go.work`、`plugin/go.mod`、`bootstrap/plugin_imports.go`；
- `.gitignore` 不得忽略 `/apps` 源码目录，且必须含 `/storage/plugin/` 与 `/config.local.json`；
- `apps/commands/registry/registry.go` 必须存在，且不得有 `apps/commands/*_commands.go` 形式的旧扁平文件；
- 禁止遗留顶层 `plugins/`、`runtime/`、`resource/`、`app/`、`shared/`、`apps/platform/`；
- 框架数据库必须在根目录 `backend/database/`，不得存在 `backend/apps/admin/database`；
- `apps/admin`、`apps/api`、`apps/install`、`apps/shared` 均须具备 `lang/` 目录（通过 `//go:embed lang` 嵌入，由 `core/lang.RegisterAppTranslations` 注册到 `app.<app>.*` 命名空间）；
- 插件内不得遗留 `app/` 目录；
- 禁止 `dao/`、`schema/`、`adminapi/` 目录（`database/schema` 除外）。

## 命名与代码风格

依据 `backend/AGENTS.md` 与 `backend/.agents/skills/`：

- **目录与文件**：应用按资源/领域分组，文件名 `snake_case.go`；包名为目录基名，小写单数风格。
- **处理器**：保持精简、资源导向，使用标准 CRUD 动作 `Index`、`Show`、`Create`、`Store`、`Edit`、`Update`、`Destroy`；不符合这些动词的操作建子资源包，不向既有资源追加自定义动词函数。
- **服务层**：拥有业务编排与查询，直接传入 `context.Context`；使用 `db.Table` / `models` / `database` 时须绑定参数并白名单化用户可选的排序列，禁止拼接不可信输入到原始 SQL。
- **模型**：纯 Go 结构体，不嵌入基类；每个字段带 `json` 标签，可空列用指针，有数据库默认值的列用 `db:",default"`；关系通过 `model` 标签声明，不依赖懒加载。采用「单表对应一个模型文件」：`apps/shared/models/sys_*.go`、`plugin/ai/internal/models/ai_*.go` 按 `TableName()` 命名；整行查询使用与真实表列严格一致的强类型 row struct，避免 `Get[map[string]any]`。
- **路由归档**：应用根目录只保留薄门面（`apps/admin/routes.go`、`apps/api/routes.go`），域路由按资源拆到 `apps/<app>/routes/*.go` 并由 `Mount` 统一装配；插件路由按 `internal/routes/admin.go` 与 `api.go` 拆分。生成式分发表（`dispatch_table.go`、`routes_meta.json`）由脚本维护，不手工编辑。
- **注释**：克制使用，只解释非显而易见的「为什么」，不逐行复述代码。
- **结构**：优先清晰领域名、短函数与浅层次，不引入推测性的仓储或抽象包装。
- **格式化**：`gofmt -l .` 必须为空；提交前可执行 `gofmt -w .` 与 `go vet ./...`。

## 测试约定

- 本地回归测试放在 `backend/tests/feature/`（`package feature_test`），按资源组织文件，例如 `tests/feature/plugin_lifecycle_test.go`；该目录被 `.gitignore` 忽略，不随主仓库提交，框架基线仅保留 `tests/tests.go` 与 `tests/fixtures/`。
- 使用真实测试数据库与框架 fakes，不 mock 查询构造器（见 `backend/.agents/skills/testing-laravel-go-apps/SKILL.md`）。
- 需要时间推进/冻结时使用 `client.Travel`、`client.TravelTo`、`client.Freeze`、`client.FreezeSecond`，不使用 `time.Sleep`。
- `backend/scripts/check.sh` 以 `GOWORK=off go test -count=1 ./...` 分别测试主模块与 `plugin` 子模块。

详见 [8.5 测试指南](testing.md)。

## 提交前检查清单

```bash
cd backend
gofmt -w .
bash scripts/gen_plugin_imports.sh
bash scripts/check.sh
```

```text
必须全部通过：
[ ] gofmt -l . 无输出
[ ] bootstrap/plugin_imports.go 与脚本生成结果一致
[ ] go vet / go build / go test（主模块 + plugin 子模块）
[ ] 四层架构与插件 internal 边界无违规
[ ] 目录布局与 .gitignore 规则无违规
```

相关章节：[8.1 开发流程](index.md)、[8.3 代码生成与脚手架](codegen.md)、[7.1 插件开发总览](../plugin/index.md)。
