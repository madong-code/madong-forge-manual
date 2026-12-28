# 7.2 插件目录结构

插件包位于 `backend/plugin/{key}/`，由 `core/plugin/paths.go` 统一解析路径。新布局优先，PHP 遗留的扁平路径（如根目录 `plugin.json`、`app/database/install.sql`、`menu/admin.json`）仅作为读取回退保留。

## 完整目录树

以 `backend/plugin/madong_demo/` 为例，标准插件包结构如下：

```text
backend/plugin/{key}/
├── .gitignore                                  # git 与发布打包忽略列表
├── register.go                                 # 编译期扩展注册入口（init()）
├── config/
│   ├── plugin.json                             # 插件清单（Manifest）
│   └── installed.json                          # 安装标记（不打包进发布包）
├── resource/
│   ├── database/
│   │   ├── migrations/
│   │   │   ├── 0000_01_01_000000_create_demo_notes.up.sql
│   │   │   └── 0000_01_01_000000_create_demo_notes.down.sql
│   │   └── seeders/
│   │       └── demo_notes.json
│   ├── data/
│   │   └── menu/
│   │       └── admin.json
│   └── template/
│       ├── admin/
│       │   ├── api/madong_demo.ts
│       │   └── views/madong_demo/index.vue
│       └── web/                                # 前台模板（可选）
├── public/
│   ├── icon.png
│   └── cover.png
└── internal/
    ├── handlers/
    │   ├── admin/note/note.go
    │   └── api/note/note.go
    ├── services/note/note.go
    ├── models/note.go
    ├── routes/routes.go
    ├── enum/note_status.go
    └── lang/
        ├── zh_CN/common.json
        └── en/common.json
```

> 提示：`internal/` 是 Go 编译器强制的可见性边界：宿主代码与其他插件都不能导入 `backend/plugin/{key}/internal/` 下的包，跨插件交互须通过 `core/plugin` 注册完成。

## 关键路径解析（core/plugin/paths.go）

`core/plugin/paths.go` 定义了 `Paths{Base, Project}`，其中 `Base` 为后端根目录，`Project` 为包含 `template/` 的工作区根目录（`filepath.Dir(basePath)`）。主要方法：

| 方法 | 解析结果（相对 `backend/`） |
| --- | --- |
| `PluginDir(key)` | `plugin/{key}` |
| `InternalDir(key)` | `plugin/{key}/internal` |
| `ConfigDir(key)` | `plugin/{key}/config` |
| `ManifestPath(key)` | `config/plugin.json`（优先），否则根目录 `plugin.json` |
| `InstalledPath(key)` | `config/installed.json`（优先），否则根目录 `installed.json` |
| `ResourceDir(key)` | `plugin/{key}/resource` |
| `DataDir(key)` | `plugin/{key}/resource/data` |
| `MenuPath(key)` | `resource/data/menu/admin.json`（优先），否则 `app/resource/data/menu/admin.json` 或根目录 `menu/admin.json` |
| `DatabaseDir(key)` / `MigrationsDir(key)` / `SeedersDir(key)` | `resource/database` 及其 `migrations`、`seeders` |
| `LangDir(key, locale)` | `plugin/{key}/internal/lang/{locale}` |
| `AdminSourceDir(key)` / `WebSourceDir(key)` | `resource/template/admin`、`resource/template/web` |
| `RuntimeDir()` | `storage/plugin`（由 `config.Get().Plugin.Runtime` 决定） |
| `TrashDir()` / `BackupDir()` / `TempDir()` | `storage/plugin/trash`、`storage/plugin/backup`、`storage/plugin/temp` |
| `ZipPath(key)` / `ReleasePath(key)` / `RegistryPath()` | `storage/plugin/{key}.zip`、`{key}.release.json`、`dependency-usage.json` |
| `AdminTemplateDir(key)` | `template/admin/src/plugin/{key}`（由 `plugin.admin_template` 决定） |
| `WebTemplateDir(key)` | `template/web/app/plugin/{key}`（由 `plugin.web_template` 决定） |
| `AdminPackageJSON()` / `WebPackageJSON()` | `template/admin/package.json`、`template/web/package.json` |
| `PublicAdminDir()` | `public/admin` |

`EnsureDirs()` 负责创建 `storage/plugin` 及其 `trash`、`backup`、`temp` 子目录。

## 清单字段（config/plugin.json）

`core/plugin/manifest.go` 的 `Manifest` 结构体定义：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `key` | string | 插件标识，必须与目录名一致；为空时取目录名 |
| `title` / `description` / `author` | string | 展示信息，写入 `sys_plugin` |
| `version` | string | 版本号，为空默认 `1.0.0` |
| `type` | string | 必须以 `madong` 开头，为空默认 `madong:app` |
| `icon` / `cover` | string | 图标与封面 |
| `support_app` | json.RawMessage | 支持数组、单字符串或逗号分隔字符串；归一化后用于依赖插件检查 |
| `require.composer` / `require.plugins` | map / []string | Composer 声明与依赖插件列表 |
| `npm_require.admin` / `.web` / `.common` | map | 前端 npm 依赖声明 |
| `uninstall.drop_tables` | bool | 卸载时是否执行迁移回滚 |
| `uninstall.remove_dependencies` | bool | 卸载时是否移除依赖声明 |
| `uninstall.undeletable` | bool | 系统内置插件标记，禁止卸载/删除 |
| `uninstall.remove_upload` | *bool | 上传文件清理标记 |

## 安装标记（config/installed.json）

`core/plugin/installed.go` 的 `Installed` 结构体由 `NewInstalled(manifest)` 生成并通过 `Save` 原子写入（临时文件 + rename）：

| 字段 | 说明 |
| --- | --- |
| `name` / `version` | 插件标识与安装版本 |
| `installed_at` | `Y-m-d H:i:s` 格式安装时间 |
| `status` | `"installed"` |
| `templates_pending` | 模板落盘文件数校验失败时的自愈标记 |
| `dependencies` | 按 `composer` / `admin` / `web` 分组的包状态（`pending` / `installed` / `existing` / `failed`） |
| `added_dependencies` | 本插件新增的包名列表，卸载时用于清理 |
| `dependency_status` | 汇总状态：`none` / `installed` / `pending` / `failed`（`failed` 优先于 `pending`） |
| `dependency_updated_at` | 依赖状态更新时间 |

> 注意：引擎通过 `installed.json` 判断插件是否已安装，不依赖数据库；`sys_plugin` 行仅用于市场列表与展示信息同步。

## 目录布局约束

`backend/scripts/check.sh` 强制校验以下布局规则：

- 框架数据库必须在根目录 `backend/database/`，只有插件可在 `backend/plugin/<key>/` 内保留 `resource/database/`；
- 禁止遗留顶层 `plugins/`、`runtime/`、`resource/`、`app/`、`shared/`、`apps/platform/`；
- 禁止 `dao/`、`schema/`、`adminapi/` 目录（`database/schema` 除外）；
- 插件内不得保留旧版 `app/` 目录，必须改名为 `internal/`；
- `go.work`、`plugin/go.mod`、`bootstrap/plugin_imports.go` 必须存在。

完整流程见 [7.3 安装与卸载生命周期](lifecycle.md) 与 [7.4 后端扩展注册](backend-plugin.md)。
