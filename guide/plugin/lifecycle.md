# 7.3 安装与卸载生命周期

`backend/core/plugin/engine.go` 实现了声明式安装引擎，沿用 PHP `PluginInstallService` / `PluginUninstallService` / `PluginDependencyService` 的 SSE 进度契约。HTTP 层由 `backend/apps/admin/handlers/plugin/install.go` 的 `bridge` / `stream` 把 `sse.Event` 桥接到 `web.EventStream`（`WithoutEndEvent: true`），路由在 `backend/apps/admin/routes.go` 中以 `.Timeout(0)` 注册；命令行层由 `backend/apps/commands/plugin/plugin.go` 的 `commandSender` 打印事件。

## Install 流程与 SSE 进度

`Install(ctx, p, key, mode, send)` 的 `mode` 为 `"local"` 或 `"remote"`。进度序列如下：

| 进度 | 消息 | 动作 |
| --- | --- | --- |
| 0 | 插件安装开始 | `LoadManifest` 解析清单；`LoadInstalled` 检查安装标记 |
| 2 | 检测到上次安装模板未完全落盘，重新部署模板 | 仅当 `installed.TemplatesPending == true` 时重新进入安装流程 |
| 5 | 检查本地模块 | 检查 `p.Exists(key)` |
| 10 | 本地模块存在 / 本地模块不存在，开始远程下载 | `remote` 模式调用 `downloadRemote` |
| 35 | 安装检查 | 调用 `CheckInstall`，`OverallStatus != "success"` 则发送 error 并中止 |
| 50 | 执行迁移与种子 | `RunMigrations`；若无受管迁移则回退 `RunInstallSQL` |
| 60 | 安装菜单 | `InsertPluginMenus` |
| 68 | 模板落盘 | `CopyTemplates`，统计 `Pending` 标记 |
| 80 | 合并插件依赖 | `mergeDependencies` → `MergeNpm` / `ComposerStatuses` / `Registry.Register` |
| 90 | 创建安装标记 | `NewInstalled(manifest)` 与 `marker.Save` |
| 95 | 安装标记创建成功 | `upsertSysPlugin` 写入/刷新 `sys_plugin`，`logPluginAction(ctx, key, "install", "", version)` 写 `sys_plugin_log` |
| completed | 插件安装完成 | 返回 `{plugin, version, templates_pending, dependency_status}` |

若插件已安装且 `TemplatesPending == false`，发送 `warning: 插件已安装，跳过安装` 并结束。任一步失败均通过 `sendError` 发送 `error` 事件终止流。

## Uninstall 流程

`Uninstall(ctx, p, key, send)` 先检查 `manifest.Uninstall.Undeletable`（为真则拒绝，提示「该插件为系统内置插件，不允许卸载」），再按安装逆序执行：

| 进度 | 消息 | 动作 |
| --- | --- | --- |
| 10 | 插件卸载开始 | `LoadManifest` |
| 30 | 回滚迁移 | 仅当 `manifest.Uninstall.DropTables == true`：`RollbackMigrations` + `RunUninstallSQL` |
| 40 | 卸载菜单 | `ClearPluginMenus` 硬删除 `source='plugin:{key}'` |
| 55 | 清理前端模板 | `DeleteTemplates` |
| 65 | 移除依赖声明 | `removeDependencies` → `RemoveNpm` + `Registry.Release` |
| 90 | 删除安装配置 | `RemoveInstalled`；`sys_plugin.installed_at` 置空 |
| completed | 插件卸载成功 | `logPluginAction(ctx, key, "uninstall", manifest.Version, "")` |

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
| 40 | 执行升级迁移与种子 | `RunMigrations`（或回退 `RunInstallSQL`） |
| 60 | 刷新菜单与权限 | `ClearPluginMenus` + `InsertPluginMenus` |
| 75 | 更新前端模板 | `CopyTemplates` |
| 85 | 合并插件依赖 | `mergeDependencies` + `marker.Save` + `upsertSysPlugin` |
| completed | 插件升级完成 | 返回 `{plugin, from_version, version}` |

HTTP 层还提供 `GET /plugin/{key}/upgrade-logs`（`backend/apps/admin/handlers/plugin/dispatch.go`，权限码 `plugin:market:upgrade-logs`）。

> 注意：升级迁移为 forward-only，新增 `*.up.sql` 时不要修改已执行的迁移文件；配套 `*.down.sql` 用于卸载回滚。数据库与菜单细节见 [7.5 插件数据库与菜单](database.md)。
