# 3.1 安装总览

本节给出 `backend` 从获取源码到完成安装向导的完整步骤清单与前置条件；各步骤的详细说明见本节后续文章。

## 前置条件清单

| 序号 | 条件 | 验证方式 |
| --- | --- | --- |
| 1 | 工作区包含 `backend/`、`template/admin/`、`template/web/`，且 `backend/go.work` 与 `backend/plugin/go.mod` 齐全 | 见 [3.2 源码获取与下载](./source.md) |
| 2 | Go `1.27` 工具链；本机路径 `D:\Work\go\.tools\go\bin` | `go version`，见 [3.3 环境要求](./environment.md) |
| 3 | MySQL 服务可连接，账号具备创建数据库与建表权限 | `DATABASE_URL` 指向的实例可用 |
| 4 | Redis 可选（默认 `CACHE_STORE=database`、`QUEUE_CONNECTION=database`） | 安装探测失败不会阻断安装 |
| 5 | `backend/` 目录可读写：`.env`、`storage/`、`storage/plugin/`、`storage/app/public/`、`public/install/` | `GET /adminapi/install/environment` 检查目录权限 |
| 6 | 如需构建前端资源：Node 与 pnpm（用于 `template/admin`）；如需热重载：`air` | `pnpm --dir ../template/admin build`、`air -c .air.toml` |

## 安装步骤清单

| 步骤 | 操作 | 对应文档 |
| --- | --- | --- |
| 1 | 确认工作区目录结构与 `go.work` / `go.mod` 模块关系 | [3.2 源码获取与下载](./source.md) |
| 2 | 安装 Go 1.27、MySQL、可选 Redis、Node/pnpm、可选 Air | [3.3 环境要求](./environment.md) |
| 3 | 配置 `backend/.env`（`DATABASE_URL`、`APP_URL`、`JWT_*`、`CACHE_STORE` 等），执行 `go build ./...` 与 `go run . serve --port 8500` | [3.4 后端安装](./backend.md) |
| 4 | 浏览器访问 `http://127.0.0.1:8500/install`，按向导完成协议、环境检测、模式选择、数据库配置与安装 | [3.5 安装向导](./wizard.md) |
| 5 | 验证 `/adminapi/install/check`、`/up`、`/admin`，使用管理员账号登录 | [2.1 快速开始](../getting-started/index.md) |

## 两种初始化方式

| 方式 | 场景 | 结果 |
| --- | --- | --- |
| 安装向导（推荐） | 访问 `/install`，通过 `/adminapi/install` SSE 流执行 | 建库、8 个基线迁移、除 `admin` 外的 6 个种子中的 5 个、创建 `id=1` 管理员、更新 `.env`、写 `install.lock` |
| 手工初始化 | 已有 `.env` 且手动执行 `go run . migrate` 与 `go run . db:seed` | 执行全部 8 个迁移与全部 6 个种子，含默认 `admin`/`123456` 超管；不会自动写 `install.lock` |

> 提示：`install.lock` 最后写入，且 `Run()` 在发出任何进度事件前会先检查安装状态（锁文件或 `APP_INSTALLED=true`）；已安装系统再次请求安装流会返回 `runtime_error`「系统已安装，请勿重复安装」。需要重新安装时须先确认并移除 `backend/storage/install.lock`（旧版可能在 `backend/install.lock`），或显式设置 `APP_ALLOW_INSTALL=true`。

## 安装后的关键检查点

```bash
curl http://127.0.0.1:8500/up
curl http://127.0.0.1:8500/adminapi/install/check
curl http://127.0.0.1:8500/adminapi/version
go run . route:list
```

- `/up` 返回健康状态，说明 `laravel.Run(bootstrap.Options())` 已正常启动。
- `/adminapi/install/check` 在锁文件存在时返回 `code:-1`、`msg:"系统已安装"`、`data.installed=true` 与 `install_time`。
- `backend/storage/install.lock` 内容为 `YYYY-MM-DD HH:MM:SS` 格式的安装时间；兼容旧版根目录 `backend/install.lock`，`APP_INSTALLED=true` 声明的已安装状态不返回 `install_time`。
- 默认超管为 `admin` / `123456`（`id=1`、`is_super=1`）。

配置与数据库细节见 [2.4 配置体系](../getting-started/configuration.md) 与 [2.5 数据库操作](../getting-started/database.md)。
