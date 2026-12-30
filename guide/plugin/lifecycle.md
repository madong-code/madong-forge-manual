# 7.3 安装与卸载生命周期

`backend/core/plugin/engine.go` 实现了声明式安装引擎，通过 SSE 进度事件推送安装/卸载过程。HTTP 层由 `backend/apps/admin/handlers/plugin/install.go` 的 `bridge` / `stream` 把 `sse.Event` 桥接到 `web.EventStream`（`WithoutEndEvent: true`），路由在 `backend/apps/admin/routes.go` 中以 `.Timeout(0)` 注册；命令行层由 `backend/apps/commands/plugin/plugin.go` 的 `commandSender` 打印事件。

## Install 流程与 SSE 进度

`Install(ctx, p, key, mode, send)` 的 `mode` 为 `"local"` 或 `"remote"`。入口先执行 `ensureOperationAllowed("插件安装")`：当 `install.env.allow_in_production=false` 且当前判定为生产环境时直接拒绝；`Uninstall` 同样受该守卫约束（配置见 [3.5 安装向导](../install/wizard.md)）。进度序列如下：

| 进度 | 消息 | 动作 |
| --- | --- | --- |
| 0 | 插件安装开始 | `LoadManifest` 解析清单；`LoadInstalled` 检查安装标记 |
| 2 | 检测到上次安装模板未完全落盘，重新部署模板 | 仅当 `installed.TemplatesPending == true` 时重新进入安装流程 |
| 5 | 检查本地模块 | 检查 `p.Exists(key)` |
| 10 | 本地模块存在 / 本地模块不存在，开始远程下载 | `remote` 模式调用 `downloadRemote` |
| 35 | 安装检查 | 调用 `CheckInstall`，`OverallStatus != "success"` 则发送 error 并中止 |
| 50 | 执行迁移与种子 | `RunMigrations`（编译期 Go 迁移或版本化 `*.up.sql` + `*.json` 种子） |
| 60 | 安装菜单 | `InsertPluginMenus` |
| 68 | 模板落盘 | `CopyTemplates` 遍历 `admin`/`web` 与独立客户端端点，统计 `Pending` 标记 |
| 80 | 合并插件依赖 | `mergeDependencies` → `MergeNpm` / 依赖状态汇总 / `Registry.Register` |
| 90 | 创建安装标记 | `NewInstalled(manifest)` 与 `marker.Save` |
| 95 | 安装标记创建成功 | `upsertSysPlugin` 写入/刷新 `sys_plugin`，`logPluginAction(ctx, key, "install", "", version)` 写 `sys_plugin_log` |
| completed | 插件安装完成 | 返回 `{plugin, version, templates_pending, dependency_status}` |

若插件已安装且 `TemplatesPending == false`，发送 `warning: 插件已安装，跳过安装` 并结束。任一步失败均通过 `sendError` 发送 `error` 事件终止流。

## Uninstall 流程

`Uninstall(ctx, p, key, send)` 先检查 `manifest.Uninstall.Undeletable`（为真则拒绝，提示「该插件为系统内置插件，不允许卸载」），再按安装逆序执行：

| 进度 | 消息 | 动作 |
| --- | --- | --- |
| 10 | 插件卸载开始 | `LoadManifest` |
| 30 | 回滚迁移 | 仅当 `manifest.Uninstall.DropTables == true`：`RollbackMigrations`（Go 迁移 `Down` 或 `*.down.sql` 逆序回滚） |
| 40 | 卸载菜单 | `ClearPluginMenus` 硬删除 `source='plugin:{key}'` |
| 55 | 清理前端资源 | `DeleteTemplates` 清理 `admin`/`web` 与独立客户端端点 |
| 65 | 移除依赖声明 | `removeDependencies` → `RemoveNpm` + `Registry.Release` |
| 90 | 删除安装配置 | `RemoveInstalled`；`sys_plugin.installed_at` 置空 |
| completed | 插件卸载成功 | `logPluginAction(ctx, key, "uninstall", manifest.Version, "")` |

## install.go 部分重写（对齐 PHP Install.php）

编译期插件可在包根目录提供 `install.go`（由 `register.go` 所在包自动编译），在 `init()` 调用 `core/plugin.RegisterInstallHooks` 注册可选钩子，无需重写整个安装引擎：

| 钩子字段 | 触发位置 |
| --- | --- |
| `BeforeInstall` | 安装检查（进度 35）之后、迁移之前 |
| `InstallMenus` | 替换「安装菜单」步骤（进度 60），可调用 `DefaultInstallMenus` 包装默认行为 |
| `InstallTemplates` | 替换「模板落盘」步骤（进度 68），可调用 `DefaultInstallTemplates` 包装默认行为 |
| `AfterInstall` | 安装标记与 `sys_plugin` 写入之后、completed 之前 |
| `BeforeUninstall` | 卸载开始（进度 10）之后、回滚迁移之前 |
| `UninstallMenus` / `UninstallTemplates` | 替换菜单/模板清理步骤，可调用 `DefaultUninstallMenus` / `DefaultUninstallTemplates` |
| `AfterUninstall` | 安装标记删除之后、completed 之前 |

钩子签名为 `func(ctx context.Context, p Paths, key, version string, send Sender) error`（步骤钩子省略 `version`），`send` 可直接推送 `sse.Progress` 事件。示例见 `backend/plugin/demo/install.go`；未注册的钩子全部回退到引擎默认实现。`core/plugin.ResetInstallHooks` 仅供测试使用，不影响 `ResetExtensions`。

## Delete 流程

`Delete(ctx, p, key)` 无 SSE 流，按以下顺序校验并删除：

1. `p.Exists(key)` 为假 → 「插件不存在，无法删除」；
2. `manifest.Uninstall.Undeletable` 为真 → 「系统内置插件不允许删除」；
3. `LoadInstalled` 存在 → 「插件已安装，请先卸载后再删除」；
4. `os.RemoveAll(p.pluginDir(key))` 删除包目录，`RemoveRelease` 删除发布描述；
5. 删除 `sys_plugin` 行，成功后一并删除 `sys_plugin_log` 中同 `key` 的记录。

## CheckInstall 六类检查

`backend/core/plugin/check.go` 的 `CheckInstall` 返回 `CheckReport{Checks, OverallStatus, Message}`；单项 `Status` 为 `success` / `error` / `warning`，汇总为 `success` 或 `failed`。六类检查为：

| 编号 | 检查组 | 源模式（source） | 二进制模式（binary） |
| --- | --- | --- | --- |
| 1 | 核心部署目标 | `template/admin`、`template/web` 目录存在 | `public/admin` 下有 `js` 与 `index.html`；`IsBaked(key)` 为真 |
| 2 | 目录权限 | 插件源码目录可读；`template/admin/src/plugin`、`template/web/app/plugin` 可写 | 插件源码目录可读；`storage/plugin` 可写 |
| 3 | 插件信息 | `LoadManifest` 成功、`type` 以 `madong` 开头 | 同左 |
| 4 | 安装状态 | `LoadInstalled` 不存在（已安装视为 error） | 同左 |
| 5 | 依赖插件 | `manifest.SupportApps()` 中除自身外的插件均需存在 `installed.json` | 同左 |
| 6 | 框架版本 | 报告 `success`「运行时满足」（Go 运行时拥有框架） | 同左 |

可写性通过尝试写入并删除 `.madong-write-probe` 探测；失败汇总由 `summarizeChecks` 生成「检查失败，发现N个错误：...」。HTTP 端 `GET /plugin/check-environment` 与 `GET /plugin/{key}/check-environment` 复用同一报告（见 `backend/apps/admin/handlers/plugin/dispatch.go`）。

## 安装标记与数据库表

| 载体 | 位置 | 作用 |
| --- | --- | --- |
| `installed.json` | `backend/plugin/{key}/config/installed.json` | 安装事实来源，包含版本、时间、依赖状态与 `templates_pending` |
| `sys_plugin` | 数据库 | 市场展示信息（`title`、`desc`、`author`、`version`、`support_app`、`status`、`installed_at`），由 `upsertSysPlugin` 维护 |
| `sys_plugin_log` | 数据库 | 安装/卸载/发布动作日志，由 `backend/core/plugin/release.go` 的 `logPluginAction` 写入 |
| `dependency-usage.json` | `backend/storage/plugin/dependency-usage.json` | npm 包与插件的归属关系，由 `core/plugin/registry.go` 维护 |

## Upgrade 备份与升级

`backend/core/plugin/upgrade.go` 的 `Upgrade(ctx, p, key, send)` 要求插件已安装且 `manifest.Version != installed.Version`（相同版本返回 `warning: 插件已是最新版本`），进度为：

| 进度 | 消息 | 动作 |
| --- | --- | --- |
| 10 | 备份当前安装状态 | 将 `installed.json` 原样复制到 `storage/plugin/backup/{key}-{installed.Version}.json` |
| 40 | 执行升级迁移与种子 | `RunMigrations`（仅应用新增的 `*.up.sql` 与种子） |
| 60 | 刷新菜单与权限 | `ClearPluginMenus` + `InsertPluginMenus` |
| 75 | 更新插件前端资源 | `CopyTemplates` |
| 85 | 合并插件依赖 | `mergeDependencies` + `marker.Save` + `upsertSysPlugin` |
| completed | 插件升级完成 | 返回 `{plugin, from_version, version}` |

HTTP 层还提供 `GET /plugin/{key}/upgrade-logs`（`backend/apps/admin/handlers/plugin/dispatch.go`，权限码 `plugin:market:upgrade-logs`）。

## 同步源、导出与批量操作

`backend/core/plugin/batch.go` 把单插件生命周期扩展为批量能力，HTTP 层位于 `backend/apps/admin/handlers/plugin/batch.go`，CLI 位于 `backend/apps/commands/plugin/batch.go`（详见 [7.7 插件命令](command.md)）：

| 操作 | 后台端点（`/adminapi` 前缀） | 权限码 | 说明 |
| --- | --- | --- | --- |
| 同步源 | `POST /plugin/sync` | `plugin:market:install` | `SyncSource` 调用 `SyncPlugins` 把本地清单同步到 `sys_plugin`，可传 `keys` 限定 |
| 导出单插件 zip | `GET /plugin/{key}/export` | `plugin:market:download` | `ExportZip` → `BuildZip`，直接返回 `application/zip` 附件流；`/plugin/{key}/download` 同时给出 `download_url` |
| 全选/多选打包 zip | `POST /plugin/develop/batch-build` 或 `POST /plugin/batch-build` | `plugin:develop:build` | `BatchBuild` 逐个 `Publish` 后生成 `storage/plugin/batch_<timestamp>.zip`，支持 `keys` 或 develop `ids`，空参数即全部本地插件 |
| 下载批量包 | `GET /plugin/batch-download?file=batch_*.zip` | `plugin:market:download` | 仅允许 `storage/plugin/` 下 `batch_*.zip` 文件名，拒绝路径穿越 |
| 批量安装 / 卸载 | `POST /plugin/batch-install`、`POST /plugin/batch-uninstall` | `plugin:market:install` / `plugin:market:uninstall` | SSE 逐条执行 `Install` / `Uninstall`，每个插件的 `completed` 转为 `progress`，整批结束才发一次 `completed` |

打包与导出始终沿用插件的 `.gitignore` 忽略列表（`config/installed.json` 永不入包）；产物落在 `backend/storage/plugin/`（`<key>.zip`、`<key>.release.json`、`batch_<timestamp>.zip`）。

> 创建插件（`POST /plugin/develop`）时，`icon`、`cover` 可传前端头像上传返回的 `/upload/avatar/...` 路径（映射到 `backend/storage/app/public/...`）、data URI 或原始 base64；图片无法解析时回退占位 PNG，创建失败会自动清理半成品插件目录，避免后续提示「插件目录已存在」。插件包及其 `tests/` 归属插件目录、随插件包分发，不随主仓库提交。

> 注意：升级迁移为 forward-only，新增 `resource/database/migrations/*.go` 编译期迁移（或动态安装回退用的 `*.up.sql`）时不要修改已执行的迁移版本；Go 迁移的 `Down`（或 `*.down.sql`）用于卸载回滚。数据库与菜单细节见 [7.5 插件数据库与菜单](database.md)。
