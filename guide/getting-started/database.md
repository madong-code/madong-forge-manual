# 2.5 数据库操作

本节说明 `backend` 中数据库查询所在分层、迁移/种子/Schema dump/工厂的文件位置、`DATABASE_URL` 配置、MySQL/PostgreSQL/SQLite 多引擎兼容，以及基线表数量与常用命令。

## 查询 belongs to services 层

四层边界要求数据库查询只出现在 `apps/<app>/services/`（或 `core/crud` 等基础设施）中：

- `apps/<app>/handlers/` **禁止**导入 `go.laravel.com/db`，**禁止**调用 `db.Table`。
- `apps/<app>/services/` 使用 `go.laravel.com/db` 的 `db.Table("表名")` 构造查询，例如 `backend/apps/admin/services/admin/auth.go` 中的 `db.Table("sys_admin")`、`db.Table("sys_dept")`、`db.Table("sys_role")`。
- 通用列表/写入动作由 `backend/core/crud/crud.go` 提供，同样使用 `db.Table(opts.Table)`，资源通过 `Options[T]` / `WriteOptions` 声明表名、列白名单与软删除行为。
- `commands/`、`jobs/`、`listeners/` 直接调用 `services/`，不另建 DAO 层。

```go
// 来自 backend/apps/admin/services/admin/auth.go 的查询风格
admin, err := db.Table("sys_admin").WhereEq("user_name", username).First[models.Admin](ctx)
```

> 注意：项目不存在 `dao/` 或应用级 `schema/` 目录；`database/schema/` 仅存放 `schema:dump` 产物，不承担查询职责。

## 数据库连接与多数据库兼容

`backend/bootstrap/app.go` 的 `Options()` 注册三个框架驱动：`Drivers: []db.Driver{mysql.Driver, postgres.Driver, sqlite.Driver}`，由 `DATABASE_URL` 的 scheme 选择实际引擎。默认仍为 MySQL，保持原有部署兼容。

| 引擎 | `DATABASE_URL` 示例 | `DB_CONNECTION` | 默认端口 | 说明 |
| --- | --- | --- | --- | --- |
| MySQL / MariaDB | `mysql://root:root@127.0.0.1:3306/madong_go` 或 `mariadb://...` | `mysql` | `3306` | 默认引擎；`mariadb://` 映射到 `mysql.Driver` |
| PostgreSQL | `postgres://postgres:postgres@127.0.0.1:5432/madong_go` | `postgres` | `5432` | 使用 `pgx/v5`；裸 SQL 占位符 `$1` |
| SQLite | `sqlite:storage/madong.db` 或 `sqlite:/abs/path/madong.db` | `sqlite` | - | 使用 `modernc.org/sqlite`，无需独立服务；父目录自动创建 |

```dotenv
DATABASE_URL=mysql://root:root@127.0.0.1:3306/madong_go
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=madong_go
DB_USERNAME=root
DB_PASSWORD=root
DB_PREFIX=
DB_READ_HOSTS=
DB_STICKY=false
```

安装器由 `backend/apps/install/services/install/driver.go` 统一分派：从表单 `driver` / `db_driver`、`DB_CONNECTION` 或 `DATABASE_URL` scheme 解析引擎，按引擎选择 `db.Driver`、校验参数（SQLite 只要求 `database` 文件路径）、生成 `DATABASE_URL` 并执行建库（`mysql://` 用 `CREATE DATABASE IF NOT EXISTS ... CHARACTER SET utf8mb4`，PostgreSQL 从维护库 `postgres` 建库，SQLite 打开文件时自动创建）。`installDatabaseTables` 与 `OpenTarget` 都使用解析出的驱动，不依赖进程启动时的 MySQL 连接。

多引擎下的裸 SQL 应通过 `db.From(ctx).Dialect()` 取方言后使用 `Quote(...)` 与 `$1` / `?` 占位符，例如 `backend/apps/admin/services/content/review.go` 的 `LoadMorphTarget`。SQLite 索引名为库级唯一，迁移中不得在不同表复用同一索引名（`0000_01_01_000003_create_system_tables.go` 已消除重复名）。

## 迁移、种子、Schema 与工厂

| 目录 | 注册表 / 关键文件 | 说明 |
| --- | --- | --- |
| `backend/database/migrations/` | `migrations.go` 的 `All` | 9 个基线迁移，键名 `0000_01_01_000000_*` 至 `0000_01_01_000008_*`，由 `go.laravel.com/schema` 的 `schema.Create` 建表；`0000` 年份确保未来 `YYYY_MM_DD_*` 迁移排在其后 |
| `backend/database/seeders/` | `seeders.go` 的 `All` | 顺序 `admin`、`configs`、`dicts`、`admin_menus`、`web_menus`、`member_levels`；`data/` 存放种子 JSON 与 `data.go` |
| `backend/database/schema/` | `schema.go` | `//go:embed *` 嵌入 `schema:dump` 写入的 SQL dump，供二进制部署从 dump 建库 |
| `backend/database/factories/` | 测试工厂 | 为特性测试提供行数据构造 |

### 9 个基线迁移

| 迁移文件 | 表数量 | 内容 |
| --- | --- | --- |
| `0000_01_01_000000_create_users_table.go` | `users` + `session.CreateTable` | 框架 users 表与 `sessions` 表 |
| `0000_01_01_000001_create_cache_table.go` | `cache.CreateTables` | `cache`、`cache_locks` |
| `0000_01_01_000002_create_jobs_table.go` | `queue.CreateTables` | `jobs`、`failed_jobs` |
| `0000_01_01_000003_create_system_tables.go` | 37 | `sys_admin`、`sys_config`、`sys_menu`、`sys_role`、`sys_dept`、`sys_upload`、`sys_plugin`、`sys_message*` 等系统表 |
| `0000_01_01_000004_create_member_tables.go` | 12 | `member`、`member_level`、`member_bill`、`member_points`、`member_sign`、`member_tag*` 等会员表 |
| `0000_01_01_000005_create_generate_tables.go` | 2 | `generate_table`、`generate_column` |
| `0000_01_01_000006_create_web_tables.go` | 3 | `web_adv`、`web_link`、`web_menu` |
| `0000_01_01_000007_create_review_tables.go` | 3 | `sys_review`、`sys_review_archive`、`sys_review_log` |
| `0000_01_01_000008_create_frontend_member_tables.go` | 1 + Alter | 新增 `member_address`，并为 `member_sign` 增加 `is_resign`（补签标记），对应 PHP `/api/*` 前台移植 |

`000003`–`000008` 合计 **58 张业务基线表**，加上 `000000`–`000002` 的框架表构成完整初始化结构。表统一为 `utf8mb4` 字符集，主键多为雪花 bigint，时间字段为 bigint Unix 秒。内置插件自己的迁移与数据库保存在 `plugin/<key>/` 内，不放根目录 `database/`。

### 6 个种子顺序

`seeders.All` 顺序即 `db:seed` 执行顺序：

| 顺序 | 名称 | 文件 | 说明 |
| --- | --- | --- | --- |
| 1 | `admin` | `backend/database/seeders/admin.go` | 清空 `sys_admin` 后插入固定 `id=1`、`admin`/`123456`（bcrypt）、`is_super=1` 的超级管理员 |
| 2 | `configs` | `configs.go` | 系统配置 |
| 3 | `dicts` | `dicts.go` | 字典与字典项 |
| 4 | `admin_menus` | `menus.go`、`menu_sync.go` | 管理端菜单 |
| 5 | `web_menus` | `menus.go`、`menu_sync.go` | 前台菜单 |
| 6 | `member_levels` | `levels.go` | 会员等级 |

## 常用命令

在 `backend/` 目录执行（若 `laravel` CLI 已安装可替换为 `laravel <command>`）：

```bash
go run . migrate               # 执行待迁移的基线迁移
go run . migrate:status        # 查看迁移状态
go run . migrate:fresh         # 删除所有表并重新执行全部迁移
go run . db:seed               # 按顺序执行 6 个种子
go run . schema:dump           # 导出数据库 Schema dump
go run . route:list            # 核对接口路由
```

> 提示：安装向导的 `installDatabase=true` 流程会调用 `Migrate`（遍历 `migrations.All`）并依次执行 `seeders.All` 中除 `admin` 外的种子，然后用向导提交的账号密码创建 `id=1` 管理员，避免覆盖用户输入。详见 [3.5 安装向导](../install/wizard.md)。
