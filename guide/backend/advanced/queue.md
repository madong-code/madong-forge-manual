# 5.8 队列与事件现状

本节如实说明队列、任务与事件相关能力的实现状态：配置与框架表已存在，应用级任务目前只有消息延迟推送一个 queued job，其余监听器与广播仍以 null/driver 占位，后台周期性执行继续依赖定时任务与命令中心。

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

框架提供的队列命令：`queue`、`queue:work`、`queue:failed`、`queue:flush`、`queue:forget`、`queue:pause`、`queue:continue`、`queue:restart`、`queue:clear`、`queue:retry`、`queue:retry-batch`、`queue:prune-batches`。

## 应用任务与监听器：现状

| 位置 | 现状 | 说明 |
| --- | --- | --- |
| `backend/apps/admin/jobs/jobs.go` | `var All = []any{communication.PushMessageJob{}}` | 消息延迟推送 job：`SendWithTemplate` 命中 `push_rule=1 && minute>0` 的模板时以 `queue.Delay(minute)` 入队，`Handle` 调 `MessagePusher.Send` 同步落库并推送；需要 `queue:work` 常驻消费，测试环境 `QUEUE_CONNECTION=sync` 下立即执行 |
| `backend/apps/admin/listeners/listeners.go` | `var All = []laravel.Listener{}` | 无事件监听器；事件消费**当前未实现/仅预留** |
| `backend/apps/admin/admin.go` | `app.Listeners(listeners.All...)`、`app.Jobs(jobs.All...)` | 注册入口已接通，监听器为空切片 |
| `backend/core/plugin/extensions.go` | `EventRegistration`、`RegisterEvents` | 编译期插件事件注册的扩展结构**当前未实现/仅预留**，当前没有运行时消费链路 |
| `backend/.env` | `BROADCAST_CONNECTION=log` | 框架广播仅日志驱动；消息实时推送不依赖框架广播，而由 `communication.PushHub` 的进程内 WebSocket（`/app/{app_key}`）承担（见 [5.7 站内消息](message.md)） |

> 注意：`jobs.All` 仅含 `PushMessageJob`，除消息延迟推送外的异步任务仍需新增 job 并自行保证有 worker 消费；`QUEUE_CONNECTION=database` 意味着入队的延迟推送需运行 `queue:work` 才会执行。

## 实际后台执行路径

当前周期性后台行为主要由 **crontab + 命令中心** 承担，消息延迟推送额外依赖队列 worker：

```text
系统 crontab (* * * * * schedule:run)
  -> backend/apps/commands/schedule.go 加载 sys_crontab (enabled=1)
  -> StartCrontabScheduler MatchesSixFieldCron 每秒匹配 + singleton 防重入
  -> commands.ExecuteTarget(ctx, target) 白名单进程内 handler
  -> 写 sys_crontab_log (return_code, running_time, stdout/stderr)
```

- 白名单 target 由 `backend/apps/commands/registry/registry.go` 维护，不接受 shell 字符串。
- 系统运维侧的导出文件自毁使用 `backend/apps/admin/handlers/files/files.go` 中的 `time.AfterFunc(300*time.Second, ...)` 定时器。
- 消息延迟推送：`queue:work` 消费 `jobs` 表中的 `PushMessageJob`；普通消息（即时）在请求内同步落库 `sys_message` 并经内置 WebSocket 推送（见 [5.7 站内消息](message.md)）。

## 相关章节

- [5.2 命令行](command.md)：命令中心与 `ExecuteTarget` 白名单。
- [5.3 定时任务](crontab.md)：当前实际生效的后台执行机制。
- [5.7 站内消息](message.md)：模板解析、邮件/短信发送、消息推送与内置 WebSocket。
