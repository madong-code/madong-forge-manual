# 3.5 安装向导

本节说明 `/install` 静态 SPA 的入口、`/adminapi/install/*` 匿名接口清单、SSE 安装的 6 个阶段与 `install.lock` 的写入时机。

## /install 静态 SPA

`backend/apps/install/web.go` 使用 `shared.SPAHandler(backend/public/install, "/install")` 注册：

```go
route.Handle("GET /install", spa)
route.Handle("GET /install/{path...}", spa)
```

静态资源来自 `backend/public/install/`（`index.html`、`config.json`、`assets/`、`favicon.ico`、`logo.png`），为共用契约安装前端。该前端通过匿名 `/adminapi/install/*` 接口驱动安装，主安装流使用 `EventSource`（GET），API 客户端也可 POST JSON。

## 匿名接口清单

`backend/apps/install/routes.go` 注册的全部接口（均在 `APIPrefix: "/adminapi"` 下，无需鉴权）：

| 方法 | 路径 | Handler | 作用 |
| --- | --- | --- | --- |
| GET | `/adminapi/install/agreement` | `install.Agreement` | 返回许可协议标题、HTML 内容与版本 `1.0.0` |
| GET | `/adminapi/install/check` | `install.Check` | 检查安装状态（`storage/install.lock`、旧版根目录 `install.lock` 或 `APP_INSTALLED=true`）；已安装返回 `code:-1`、`msg:"系统已安装"` 与 `installed`、`install_time`（仅文件锁有值），未安装返回 `installed:false` |
| GET | `/adminapi/install/environment` | `install.Environment` | 检查 Go 版本、目录权限，返回 `check_items`、`directory_check_items`、`all_requirements_met` 等 |
| GET | `/adminapi/install/mode` | `install.Mode` | 返回 `default_mode: "separated"` 与 `separated` / `mono` 两种模板布局选项 |
| GET | `/adminapi/install/edition` | `install.Edition` | 返回 `edition: "standard"`、`saas_mode: false` |
| GET | `/adminapi/install/framework` | `install.Framework` | 返回 `verified:true`、`framework:{name:"madong-go",version:"1.0.0",supports_tenant:false}` |
| POST | `/adminapi/install/test-database` | `install.TestDatabase` | 校验数据库参数、按所选引擎连接并 ping（MySQL/MariaDB、PostgreSQL 或 SQLite，及可选 Redis），成功时写入 `.env` 中的数据库与 Redis 配置 |
| POST | `/adminapi/install/validate-config` | `install.ValidateConfig` | 校验数据库配置与管理员配置，返回按 `database` / `admin` 分组的错误列表 |
| GET / POST | `/adminapi/install` | `install.Install` | SSE 安装流，注册时带 `.Timeout(0)`，由 `apps/install/services/install.Run` 执行 |

### 参数格式

`DatabaseParams`、`AdminParams`、`redisParams`（`backend/apps/install/services/install/doc.go`）同时兼容三种提交形式，便于共用契约前端与 API 客户端对接：

| 参数组 | 扁平键 | 嵌套对象 | 前缀键 |
| --- | --- | --- | --- |
| 数据库 | `driver`（`mysql`/`mariadb`/`postgres`/`sqlite`）、`host`、`port`、`username`、`password`、`database`、`prefix` | `{"database":{...}}` | `db_*` |
| 管理员 | `username`、`password`、`email` | `{"admin":{...}}` | `admin_*` |
| Redis | `host`、`port`、`password` | `{"redis":{...}}` | `redis_*` |

校验规则（`backend/apps/install/services/install/config.go`、`driver.go`）：引擎由 `driver` / `db_driver`、`DB_CONNECTION` 或 `DATABASE_URL` scheme 决定，默认 `mysql`；MySQL/PostgreSQL 要求 `host`/`port`/`username`/`password`/`database` 非空、端口 1–65535、库名匹配 `^[a-zA-Z_][a-zA-Z0-9_]*$`，SQLite 仅要求 `database` 文件路径非空；管理员 `username`/`password`/`email` 非空、邮箱格式合法、密码不少于 6 位。请求体还可通过 `install_database` 控制是否执行完整数据库安装（`false` 时仅创建系统管理员）。

## SSE 安装流程

`backend/apps/install/handlers/install/install.go` 通过 `bridge` 将 `core/foundation/sse.Event` 转为 `web.Event`，以 `web.EventStream{Stream: ..., WithoutEndEvent: true}` 返回；帧格式为 `id: ...\nevent: ...\ndata: {...}\n\n`，常用事件为 `progress`、`completed`、`runtime_error`。

`backend/apps/install/services/install/install.go` 的 `Run` 以 `"install_" + uuid.NewString()` 作为会话 ID，**在发出任何进度前先检查 `IsInstalled()`**，已安装则直接发送 `runtime_error`「系统已安装，请勿重复安装」。

### 6 个阶段

| 阶段 | 进度消息 | 百分比 | 实际操作 |
| --- | --- | --- | --- |
| 起始 | `> 执行安装` | 1 | 开始输出 SSE 进度 |
| 1/6 | `> 1/6 验证安装状态` | 5 | 再次确认 `IsInstalled()` 为 false |
| 2/6 | `> 2/6 环境检测...` | 12 | 调用 `checkEnvironmentWith(true)`（只读的 `GET /adminapi/install/environment` 走 `checkEnvironmentWith(false)`），要求 `all_requirements_met == true`；安装流程才会按需补齐目录与 `.env` |
| 3/6 | `> 3/6 数据库配置验证` | 17 | `ValidateDatabaseConfig(dbCfg)`，按所选引擎校验 |
| 4/6 | `> 4/6 参数配置验证` | 22 | `ValidateAdminConfig(adminCfg)`，随后 28%「测试数据库连接」 |
| 5/6 | `> 5/6 执行数据库安装` / `> 5/6 创建系统管理员` | 30（迁移 35–40、导入 45、完成 52） | `install_database=true` 时 `ensureDatabase` 按引擎建库（MySQL `CREATE DATABASE`、PostgreSQL 维护库建库、SQLite 自动建文件）、运行 `migrations.All`、执行 `seeders.All` 中除 `admin` 外的种子并创建 `id=1` 管理员；否则仅创建管理员；80% 发布前端静态资源 |
| 6/6 | `> 6/6 创建.env配置文件` | 90 | `SaveDatabaseConfig` 更新 `DB_CONNECTION`、`DB_*`、`DATABASE_URL`（`mysql://`、`mariadb://`、`postgres://`、`sqlite:`）、`REDIS_*`、`REDIS_URL`，`ensureJWTSecret` 生成随机 64 位十六进制 `JWT_SECRET` |

最终在 98% 输出「> 创建安装锁」，调用 `WriteLock(installTime)` 写入 `backend/storage/install.lock`（内容为 `YYYY-MM-DD HH:MM:SS`，自动创建 `storage/`），随后发送 `completed`「安装完成」及 `{"install_time": installTime}`。

> 提示：`install.lock` **必须在 `.env` 写入成功后创建**；`WriteLock` 位于 `SaveDatabaseConfig` 之后，避免 `.env` 写入失败却留下已安装标记。

## 安装后的状态判定

| 文件 / 接口 | 表现 |
| --- | --- |
| `backend/storage/install.lock` | 存在且非目录即视为已安装；内容记录安装时间 |
| `backend/install.lock` | 旧版根目录锁，兼容保留，防止升级后误开放安装 |
| `APP_INSTALLED=true` | 无锁文件也视为已安装（只读发布目录场景），`install_time` 为空 |
| `APP_ALLOW_INSTALL=true` | 显式解锁安装向导，优先级高于锁文件与 `APP_INSTALLED` |
| `GET /adminapi/install/check` | 已安装返回 `installed:true` 与 `install_time`（文件锁时） |
| `GET|POST /adminapi/install` | 已安装时返回 `runtime_error`，拒绝重复迁移与填充 |
| `GET /adminapi/install/environment` | 报告 Go 版本、目录权限与 `all_requirements_met` |

## 安装环境识别与防误写入（install.env）

`backend/config/install.json` 的 `install.env` 控制安装检测与写盘行为，可由 `backend/config.local.json` 或 `MADONG_INSTALL_*` 环境变量覆盖：

```json
{
  "install": {
    "env": {
      "environment": "auto",
      "base_path": "",
      "auto_create_dirs": false,
      "allow_in_production": true
    }
  }
}
```

| 字段 / 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `environment` / `MADONG_INSTALL_ENVIRONMENT` | `auto` | `auto` 由 `APP_ENV` 推导：`local`/`development`/`dev`/`testing`/`test` → 开发环境，其余 → 生产环境；也可显式设为 `development`/`production` |
| `base_path` / `MADONG_INSTALL_BASE_PATH` | 空 | 锚定 `.env` 与 `storage/install.lock` 的应用根；优先级 `APP_BASE_PATH` > 此项 > `Config.BasePath` > 向上探测项目根，避免子目录 CWD 漂移 |
| `auto_create_dirs` / `MADONG_INSTALL_AUTO_CREATE_DIRS` | `false` | 环境检查是否自动创建缺失目录与 `.env`；默认只读，真实安装流程仍会显式创建 |
| `allow_in_production` / `MADONG_INSTALL_ALLOW_IN_PRODUCTION` | `true` | 设为 `false` 时，生产环境禁止插件安装/卸载/更新（`core/plugin/env.go` 与 `install.OperationAllowed` 守卫） |

环境探测只读化解决了在子目录执行环境检查时误生成 `.env`、`public/`、`runtime/`、`storage/` 等残留的问题。相关测试见 `backend/apps/install/services/install/driver_test.go` 的 `TestEnvironmentCheckDoesNotCreateFiles`。

> 注意：如需重新执行安装向导，必须先备份数据并确认后移除 `backend/storage/install.lock`（及可能存在的根目录旧锁），或显式设置 `APP_ALLOW_INSTALL=true`；不要在运行中的数据库上直接重复安装。后续配置与命令见 [3.4 后端安装](./backend.md) 与 [2.5 数据库操作](../getting-started/database.md)。
