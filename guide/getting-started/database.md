# 2.5 数据库操作

本节说明 `backend` 中数据库查询所在分层、迁移/种子/Schema dump/工厂的文件位置、`DATABASE_URL` 配置，以及基线表数量与常用命令。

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

## 数据库连接

`backend/.env` 中框架驱动由 `bootstrap.Options()` 的 `Drivers: []db.Driver{mysql.Driver}` 固定为 MySQL：

```dotenv
DATABASE_URL=mysql://root:root@127.0.0.1:3306/madong_go
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=madong_go
DB_USERNAME=root
DB_PASSWORD=root
DB_PREFIX=
DB_READ_HOSTS=
DB_STICKY=false
```

安装向导会基于提交的数据库参数重新生成 `DATABASE_URL`（格式 `mysql://user:pass@host:port/database`），并通过 `db.Open(db.Config{URL, BasePath}, mysql.Driver)` 在目标库上下文中执行迁移与种子，避免依赖进程启动时的连接。

## 迁移、种子、Schema 与工厂

| 目录 | 注册表 / 关键文件 | 说明 |
| --- | --- | --- |
| `backend/database/migrations/` | `migrations.go` 的 `All` | 8 个基线迁移，键名 `0000_01_01_000000_*` 至 `0000_01_01_000007_*`，由 `go.laravel.com/schema` 的 `schema.Create` 建表；`0000` 年份确保未来 `YYYY_MM_DD_*` 迁移排在其后 |
| `backend/database/seeders/` | `seeders.go` 的 `All` | 顺序 `admin`、`configs`、`dicts`、`admin_menus`、`web_menus`、`member_levels`；`data/` 存放种子 JSON 与 `data.go` |
| `backend/database/schema/` | `schema.go` | `//go:embed *` 嵌入 `schema:dump` 写入的 SQL dump，供二进制部署从 dump 建库 |
| `backend/database/factories/` | 测试工厂 | 为特性测试提供行数据构造 |

### 8 个基线迁移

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

`000003`–`000007` 合计 **57 张业务基线表**，加上 `000000`–`000002` 的框架表构成完整初始化结构。表统一为 `utf8mb4` 字符集，主键多为雪花 bigint，时间字段为 bigint Unix 秒。内置插件自己的迁移与数据库保存在 `plugin/<key>/` 内，不放根目录 `database/`。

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
