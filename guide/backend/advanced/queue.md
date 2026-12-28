# 5.8 队列与事件现状

本节如实说明队列、任务与事件相关能力的实现状态：配置与框架表已存在，但应用级任务、监听器与广播消费者均为空，当前后台执行完全依赖定时任务与命令中心。

## 配置与表结构：已存在

`backend/.env` 保留队列与广播配置：

```dotenv
QUEUE_CONNECTION=database
DB_QUEUE_TABLE=jobs
DB_QUEUE=default
DB_QUEUE_FAILED_TABLE=failed_jobs
BROADCAST_CONNECTION=log
```

`backend/database/migrations/0000_01_01_000002_create_jobs_table.go` 调用 `queue.CreateTables(ctx)` 创建 `jobs` 等框架队列表；`backend/apps/install/services/install/env.go` 在安装配置中同样写入 `QUEUE_CONNECTION=database`。单元测试在 `backend/tests/tests.go` 中覆盖为 `QUEUE_CONNECTION=sync`、`BROADCAST_CONNECTION=discard`。

## 应用任务与监听器：当前未实现/仅预留

| 位置 | 现状 | 说明 |
| --- | --- | --- |
| `backend/apps/admin/jobs/jobs.go` | `var All = []any{}` | 无应用级 queued job；后台任务**当前未实现/仅预留** |
| `backend/apps/admin/listeners/listeners.go` | `var All = []laravel.Listener{}` | 无事件监听器；事件消费**当前未实现/仅预留** |
| `backend/apps/admin/admin.go` | `app.Listeners(listeners.All...)`、`app.Jobs(jobs.All...)` | 注册入口已接通，但注入为空切片 |
| `backend/core/plugin/extensions.go` | `EventRegistration`、`RegisterEvents` | 编译期插件事件注册的扩展结构**当前未实现/仅预留**，当前没有运行时消费链路 |
| `backend/.env` | `BROADCAST_CONNECTION=log` | 仅日志驱动，无 WebSocket/Reverb 消费端；实时推送**当前未实现/仅预留** |

> 注意：由于 `jobs.All` 为空，即使把消息、导出或通知流程改写成入队调用，也不会有 worker 消费；请勿假设 `QUEUE_CONNECTION=database` 意味着业务异步任务已可用。

## 实际后台执行路径

当前所有周期性或异步后台行为由 **crontab + 命令中心** 承担：

```text
系统 crontab (* * * * * schedule:run)
  -> backend/apps/commands/schedule.go 加载 sys_crontab (enabled=1)
  -> fiveFieldCron 6 段转 5 段 + WithoutOverlapping (singleton=1)
  -> commands.ExecuteTarget(ctx, target) 白名单进程内 handler
  -> 写 sys_crontab_log (return_code, running_time, stdout/stderr)
```

- 白名单 target 由 `backend/apps/commands/registry/registry.go` 维护，不接受 shell 字符串。
- 系统运维侧的导出文件自毁使用 `backend/apps/admin/handlers/files/files.go` 中的 `time.AfterFunc(300*time.Second, ...)` 定时器，而非 PHP 版延迟队列任务。
- 站内消息未读数由前端 REST 轮询（见 [5.7 站内消息](message.md)）。

## 相关章节

- [5.2 命令行](command.md)：命令中心与 `ExecuteTarget` 白名单。
- [5.3 定时任务](crontab.md)：当前实际生效的后台执行机制。
- [5.7 站内消息](message.md)：无 WebSocket 实时推送的现状说明。
