# 7.5 插件数据库与菜单

插件的数据侧由 `backend/core/plugin/` 中的 `extensions.go`、`migrations.go`、`menus.go`、`installed.go` 与 `registry.go` 共同管理：Go 版版本化迁移与 JSON 种子负责表与业务数据，`resource/data/menu/admin.json` 负责后台菜单注入，`installed.json` 与 `dependency-usage.json` 负责安装与依赖状态。

## 迁移与种子（core/plugin/migrations.go）

插件数据库位于 `backend/plugin/{key}/resource/database/`，与框架 `database/migrations` 一致，优先使用 Go 迁移文件：

```text
resource/database/
├── migrations/
│   └── 0000_01_01_000000_create_demo_notes.go
└── seeders/
    └── demo_notes.json
```

编译期注册的 Go 迁移通过 `core/plugin.RegisterMigrations` 加入 `Extensions.Migrations`，由插件 `register.go` blank import 触发；运行时动态安装的插件也可继续使用 `*.up.sql` / `*.down.sql` 声明式文件（同名时 Go 迁移优先）。一次性 `install.sql` / `uninstall.sql` 不再支持。

`RunMigrations(ctx, p, key)` 返回 `(applied int, err error)`：

1. `collectMigrations` 合并 `MigrationsFor(key)`（`Name` 升序）与 `sortedSQLFiles(dir, ".up.sql")`，按迁移基名构造 `db.Migration{Name: "plugin:" + key + ":" + base}`；两者均为空时返回 `(0, nil)`。
2. Go 迁移的 `Up` 使用 `go.laravel.com/schema` 的 `schema.Create` / `schema.Alter`（与 `backend/database/migrations/*.go` 同类写法）；SQL 文件经 `splitSQL` 拆分后逐条 `db.Unprepared(ctx, statement)` 执行。
3. 迁移记录写入框架 `migrations` 表，`migration` 命名空间为 `plugin:<key>:<name>`；正常运行使用 `db.Migrator{DB: conn, Migrations: migrations}.Migrate(ctx)`，事务绑定连接下使用 `runPluginMigrations` 镜像记录语义（用于 feature 测试）。
4. 随后调用 `RunSeeders(ctx, p, key)`：每个 `*.json` 以文件名（去 `.json`）作为表名，内容为行对象数组；带 `id` 的行若已存在则跳过，保证重复安装幂等。

`RollbackMigrations(ctx, p, key)` 在卸载且 `manifest.Uninstall.DropTables == true` 时执行：按 `migration LIKE 'plugin:<key>:%' ORDER BY id DESC` 查询记录，优先调用 Go 迁移的 `Down`，否则读取同名 `*.down.sql` 逆序回滚，并删除 `migrations` 记录。缺少回滚实现会报错。

> 提示：示例插件 `backend/plugin/madong_demo/resource/database/migrations/0000_01_01_000000_create_demo_notes.go` 用 `schema.Create` 建 `demo_notes`（`id` 雪花 BIGINT、`title` VARCHAR(128)、`content` TEXT、`status` TINYINT、`created_at`/`updated_at` INT），`Down` 调用 `schema.DropIfExists`；种子 `demo_notes.json` 写入一条 `id=1` 的示例便签。

## 菜单注入（core/plugin/menus.go）

`InsertPluginMenus(ctx, p, key)` 读取 `p.MenuPath(key)`（优先 `resource/data/menu/admin.json`），返回写入行数；文件不存在时返回 `(0, nil)`，不视为错误。

`MenuNode` 字段：`name`、`code`、`pid_code`、`path`、`component`、`icon`、`type`、`sort`、`children`。注入规则：

| 规则 | 实现细节 |
| --- | --- |
| `source` | 固定写入 `"plugin:" + key`，`app` 固定 `"admin"` |
| 主键 | `snowflake.Next()` |
| `code` 生成 | 优先 `node.Code`；为空时用 `autoMenuCode(path)`（去首尾斜杠、斜杠替换为冒号）；仍为空用 `plugin:level<level>_<index+1>` |
| `pid_code` | 仅 `level == 1` 生效，在 `source='system' AND deleted_at IS NULL AND type=1` 的系统目录集合中按 `code` 查找父 ID |
| 父子关系 | 子节点以刚插入的父 ID 递归挂载 |
| `type` | 第一层默认 `1`，其余默认 `2`，可被 `node.Type` 覆盖 |
| `component` | 第一层为空时填 `/layout` |
| 固定标志 | `is_show=1`、`is_tab=1`、`is_link=0`、`is_cache=0`、`is_sync=0` |
| 卸载清理 | `ClearPluginMenus(ctx, key)` 硬删除 `source='plugin:'+key` 的全部行 |

示例 `backend/plugin/madong_demo/resource/data/menu/admin.json` 定义了三层节点：`plugin:madong_demo`（目录，路径 `/madong-demo`）→ `plugin:madong_demo:list`（菜单，路径 `/madong-demo/notes`）→ `plugin:madong_demo:create`（按钮）。其中 `list` 与 `create` 正是 `backend/plugin/madong_demo/internal/routes/routes.go` 中的 `Permission` 码。

> 注意：`pid_code` 只能挂载到系统目录（`type=1`）；`ClearPluginMenus` 是硬删除，不会保留回收站记录。

## 安装标记与依赖状态

### installed.json（core/plugin/installed.go）

`NewInstalled(manifest)` 生成安装标记，`Save(p, key)` 以 `target + ".tmp"` 写入后 `os.Rename` 原子落盘，`RemoveInstalled` 在卸载第 90 步删除。

`SetDependency(endpoint, statuses)` 调用 `refreshStatus()` 汇总 `dependency_status`：无任何记录为 `none`；存在 `failed` 为 `failed`；否则存在 `pending` 为 `pending`；其余为 `installed`。

`LoadInstalled` 返回的 `Installed` 还携带 `TemplatesPending` 与 `AddedDependencies`：`TemplatesPending == true` 时再次 `Install` 会进入进度 2 的前端资源重部署自愈流程。

### dependency-usage.json（core/plugin/registry.go）

`Registry` 结构为 `{ "owners": { "<endpoint>": { "<package>": ["<plugin>", ...] } } }`，路径由 `p.RegistryPath()` 解析为 `backend/storage/plugin/dependency-usage.json`。

| 方法 | 作用 |
| --- | --- |
| `LoadRegistry(p)` | 读取文件并调用 `pruneStale` 清理已无 `installed.json` 的归属者 |
| `Register(plugin, endpoint, packages)` | 记录插件对包的所有权 |
| `Release(plugin)` | 移除插件全部归属，并返回其独占的包清单 |
| `IsUsedByOthers(endpoint, pkg, plugin)` | 判断包是否仍被其他插件使用，供 `RemoveNpm` 保留共享包 |
| `Save()` | 写回 JSON |

`mergeDependencies` 在二进制模式（`p.IsBinary()`）下直接返回，不写 `package.json` 与归属文件；源模式下写入 `template/admin/package.json` 与 `template/web/package.json` 并注册归属。

## 与系统表的关系

| 表 | 写入点 | 说明 |
| --- | --- | --- |
| `migrations` | `RunMigrations` / `runPluginMigrations` | 记录 `plugin:<key>:<name>` 命名空间 |
| `sys_menu` | `InsertPluginMenus` / `ClearPluginMenus` | `source='plugin:<key>'` |
| `sys_plugin` | `engine.go` 的 `upsertSysPlugin` | 市场与展示信息；卸载时仅置空 `installed_at` |
| `sys_plugin_log` | `release.go` 的 `logPluginAction` | 记录 `install` / `uninstall` / `publish` 动作 |

完整安装顺序见 [7.3 安装与卸载生命周期](lifecycle.md)，前端资源与依赖声明见 [7.6 共用契约前端与资源](frontend-plugin.md)。
