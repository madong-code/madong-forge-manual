# 7.2 插件目录结构

插件包位于 `backend/plugin/{key}/`，由 `core/plugin/paths.go` 统一解析路径。清单优先 `config/info.json`（对齐 PHP `config/info.php`）；同时兼容 `config/plugin.json` 与根目录 `plugin.json`、`menu/admin.json` 等扁平路径。数据库结构统一采用 `resource/database/` 下的版本化迁移与 JSON 种子，不使用 `install.sql`。

## 完整目录树

以 `backend/plugin/demo/` 为例，标准插件包结构如下：

```text
backend/plugin/{key}/
├── .gitignore                                  # git 与发布打包忽略列表
├── register.go                                 # 编译期扩展注册入口（init()）
├── install.go                                  # 安装/卸载钩子（可选，对齐 PHP Install.php）
├── config/
│   ├── info.json                               # 插件清单（Manifest，对齐 PHP config/info.php）
│   └── installed.json                          # 安装标记（不打包进发布包）
├── resource/
│   ├── database/
│   │   ├── migrations/
│   │   │   └── 0000_01_01_000000_create_demo_notes.go
│   │   └── seeders/
│   │       └── demo_notes.json
│   ├── data/
│   │   └── menu/
│   │       └── admin.json
│   └── template/
│       ├── admin/                              # 与 PHP demo 插件前端资源对齐（含 api、views 等）
│       └── web/                                # 前台前端资源（可选）
├── public/
│   ├── icon.png
│   └── cover.png
├── tests/
│   └── plugin_test.go                          # 插件代码测试与脚本唯一归属目录
└── internal/
    ├── handlers/
    │   ├── admin/note/note.go
    │   └── api/note/note.go
    ├── services/note/note.go
    ├── models/                                 # 单表对应一个模型文件
    │   ├── demo_notes.go
    │   └── doc.go
    ├── routes/                                 # 按 admin / api 拆分
    │   ├── admin.go
    │   ├── api.go
    │   └── doc.go
    ├── enum/note_status.go
    └── lang/
        ├── zh_CN/common.json
        └── en/common.json
```

> 示例插件 `demo` 的 `resource/template/` 已从 PHP `backend/plugin/demo/resource/template` 复制 153 个前端模板资源，并保留 Go 专属的 `admin/api/demo.ts` 与 `admin/views/demo/index.vue`；安装副本对齐在 `template/admin/src/plugin/demo/`。插件目录名、`config/info.json` 的 `key`、Go import 路径 `madong/plugin/demo`、权限码 `plugin:demo:*`、菜单路径 `/demo` 与翻译命名空间 `plugin.demo.*` 统一使用 `demo`。

> 提示：`internal/` 是 Go 编译器强制的可见性边界：宿主代码与其他插件都不能导入 `backend/plugin/{key}/internal/` 下的包，跨插件交互须通过 `core/plugin` 注册完成。插件代码测试与相关测试脚本归属插件目录 `tests/`（单文件 `plugin_test.go`），不在 `internal/` 各板块或主仓库 `backend/tests/` 下散落插件测试。

## 关键路径解析（core/plugin/paths.go）

`core/plugin/paths.go` 定义了 `Paths{Base, Project}`，其中 `Base` 为后端根目录，`Project` 为包含 `template/` 的项目根目录（`filepath.Dir(basePath)`，即 `backend/` 的上一级）。主要方法：

| 方法 | 解析结果（相对 `backend/`） |
| --- | --- |
| `PluginDir(key)` | `plugin/{key}` |
| `InternalDir(key)` | `plugin/{key}/internal` |
| `ConfigDir(key)` | `plugin/{key}/config` |
| `ManifestPath(key)` | `config/info.json`（优先），回退 `config/plugin.json` 或根目录 `plugin.json` |
| `InstalledPath(key)` | `config/installed.json`（优先），否则根目录 `installed.json` |
| `ResourceDir(key)` | `plugin/{key}/resource` |
| `DataDir(key)` | `plugin/{key}/resource/data` |
| `MenuPath(key)` | `resource/data/menu/admin.json`（优先），否则 `app/resource/data/menu/admin.json` 或根目录 `menu/admin.json` |
| `DatabaseDir(key)` / `MigrationsDir(key)` / `SeedersDir(key)` | `resource/database` 及其 `migrations`、`seeders` |
| `LangDir(key, locale)` | `plugin/{key}/internal/lang/{locale}` |
| `AdminSourceDir(key)` / `WebSourceDir(key)` | `resource/template/admin`、`resource/template/web`（`TemplateSourceDir` 支持 `resource.template` 覆盖） |
| `TemplateTargetDir(key, endpoint, manifest)` | 解析模板落盘目标：本地/环境覆盖 > `manifest.template[endpoint]` > `plugin.*_template` 默认 |
| `RuntimeDir()` | `storage/plugin`（由 `config.Get().Plugin.Runtime` 决定） |
| `TrashDir()` / `BackupDir()` / `TempDir()` | `storage/plugin/trash`、`storage/plugin/backup`、`storage/plugin/temp` |
| `ZipPath(key)` / `ReleasePath(key)` / `RegistryPath()` | `storage/plugin/{key}.zip`、`{key}.release.json`、`dependency-usage.json` |
| `AdminTemplateDir(key)` | `template/admin/src/plugin/{key}`（由 `plugin.admin_template` 决定） |
| `WebTemplateDir(key)` | `template/web/app/plugin/{key}`（由 `plugin.web_template` 决定） |
| `AdminPackageJSON()` / `WebPackageJSON()` | `template/admin/package.json`、`template/web/package.json` |
| `PublicAdminDir()` | `public/admin` |

`EnsureDirs()` 负责创建 `storage/plugin` 及其 `trash`、`backup`、`temp` 子目录。

## 清单字段（config/info.json）

`core/plugin/manifest.go` 的 `Manifest` 结构体定义：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `key` | string | 插件标识，必须与目录名一致；为空时取目录名 |
| `title` / `description` / `author` | string | 展示信息，写入 `sys_plugin` |
| `version` | string | 版本号，为空默认 `1.0.0` |
| `type` | string | 必须以 `madong` 开头，为空默认 `madong:app` |
| `icon` / `cover` | string | 图标与封面 |
| `support_app` | json.RawMessage | 支持数组、单字符串或逗号分隔字符串；归一化后用于依赖插件检查 |
| `require.plugins` | []string | 依赖插件列表 |
| `npm_require.admin` / `.web` / `.common` | map | 前端 npm 依赖声明 |
| `template.<endpoint>` | map[string]string | 模板落盘基准目录（相对项目根，追加 `{key}`）：内置 `admin`/`web` 及独立客户端端点如 `cms`/`h5`/`uniapp`；未声明的额外端点默认 `template/{endpoint}/src/plugin`，见 [7.6 共用契约前端与资源](frontend-plugin.md) |
| `resource.template` | string | 插件内前端资源根目录，默认 `resource/template` |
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
| `templates_pending` | 前端资源落盘文件数校验失败时的自愈标记 |
| `dependencies` | 按 `admin` / `web` 等端点分组的包状态（`pending` / `installed` / `existing` / `failed`） |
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
