# 1.2 技术栈

本节汇总 `madong-forge` 后端 `backend/go.mod`、`backend/go.work`、`backend/.env` 中实际采用的 Go 依赖、数据库与缓存组件、共用契约前端体系及手册渲染方案，作为环境准备与依赖排查的依据。

## 语言与核心框架

| 类别 | 版本 / 取值 | 来源 |
| --- | --- | --- |
| Go | `go 1.27` | `backend/go.mod` 第 3 行、`backend/go.work` 第 1 行 |
| 应用框架 | `go.laravel.com v0.3.0` | `backend/go.mod` |
| Workspace | `use (. ./plugin)` | `backend/go.work` |
| 本地插件模块 | `madong/plugin v0.0.0`，`replace madong/plugin => ./plugin` | `backend/go.mod` |

`backend/main.go` 通过 `laravel.Run(bootstrap.Options())` 将启动配置交给 `go.laravel.com`；`bootstrap.Options()` 返回的 `laravel.Options` 指定 `APIPrefix: "/adminapi"`、`Health: "/up"`、`Drivers: []db.Driver{mysql.Driver}`。

## 直接依赖

来自 `backend/go.mod` 的 `require` 块：

| 模块 | 版本 | 用途 |
| --- | --- | --- |
| `github.com/go-sql-driver/mysql` | `v1.10.1` | MySQL 驱动；由 `go.laravel.com/db/mysql` 的 `mysql.Driver` 使用 |
| `github.com/golang-jwt/jwt/v5` | `v5.4.0` | HS256 JWT 签发与解析，`core/foundation/jwt` |
| `github.com/google/uuid` | `v1.6.0` | SSE 会话 ID（`install_` 前缀）等唯一标识 |
| `github.com/mojocn/base64Captcha` | `v1.3.8` | 登录验证码，`core/foundation/captcha` |
| `go.laravel.com` | `v0.3.0` | 路由、数据库、Schema、缓存、队列、调度与包注册 |
| `golang.org/x/crypto` | `v0.59.0` | `bcrypt` 密码哈希 |
| `madong/plugin` | `v0.0.0` | 编译期内置插件包，本地 `./plugin` 替换 |

框架间接依赖中值得关注的有 `github.com/redis/go-redis/v9 v9.23.0`、`github.com/joho/godotenv v1.5.1`、`github.com/rs/cors v1.11.1`、`go.opentelemetry.io/otel` 系列以及 `google.golang.org/grpc`，均由 `go.laravel.com` 引入。

## 运行时存储与中间件

`backend/.env` 当前配置如下（框架层配置由 `go.laravel.com/config` 读取）：

| 分组 | 关键变量与当前值 | 说明 |
| --- | --- | --- |
| 应用 | `APP_NAME=MadongAdmin`、`APP_ENV=local`、`APP_DEBUG=true`、`APP_URL=http://127.0.0.1:8500` | `APP_URL` 为约定访问地址；框架默认监听 `127.0.0.1:8000`，需 `SERVER_PORT=8500` 或 `--port 8500` |
| 日志 | `LOG_CHANNEL=stderr`、`LOG_LEVEL=info` | 输出到标准错误 |
| 数据库 | `DATABASE_URL=mysql://root:root@127.0.0.1:3306/madong_go`、`DB_READ_HOSTS=`、`DB_STICKY=false` | 另保留 `DB_HOST`/`DB_PORT`/`DB_DATABASE`/`DB_USERNAME`/`DB_PASSWORD`/`DB_PREFIX` |
| JWT | `JWT_SECRET`、`JWT_ISSUER=webman`、`JWT_ACCESS_TTL=7200`、`JWT_REFRESH_TTL=604800`、`JWT_LOGIN_MODE=multi`、`JWT_REDIS_PREFIX=jwt:` | 安装向导阶段会替换为随机 64 位十六进制密钥 |
| 验证码 | `CAPTCHA_EXPIRE=300` | 验证码有效期（秒） |
| 会话 | `SESSION_DRIVER=`、`SESSION_CONNECTION=`、`SESSION_TABLE=sessions`、`SESSION_LIFETIME=120`、`SESSION_ENCRYPT=false` | 无状态管理 API 关闭 session 驱动 |
| Redis | `REDIS_URL=redis://127.0.0.1:6379`、`REDIS_DB=0`、`REDIS_CACHE_DB=1`、`REDIS_HOST=127.0.0.1`、`REDIS_PORT=6379`、`REDIS_PASSWORD=` | Redis 可选；安装探测失败不阻断安装 |
| 缓存 | `CACHE_STORE=database`、`DB_CACHE_TABLE=cache`、`DB_CACHE_LOCK_TABLE=cache_locks` | 默认使用数据库缓存 |
| 队列 | `QUEUE_CONNECTION=database`、`DB_QUEUE_TABLE=jobs`、`DB_QUEUE=default`、`DB_QUEUE_FAILED_TABLE=failed_jobs`、`REDIS_QUEUE_CONNECTION=default`、`REDIS_QUEUE=default` | 默认数据库队列 |
| 文件系统 | `FILESYSTEM_DISK=local` | 上传文件写入 `backend/storage/app/public` |
| 加密 / 邮件 / 短信 | `BCRYPT_ROUNDS=10`、`MAIL_MAILER=log`、`SMS_SENDER=log`、`BROADCAST_CONNECTION=log` | 本地开发均走日志驱动 |

> 提示：`JWT_SECRET` 在 `backend/.env` 中已有有效值；`core/foundation/jwt.NewManager` 对空密钥会直接 panic，安装时 `ensureJWTSecret` 会生成 64 位随机十六进制串替换空值或占位值。

## 前端与文档配套

| 组件 | 位置 | 说明 |
| --- | --- | --- |
| 管理端共用契约前端 | `template/admin` | Vue Vben Admin；开发期 `pnpm dev`，构建产物在 `template/admin/dist` |
| 会员端共用契约前端 | `template/web` | 与 `apps/api` 的前台站点接口配套 |
| 管理端静态产物 | `backend/public/admin` | 由 `/admin`、`/_app.config.js`、`/js/*`、`/css/*` 提供服务 |
| 安装前端产物 | `backend/public/install` | 安装向导静态 SPA |
| 手册站点 | `manual/` | Docsify 静态文档站，直接读取 `.md` 源文件渲染，无需打包 |

> 注意：本手册聚焦 `backend`，`template/*` 是共用契约前端（`template/admin`、`template/web`），仅说明其静态产物与后端路由的衔接关系。

## 本机工具链路径

本机的 Go 工具链位于 `D:\Work\go\.tools\go\bin`。在该目录下执行 Go 命令需先设置环境：

```bash
GOROOT=/d/Work/go/.tools/go PATH=/d/Work/go/.tools/go/bin:$PATH go version
GOROOT=/d/Work/go/.tools/go PATH=/d/Work/go/.tools/go/bin:$PATH go build ./...
```

`backend/scripts/build-binary.sh` 在未找到 `go` 命令时会自动尝试 `$WORKSPACE/.tools/go/bin`。更多安装与启动细节见 [2.1 快速开始](../getting-started/index.md) 与 [3.3 环境要求](../install/environment.md)。
