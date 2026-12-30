# 3.3 环境要求

本节列出运行与开发 `backend` 所需的 Go、数据库（MySQL/MariaDB、PostgreSQL、SQLite）、Redis、Node/pnpm 与热重载工具，并给出 Go 工具链配置方式与安装向导的环境检测口径。

## 运行环境要求

| 组件 | 要求 | 依据 / 说明 |
| --- | --- | --- |
| Go | `1.27` | `backend/go.mod` 与 `backend/go.work` 声明 `go 1.27` |
| 数据库（三选一） | MySQL/MariaDB 可连接且账号具备建库/建表权限；或 PostgreSQL 可连接；或 SQLite 文件路径可写 | `backend/bootstrap/app.go` 注册 `mysql.Driver`、`postgres.Driver`、`sqlite.Driver`，由 `DATABASE_URL` scheme 选择；默认 `mysql://root:root@127.0.0.1:3306/madong_go`，详见 [2.5 数据库操作](../getting-started/database.md) |
| Redis | 可选 | `backend/.env` 中 `REDIS_URL=redis://127.0.0.1:6379`；默认 `CACHE_STORE=database`、`QUEUE_CONNECTION=database`，安装向导中 Redis 探测失败不阻断安装 |

安装向导 `backend/apps/install/services/install/agreement.go` 的 `checkSystemRequirements()` 报告 Go 版本检查项为 `>= go1.24`，但项目 `go.mod` 实际要求 `go 1.27`，请以 `go.mod` 为准。

> 注意：安装向导 2/6 阶段要求 `all_requirements_met == true`，并检查应用根目录、`.env`、`storage/plugin`、`storage/app/public`、`storage` 的读写权限。`GET /adminapi/install/environment` 为**只读检查**，不会创建目录或 `.env`；仅当真实安装流程（`install.Run` 的 2/6 阶段）或显式开启 `install.env.auto_create_dirs=true` 时才补齐缺失目录与 `.env`，避免环境探测在任意工作目录下产生残留文件。

## 开发与前端配套工具

| 工具 | 用途 | 来源 |
| --- | --- | --- |
| Node / pnpm | 构建或开发共用契约前端 `template/admin`；`scripts/build-binary.sh` 调用 `pnpm --dir "$TPL_ADMIN" build` | `backend/README.md`、`backend/scripts/build-binary.sh` |
| npm 脚本 | `npm run types:check`、`npm run check`、`npm run check:fix`、`npm run build`、`npm run build:ssr` | `backend/AGENTS.md`（在共用契约前端目录执行） |
| Air | 热重载，`bash scripts/dev.sh` 使用 `air -c .air.toml` | `backend/scripts/dev.sh`、`backend/.air.toml`；安装命令 `go install github.com/air-verse/air@latest` |
| `laravel` CLI（可选） | 直接运行 `laravel route:list` 等命令；未安装时用 `go run . <command>` | `backend/AGENTS.md`、`backend/README.md` |

## Go 工具链

安装 Go `1.27` 并加入系统 `PATH` 后验证：

```bash
go version
go build ./...
```

若使用 PowerShell 临时指定：

```powershell
$env:PATH = "<Go 安装目录>\bin;$env:PATH"
go version
```

`backend/scripts/build-binary.sh` 在未找到 `go` 时会自动探测项目根目录下的 `$WORKSPACE/.tools/go/bin`（可选的工具链放置位置）。

## 端口与目录权限

| 项目 | 取值 | 说明 |
| --- | --- | --- |
| HTTP 端口 | `8500` | `APP_URL=http://127.0.0.1:8500`；需设置 `SERVER_PORT=8500` 或 `go run . serve --port 8500` |
| 数据库端口 | `3306`（MySQL/MariaDB）、`5432`（PostgreSQL）、无（SQLite） | `DATABASE_URL` 与 `DB_PORT` |
| Redis 端口 | `6379` | `REDIS_URL`、`REDIS_PORT` |
| 可写目录 | 应用根与 `storage/` | `.env` 与 `storage/install.lock` 相对 `basePath()` 解析；优先级 `APP_BASE_PATH` > `install.env.base_path` > `Config.BasePath` > 自动探测项目根 |
| 运行时可写 | `backend/storage/`、`backend/storage/plugin/`、`backend/storage/app/public/` | 日志、插件运行时状态与上传文件 |

> 提示：使用 MySQL/PostgreSQL 时先确保数据库服务可连接；若使用安装向导，目标库可由向导自动创建（MySQL 执行 `CREATE DATABASE IF NOT EXISTS ... CHARACTER SET utf8mb4`，PostgreSQL 从维护库 `postgres` 创建）。SQLite 只需保证 `storage/` 可写。

下一步请看 [3.4 后端安装](./backend.md) 与 [3.5 安装向导](./wizard.md)。
