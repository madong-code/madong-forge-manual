# 10.6 Docker 部署说明

项目根目录已内置官方容器化配置：`docker-compose.yml`、`.dockerignore` 与 `backend/Dockerfile`，包含 MySQL 8.0 与应用两个服务。编排以**项目根目录**为构建上下文，因此构建与容器内命令都能管理同级的 `template/*` 前端模板。

## 文件构成

| 文件 | 作用 |
| --- | --- |
| `docker-compose.yml` | 位于项目根目录；`mysql:8.0` + 应用服务，健康检查、命名卷持久化，并把 `./template/{admin,web,ai-client}` 绑定挂载到容器 |
| `.dockerignore` | 排除 `.git`、各级 `.env`、`madong.exe`、`node_modules`、`dist`、`.tools/` 与本地日志 |
| `backend/Dockerfile` | 多阶段镜像：构建阶段在 `node:20-bookworm-slim` 中叠加 Go 1.27，运行官方 `backend/scripts/build-binary.sh`；运行阶段为 `alpine:3.21` |

构建阶段完整复用发布构建链路：`pnpm --dir template/admin install --frozen-lockfile` → `gen_plugin_imports.sh` → 将插件 Vue 页面拷入 `template/admin/src/plugin` → `pnpm build` 烘焙 `backend/public/admin` → `go build` 产出二进制。因此**无需事先在构建机执行 `build-binary.sh`**，且插件页面与模板改动会随镜像构建一起生效。

## 目录布局与模板管理

容器内保持与源码工作区一致的同级结构：

```text
/opt/madong/
├── backend/                 # 应用根与二进制（不含 go.mod，config.Root() 指向此处）
│   ├── madong
│   ├── public/ config/ plugin/ lang/
│   └── storage/             # 命名卷 madong_storage
└── template/                # 绑定挂载宿主机 ./template/
    ├── admin/
    ├── web/
    └── ai-client/
```

`core/plugin/paths.go` 的 `Paths.Project = filepath.Dir(Base)` 解析到 `/opt/madong`，因此 `madong-download:template`、`madong-plugin:*` 等命令读写模板时直接落盘到宿主机 `./template/*`：

```bash
# 在容器内运行二进制 CLI（第一个 madong 为服务名，第二个为二进制名）
docker compose exec -T madong madong madong-download:template --force
docker compose exec -T madong madong madong-plugin:sync --keys demo

# 修改或更新模板/插件页面后重建镜像，重新烘焙 public/admin
docker compose up --build -d
```

容器显式设置了 `MADONG_PLUGIN_MODE=binary`：即使挂载了 `template/admin` 与 `template/web`，也不会因 `auto` 模式切换为 `source` 而在缺少 pnpm 的运行时尝试合并前端依赖。运行时镜像包含 `git` 与 `bash` 以供模板下载命令使用，但不包含 Node/pnpm；前端依赖安装与 SPA 构建发生在镜像构建阶段。

## 快速启动

在项目根目录执行：

```bash
docker compose up --build -d
docker compose ps
```

首次安装需约 8 GB 可用内存（`template/admin` 构建脚本设置 `NODE_OPTIONS=--max-old-space-size=8192`）。待 `mysql` 与 `madong` 均健康后，访问 `http://localhost:8500/install` 完成安装向导（创建表与管理账号）。健康检查路径为 `/up`。

生产环境请覆盖下表中的默认开发密钥，根目录的 `.env` 可直接作为 compose 的变量文件（不会与 `backend/.env` 冲突）：

```bash
openssl rand -hex 32        # JWT_SECRET
openssl rand -base64 32     # APP_KEY（加 "base64:" 前缀）
docker compose --env-file .env.production up --build -d
```

| 变量 | 默认值（仅开发） | 说明 |
| --- | --- | --- |
| `APP_PORT` | `8500` | 宿主机映射端口，容器内固定 `8500` |
| `APP_URL` | `http://localhost:8500` | 对外访问地址 |
| `APP_KEY` | 与开发 `.env` 相同 | 生产必须独立生成 |
| `JWT_SECRET` | 与开发 `.env` 相同 | 生产必须独立生成；为空会在启动时 panic |
| `MYSQL_DATABASE` / `MYSQL_USER` / `MYSQL_PASSWORD` | `madong_go` / `madong` / `change-me` | 需与 `DATABASE_URL`、`DB_*` 保持一致 |
| `MYSQL_ROOT_PASSWORD` | `change-me-root` | MySQL root 密码，供健康检查使用 |
| `LOG_LEVEL` | `info` | 日志级别，日志统一输出到 `stderr` |

compose 中显式设置了 `SERVER_HOST=0.0.0.0`、`SERVER_PORT=8500`、`MADONG_PLUGIN_MODE=binary`、`CACHE_STORE=database`、`QUEUE_CONNECTION=database`、`FILESYSTEM_DISK=local`。框架默认监听 `127.0.0.1:8000`，不可省略这些变量。

## 数据与运维

- 持久化卷：`mysql_data`（数据库文件）与 `madong_storage`（`/opt/madong/backend/storage`，含 `install.lock`、`app/public` 上传文件与 `plugin` 运行时状态）。`template/*` 使用宿主机绑定挂载，直接随源码目录留存。
- 配置来源：容器 `environment` 优先，不依赖 `backend/.env`；安装向导生成的 `.env` 写在容器可写层，如需以向导写入的配置为准可执行 `docker compose restart madong`。
- 定时任务：`serve` 进程内已通过 `svcops.StartCrontabScheduler` 每秒轮询执行 `sys_crontab` 中 6 段规则的启用任务，无需额外 `schedule:run` sidecar。手动执行可运行 `docker compose exec -T madong madong schedule:run`。
- 常用命令：

```bash
docker compose logs -f madong
docker compose exec -T madong madong cache:clear
docker compose exec -T madong madong schedule:list
docker compose down              # 停止但保留卷
```

- 多实例部署：`storage/app/public` 与 `storage/plugin` 必须换成共享存储（或将上传切换为 oss/cos/qiniu/s3 云驱动），`CACHE_STORE` 须为共享的 `database` 或 `redis`，否则 `WithoutOverlapping` 缓存锁失效；此时把 `mysql` 替换为外部数据库并移除 `depends_on`。

## 相关阅读

- [10.1 部署总览](index.md)
- [10.2 后端部署与二进制构建](backend.md)
- [10.5 进程守护与定时任务](supervisor.md)
- [11.3 部署问题](../faq/deploy.md)
