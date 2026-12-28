# 8.6 升级与合并

本节说明框架与模块依赖、数据库迁移、菜单同步、插件升级以及本地配置覆盖的升级约定。目标是保证升级过程可重复、可回滚配置，并且不破坏已发布的迁移历史。

## 模块与 Go 工作区

`backend/` 使用 `go.work` 管理主模块与插件子模块：

`backend/go.work`：

```go
go 1.27

use (
	.
	./plugin
)
```

| 文件 | 模块名 | 关系 |
| --- | --- | --- |
| `backend/go.mod` | `madong` | 要求 `go.laravel.com v0.3.0`、`madong/plugin v0.0.0`，并有 `replace madong/plugin => ./plugin` |
| `backend/plugin/go.mod` | `madong/plugin` | 要求 `go.laravel.com v0.3.0`、`madong v0.0.0`，并有 `replace madong => ..` |

> 注意：`backend/scripts/check.sh` 在 `go vet`、`go build`、`go test` 时均使用 `GOWORK=off` 分别检查两个模块。升级 `go.laravel.com` 时必须同步更新 `backend/go.mod` 与 `backend/plugin/go.mod` 的版本号与 `go.sum`，并分别验证。

升级 `go.laravel.com` 可参照 `backend/.agents/skills/upgrading-laravel-go/SKILL.md` 的步骤：先用 `go list -m -f '{{.Version}}{{if .Replace}} (replaced by {{.Replace.Path}}){{end}}' go.laravel.com` 记录当前版本，再 `go get go.laravel.com@latest` 并阅读新版本附带升级指南，最后执行 `bash scripts/check.sh` 验证。

## 框架迁移：forward-only

`backend/.agents/skills/database-and-models/SKILL.md` 明确规定：

- 迁移为 **forward-only**，没有 `down` 函数或回滚命令；
- **绝不编辑或重命名已在共享/生产环境执行过的迁移**，需要变更时新增一个前向迁移；
- 本地开发且尚未部署时，可编辑未发布迁移并用 `laravel migrate:fresh` 重建；
- MySQL / MariaDB 的 DDL 会隐式提交事务，应把每张表的变更放在独立迁移文件中；
- 所有 `schema.*`、`db.*`、`model.*` 调用都要传递 `ctx`。

框架迁移位于 `backend/database/migrations/`，清单为 `backend/database/migrations/migrations.go` 的 `migrations.All`；手写迁移必须登记到该清单，否则不会执行。

现有框架迁移文件：

```text
backend/database/migrations/
├── 0000_01_01_000000_create_users_table.go
├── 0000_01_01_000001_create_cache_table.go
├── 0000_01_01_000002_create_jobs_table.go
├── 0000_01_01_000003_create_system_tables.go
├── 0000_01_01_000004_create_member_tables.go
├── 0000_01_01_000005_create_generate_tables.go
├── 0000_01_01_000006_create_web_tables.go
├── 0000_01_01_000007_create_review_tables.go
└── migrations.go
```

## 插件迁移与升级

插件数据库位于 `backend/plugin/{key}/resource/database/`，与框架迁移分离：

- 编译期 Go 迁移（`resource/database/migrations/*.go`，经 `core/plugin.RegisterMigrations` 注册）或动态安装包的 `migrations/*.up.sql` 经 `db.Migrator` 应用，记录命名空间为 `plugin:<key>:<name>`；
- Go 迁移的 `Down` 或 `migrations/*.down.sql` 供卸载回滚（`manifest.Uninstall.DropTables == true` 时执行）；
- `seeders/*.json` 按文件名作为表名，带 `id` 的行已存在则跳过。

插件升级由 `backend/core/plugin/upgrade.go` 的 `Upgrade` 执行，要求插件已安装且 `manifest.Version != installed.Version`：

1. 进度 10：把当前 `config/installed.json` 备份到 `backend/storage/plugin/backup/{key}-{installed.Version}.json`；
2. 进度 40：`RunMigrations` 仅执行新增版本化迁移与种子；
3. 进度 60：`ClearPluginMenus` + `InsertPluginMenus` 刷新菜单与权限码；
4. 进度 75：`CopyTemplates` 更新插件前端资源（二进制模式跳过）；
5. 进度 85：`mergeDependencies` 合并依赖声明、保存新 `installed.json`、`upsertSysPlugin` 刷新 `sys_plugin`；
6. 发送 `completed` 事件，返回 `{plugin, from_version, version}`。

> 提示：插件升级同样只允许追加新版本 `*.up.sql`，不要改写已发布版本对应的迁移文件；需要卸载时再依赖对应的 `*.down.sql` 回滚。详见 [7.3 安装与卸载生命周期](../plugin/lifecycle.md) 与 [7.5 插件数据库与菜单](../plugin/database.md)。

## 菜单同步：--sync 与 --full

`backend/apps/commands/config/menu.go` 注册 `madong:migrate-admin-menu` 与 `madong:migrate-web-menu`，种子数据来自 `backend/database/seeders/data/menu/admin.json` 与 `web.json`：

| 参数 | 行为 | 实现 |
| --- | --- | --- |
| `--sync` | 按 `code` 逐行 upsert，保留已有 ID 与未包含在种子中的行 | `backend/database/seeders/menu_sync.go` 的 `SyncMenus(ctx, endpoint, false)` |
| `--full` | 用种子替换整张菜单表 | `SyncMenus(ctx, endpoint, true)` |
| 两者都不传 | `full := c.Full \|\| !c.Sync` 默认为 `full` 模式 | 同上 |

```bash
laravel madong:migrate-admin-menu --sync
laravel madong:migrate-admin-menu --full
laravel madong:migrate-web-menu --sync
laravel madong:migrate-web-menu --full
```

进程内目标 `madong:migrate-admin-menu` / `madong:migrate-web-menu` 在 `init()` 中直接以 `cmdutil.Contains(args, "--full")` 判定是否替换整表。

> 注意：升级已有环境时优先使用 `--sync`（按 `code` 更新插入），避免 `--full` 覆盖数据库中已调整的菜单与权限分配；仅在新环境初始化或明确需要重建时使用 `--full`。插件菜单由 `source='plugin:<key>'` 标识，不在这两条命令的替换范围内。

## 本地配置覆盖

`backend/config/config.go` 的分层优先级（从低到高）：

1. `backend/config/app.json` 内嵌默认值（`//go:embed *.json`）；
2. `backend/config.local.json`（可选，位于后端根目录，被 `.gitignore` 忽略）；
3. `MADONG_*` 环境变量。

`merge` 函数逐字段覆盖 `Plugin`（`mode`、`root`、`runtime`、`admin_template`、`web_template`）、`Lang`（`default`、`locales`、`framework_root`、`admin_locales`、`web_locales`）与 `Upload.Root`；`applyEnv` 覆盖 `MADONG_PLUGIN_MODE`、`MADONG_PLUGIN_ROOT`、`MADONG_PLUGIN_RUNTIME`、`MADONG_PLUGIN_ADMIN_TEMPLATE`、`MADONG_PLUGIN_WEB_TEMPLATE`、`MADONG_LANG_DEFAULT`、`MADONG_LANG_LOCALES`、`MADONG_UPLOAD_ROOT`。

框架级配置（数据库、JWT、日志、缓存）仍在 `backend/.env`，由 `go.laravel.com/config` 加载。JWT 密钥可用 `laravel jwt:secret --print` / `--rotate` 查看或轮换（`backend/apps/commands/maintenance/maintenance.go`）。

> 提示：升级合并时不要提交 `backend/config.local.json` 或 `.env`；保留本机覆盖文件，并用 `MADONG_*` 环境变量在部署层覆盖差异项。

## 升级后验证

```bash
cd backend
bash scripts/gen_plugin_imports.sh
bash scripts/check.sh
laravel route:list
laravel madong:migrate-admin-menu --sync
```

检查清单：

- `go.work`、`backend/go.mod`、`backend/plugin/go.mod` 版本一致，`GOWORK=off` 下两个模块均通过 vet/build/test；
- 新增迁移已在 `backend/database/migrations/migrations.go` 的 `migrations.All` 登记；
- 菜单与权限码通过 `--sync` 同步，`backend/tests/feature/route_contract_test.go` 通过；
- 插件 `installed.json` 与 `sys_plugin` 版本信息一致。

相关章节：[8.1 开发流程](index.md)、[8.3 代码生成与脚手架](codegen.md)、[7.3 安装与卸载生命周期](../plugin/lifecycle.md)。
