# 3.4 后端安装

本节说明在 `backend/` 目录配置 `.env`、编译与启动服务、使用框架命令初始化数据库，以及通过开发脚本热重载的完整操作。

## 配置 .env

`backend/.env` 由 `go.laravel.com/config` 加载，安装前重点确认以下几组：

```dotenv
APP_NAME=MadongAdmin
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8500

LOG_CHANNEL=stderr
LOG_LEVEL=info

DATABASE_URL=mysql://root:root@127.0.0.1:3306/madong_go

JWT_SECRET=99d2b7afa8037adc14d05e1cfa30dcfb7836ce3d9dde12882ec441b9807f2d7f
JWT_ISSUER=webman
JWT_ACCESS_TTL=7200
JWT_REFRESH_TTL=604800
JWT_LOGIN_MODE=multi
JWT_REDIS_PREFIX=jwt:

REDIS_URL=redis://127.0.0.1:6379
CACHE_STORE=database
QUEUE_CONNECTION=database
FILESYSTEM_DISK=local
SESSION_DRIVER=
```

| 配置项 | 说明 |
| --- | --- |
| `APP_URL` | 本地服务地址，`http://127.0.0.1:8500` |
| `DATABASE_URL` | MySQL 连接串，`mysql://user:pass@host:port/database`；`bootstrap.Options()` 使用 `mysql.Driver` |
| `JWT_SECRET` | 不得为空；`core/foundation/jwt.NewManager` 对空密钥直接 panic，可用 `go run . jwt:secret` 生成/轮换 |
| `CACHE_STORE` / `QUEUE_CONNECTION` | 默认 `database`，因此 Redis 不是安装必需项 |
| `SESSION_DRIVER` | 留空，管理端 API 为无状态 JWT 模式 |

> 提示：项目级路径配置（`MADONG_*`、`config.local.json`）与 `.env` 相互独立，详见 [2.4 配置体系](../getting-started/configuration.md)。

## 构建与启动

在 `backend/` 目录执行（若 `go` 不在 PATH，先设置 `GOROOT=/d/Work/go/.tools/go PATH=/d/Work/go/.tools/go/bin:$PATH`）：

```bash
go build ./...
go run . route:list
go run . serve --port 8500
```

> 注意：`go.laravel.com` 默认监听 `127.0.0.1:8000`，需在 `.env` 中设置 `SERVER_PORT=8500` 或启动命令带 `--port 8500` 才能与 `APP_URL` 及共用契约前端代理一致。

启动后访问：

| 地址 | 预期 |
| --- | --- |
| `http://127.0.0.1:8500/up` | 健康检查通过 |
| `http://127.0.0.1:8500/install` | 安装向导 SPA（见 [3.5 安装向导](./wizard.md)） |
| `http://127.0.0.1:8500/admin` | 管理端 SPA |
| `http://127.0.0.1:8500/adminapi/version` | `{"app":"madong-admin","version":"1.0.0"}` |

## 框架命令

若已安装 `laravel` CLI，可直接用 `laravel <command>`；否则使用 `go run . <command>`。`backend/AGENTS.md` 与 `backend/README.md` 均记录这两种方式。

| 命令 | 用途 |
| --- | --- |
| `go run . list` | 查看全部命令（含框架、madong、madong-plugin、demo 分组） |
| `go run . route:list` | 查看已注册路由 |
| `go run . migrate` | 执行待迁移的 8 个基线迁移 |
| `go run . migrate:status` | 查看迁移状态 |
| `go run . migrate:fresh` | 删除所有表并重新执行全部迁移 |
| `go run . db:seed` | 按 `admin`、`configs`、`dicts`、`admin_menus`、`web_menus`、`member_levels` 顺序填充 |
| `go run . jwt:secret` | 生成或轮换 `.env` 中的 `JWT_SECRET` |
| `go run . madong:lang:check` | 校验内嵌框架翻译包 |
| `go run . madong-plugin:list` | 查看本地插件包及安装状态 |
| `go run . schedule:list` | 查看调度任务 |
| `go run . schema:dump` | 导出数据库 Schema dump 到 `backend/database/schema/` |

手工初始化示例：

```bash
go run . migrate
go run . db:seed
```

`db:seed` 的 `admin` 种子会创建 `id=1` 的 `admin`/`123456` 超级管理员（`is_super=1`）。若改用 `/install` 向导安装，向导会跳过 `admin` 种子并用提交的管理员信息创建 `id=1` 账号，最后写 `install.lock`。

> 注意：不要对已通过向导安装的数据库执行 `migrate:fresh`，它会清空包括管理员与业务数据在内的全部表。

## 开发热重载与质量门禁

`backend/scripts/dev.sh` 自动发现插件 Go 包并启动 Air：

```bash
bash scripts/dev.sh
```

脚本内容：先执行 `bash scripts/gen_plugin_imports.sh` 更新 `bootstrap/plugin_imports.go`，再检查 `air` 是否存在，最后 `exec air -c .air.toml`。`backend/.air.toml` 监听 `.go`、`go.mod`、`go.sum`、`go.work`、`plugin/go.mod`、`plugin/go.sum`、`bootstrap/plugin_imports.go`、`.env`、`config/app.json`、`config.local.json`，临时构建目录为 `storage/framework/air`。

提交前运行完整门禁：

```bash
bash scripts/check.sh
```

该脚本依次执行 `gofmt`、`scripts/gen_plugin_imports.sh --check`、`go vet`、`go build`、主模块与 `plugin` 模块的 `go test -count=1`，以及四层依赖边界检查（详见 [2.2 架构概览](../getting-started/architecture.md)）。
