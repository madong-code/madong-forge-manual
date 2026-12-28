# 5.1 高级功能总览

本节覆盖 Madong Admin Go 移植版中面向运维、开发工具和消息通知的高级能力，明确区分「已实现」与「当前未实现/仅预留」的边界，避免在二次开发时误判可用接口。

## 已实现能力清单

| 章节 | 能力 | 核心源码 | 关键约束 |
| --- | --- | --- | --- |
| [5.2 命令行](command.md) | 命令中心 registry、分组框架命令、进程内白名单 target | `backend/apps/commands/`、`backend/apps/commands/registry/registry.go` | 首次注册优先；`ExecuteTarget` 不启 shell |
| [5.3 定时任务](crontab.md) | `sys_crontab` 调度、6 段 PHP cron 转 5 段、singleton、执行日志 | `backend/apps/commands/schedule.go`、`backend/apps/admin/services/ops/crontab.go` | 系统 crontab 调用 `schedule:run`；target 白名单 |
| [5.4 Web 终端](terminal.md) | 固定 argv 白名单、SSE 流式输出、配置持久化 | `backend/apps/admin/handlers/devtools/terminal/`、`backend/apps/admin/services/devtools/terminal/` | `sys_config` 白名单，5 分钟超时，无 shell 插值 |
| [5.5 SSE 流式响应](sse.md) | `id/event/data` 帧、7 类事件、`Writer`、长连接路由 | `backend/core/foundation/sse/sse.go` | 路由 `.Timeout(0)`，`?token=` 传令牌 |
| [5.6 文件上传](upload.md) | 本地驱动上传、去重、base64、远程抓图、下载与导出 | `backend/apps/admin/handlers/files/files.go`、`backend/apps/admin/services/files/` | 仅 `local` 驱动；可执行扩展名过滤 |
| [5.7 站内消息](message.md) | 通知、分类、模板、订阅、未读数 REST 轮询 | `backend/apps/admin/handlers/content/message/`、`backend/apps/admin/services/content/message/` | 无 WebSocket 实时推送 |
| [5.9 性能与运维监控](performance.md) | Redis/服务器监控、操作/登录/定时任务日志、限流规则 | `backend/apps/admin/handlers/ops/`、`backend/apps/admin/services/ops/` | 列表默认 `limit=10`，Redis 不可用降级为零值 |

## 当前未实现 / 仅预留能力

| 能力 | 现状 | 证据 |
| --- | --- | --- |
| 队列任务与监听器 | `jobs` 表与 `QUEUE_CONNECTION=database` 配置存在，但 `backend/apps/admin/jobs/jobs.go` 的 `All = []any{}`、`backend/apps/admin/listeners/listeners.go` 的 `All = []laravel.Listener{}` 均为空；实际后台任务由 crontab + 命令中心承担 | [5.8 队列与事件现状](queue.md) |
| 事件广播 / WebSocket | 无 WebSocket 实时推送实现；`.env` 中 `BROADCAST_CONNECTION=log`；站内消息采用 REST 轮询 | [5.7 站内消息](message.md) |
| `EventRegistration` 事件处理 | `backend/core/plugin/extensions.go` 定义了 `EventRegistration` 与 `RegisterEvents`，供编译期插件扩展结构声明，**当前未实现/仅预留**，未在运行时消费 | [5.8 队列与事件现状](queue.md) |
| 云存储驱动 | `upload` 仅实现 `local` 驱动；OSS/COS/七牛/S3 等仅存在于 `system.CloudStorage` 枚举，**当前未实现/仅预留** | [5.6 文件上传](upload.md) |
| 多租户与租户切换 | 单租户架构，无 `platform`/租户层；`/auth/tenant-mode` 固定返回 404 | [4.1 基础功能总览](../basic/index.md) |

> 提示：基础请求链路、认证权限、CRUD、缓存与日志见 [4.1 基础功能总览](../basic/index.md)。
