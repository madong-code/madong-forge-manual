# 3.3 环境要求

本节列出运行与开发 `backend` 所需的 Go、MySQL、Redis、Node/pnpm 与热重载工具，并给出本机 Go 工具链路径与安装向导的环境检测口径。

## 运行环境要求

| 组件 | 要求 | 依据 / 说明 |
| --- | --- | --- |
| Go | `1.27` | `backend/go.mod` 与 `backend/go.work` 声明 `go 1.27` |
| MySQL | 可连接，账号具备创建数据库、建表与写入权限 | `backend/.env` 的 `DATABASE_URL=mysql://root:root@127.0.0.1:3306/madong_go`；`bootstrap.Options()` 仅注册 `mysql.Driver` |
| Redis | 可选 | `backend/.env` 中 `REDIS_URL=redis://127.0.0.1:6379`；默认 `CACHE_STORE=database`、`QUEUE_CONNECTION=database`，安装向导中 Redis 探测失败不阻断安装 |

安装向导 `backend/apps/install/services/install/agreement.go` 的 `checkSystemRequirements()` 报告 Go 版本检查项为 `>= go1.24`，但项目 `go.mod` 实际要求 `go 1.27`，请以 `go.mod` 为准。

> 注意：安装向导 2/6 阶段要求 `all_requirements_met == true`，并检查 `backend/` 根目录、`.env`、`storage/plugin`、`storage/app/public`、`storage` 的读写权限；缺失的目录会被自动创建。

## 开发与前端配套工具

| 工具 | 用途 | 来源 |
| --- | --- | --- |
| Node / pnpm | 构建或开发共用前端模板 `template/admin`；`scripts/build-binary.sh` 调用 `pnpm --dir "$TPL_ADMIN" build` | `backend/README.md`、`backend/scripts/build-binary.sh` |
| npm 脚本 | `npm run types:check`、`npm run check`、`npm run check:fix`、`npm run build`、`npm run build:ssr` | `backend/AGENTS.md`（在前端模板目录执行） |
| Air | 热重载，`bash scripts/dev.sh` 使用 `air -c .air.toml` | `backend/scripts/dev.sh`、`backend/.air.toml`；安装命令 `go install github.com/air-verse/air@latest` |
| `laravel` CLI（可选） | 直接运行 `laravel route:list` 等命令；未安装时用 `go run . <command>` | `backend/AGENTS.md`、`backend/README.md` |
| PHP（可选） | 仅运行 `scripts/convert_seed_data.php` / `scripts/validate_seed_data.php` 种子转换与校验辅助脚本 | `backend/scripts/` |

## 本机 Go 工具链路径

本机 Go 位于 `D:\Work\go\.tools\go\bin`。在 Git Bash 中设置：

```bash
GOROOT=/d/Work/go/.tools/go PATH=/d/Work/go/.tools/go/bin:$PATH export GOROOT PATH
go version
go build ./...
```

若使用 PowerShell：

```powershell
$env:GOROOT = "D:\Work\go\.tools\go"
$env:PATH = "D:\Work\go\.tools\go\bin;$env:PATH"
go version
```

`backend/scripts/build-binary.sh` 在未找到 `go` 时会自动探测 `$WORKSPACE/.tools/go/bin`（即 `D:\Work\go\.tools\go\bin`）。

## 端口与目录权限

| 项目 | 取值 | 说明 |
| --- | --- | --- |
| HTTP 端口 | `8500` | `APP_URL=http://127.0.0.1:8500`；需设置 `SERVER_PORT=8500` 或 `go run . serve --port 8500` |
| MySQL 端口 | `3306` | `DATABASE_URL` 与 `DB_PORT` |
| Redis 端口 | `6379` | `REDIS_URL`、`REDIS_PORT` |
| 可写根目录 | `backend/` | `.env` 与 `install.lock` 写入进程当前工作目录，`APP_BASE_PATH` 可覆盖 |
| 运行时可写 | `backend/storage/`、`backend/storage/plugin/`、`backend/storage/app/public/` | 日志、插件运行时状态与上传文件 |

> 提示：安装前先启动 MySQL；若使用安装向导，数据库本身可由向导执行 `CREATE DATABASE IF NOT EXISTS ... CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci` 创建。

下一步请看 [3.4 后端安装](./backend.md) 与 [3.5 安装向导](./wizard.md)。
