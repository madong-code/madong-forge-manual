# 10.1 部署总览

本节给出 `madong-admin-go` 的两条部署路线（源码部署与二进制部署）、运行所需环境变量清单以及静态资源与可写目录清单。后续小节分别展开后端构建、前端资源、Nginx、进程守护与 Docker，入口见 [10.2 后端部署与二进制构建](backend.md)。

## 两种部署方式

| 维度 | 源码部署 | 二进制部署 |
| --- | --- | --- |
| 目标环境 | 开发机、需要在线加载插件前端资源的环境 | 生产服务器，无 Go 工具链与共用契约前端 `template/` |
| 必需文件 | `backend/` 全部源码 + `go.work` + `go 1.27` + 同级 `template/admin` | `madong.exe`、`public/`、`config/`、`plugin/`、`storage/plugin/`、`.env`（可选 `config.local.json`） |
| 插件模式 | `auto` 时若同级存在 `template/admin` 与 `template/web` 则解析为 `source` | `MADONG_PLUGIN_MODE=binary` 或 `config.local.json` 中 `{"plugin":{"mode":"binary"}}` |
| 启动方式 | `cd backend && go run . serve --host 0.0.0.0 --port 8500` | `./madong.exe serve --host 0.0.0.0 --port 8500` |
| 构建入口 | `bash scripts/gen_plugin_imports.sh` / `bash scripts/dev.sh` | `bash scripts/build-binary.sh` |

源码模式下 `backend/core/plugin/mode.go` 的 `Paths.Mode()` 会检测 `Project` 下是否存在 `template/admin` 与 `template/web`；两者都存在时为 `source`，否则回落到 `binary`。显式配置 `MADONG_PLUGIN_MODE` 始终优先。

> 提示：`backend/scripts/build-binary.sh` 结束时明确提示「将二进制放在任何 Go module 树之外，以便框架 `config.Root()` 解析到自身所在目录」；生产环境不要把 `madong.exe` 直接放进 `backend/` 这类包含 `go.mod` 的目录树中运行。

## 环境变量清单

框架配置（DB / JWT / LOG / CACHE / QUEUE）由 `go.laravel.com/config` 从 `.env` 与进程环境读取；`madong-admin-go` 项目专属路径由 `backend/config/config.go` 按「嵌入默认值 → `config.local.json` → `MADONG_*` 环境变量」的顺序覆盖。

### 框架与业务 `.env`

| 变量 | 示例值（来自 `backend/.env`） | 用途 |
| --- | --- | --- |
| `APP_NAME` | `MadongAdmin` | 应用名 |
| `APP_ENV` | `local` → 生产改 `production` | 运行环境 |
| `APP_DEBUG` | `true` → 生产改 `false` | 调试信息输出，生产必须关闭 |
| `APP_KEY` | `base64:...` | 应用密钥，生产需独立生成 |
| `APP_URL` | `http://127.0.0.1:8500` | 对外访问地址 |
| `DATABASE_URL` | `mysql://root:root@127.0.0.1:3306/madong_go` | MySQL 连接串，与 `DB_*` 同步维护 |
| `JWT_SECRET` | 64 位十六进制随机串 | JWT 签名密钥，为空会在启动时 panic |
| `JWT_ISSUER` | `webman` | JWT `iss` 声明 |
| `JWT_ACCESS_TTL` / `JWT_REFRESH_TTL` | `7200` / `604800` | 访问/刷新令牌有效期（秒） |
| `CACHE_STORE` | `database` | 缓存与调度锁使用的驱动 |
| `DB_CACHE_TABLE` / `DB_CACHE_LOCK_CONNECTION` / `DB_CACHE_LOCK_TABLE` | `cache` / 空 / `cache_locks` | 数据库缓存与锁表 |
| `QUEUE_CONNECTION` | `database` | 队列连接（当前应用任务列表为空，属预留） |
| `FILESYSTEM_DISK` | `local` | 框架默认磁盘；项目实际上传驱动以数据库 `sys_config` 的 `upload.mode` 为准（见 [5.6 文件上传](../backend/advanced/upload.md)） |
| `SESSION_DRIVER` | 空 | 无状态后台 API 不使用会话 |
| `LOG_CHANNEL` / `LOG_LEVEL` | `stderr` / `info` | 日志通道与级别 |
| `SERVER_HOST` / `SERVER_PORT` | `0.0.0.0` / `8500` | 框架监听地址与端口；框架默认 `127.0.0.1:8000` |
| `APP_BASE_PATH` | 应用根目录 | 工作目录不在应用根时显式指定，供安装向导等定位 `.env` / `storage/install.lock` |
| `APP_INSTALLED` | 未设置 | `true` 时声明系统已安装（适合二进制只读根目录，无 `install_time`） |
| `APP_ALLOW_INSTALL` | 未设置 | `true` 时显式解锁安装向导，优先级高于锁文件与 `APP_INSTALLED` |

> 注意：端口 `8500` 是本项目的约定端口（`backend/README.md`、`APP_URL`、`template/admin` 的开发代理均指向 `127.0.0.1:8500`），而 `go.laravel.com` 的默认监听是 `127.0.0.1:8000`。必须在 `.env` 中设置 `SERVER_PORT=8500`，或启动命令带 `--port 8500`。详见 [11.3 部署问题](../faq/deploy.md)。

### madong-admin-go 项目专属 `MADONG_*`

来自 `backend/config/config.go` 的 `applyEnv`：

| 变量 | 覆盖项 | 默认（来自 `backend/config/app.json`） |
| --- | --- | --- |
| `MADONG_PLUGIN_MODE` | `plugin.mode` | `auto`（可选 `source` / `binary`） |
| `MADONG_PLUGIN_ROOT` | `plugin.root` | `plugin` |
| `MADONG_PLUGIN_RUNTIME` | `plugin.runtime` | `storage/plugin` |
| `MADONG_PLUGIN_ADMIN_TEMPLATE` | `plugin.admin_template` | `template/admin/src/plugin` |
| `MADONG_PLUGIN_WEB_TEMPLATE` | `plugin.web_template` | `template/web/app/plugin` |
| `MADONG_LANG_DEFAULT` | `lang.default` | `zh_CN` |
| `MADONG_LANG_LOCALES` | `lang.locales`（逗号分隔） | `zh_CN,en` |
| `MADONG_UPLOAD_ROOT` | `upload.root` | `storage/app/public`（仅 `local` 驱动使用；云驱动按对象存储桶保存） |

### 第三方对象存储

上传驱动不在 `.env` 中配置，而在后台「系统配置」里维护：`sys_config` 的 `upload.mode` 选择 `local` / `oss` / `cos` / `qiniu` / `s3`，对应 `code=<mode>` 的配置行保存密钥、Bucket、Endpoint/Region、访问域名、`dirname` 与 `is_private`。默认种子位于 `backend/database/seeders/data/config/config.json`。切换为云驱动后无需共享 `backend/storage/app/public/`，但需保证服务器可访问厂商 Endpoint；启用 `is_private` 时前端会通过匿名 `POST /system/files/access-urls` 换取 15 分钟签名直链。详见 [5.6 文件上传](../backend/advanced/upload.md)。

## 静态资源与可写目录清单

| 路径 | 提供方式 | 说明 |
| --- | --- | --- |
| `backend/public/admin/` | `/admin`、`/admin/*` 及 `/js/*`、`/css/*`、`/_app.config.js` | Vue Vben Admin 生产构建产物，由 `shared.SPAHandler` 提供 |
| `backend/public/install/` | `/install`、`/install/*` | 安装向导静态 SPA；其 API/SSE 在 `/adminapi/install/*` |
| `backend/public/logo.png`、`backend/public/favicon.ico` | `/logo`、`/logo.png`、`/favicon.ico` | 站点图标，缺失时回落 `public/install/` 内副本 |
| `backend/storage/app/public/` | `/upload/{path...}` | `local` 驱动的上传文件根目录，需可写并在多实例间共享或持久化；切换 oss/cos/qiniu/s3 后云端对象无需此目录 |
| `backend/storage/plugin/` | 插件引擎运行时 | `backup/`、`trash/`、`temp/`、安装标记与发布包，需可写 |
| `backend/config/app.json` | 由 `backend/config/config.go` 内嵌 | 默认配置；`config.local.json` 可覆盖，二者随二进制内嵌/读取 |

详见 [10.3 前端静态资源](frontend.md)。

## 部署前置检查

1. MySQL 可达且 `DATABASE_URL` 正确；`CACHE_STORE=database` 时数据库需先完成迁移以建立 `cache` 与 `cache_locks` 表（`backend/database/migrations/0000_01_01_000001_create_cache_table.go` 调用 `cache.CreateTables`）。
2. `JWT_SECRET` 已配置为非空随机值；可用 `go run . jwt:secret` 生成或轮换。
3. 健康检查路径为 `/up`（`backend/bootstrap/app.go` 中 `Routes.Health`）。
4. 静态目录与上传目录已随发布包部署且进程具备读写权限。

## 相关阅读

- [10.2 后端部署与二进制构建](backend.md)
- [10.3 前端静态资源](frontend.md)
- [10.4 Nginx 配置](nginx.md)
- [10.5 进程守护与定时任务](supervisor.md)
- [10.6 Docker 部署说明](docker.md)
- [10.7 1Panel 部署教程](1panel.md)
