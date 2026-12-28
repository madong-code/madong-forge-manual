# 10.6 Docker 部署说明

本节如实说明当前仓库并未提供官方 Dockerfile 或 docker-compose 文件，并给出以现有产物为基础的**参考示例**，供团队自行维护容器化部署。

## 仓库现状

`backend/` 目录下不存在 `Dockerfile`、`.dockerignore`（backend 内）或 `docker-compose.yml`。源码中的官方发布路径是 `backend/scripts/build-binary.sh`，其最终产物清单为：

```text
madong.exe, public/, config/, plugin/, storage/plugin/, .env
```

因此下文所有 Dockerfile 与 compose 文件均为**示例，不是仓库内置文件**；部署前请按实际镜像仓库、密码策略与网络环境调整。

> 注意：示例采用「先在构建机执行 `bash scripts/build-binary.sh` 生成 `madong.exe` 与 `public/admin`，再打包进运行时镜像」的方式。这样做的原因是构建脚本需要 `template/admin` 与 `pnpm` 来烘焙插件 Vue 页面，而二进制模式的目标镜像不需要 Go 工具链与共用契约前端 `template/`。

## 示例 Dockerfile

以下文件在示例中命名为 `Dockerfile.example`，**非仓库自带**：

```dockerfile
FROM debian:bookworm-slim

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/madong

# 以下路径由构建机执行 backend/scripts/build-binary.sh 后提供
COPY madong.exe ./madong.exe
COPY public/ ./public/
COPY config/ ./config/
COPY plugin/ ./plugin/
COPY storage/ ./storage/
COPY .env ./.env

ENV APP_ENV=production \
    APP_DEBUG=false \
    MADONG_PLUGIN_MODE=binary \
    SERVER_HOST=0.0.0.0 \
    SERVER_PORT=8500

RUN mkdir -p storage/app/public storage/plugin/backup storage/plugin/trash storage/plugin/temp

EXPOSE 8500

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD ["sh", "-c", "wget -qO- http://127.0.0.1:8500/up >/dev/null || exit 1"]

ENTRYPOINT ["./madong.exe", "serve"]
```

> 提示：若 `wget` 不在精简镜像中，可移除 `HEALTHCHECK` 或改用 compose 侧探针；`/up` 是 `backend/bootstrap/app.go` 中 `Routes.Health` 注册的健康检查路径。

## 示例 docker-compose.yml

以下为**示例** `docker-compose.yml`，**非仓库自带**：

```yaml
services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: madong_go
      MYSQL_USER: madong
      MYSQL_PASSWORD: change-me
      MYSQL_ROOT_PASSWORD: change-me-root
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-u", "root", "-pchange-me-root"]
      interval: 10s
      timeout: 5s
      retries: 10

  madong:
    build:
      context: .            # 构建上下文为包含 madong.exe、public/、config/ 等的发布目录
      dockerfile: Dockerfile.example
    depends_on:
      mysql:
        condition: service_healthy
    ports:
      - "8500:8500"
    environment:
      APP_NAME: MadongAdmin
      APP_ENV: production
      APP_DEBUG: "false"
      APP_URL: http://127.0.0.1:8500
      LOG_CHANNEL: stderr
      LOG_LEVEL: info
      DATABASE_URL: mysql://madong:change-me@mysql:3306/madong_go
      DB_HOST: mysql
      DB_PORT: "3306"
      DB_DATABASE: madong_go
      DB_USERNAME: madong
      DB_PASSWORD: change-me
      JWT_SECRET: replace-with-64-hex-random-secret-generated-by-jwt-secret
      JWT_ISSUER: webman
      CACHE_STORE: database
      DB_CACHE_TABLE: cache
      DB_CACHE_LOCK_TABLE: cache_locks
      QUEUE_CONNECTION: database
      FILESYSTEM_DISK: local
      MADONG_PLUGIN_MODE: binary
      SERVER_HOST: 0.0.0.0
      SERVER_PORT: "8500"
    volumes:
      - ./storage/app/public:/opt/madong/storage/app/public
      - ./storage/plugin:/opt/madong/storage/plugin
      - ./.env:/opt/madong/.env:ro
    restart: unless-stopped

volumes:
  mysql_data:
```

## 关键配置说明

| 项目 | 说明 |
| --- | --- |
| `.env` | 容器进程环境优先于 `.env`；可在 compose 中挂载只读 `.env`，也可完全由 `environment` 提供。生产务必覆盖 `APP_DEBUG=false` 与独立 `JWT_SECRET` |
| `DATABASE_URL` | 框架 MySQL 连接串，格式 `mysql://user:pass@host:3306/db`；与 `DB_*` 保持一致（见 `backend/apps/install/services/install/env.go`） |
| 端口 `8500` | 容器内 `SERVER_HOST=0.0.0.0`、`SERVER_PORT=8500`，映射到宿主机 `8500:8500`；框架默认监听 `127.0.0.1:8000`，必须显式设置 |
| `MADONG_PLUGIN_MODE=binary` | 容器内无 `template/admin` 与 `template/web`，显式指定二进制模式，避免依赖共用契约前端部署 |
| 上传与插件卷 | 挂载 `storage/app/public`（`/upload/*` 文件）与 `storage/plugin`（插件备份、安装标记、发布包）以保证持久化 |
| 数据库迁移 | 容器启动前或发布步骤中执行一次 `./madong.exe migrate --force`（框架 `go.laravel.com/docs/deployment.md` 的 `--force` 用法），确保 `cache`、`cache_locks`、`jobs` 等表存在 |
| 定时任务 | 容器内不内置 cron；可在宿主机系统 crontab 调用 `docker compose exec -T madong ./madong.exe schedule:run`，或另起一个运行相同镜像、入口为 `schedule:run` 的 sidecar 服务 |

> 注意：多实例部署时，`storage/app/public` 与 `storage/plugin` 不能各自使用本地卷，否则上传文件与插件状态不一致；`CACHE_STORE` 也必须选择所有实例共享的 `database` 或 `redis`，否则 `WithoutOverlapping` 缓存锁失效。

## 相关阅读

- [10.1 部署总览](index.md)
- [10.2 后端部署与二进制构建](backend.md)
- [10.5 进程守护与定时任务](supervisor.md)
- [11.3 部署问题](../faq/deploy.md)
