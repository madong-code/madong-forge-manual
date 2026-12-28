# 11.3 部署问题

本节汇总 `madong-forge` 部署与运维中的常见真实问题，逐项给出源码依据与排查步骤。后端功能与接口语义相关问题见 [11.2 后端问题](backend.md)。

## 端口 8500 占用或未监听

**现象**：服务启动后访问 `http://127.0.0.1:8500` 无响应，或启动报端口已被占用。

**原因**：端口 `8500` 是项目约定（`backend/README.md`、`backend/.env` 的 `APP_URL`、`template/admin` 的开发代理），但 `go.laravel.com/config/config.go` 的 `serverFromEnv` 默认监听 `127.0.0.1:8000`。若 `.env` 没有 `SERVER_PORT=8500` 且启动命令未带 `--port`，实际监听的是 8000；反之若 8500 已被占用，需要释放或换端口。

**处理**：

```bash
# 显式指定监听地址与端口
./madong.exe serve --host 0.0.0.0 --port 8500
# 或在 .env 中配置（容器环境必须设置 SERVER_HOST=0.0.0.0）
SERVER_HOST=0.0.0.0
SERVER_PORT=8500
```

检查监听状态与占用进程（Linux 示例）：

```bash
ss -lntp | grep 8500
```

换端口时记得同步修改 `APP_URL` 与 Nginx 的 `proxy_pass`，否则前端跳转与上传文件 URL 会指向错误地址。健康检查路径为 `/up`。

## 数据库连不上

**现象**：启动或执行 `migrate` / `schedule:run` 时报错，提示连接 MySQL 失败、认证失败或数据库不存在。

**排查**：

1. 核对 `.env` 中的 `DATABASE_URL` 与 `DB_HOST`、`DB_PORT`、`DB_DATABASE`、`DB_USERNAME`、`DB_PASSWORD` 是否一致。`backend/apps/install/services/install/env.go` 的 `SaveDatabaseConfig` 会同时更新这两组值；手工修改时也要同步。
2. `DATABASE_URL` 格式为 `mysql://user:password@host:3306/dbname`；密码含特殊字符时需 URL 编码。
3. 确认 MySQL 已启动、账号具备建表权限（首次迁移/安装）以及网络可达（容器内主机名通常是 compose 服务名如 `mysql`，不是 `127.0.0.1`）。
4. 确认 `backend/bootstrap/app.go` 的 `Drivers: []db.Driver{mysql.Driver}` 只注册了 MySQL 驱动；其他数据库类型不被支持。
5. 迁移命令：

```bash
cd backend
go run . migrate
# 生产非交互部署按框架约定使用 --force
./madong.exe migrate --force
```

## CACHE_STORE=database 需先迁移

**现象**：使用缓存、JWT JTI 注册表、权限码缓存或 `WithoutOverlapping` 调度锁时，报错提示找不到 `cache` 或 `cache_locks` 表。

**原因**：`backend/.env` 默认 `CACHE_STORE=database`、`DB_CACHE_TABLE=cache`、`DB_CACHE_LOCK_TABLE=cache_locks`。`backend/database/migrations/0000_01_01_000001_create_cache_table.go` 调用 `cache.CreateTables(ctx)` 创建这些表，同时 `0000_01_01_000002_create_jobs_table.go` 调用 `queue.CreateTables(ctx)` 创建队列相关表。若数据库为空却跳过了迁移，缓存与锁都会失败。

**处理**：先运行 `./madong.exe migrate --force`（或走 `/install` 安装向导完成迁移），再启动服务与 `schedule:run`。跨进程共享锁不要用 `memory` 驱动，详见 [10.5 进程守护与定时任务](../deploy/supervisor.md)。

## SSE 被代理缓冲

**现象**：`/install` 安装进度长时间停在同一百分比、插件安装无实时日志、Web 终端无输出，直到结束或超时才一次性显示。

**原因**：`backend/core/foundation/sse/sse.go` 的 `Writer.Send` 每条事件帧后都调用 `Flush()`，安装与插件等 SSE 路由在 `backend/apps/install/routes.go`、`backend/apps/admin/routes.go` 中注册了 `.Timeout(0)`；但 Nginx 默认 `proxy_buffering on` 会缓冲响应，导致帧无法及时到达浏览器。

**处理**：对 SSE 路径关闭缓冲并放宽超时：

```nginx
location ~ ^/adminapi/(?:install(?:/|$)|plugin/|terminal(?:/|$)) {
    proxy_pass http://127.0.0.1:8500;
    proxy_http_version 1.1;
    proxy_buffering off;
    proxy_cache off;
    gzip off;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

完整示例见 [10.4 Nginx 配置](../deploy/nginx.md)。另外，SSE 的 `EventSource` 若走 `JWTAuth`，需通过 `?token=Bearer%20...` 传入令牌（见 `backend/apps/shared/middleware/auth.go`）。

## 静态资源 404

**现象**：`/admin`、`/install`、`/js/*`、`/css/*`、`/_app.config.js` 或 `/upload/*` 返回 404。

**原因与处理**：

| 路径 | 常见原因 | 处理 |
| --- | --- | --- |
| `/admin`、`/admin/*`、`/js/*`、`/css/*`、`/_app.config.js` | 缺少 `backend/public/admin` 或未执行前端构建 | 在构建机运行 `bash scripts/build-binary.sh`（内部执行 `pnpm --dir ../template/admin build` 并拷贝 `dist` 到 `public/admin`），详见 [10.2 后端部署与二进制构建](../deploy/backend.md) |
| `/install`、`/install/*` | 缺少 `backend/public/install` | 随发布包拷贝 `public/install` 静态 SPA |
| `/upload/*` | 文件未落盘到 `storage/app/public`，或扩展名被黑名单拒绝（403），或 `sys_upload` 记录的物理路径不在 public storage root 内 | 核对 `MADONG_UPLOAD_ROOT` / `upload.root`、目录写权限及 `sys_config` 中 `upload.exclude`；见 [10.3 前端静态资源](../deploy/frontend.md) |
| `/adminapi/*` | 被误当成静态路径改写，或请求前缀不对 | 确认 `backend/bootstrap/app.go` 的 `APIPrefix: "/adminapi"` 且 Nginx 直接 `proxy_pass` |

> 提示：`shared.SPAHandler` 对不存在的文件会回落到 `index.html`（返回 200 HTML）；若浏览器 console 报 `Unexpected token '<'`，通常是 JS/CSS 资源请求落到了 SPA `index.html`，应检查 `/js/*`、`/css/*`、`/_app.config.js` 对应的 `public/admin` 文件是否齐全。

## 二进制模式与源码模式差异

**现象**：开发环境插件前端与共用契约前端正常，部署到二进制环境后插件前端资源、菜单或依赖合并行为不同。

**原因**：`backend/core/plugin/mode.go` 定义了 `auto`、`source`、`binary` 三种模式：

| 模式 | 判定方式 | 行为 |
| --- | --- | --- |
| `source` | 显式 `MADONG_PLUGIN_MODE=source` 或 `config.local.json` 设置，或 `auto` 且同级存在 `template/admin` 与 `template/web` | 插件引擎向 `plugin.admin_template` / `plugin.web_template` 部署插件前端资源并合并依赖 |
| `binary` | 显式 `MADONG_PLUGIN_MODE=binary` 或 `auto` 且同级没有 `template/admin` 与 `template/web` | 跳过前端资源部署与依赖合并，依赖 `scripts/build-binary.sh` 烘焙进 `public/admin` 的页面 |
| `auto` | 默认值（`backend/config/app.json`） | 按上述目录存在性自动选择 |

**处理**：二进制部署显式设置 `MADONG_PLUGIN_MODE=binary`（或 `{"plugin":{"mode":"binary"}}`），并确保构建阶段已运行 `bash scripts/build-binary.sh`；目标机只需 `madong.exe`、`public/`、`config/`、`plugin/`、`storage/plugin/`、`.env`，无需 Go 工具链与 `template/`。此外，二进制应放在 Go module 树之外，以便框架 `config.Root()` 解析到自身目录。

## Go 工具链路径

**现象**：执行 `go run .`、`bash scripts/check.sh` 或 `bash scripts/build-binary.sh` 时提示 `go: command not found` 或 Go 版本不满足。

**原因**：`backend/go.mod` 与 `backend/go.work` 均声明 `go 1.27`。本机 Go 工具链可能不在系统 `PATH` 中；`backend/README.md` 记录该机器位于 `D:\Work\go\.tools\go\bin`。

**处理**：

```bash
# 按 backend/README.md 的方式临时注入工具链
export GOROOT=/d/Work/go/.tools/go
export PATH=/d/Work/go/.tools/go/bin:$PATH
cd /d/Work/go/backend
go version
go test ./...
```

`backend/scripts/build-binary.sh` 与 `backend/scripts/gen_plugin_imports.sh` 在 `go` 不在 `PATH` 时会自动检查 `$WORKSPACE/.tools/go/bin/go` 并临时设置 `GOROOT` 与 `PATH`。`backend/scripts/dev.sh` 依赖 `air` 热重载工具，缺失时提示 `go install github.com/air-verse/air@latest`。

## 相关阅读

- [11.1 FAQ 总览](index.md)
- [11.2 后端问题](backend.md)
- [10.1 部署总览](../deploy/index.md)
- [10.6 Docker 部署说明](../deploy/docker.md)
