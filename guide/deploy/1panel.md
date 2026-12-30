# 10.7 1Panel 部署教程

本节给出在 1Panel 面板上部署 `madong-admin-go` 的完整操作，覆盖两种方式：

- **方式 A（推荐）**：Linux 二进制 + 1Panel 进程守护（Supervisor）+ 1Panel OpenResty 反向代理 + 1Panel MySQL/Redis。资源占用小，适合生产。
- **方式 B**：使用项目根目录自带的 `docker-compose.yml`，通过 1Panel「容器 → 编排」部署，适合需要容器化统一管理的场景；构建内存需求较高（约 8 GB）。

> 1Panel 不同版本的菜单名称略有差异（如「进程守护 / Supervisor」「网站 → 反向代理」），按实际界面等价操作即可。所有面板创建的反代配置请通过面板保存，不要手写 vhost 文件绕过面板。

## 部署架构

```text
浏览器 / 客户端
      │  HTTPS 443
      ▼
1Panel OpenResty（默认 host 网络）
      │  http://127.0.0.1:8500
      ▼
Supervisor 守护的进程  /opt/madong/backend/madong serve --host 127.0.0.1 --port 8500
      │
      ├── MySQL 8.0（127.0.0.1:3306）
      ├── Redis（可选但强烈建议，AI 插件队列/WS 使用）
      └── 本地目录 /opt/madong/backend/storage（上传、安装锁、插件运行时）
```

## 一、准备 Linux 发布包（方式 A）

发布包需要包含已烘焙插件的 `public/admin` 与已编译内置插件的二进制。当前仓库已内置 `ai`、`demo` 两个插件（`bootstrap/plugin_imports.go` 的 `MarkBaked("ai", "demo")`）。

### 1. 在 Linux 构建机完整构建（推荐）

构建机需要：Go 1.27+、Node 20+、pnpm 10+、bash，以及同级的 `template/admin` 目录。

```bash
cd backend
bash scripts/build-binary.sh
```

`build-binary.sh` 会依次：重新生成 `bootstrap/plugin_imports.go` → 把插件 Vue 页面拷入 `template/admin/src/plugin` → `pnpm build` 烘焙 `public/admin` → `go build -o madong.exe .`。

> Linux 上脚本输出文件仍名为 `madong.exe`，部署时重命名为 `madong` 即可（`mv madong.exe madong`）。

### 2. 在 Windows 构建机交叉编译 Linux 二进制（已实测）

前端产物与插件导入必须已经是最新（在当前仓库执行过 `bash scripts/build-binary.sh` 即可）。随后在 `backend/` 下面交叉编译：

```bash
cd backend
GOWORK=off GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -o madong .
```

产物为静态链接的 Linux x86-64 ELF（约 76 MB）。ARM64 服务器改用 `GOARCH=arm64`。

### 3. 发布包文件清单

在服务器创建目录 `/opt/madong/backend`，只上传运行所需内容（可先打 tar.gz 上传后在 1Panel 文件管理中解压）：

```text
/opt/madong/backend/
├── madong                 # Linux 可执行文件，chmod +x
├── .env                   # 生产配置（见下文模板）
├── config.local.json      # 可选：{"plugin":{"mode":"binary"}}
├── config/                # app.json、install.json、mcp.json 等
├── lang/                  # 框架兜底语言包
├── public/                # admin/（已烘焙 31MB SPA）、install/、logo.png、favicon.ico
├── plugin/
│   ├── ai/                # 插件清单、迁移、种子、菜单、模板；可只保留运行所需文件
│   └── demo/
└── storage/
    ├── app/public/        # 上传目录（必须可写、需持久化）
    ├── plugin/{backup,trash,temp}/  # 插件运行时目录（必须可写）
    └── logs/
```

**务必不要从开发机带入以下文件**（会直接造成「系统已安装」或插件被跳过安装）：

- `storage/install.lock`（存在即视为已安装）
- `plugin/*/config/installed.json`（存在即视为插件已安装）
- `storage/plugin/` 下的 `dependency-usage.json`、`*.zip`、`backup/`、`trash/` 等运行时数据
- `storage/app/public/` 下的开发上传文件
- 开发 `.env`（含本地密码、`APP_DEBUG=true`）
- `go.mod`、`go.work`、`go.sum`、`template/`、Go 源码（二进制模式运行时不需要）。**应用根目录不能放 `go.mod`**，否则框架 `config.Root()` 会解析到该目录而非运行目录。

### 4. 生产 `.env` 模板

安装向导会保留已有 `.env` 内容并只更新数据库/Redis/JWT 等键，因此建议先写好生产配置再进向导：

```dotenv
APP_NAME=MadongAdmin
APP_ENV=production
APP_DEBUG=false
APP_KEY=base64:请用 openssl rand -base64 32 生成
APP_URL=https://admin.example.com

LOG_CHANNEL=stderr
LOG_LEVEL=info

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=madong_go
DB_USERNAME=madong
DB_PASSWORD=请填写强密码
DB_PREFIX=
DATABASE_URL=mysql://madong:请填写强密码@127.0.0.1:3306/madong_go

JWT_SECRET=请用 openssl rand -hex 32 生成（64 位十六进制）
JWT_ISSUER=webman
JWT_ACCESS_TTL=7200
JWT_REFRESH_TTL=604800
JWT_LOGIN_MODE=multi

REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=
# Redis 有密码时建议同时写入 URL（框架 redis 驱动只读 REDIS_URL）：
# REDIS_URL=redis://:你的Redis密码@127.0.0.1:6379
REDIS_URL=redis://127.0.0.1:6379

CACHE_STORE=database
DB_CACHE_TABLE=cache
DB_CACHE_LOCK_TABLE=cache_locks
QUEUE_CONNECTION=database
DB_QUEUE_TABLE=jobs
FILESYSTEM_DISK=local
SESSION_DRIVER=

SERVER_HOST=127.0.0.1
SERVER_PORT=8500
SERVER_SHUTDOWN_TIMEOUT=20

# 演示/沙盒环境开关（默认关闭；演示站设为 true 后拦截敏感写操作）
PLAYGROUND_ENABLE=false
```

说明：

- 新版二进制默认监听 `127.0.0.1:8500`（`--host/--port` 参数 > `SERVER_HOST/SERVER_PORT` 环境变量或 `.env` > 项目约定 `127.0.0.1:8500`）；仍建议显式写入 `SERVER_PORT=8500`，便于后续排查。若确认日志监听 `8000`，通常是使用了旧二进制或显式设置了 `SERVER_PORT=8000`。
- `JWT_SECRET` 不能为空，否则启动时 panic；`APP_KEY`、数据库密码务必使用生产独立强密钥。
- 密码含 URL 特殊字符时，`DATABASE_URL` 中的密码需要 URL 编码，同时保持 `DB_PASSWORD` 一致。
- **二进制模式配置注意**：`serve` 现在会先把 `.env` 导出到进程环境再装配应用，`MADONG_PLUGIN_MODE`、`PLAYGROUND_ENABLE` 等写入 `.env` 即可生效；仍推荐在 `/opt/madong/backend/config.local.json` 显式写入：

```json
{
  "plugin": { "mode": "binary" }
}
```

> 不写也可以：部署目录同级不存在 `template/admin` 与 `template/web` 时 `auto` 会自动落到 `binary`。显式写入可避免误判。

- 权限：使用 root 运行 Supervisor 最简单；如使用专用用户，需 `chown -R <user>:<user> /opt/madong/backend`，并保证 `.env`、`storage/`、`storage/plugin/`、`storage/app/public/`、`public/install/` 对该用户可读写。

## 二、1Panel 环境准备

1. **应用商店**安装并启动：
   - `OpenResty`（反向代理与 HTTPS 必需；1Panel 默认使用 host 网络）
   - `MySQL 8.0`（数据库；设定 root 密码，并尽量调低内存参数以适配机器规格）
   - `Redis`（可选但建议；AI 插件队列、实时推送、WebSocket ticket 依赖 Redis，无 Redis 时退化为单进程内存存储）
   - 可选 `phpMyAdmin` 便于管理数据库
2. **工具箱 → 进程守护（Supervisor）**：首次进入按提示安装并初始化，确认 Supervisor 状态正常。
3. **数据库准备**：在 1Panel「数据库」中创建数据库 `madong_go`（字符集 `utf8mb4`、排序规则 `utf8mb4_unicode_ci`），创建用户 `madong` 并授予该库全部权限。
   - 若打算让安装向导自动建库，则数据库账号还需要 `CREATE DATABASE` 权限；更稳妥的是先在面板建好库与账号。
   - 确认宿主机能连 MySQL：`ss -lntp | grep 3306`，或在面板确认 MySQL 的端口映射到本机 `127.0.0.1:3306`。
4. **防火墙与域名**：
   - 域名 A 记录指向服务器公网 IP。
   - 1Panel「主机 → 防火墙」放行 `80`、`443`；云厂商安全组同步放行（面板自身端口按实际保留）。
   - 不要对公网放行 `3306`、`6379`；`8500` 也建议只在配置阶段临时使用或不对公网开放，由 OpenResty 反代。
5. 建议同步服务器时区为东八区：`timedatectl set-timezone Asia/Shanghai`。

> **如果改用 1Panel「运行环境 → Go」容器方式（而非进程守护）**：容器内进程必须监听 `0.0.0.0`，否则端口映射和宿主机反代都连不上（`127.0.0.1` 只对容器自身回环有效）。新版二进制会在容器内（检测到 `/.dockerenv` 或 `CONTAINER` 环境变量）自动把默认监听放宽为 `0.0.0.0`；也可以在运行环境的环境变量里显式设置 `SERVER_HOST=0.0.0.0`。启动命令不要带 `--host 127.0.0.1`。运行环境的「外部映射端口」把容器端口 `8500` 映射到宿主机即可（如 `9100 -> 8500`），反代指向 `127.0.0.1:<映射后的宿主机端口>`。

## 三、配置 1Panel 进程守护（Supervisor）

> 若使用 1Panel「运行环境 → Go」/ Docker 容器运行，请跳至第三节末的容器方式说明；下面的 Supervisor 适用于在宿主机直接运行二进制。

进入 **工具箱 → 进程守护 → 创建守护进程**，按如下填写：

| 字段 | 建议值 |
| --- | --- |
| 名称 | `madong` |
| 启动用户 | `root`（或已授权目录的专用用户） |
| 运行目录 | `/opt/madong/backend`（**必须是应用根目录**，`.env`、`config.local.json`、`plugin/`、`storage/` 都按它解析） |
| 启动命令 | `/opt/madong/backend/madong serve --host 127.0.0.1 --port 8500` |
| 进程数量 | `1`（保持单进程；AI 插件 WebSocket Hub 与后台 worker 在 `serve` 进程内启动） |
| 自动重启 | 开启；启动等待约 3 秒；停止等待 30 秒 |

对应 Supervisor 配置等价于：

```ini
[program:madong]
command=/opt/madong/backend/madong serve --host 127.0.0.1 --port 8500
directory=/opt/madong/backend
autostart=true
autorestart=true
startsecs=3
stopwaitsecs=30
stopsignal=TERM
stdout_logfile=/var/log/supervisor/madong.log
stderr_logfile=/var/log/supervisor/madong.err.log
```

启动后先做本机验证：

```bash
curl -i http://127.0.0.1:8500/up
# 预期 HTTP 200 健康检查通过
```

> `serve` 进程已内置每秒轮询 `sys_crontab` 的调度器（仅执行 6 段、秒在前的启用任务），**不需要**额外配置 `schedule:run` 的 crontab 常驻任务；手动执行可用 `./madong schedule:run`。

### 常见启动失败排查

- 查看 1Panel 进程守护日志或 `/var/log/supervisor/madong*.log`。
- `listen tcp ...: address already in use`：`ss -lntp | grep 8500` 找占用进程，或更换端口并同步修改 `.env` 与反代。
- 启动后日志显示监听 `8000`：确认已使用新版二进制，并检查启动命令是否显式传了 `--port 8000` 或 `.env` 中 `SERVER_PORT=8000`（旧二进制无此修复时默认是框架的 `8000`）。
- 数据库连不上：检查 `.env` 的 `DB_*` 与 `DATABASE_URL` 是否一致、MySQL 是否监听 `127.0.0.1:3306`、账号密码是否正确。
- 若当前运行目录里存在 `go.mod`，请移出至其他目录后重启，确保运行目录为发布目录。

### 容器方式（1Panel 运行环境 → Go / Docker）：端口映射与 502

1Panel 的「运行环境 → Go」本质是 `golang` 镜像容器，运行目录挂载到容器内 `/app`。宿主机的「外部映射端口」是 `宿主机端口 -> 容器端口`，与进程实际监听端口必须一致。

- **监听地址**：容器内必须监听 `0.0.0.0`，不能用 `127.0.0.1`。可设置环境变量 `SERVER_HOST=0.0.0.0`、`SERVER_PORT=8500`；新版二进制在容器内（`/.dockerenv` 或 `CONTAINER` 环境变量）也会自动放宽默认监听地址。启动命令不要带 `--host 127.0.0.1`。
- **端口映射**：把容器内端口 `8500` 映射到宿主机端口，例如 `9100 -> 8500`。如果环境里已有 `9100 -> 8500`，容器内监听 `8500` 即正确；`8000 -> 8000` 是框架旧默认端口产生的映射，可删除或忽略。
- **反向代理**：代理地址必须指向映射后的**宿主机端口**，例如 `http://127.0.0.1:9100`（不是容器名，也不是容器内的 `8500`）。如果运行环境里没有把 `8500` 映射出来的话，反代 `9100` 或 `8500` 都会 502。
- **验证**：先在宿主机执行 `curl -i http://127.0.0.1:9100/up`，返回 200 后再检查反代；若宿主机也不通，看容器日志里 `Server running addr=...` 是否为 `0.0.0.0:8500`，并检查 1Panel 映射端口是否已重新保存生效。
- **1Panel 运行环境操作**：停止后修改启动命令为 `exec ./madong_linux_amd64 serve`（或对应文件名），环境变量加 `SERVER_HOST=0.0.0.0`、`SERVER_PORT=8500`、`APP_ENV=production`、`TZ=Asia/Shanghai`，保存后启动。


## 四、配置 OpenResty 反向代理与 HTTPS

### 1. 创建反向代理网站

进入 **网站 → 创建网站 → 反向代理**：

- 主域名：`admin.example.com`
- 代理地址：`http://127.0.0.1:8500`

> 1Panel 官方 OpenResty 默认 `network_mode: host`，所以用 `127.0.0.1:8500` 即可；不要在默认 host 网络模式下填容器名（会报 `host not found in upstream` / 502）。可用 `docker inspect --format '{{.HostConfig.NetworkMode}}' <OpenResty容器名>` 确认；若不是 `host`，需保证 OpenResty 能访问到后端宿主机地址，并把应用监听改为 `0.0.0.0` 或加入同一 Docker 网络。

### 2. 修改代理配置（关键：SSE 必须关闭缓冲）

本项目安装向导（`/adminapi/install`）、插件安装/升级、Web 终端均使用 SSE 流式响应，Nginx 默认 `proxy_buffering on` 会导致安装进度或插件日志卡住不动，直到超时才一次性出现。

进入站点 **配置 → 配置文件**（或在反向代理规则中编辑），将 1Panel 生成的根规则 `location ^~ / { ... }` 调整为：

```nginx
client_max_body_size 50m;

location ^~ / {
    proxy_pass http://127.0.0.1:8500;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    # SSE：关闭缓冲/缓存与压缩，放宽长连接超时
    proxy_buffering off;
    proxy_cache off;
    gzip off;
    proxy_connect_timeout 60s;
    proxy_send_timeout 3600s;
    proxy_read_timeout 3600s;
    keepalive_timeout 3600s;
}
```

`client_max_body_size` 放在 `server` 块内（与 `location` 同级）才全局生效，按最大上传需求调整（如 50m）。

> 说明：本项目 `/admin`、`/install`、`/js/*`、`/css/*`、`/_app.config.js`、`/upload/*`、`/adminapi/*` 全部由 Go 后端提供，反代只需原样透传路径，不要把前端目录配成 Nginx 静态 root，也不要改写 `/upload/`，否则会绕过后端上传校验。

### 3. WebSocket（使用 AI 插件或实时推送时）

AI 插件使用 `/ws/ai`，后台推送使用 `/app/`（Pusher 兼容 WebSocket）。在创建/编辑反向代理时打开 1Panel 的 WebSocket 开关（如面板版本提供）；若没有该开关，在 OpenResty 的 `http` 级配置中定义 map：

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
}
```

并在 `location ^~ /` 中补充：

```nginx
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection $connection_upgrade;
```

> 不要对所有普通请求硬编码 `Connection: upgrade`，应按 map 方式处理。若暂不使用 AI 插件，可跳过本节。

### 4. 申请并开启 HTTPS

站点 **HTTPS** → 申请证书（Let's Encrypt，HTTP 校验需 80 端口公网可达且域名解析已生效）→ 保存并开启 HTTPS / 强制 HTTPS。

随后把 `.env` 中 `APP_URL` 改为 `https://admin.example.com`，重启 `madong` 守护进程。若使用 CDN，请对 `/adminapi/`、`/ws/ai`、`/app/` 关闭缓存与缓冲并放长超时。

## 五、执行安装向导

安装向导地址：`https://admin.example.com/install`（若反代未配置好，可临时在防火墙放行 8500 后用 `http://服务器IP:8500/install` 完成，安装完成后关闭 8500 公网访问）。

准备项：确认 `storage/`、`storage/plugin/`、`storage/app/public/` 与 `.env` 可写；安装向导会检查这些目录的读写权限。

按向导填写：

| 步骤 | 填写说明 |
| --- | --- |
| 协议与环境检测 | 环境全部通过后继续（Go 版本、目录权限等） |
| 数据库 | 驱动 MySQL；主机 `127.0.0.1`、端口 `3306`、库名 `madong_go`、用户名/密码与 `.env` 一致（若使用 Docker Compose 方式，主机填服务名 `mysql`） |
| Redis（可选） | 主机 `127.0.0.1`、端口 `6379`，有密码则填写；AI 插件建议配置 |
| 管理员 | 用户名、密码（至少 6 位）、邮箱，将创建 `id=1` 的系统管理员 |
| 开始安装 | SSE 进度依次完成：环境检测 → 建库/迁移 → 种子数据 → 创建管理员 → 写 `.env` → 写 `storage/install.lock` |

安装成功后：

1. 重启 `madong` 守护进程，让新写入的 `.env`（数据库、JWT、Redis 等）生效。
2. 验证：

```bash
curl -s http://127.0.0.1:8500/up
curl -s http://127.0.0.1:8500/adminapi/install/check   # 已安装会返回 installed:true
```

3. 访问 `https://admin.example.com/admin`，使用向导设置的管理员账号登录。

> 重新安装必须备份数据库后删除 `/opt/madong/backend/storage/install.lock`，或在进程环境中设置 `APP_ALLOW_INSTALL=true`；不要在运行中的数据库上直接重复安装。误把开发机 `storage/install.lock` 或 `plugin/*/config/installed.json` 带入是「系统已安装，请勿重复安装」的最常见原因。

## 六、安装内置插件（ai / demo）

二进制已编译插件 Go 代码、`public/admin` 已烘焙插件页面，但二进制模式仍需要每个插件执行一次安装流水线（迁移插件表、注入菜单、写 `installed.json`）。安装向导不会自动执行这一步。

安装完成后在服务器上执行（运行目录即应用根目录，使用 `.env` 中的数据库配置；`--source local` 表示使用 `plugin/` 下已有包）：

```bash
cd /opt/madong/backend

# 先查看本地插件与安装状态
./madong madong-plugin:list

# 安装 AI 插件（执行插件迁移、菜单注入、写入 AI_SECRET_KEY 等）
./madong madong-plugin:install ai --source local

# 可选：安装 demo 插件
./madong madong-plugin:install demo --source local

# 再次确认
./madong madong-plugin:list
```

注意事项：

- 如果命令提示「插件已安装，跳过安装」，说明误带了开发机的 `plugin/ai/config/installed.json`，删除它后重新执行；若数据库里没有对应表，需卸载/清理后重装。
- `ai` 安装过程会向 `/opt/madong/backend/.env` 追加 `AI_SECRET_KEY`，安装后**重启 `madong` 进程**使密钥生效。也可随时手动轮换：`./madong madong:ai:secret`。
- `ai` 插件会把独立 AI 客户端模板从 `resource/template/ai-client` 复制到应用根的上级目录 `/opt/madong/template/ai-client`（由 Nginx/AI 客户端配置提供），请保证 `/opt/madong` 可写；不需要该客户端时可忽略。
- 二进制模式下插件依赖合并与前端模板落盘会自动跳过，页面已随 `public/admin` 烘焙；不要在面板中尝试重新安装 npm 依赖。
- 插件安装/升级的 SSE 需要在反向代理中关闭缓冲（见第四节），并在 1Panel 防火墙与云安全组放行；安装过程中不要切换页面或关闭浏览器。
- 后台菜单首次加载如未刷新，可在「系统管理」清理缓存或执行 `./madong cache:clear` 后重新登录。

## 七、更新与备份

### 更新发布

1. 备份数据库（1Panel「数据库 → 备份」）与可写数据：停止守护进程后打包 `/opt/madong/backend/.env`、`storage/app/public/`、`storage/plugin/`、`plugin/*/config/installed.json`。
2. 替换二进制与静态文件：上传新 `madong`、`public/`、`plugin/`、`config/`、`lang/` 并覆盖（保留 `.env`、`config.local.json`、`storage/`）。注意不要覆盖掉 `plugin/*/config/installed.json`（已安装标记属于运行状态，应保留），也不要删 `storage/install.lock`。
3. 启动守护进程；若新版本包含数据库迁移，按需执行 `./madong migrate --force`。插件升级在后台「插件管理」中执行升级流程，或在发布新插件后按管理端提示操作。
4. 验证：`curl http://127.0.0.1:8500/up`、访问 `/admin`、抽查业务与插件。回滚时恢复旧二进制/前端与对应数据库备份。

> 新增或修改插件 Go 代码必须重新运行 `bash scripts/build-binary.sh` 重新生成 `bootstrap/plugin_imports.go` 并烘焙 `public/admin`，仅替换插件目录不会让新 Go 代码生效。

### 常见备份对象

- MySQL 数据库 `madong_go`
- `/opt/madong/backend/.env`（含 `APP_KEY`、`JWT_SECRET`、`AI_SECRET_KEY`、数据库/Redis 连接）
- `/opt/madong/backend/storage/app/public/`（本地上传文件）
- `/opt/madong/backend/storage/plugin/`（插件运行时备份/回收站）
- 若使用 Redis 且缓存/队列中有重要数据，按需备份；默认 `CACHE_STORE=database`、`QUEUE_CONNECTION=database` 时缓存与队列在 MySQL 中。

## 八、方式 B：1Panel Docker Compose 编排部署（可选）

项目根目录已提供 `docker-compose.yml`、`.dockerignore`、`backend/Dockerfile`（MySQL 8.0 + 应用）。镜像构建阶段会自动执行 `pnpm install` + `build-binary.sh`，无需提前本地构建。

### 1. 上传构建上下文

把**项目根目录**完整上传到服务器（例如 `/opt/madong`），至少包含：

```text
/opt/madong/
├── docker-compose.yml
├── .dockerignore
├── backend/
└── template/{admin,web,ai-client}
```

构建需要约 **8 GB 可用内存**（`template/admin` 构建设置 `NODE_OPTIONS=--max-old-space-size=8192`），以及访问 npm/Go 模块源与 Docker Hub 的网络能力。

### 2. 准备生产环境变量文件

在 `/opt/madong/.env`（与 `docker-compose.yml` 同目录，compose 会自动读取）写入，覆盖默认开发密钥：

```dotenv
APP_URL=https://admin.example.com
APP_PORT=8500
APP_KEY=base64:请用 openssl rand -base64 32 生成
JWT_SECRET=请用 openssl rand -hex 32 生成
MYSQL_DATABASE=madong_go
MYSQL_USER=madong
MYSQL_PASSWORD=请填写强密码
MYSQL_ROOT_PASSWORD=请填写强密码
LOG_LEVEL=info
```

> compose 默认把 `8500:8500` 映射到所有网卡；生产建议在 `docker-compose.yml` 中把应用的 `ports` 改为 `"127.0.0.1:${APP_PORT:-8500}:8500"`，由 OpenResty 从本机回环访问，不向公网暴露 8500 端口。
>
> 构建前请确认 `backend/plugin/*/config/installed.json` 未被带入镜像（本项目 `.dockerignore` 未忽略该文件），否则插件会被视为已安装而跳过建表。若存在请先删除本地开发机文件再构建，或在镜像运行后手动清理后重装。

### 3. 用 1Panel 创建编排

1. 进入 **容器 → 编排 → 创建编排**。
2. 名称：`madong`。
3. 选择「路径选择」，指向 `/opt/madong/docker-compose.yml`（确保 `.env` 与该文件同目录）。
4. 保存并启动构建；在编排详情或容器日志查看 `mysql` 与 `madong` 状态，等待健康检查通过（`/up`）。
5. 访问 `https://admin.example.com/install`（或临时 `http://服务器IP:8500/install`）完成安装向导。向导中数据库主机必须填 `mysql`（compose 服务名），数据库名/用户/密码必须与 `.env` 中的 `MYSQL_*` 一致。

> 容器内环境变量（compose `environment`）优先级高于向导写入的 `.env`；向导写出的 `.env` 位于容器可写层，重建容器会丢失，长期配置请以 compose `.env` 为准。

### 4. 反代与插件

- 反向代理同样使用 OpenResty 指向 `http://127.0.0.1:8500`（compose 已发布宿主机 8500 端口），SSE 关闭缓冲、超时配置同第四节。
- 容器内已烘焙 `ai`/`demo` 插件并携带 `plugin/` 源码，进入容器执行安装（容器内二进制名为 `madong`，compose 服务名也为 `madong`）：

```bash
docker compose exec -T madong madong madong-plugin:list
docker compose exec -T madong madong madong-plugin:install ai --source local
docker compose exec -T madong madong madong-plugin:install demo --source local
docker compose exec -T madong madong madong-plugin:list
```

- 安装后重启容器：`docker compose restart madong`。
- 常用命令：

```bash
docker compose ps
docker compose logs -f madong
docker compose exec -T madong madong cache:clear
docker compose exec -T madong madong schedule:list
docker compose down          # 停止但保留数据卷
```

- 持久化：`mysql_data`（MySQL 数据）、`madong_storage`（`/opt/madong/backend/storage`，含上传文件、安装锁、插件运行时）；`template/*` 绑定挂载宿主机目录。

## 九、故障排查速查

| 现象 | 排查与处理 |
| --- | --- |
| 访问域名 502 | 进程未启动或端口不对；`curl http://127.0.0.1:8500/up` 先本机验证。OpenResty 默认 host 网络填 `127.0.0.1:8500`；非 host 网络时不能填 127.0.0.1，也不能在 host 模式下填容器名 |
| 安装进度 / 插件日志卡住不动 | 反代未关闭 SSE 缓冲；按第四节在站点配置加 `proxy_buffering off; proxy_cache off; gzip off;` 与长超时，并确认 `location ^~ /` 规则实际使用 |
| 启动后访问无响应 / 日志监听 8000 | 新版二进制默认即监听 `127.0.0.1:8500`；如仍为 8000，确认已换用新二进制且未显式设置 `--port 8000` / `SERVER_PORT=8000`，并同步 `APP_URL` |
| 渲染页面 404、JS 加载成 HTML | 缺少 `public/admin/` 或未烘焙插件页面；重新执行 `build-binary.sh` 并整包上传 `public/` |
| 提示「系统已安装，请勿重复安装」 | 删除了运行目录中残留的 `storage/install.lock`（先备份数据库），或设置 `APP_ALLOW_INSTALL=true` |
| 插件列表已安装但后台无菜单 / 缺表 | 误带了开发机 `plugin/*/config/installed.json`；删除标记后重新 `madong-plugin:install <key>`；确认 `plugin/<key>/resource/` 完整上传 |
| 安装向导环境检测失败 | 确认 `.env`、`storage/`、`storage/plugin/`、`storage/app/public/` 存在且运行用户可读写；root 运行即可满足 |
| 数据库连接失败 | `.env` 的 `DB_*` 与 `DATABASE_URL` 保持一致；确认 MySQL 端口从应用所在环境可达（宿主机 `127.0.0.1:3306`，compose 内为 `mysql:3306`） |
| AI 插件无法对话 / 队列不动 / WebSocket 报错 / 页面弹出 `NOAUTH Authentication required.` | Redis 配置缺少密码：`.env` 中 `REDIS_URL` 必须带上密码 `redis://:密码@host:port`（框架 redis 驱动只读 `REDIS_URL`，不看 `REDIS_PASSWORD`），同时保持 `REDIS_PASSWORD` 一致；安装向导现在会自动写入带密码的 URL。若已安装系统，手工改 `.env` 的 `REDIS_URL` 后重启容器；确认反代已支持 WebSocket；`AI_SECRET_KEY` 已写入 `.env` 并重启生效 |
| 上传文件重启丢失 | `storage/app/public/` 未持久化或被覆盖；方式 A 需保留该目录，方式 B 需保留 `madong_storage` 卷或改用对象存储 |
| 定时任务不执行 | 仅支持 6 段（秒在前）规则；`serve` 进程已内置调度，无需额外 `schedule:run`；`WithoutOverlapping` 需 `CACHE_STORE=database` 或 `redis`，不能用 `memory` |
| 日志里出现各种 panic / 路径错乱 | 确认 Supervisor 运行目录是应用根且其中没有 `go.mod`；`APP_URL` 与域名/协议一致 |

## 相关阅读

- [10.1 部署总览](index.md)
- [10.2 后端部署与二进制构建](backend.md)
- [10.3 前端静态资源](frontend.md)
- [10.4 Nginx 配置](nginx.md)
- [10.5 进程守护与定时任务](supervisor.md)
- [10.6 Docker 部署说明](docker.md)
- [11.3 部署问题](../faq/deploy.md)
