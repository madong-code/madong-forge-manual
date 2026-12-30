# 7.1 插件开发总览

`madong-admin-go` 的插件体系由两部分组成：**编译期扩展（Go 代码随主程序编译）** 与 **声明式安装生命周期（配置、SQL、菜单、插件前端资源随安装流程落盘）**。两者分工明确：Go 后端无法通过 `dlopen` 在 Windows 上动态加载插件，因此路由、命令、枚举、翻译等代码能力在编译期烘焙；数据库表、菜单、插件前端资源与 npm 依赖声明则通过 `core/plugin` 引擎按安装/卸载流程管理。

## 核心设计

| 维度 | 机制 | 真实源码 |
| --- | --- | --- |
| 代码扩展 | 编译期 `init()` 注册 + 静态空白导入烘焙 | `backend/plugin/demo/register.go`、`backend/bootstrap/plugin_imports.go`、`backend/core/plugin/extensions.go` |
| 安装生命周期 | 声明式 `Install` / `Uninstall` / `Delete` / `Upgrade` + SSE 进度 | `backend/core/plugin/engine.go`、`backend/core/plugin/upgrade.go` |
| 数据库与菜单 | 版本化 SQL 迁移 + JSON 种子 + `sys_menu` 注入 | `backend/core/plugin/migrations.go`、`backend/core/plugin/menus.go` |
| 插件前端资源 | 源模式复制、隔离到 `storage/plugin/trash`；二进制模式跳过 | `backend/core/plugin/templates.go`、`backend/core/plugin/mode.go` |
| 依赖声明 | 合并 `package.json` 声明，不执行下载 | `backend/core/plugin/deps.go`、`backend/core/plugin/registry.go` |
| 命令行入口 | 命令中心 `madong-plugin:*` 组（含同步/导出/批量） | `backend/apps/commands/plugin/plugin.go`、`backend/apps/commands/plugin/batch.go` |
| 同步源 / 导出 / 全选打包 | `SyncSource` / `ExportZip` / `BatchBuild` / `BatchInstall` / `BatchUninstall` | `backend/core/plugin/batch.go`、`backend/apps/admin/handlers/plugin/batch.go`；zip 产物落在 `storage/plugin/` |

> 提示：示例插件 `backend/plugin/demo/` 是完整的参考实现，涵盖四层 Go 代码、迁移与种子、菜单、多语言、前端资源与编译期扩展注册，建议先通读该目录再开发新插件。插件包及其 `tests/` 由插件管理器分发（被主仓库 `.gitignore` 忽略），不随主仓库提交。

## 示例插件 demo

`backend/plugin/demo/config/info.json` 定义了插件清单：

```json
{
  "key": "demo",
  "title": "Go 示例插件",
  "version": "1.0.0",
  "type": "madong:app",
  "uninstall": {
    "drop_tables": true,
    "remove_dependencies": true,
    "undeletable": false
  }
}
```

`backend/plugin/demo/register.go` 在 `init()` 中完成六类注册：

- `RegisterAdminRoutes` / `RegisterAPIRoutes`：后台与前台 API 路由；
- `RegisterEnums`：`plugin.demo.NoteStatus` 及别名 `sys_demo_note_status`；
- `RegisterTranslations`：`zh_CN` 与 `en` 语言包；
- `RegisterMorphMaps`：`demo_note` 审核多态别名与 `demo_notes` 字段映射；
- `RegisterCommands`：`demo:notes-count` 命令。

## 开发路径

1. 按 [7.2 插件目录结构](directory.md) 准备 `config/`、`resource/`、`public/`、`internal/`、`register.go` 与 `install.go`；后台 `POST /plugin/develop` 脚手架按框架示例自动生成为这一结构，不生成 SQL 文件。
2. 按 [7.4 后端扩展注册](backend-plugin.md) 编写四层代码与 `register.go`，在 `install.go` 中按需重写安装/卸载钩子，再运行 `scripts/gen_plugin_imports.sh` 烘焙插件包。
3. 按 [7.5 插件数据库与菜单](database.md) 编写 `resource/database/migrations/*.go` 版本化 Go 迁移、JSON 种子与 `resource/data/menu/admin.json`（仅在无需编译烘焙的动态安装场景才回退到 `*.up.sql` / `*.down.sql`）。
4. 按 [7.6 共用契约前端与资源](frontend-plugin.md) 放置 `resource/template/{admin,web}` 与 `public/` 图标资源。
5. 在 `tests/plugin_test.go` 编写插件统一测试（不在 `internal/` 各板块散落 `*_test.go`），再按 [7.3 安装与卸载生命周期](lifecycle.md) 或 [7.7 插件命令](command.md) 安装并验证。

> 注意：`backend/AGENTS.md` 与 `backend/scripts/check.sh` 对插件施加了与主应用相同的架构边界检查，且禁止跨插件导入 `internal/` 包。插件间交互应通过 `core/plugin` 的注册表完成。

## 与其他章节的关系

- 开发工作流与质量门禁：[8.1 开发流程](../dev-guide/index.md)、[8.4 编码规范与架构边界](../dev-guide/code-style.md)。
- 脚手架与插件导入生成：[8.3 代码生成与脚手架](../dev-guide/codegen.md)。
- 插件升级备份机制：[8.6 升级与合并](../dev-guide/upgrade.md)。
