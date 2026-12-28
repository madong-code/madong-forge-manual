# 2.1 快速开始

本节给出在已具备 MySQL 与本机 Go 工具链的环境中构建、启动并验证 `backend` 的最短路径，同时列出日常使用的框架命令与默认管理员账号。

## 前置条件

| 项目 | 要求 |
| --- | --- |
| Go 工具链 | `go 1.27`，本机路径 `D:\Work\go\.tools\go\bin` |
| MySQL | `.env` 中 `DATABASE_URL=mysql://root:root@127.0.0.1:3306/madong_go` 可达 |
| Redis | 可选；`CACHE_STORE=database`、`QUEUE_CONNECTION=database`，Redis 仅用于缓存/队列/JWT 前缀等扩展场景 |
| 工作目录 | `D:\Work\go\backend`（`.env` 位于进程工作目录，安装锁写入 `storage/install.lock`） |

> 提示：如果系统 PATH 中没有 `go`，每次执行 Go 命令前先设置 `GOROOT` 与 `PATH`，详见 [1.2 技术栈](../intro/tech-stack.md)。

```bash
export GOROOT=/d/Work/go/.tools/go
export PATH=/d/Work/go/.tools/go/bin:$PATH
```

## 构建与启动

在 `backend/` 目录下执行：

```bash
go build ./...
go run . route:list
go run . serve --port 8500
```

`go run . serve --port 8500` 启动后监听 `8500` 端口（与 `backend/.env` 的 `APP_URL=http://127.0.0.1:8500` 及共用契约前端代理一致）：

> 注意：`go.laravel.com` 默认监听 `127.0.0.1:8000`，`APP_URL` 不会改变实际监听端口。也可在 `.env` 中增加 `SERVER_PORT=8500`（或 `SERVER_HOST=0.0.0.0`）后再执行 `go run . serve`。

| 地址 | 用途 |
| --- | --- |
| `http://127.0.0.1:8500/up` | 健康检查，由 `bootstrap.Options()` 的 `Health: "/up"` 配置 |
| `http://127.0.0.1:8500/` | 返回 `{"app":"madong-admin","mode":"api"}` |
| `http://127.0.0.1:8500/admin` | 管理端 SPA 静态入口（`backend/public/admin`） |
| `http://127.0.0.1:8500/install` | 安装向导 SPA 静态入口（`backend/public/install`） |
| `http://127.0.0.1:8500/adminapi/version` | 匿名版本接口，返回 `{"app":"madong-admin","version":"1.0.0"}` |

`go build ./...` 会编译主模块与 `./plugin`（`go.work` 包含 `.` 与 `./plugin`）；单独构建可执行文件可使用 `go build -o madong.exe .` 或 `bash scripts/build-binary.sh`。

## 常用命令

应用命令可直接用 `go run . <command>` 执行；若已安装 `laravel` CLI，也可用 `laravel <command>`（`backend/AGENTS.md` 与 `backend/README.md` 均记录此约定）。

```bash
go run . list                  # 查看全部可用命令
go run . route:list            # 查看全部已注册路由
go run . migrate               # 执行待迁移的基线迁移
go run . db:seed               # 按顺序执行 6 个种子
go run . migrate:status        # 查看迁移状态
go run . jwt:secret            # 生成或轮换 .env 中的 JWT_SECRET
go run . madong-plugin:list    # 查看本地插件包及安装状态
go run . schedule:list         # 查看调度任务
```

质量与开发命令：

```bash
go test ./...                          # 运行全部特性测试
go vet ./...                           # 静态检查
gofmt -w .                             # 格式化
bash scripts/check.sh                  # 完整门禁（含四层依赖边界检查）
bash scripts/dev.sh                    # 生成插件导入并启动 Air 热重载
```

> 提示：`bash scripts/dev.sh` 先调用 `bash scripts/gen_plugin_imports.sh` 自动发现插件 Go 包，再执行 `air -c .air.toml`；需要本机已安装 `air`（`go install github.com/air-verse/air@latest`）。

## 默认管理员账号

种子 `backend/database/seeders/admin.go` 的 `seedAdmin` 固定创建 `id=1` 的超级管理员；安装向导在 `installDatabase=false` 时也会以提交的管理员信息创建/更新 `id=1` 账号，默认回退值同样为 `admin` / `123456`：

| 字段 | 值 |
| --- | --- |
| `id` | `1` |
| `user_name` | `admin` |
| `password` | `123456`（bcrypt 哈希后存入 `sys_admin.password`） |
| `email` | `admin@example.com` |
| `real_name` / `nick_name` | `超级管理员` |
| `is_super` | `1`（超级管理员，跳过权限码校验） |
| `enabled` | `1` |

登录接口为 `POST /adminapi/auth/login`，认证请求在 `Authorization` 头携带 `Bearer <access_token>`；SSE 流使用 `?token=Bearer%20...`。

> 注意：生产环境或重新安装时请通过安装向导设置强密码，`ensureJWTSecret` 也会为空白/占位 `JWT_SECRET` 生成 64 位随机十六进制密钥。

## 下一步

| 文档 | 内容 |
| --- | --- |
| [1.3 整体架构](../intro/architecture.md) | 启动装配、四层边界、插件编译期注册 |
| [2.2 架构概览](./architecture.md) | 依赖方向与 `AGENTS.md` 规则 |
| [2.4 配置体系](./configuration.md) | 配置覆盖优先级与全部 `MADONG_*` 变量 |
| [3.1 安装总览](../install/index.md) | 完整安装步骤与向导接口 |
