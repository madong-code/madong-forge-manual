# 8.3 代码生成与脚手架

`backend/` 中的代码生成分为两类：**项目内 `make:*` 脚手架命令**（`backend/apps/commands/make/make.go`）与 **插件静态导入生成器**（`backend/scripts/gen_plugin_imports.sh`）。

## 项目内 make:* 命令

`backend/apps/commands/make/make.go` 在 `init()` 中注册 4 个脚手架命令：

```go
for _, kind := range []string{"controller", "service", "model", "enum"} {
	registry.Register(registry.Entry{Source: "framework", CLI: &MakeCommand{Kind: kind}})
}
```

`MakeCommand` 接收一个 `NAME`（snake_case），将 `-` 转为 `_` 并转小写，拒绝包含 `/\` 的名称，目标文件已存在时报错，使用 `cmdutil.WriteFile` 写入：

| 命令 | 目标目录 | 生成文件 | 生成内容 |
| --- | --- | --- | --- |
| `make:controller <name>` | `handlers/<name>` | `<name>.go` | `Index(r *web.Request) *web.Response`，返回 `envelope.SuccessMsg("ok", []any{})` |
| `make:service <name>` | `services/<name>` | `<name>.go` | `List(ctx context.Context) ([]any, error)` |
| `make:model <name>` | `models` | `<name>.go` | 以 `toCamel(name)` 命名的结构体，含 `ID int64` 与 `db:"id" json:"id"` 标签 |
| `make:enum <name>` | `apps/shared/enum/common` | `<name>.go` | `type <Name> int64` 及 `Disabled = 0`、`Enabled = 1` 常量 |

> 注意：这些命令以当前工作目录为相对根路径生成文件，应在 `backend/`（或对应应用目录）下按目标层次执行；生成的是最小骨架，需按四层架构补充实际实现与注册。

`make:migration`、`make:command`、`make:job` 由已安装的 `go.laravel.com v0.3.0` 框架提供，不在 `backend/apps/commands/make/make.go` 中定义；技能文档 `backend/.agents/skills/database-and-models/SKILL.md` 与 `backend/.agents/skills/queues-and-workflows/SKILL.md` 给出了用法示例：

```bash
laravel make:migration create_posts_table
laravel make:job ProcessPodcast
# 或 go run . make:migration ...
```

> 提示：框架命令生成的文件需要登记到对应清单（如 `database/migrations/migrations.go` 的 `migrations.All`、`jobs.All`），否则不会执行；可用 `laravel list` 核对当前版本实际提供的命令。

## 插件导入生成器

`backend/scripts/gen_plugin_imports.sh` 扫描 `backend/plugin/` 独立 Go 子模块，自动发现同时含 `config/info.json`（兼容 `config/plugin.json`） 与 `register.go`、且未被 `.gitignore` 忽略（即已纳入主仓库管理）的插件，生成 `backend/bootstrap/plugin_imports.go`：

```bash
bash scripts/gen_plugin_imports.sh          # 重新生成
bash scripts/gen_plugin_imports.sh --check  # 校验是否过期（质量门禁使用）
```

生成文件通过静态空白导入与 `coreplugin.MarkBaked(...)` 把插件 Go 代码烘焙进二进制。详细规则见 [7.4 后端扩展注册](../plugin/backend-plugin.md)。

## 菜单与其他生成入口

- 菜单种子同步不是代码生成，而是数据迁移：`laravel madong:migrate-admin-menu --sync` / `--full` 与 `laravel madong:migrate-web-menu --sync` / `--full`（`backend/apps/commands/config/menu.go`）。
- 插件开发 CRUD 脚手架位于 `backend/apps/admin/handlers/plugin/develop.go` 的 `DevelopStore` / `scaffoldPackage`，对齐 `plugin/madong_demo` 生成 `register.go`（编译期迁移与语言包注册）、`install.go`（PHP 式安装/卸载钩子）、`config/info.json`（含 `template` 与 `uninstall` 默认配置）、`resource/database/migrations/0000_01_01_000000_create_<key>_tables.go`、`tests/plugin_test.go`（单个统一测试，不在 `internal/` 各层散落 `*_test.go`）、JSON 种子/菜单与 `resource/template/admin` 前端骨架；不再生成 `install.sql` 或 `*.up.sql` / `*.down.sql`。`icon` / `cover` 接受 `/upload/avatar/...` 上传路径、data URI 或 base64，统一写入 `public/icon.png`、`public/cover.png`，异常时回退占位 PNG；创建失败会回滚已生成的插件目录。
- `backend/apps/admin/dispatch.go` 与 `backend/core/foundation/enums/catalog.go` 均标注 `DO NOT EDIT`，由生成脚本维护，需要调整时应修改生成规则并重新生成，不要直接改生成结果。
- 发布构建：`backend/scripts/build-binary.sh` 先执行 `gen_plugin_imports.sh`，再复制插件包内前端资源到共用契约前端 `template/admin/src/plugin/{key}` 并构建 `backend/public/admin`。

完整流程见 [8.1 开发流程](index.md) 与 [8.2 新增业务模块](new-module.md)。
