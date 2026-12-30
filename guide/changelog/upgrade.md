# 12.2 升级指南

本节说明升级 `madong-admin-go` 及 `go.laravel.com` 依赖的标准流程，覆盖 `go.mod` / `go.work` 与插件子模块、forward-only 迁移、菜单同步、插件升级与备份、配置覆盖层级以及 `scripts/check.sh` 校验。当前版本基线见 [12.1 版本记录](index.md)。

## 1. 升级前准备

1. 备份数据库与运行目录：至少包含 `.env`、`config.local.json`、`storage/install.lock`（旧版可能在根目录 `install.lock`）、`storage/app/public`（上传文件）、`storage/plugin`（插件安装标记与备份）。
2. 记录当前框架版本（来自 `backend/.agents/skills/upgrading-laravel-go/SKILL.md`）：

```bash
cd backend
go list -m -f '{{.Version}}{{if .Replace}} (replaced by {{.Replace.Path}}){{end}}' go.laravel.com
```

3. 确认 `go 1.27` 工具链可用；若 `go` 不在 `PATH`，按 [11.3 部署问题](../faq/deploy.md) 注入 `GOROOT` 与 `PATH`。

## 2. go.mod / go.work 与插件子模块

Go 工作区由 `backend/go.work` 统一管理（主模块与插件子模块）：

```text
go 1.27

use (
	.
	./plugin
)
```

两个模块通过本地 `replace` 相互指向：

| 文件 | 指令 |
| --- | --- |
| `backend/go.mod` | `replace madong/plugin => ./plugin` |
| `backend/plugin/go.mod` | `replace madong => ..` |

升级 `go.laravel.com` 时，**根模块与插件子模块都要保持一致**（当前均为 `go.laravel.com v0.3.0`）：

```bash
cd backend
# 若 go.mod 没有本地 replace go.laravel.com => ...，可升级：
go get go.laravel.com@latest
go mod tidy
(cd plugin && go mod tidy)
```

> 注意：若 `go.mod` 使用本地 `replace go.laravel.com => ...` 指向本地框架源码，按 `upgrading-laravel-go` 技能要求，不要直接用 `go get` 覆盖它，除非明确要切回发布版；此时应直接阅读本地替换目录的 `docs/upgrade.md`。

升级后按版本从旧到新阅读**新版本**的 `<docs>/upgrade.md`，定位命令：

```bash
cd backend
bash .agents/skills/writing-laravel-go-apps/scripts/docs-path.sh
```

详细框架升级步骤参见 [9.3 使用方式](../skills/usage.md) 与 `backend/.agents/skills/upgrading-laravel-go/SKILL.md`。

## 3. 数据库迁移：forward-only

`backend/.agents/skills/database-and-models/SKILL.md` 明确说明：迁移是 **forward-only**，没有 `down` 函数或回滚命令；框架迁移由 `go.laravel.com` 在事务中执行（MySQL/MariaDB 的 DDL 会隐式提交，因此每个表变更应放在独立迁移文件）。

规则：

| 场景 | 做法 |
| --- | --- |
| 已发布/已在生产执行过的迁移 | **绝不改写或重命名**，新增一条前向迁移文件 |
| 本地尚未部署的迁移 | 可编辑后使用 `laravel migrate:fresh` 重建 |
| 手写的新迁移 | 必须登记到 `backend/database/migrations/migrations.go` 的 `migrations.All`，否则不会执行 |
| 框架托管表 | 使用 `cache.CreateTables`、`queue.CreateTables`、`session.CreateTable` 等内置助手，见 `backend/database/migrations/0000_01_01_000001_create_cache_table.go` 与 `0000_01_01_000002_create_jobs_table.go` |

部署时在执行服务启动前跑一次迁移，生产环境使用 `--force`：

```bash
./madong.exe migrate --force
```

> 提示：多服务器部署时只在一个节点或发布步骤执行迁移；框架会在迁移过程中持有数据库锁，并发执行也只会让每条迁移跑一次（见 `go.laravel.com/docs/deployment.md`）。

## 4. 菜单同步：--sync 与 --full

菜单命令位于 `backend/apps/commands/config/menu.go`，数据来自 `backend/database/seeders/data/menu/{admin,web}.json`：

```bash
# 按 code 增量更新，不删除已有行（推荐用于升级）
go run . madong:migrate-admin-menu --sync
go run . madong:migrate-web-menu --sync

# 用种子表替换整个菜单表（会删除现有行，谨慎使用）
go run . madong:migrate-admin-menu --full
go run . madong:migrate-web-menu --full
```

| 参数 | 行为 |
| --- | --- |
| `--sync` | `seeders.SyncMenus(ctx, endpoint, false)`，按 `code` upsert，不删除已有行 |
| `--full` | `seeders.SyncMenus(ctx, endpoint, true)`，替换菜单表 |
| 两者都不传 | CLI 默认 `full := c.Full || !c.Sync`，即**整表替换**；升级时请显式加 `--sync` |

进程内命令目标 `madong:migrate-admin-menu` / `madong:migrate-web-menu`（`sys_crontab` 可调用）只检测 `--full` 参数：不带 `--full` 时走增量同步。

菜单变更后建议执行 `./madong.exe cache:clear` 清理 `menu_tree`、`menu_list`、`rule_catalog` 与管理员 `perm_codes_<id>` 缓存（见 [11.2 后端问题](../faq/backend.md)）。

## 5. 插件升级与备份

`backend/core/plugin/upgrade.go` 的 `Upgrade` 定义了插件升级流程（SSE 进度事件与安装一致）：

1. 校验 `plugin/<key>` 的 manifest 与已安装标记；版本相同则提示「插件已是最新版本」。
2. **备份当前安装状态**：把安装标记写入 `storage/plugin/backup/<key>-<installed.Version>.json`。
3. 执行插件待运行迁移与种子（`RunMigrations`，仅运行未记录在 `migrations` 表中的新增迁移）。
4. 刷新菜单与权限（`ClearPluginMenus` → `InsertPluginMenus`）。
5. 更新插件前端资源（`CopyTemplates`）、合并插件依赖、更新安装标记并同步 `sys_plugin`。

> 注意：插件 Go 代码属于编译期注册（`backend/core/plugin/extensions.go`「Windows cannot dlopen Go plugins」）。升级含新 Go 代码的插件时，必须重新运行 `bash scripts/gen_plugin_imports.sh` 并重建二进制，再重启服务；二进制模式还需运行 `bash scripts/build-binary.sh` 重新烘焙插件 Vue 页面。详见 [10.2 后端部署与二进制构建](../deploy/backend.md)。

升级前仍建议自行备份 `storage/plugin/` 与数据库，因为 forward-only 迁移与菜单刷新无法通过回滚命令撤销。

## 6. 配置覆盖：config.local.json 与 MADONG_*

`backend/config/config.go` 的加载优先级（低 → 高）：

1. `backend/config/*.json` 嵌入默认值（`app.json`）。
2. 应用根目录可选的 `config.local.json`（在 `backend/.gitignore` 中，不随源码提交）。
3. `MADONG_*` 环境变量。

| 覆盖项 | config.local.json 键 | 环境变量 |
| --- | --- | --- |
| 插件模式 | `plugin.mode` | `MADONG_PLUGIN_MODE` |
| 插件根目录 | `plugin.root` | `MADONG_PLUGIN_ROOT` |
| 插件运行时目录 | `plugin.runtime` | `MADONG_PLUGIN_RUNTIME` |
| 后台共用契约前端 | `plugin.admin_template` | `MADONG_PLUGIN_ADMIN_TEMPLATE` |
| 前台共用契约前端 | `plugin.web_template` | `MADONG_PLUGIN_WEB_TEMPLATE` |
| 默认语言 | `lang.default` | `MADONG_LANG_DEFAULT` |
| 语言列表 | `lang.locales` | `MADONG_LANG_LOCALES`（逗号分隔） |
| 上传根目录 | `upload.root` | `MADONG_UPLOAD_ROOT` |

框架配置（DB / JWT / LOG / CACHE / QUEUE）不在此层级，仍在 `.env` 或进程环境中读取。升级后请核对 `APP_DEBUG=false`、`JWT_SECRET`、`DATABASE_URL`、`CACHE_STORE` 与 `SERVER_PORT`，并参考 [10.1 部署总览](../deploy/index.md) 的环境变量清单。

## 7. 发布后校验：scripts/check.sh

`backend/scripts/check.sh` 是完整质量门禁，依次执行：

| 阶段 | 命令 / 检查 |
| --- | --- |
| 格式 | `gofmt -l .` 必须为空 |
| 插件导入 | `bash scripts/gen_plugin_imports.sh --check` |
| 静态分析 | `GOWORK=off go vet ./...` 与 `(cd plugin && GOWORK=off go vet ./...)` |
| 编译 | `GOWORK=off go build ./...` 与插件子模块 `go build` |
| 测试 | `GOWORK=off go test -count=1 ./...` 与插件子模块 `go test` |
| 依赖边界 | `core/` 不导入 `apps/`；`services/` 不导入 handlers 或 `go.laravel.com/web`；`handlers/` 不导入 `go.laravel.com/db` 且不调用 `db.Table`；插件 `internal/` 不被跨插件或宿主导入 |
| 目录布局 | 检查 `go.work`、`plugin/go.mod`、`bootstrap/plugin_imports.go`、`.gitignore` 条目、命令中心分组、各应用 `lang/` 目录及无遗留 `dao/`、`schema/` 等 |

执行与补充验证：

```bash
cd backend
bash scripts/check.sh
go run . route:list
```

发布后建议按部署方式执行 `./madong.exe schedule:interrupt`（存在秒级任务时）、重启服务与进程守护，并确认 `/up` 健康检查与 `/admin`、`/install` 静态资源可访问，详见 [10.5 进程守护与定时任务](../deploy/supervisor.md)。

## 相关阅读

- [12.1 版本记录](index.md)
- [9.3 使用方式](../skills/usage.md)
- [10.2 后端部署与二进制构建](../deploy/backend.md)
- [11.3 部署问题](../faq/deploy.md)
