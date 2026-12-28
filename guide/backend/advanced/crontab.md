# 5.3 定时任务

定时任务以 `sys_crontab` 表为配置源，由 `backend/apps/commands/schedule.go` 的 `Schedule` 注册到框架调度器，执行时通过 `ExecuteTarget` 白名单调用进程内处理函数，结果写入 `sys_crontab_log`；系统 crontab 每分钟调用 `schedule:run` 触发调度。

## 调度注册与 6 段 cron 转换

`backend/apps/admin/admin.go` 通过 `app.Schedule(commands.Schedule)` 挂载；`Schedule(ctx, s *schedule.Schedule)` 读取 `sys_crontab` 中 `enabled = 1` 的行：

```go
// backend/apps/commands/schedule.go
func fiveFieldCron(rule string) string {
	fields := strings.Fields(strings.TrimSpace(rule))
	if len(fields) == 6 {
		fields = fields[1:]
	}
	if len(fields) != 5 {
		return ""
	}
	return strings.Join(fields, " ")
}
```

6 段（秒在前）cron 规则由 `fiveFieldCron` 转为 5 段：如 `0 */5 * * * *` 丢弃秒字段得到 `*/5 * * * *`，`go.laravel.com/schedule` 接受 5 段表达式。非 5/6 段的规则被跳过；任务名取 `crontab:<title>`（title 为空时用任务 ID）。

| 字段 | 说明 |
| --- | --- |
| `rule` | 6 段 cron 表达式，由 `backend/apps/admin/services/ops/crontab.go` 的 `generateRule` 按 `task_cycle` 与周期字段生成 |
| `singleton` | 为 `1` 时对调度作业调用 `job.WithoutOverlapping()`，防止上轮未结束前重入 |
| `enabled` | `1` 才注册调度 |
| `target` | 白名单进程内目标，例如 `verify`、`cache:clear`、`madong-plugin:list` |

`generateRule` 支持 `task_cycle` 1~8（每天、每小时、每周、每月、每年、N 小时、N 分钟、N 秒），其中 N 秒要求 `second` 是 60 的因数；各周期字段做范围检查（minute 59、hour 23、day 31、week 6、month 12、second 59）。

## ExecuteTarget 白名单：不启 shell

`backend/apps/commands/registry/registry.go` 的 `ExecuteTarget` 只做 `strings.Fields` 分词并去掉 `command:` 前缀，再从 `targets` 映射查找 `CommandHandler`；既不接受分号、管道或 `$()`，也不调用 `exec.Command`。例如 `verify; echo pwned` 会被判为「未注册的命令」并记录失败日志（见 `backend/tests/feature/command_test.go` 的 `TestCrontabExecuteWhitelistedTarget`）。

```go
// backend/apps/commands/registry/registry.go
func ExecuteTarget(ctx context.Context, target string) (CommandResult, error) {
	fields := strings.Fields(strings.TrimSpace(target))
	if len(fields) == 0 {
		return CommandResult{ReturnCode: 1}, errors.New("crontab target 不能为空")
	}
	name := strings.TrimPrefix(fields[0], "command:")
	// 查 targets[name]，未命中则返回「未注册的命令: ...（允许: ...）」
}
```

`CommandResult` 包含 `Stdout`、`Stderr`、`ReturnCode` 与 `Running`（秒，两位小数）；`backend/apps/admin/services/ops/executor.go` 仅作为别名层转发到 `commands.ExecuteTarget` / `RegisteredTargets`。

> 注意：新增定时任务目标必须通过 `commands.RegisterCommand` / `commands.Register` 或插件 `RegisterPlugin` 注册到命令中心；任何 shell 字符串都不会被执行。

## 执行与 sys_crontab_log

调度触发执行 `runScheduledCrontab(ctx, id)`：读取任务行、更新 `last_running_time` 与 `updated_at`、调用 `ExecuteTarget(ctx, stringValue(task.Target))`、计算 `running_time`（`%.2f` 秒），写入 `sys_crontab_log`：

| 字段 | 内容 |
| --- | --- |
| `id` | `snowflake.Next()` |
| `crontab_id` / `target` | 任务 ID 与目标字符串 |
| `log` | `任务 <title> 执行完成 (return_code=<n>, running_time=<x.xx>)`，追加 stdout/stderr，超 3000 字符截断并加 `...` |
| `return_code` | `0` 成功，`1` 失败 |
| `running_time` | 两位小数的秒数字符串 |
| `created_at` / `updated_at` | `time.Now().Unix()` |

管理后台手动执行走 `backend/apps/admin/services/ops/crontab.go` 的 `CrontabExecute`（`PUT /adminapi/ops/crontab/{id}/execute`，权限 `crontab:task:execute`）：递增 `running_times`、更新 `last_running_time`，当 `singleton == 0` 时执行后置 `enabled = 0`，再写入带 `source` 字段的 `sys_crontab_log` 并返回 `{"code","log","crontab_id"}`。

其他任务管理端点：`GET/POST/DELETE /ops/crontab`、`GET/PUT/DELETE /ops/crontab/{id}`、`PUT /ops/crontab/{id}/pause`、`PUT /ops/crontab/{id}/resume`、`GET/DELETE /ops/crontab-log...`。

## 系统 crontab 接入

在操作系统 crontab 中每分钟运行一次框架调度入口（Go 进程内注册了 `sys_crontab` 的任务列表）：

```cron
* * * * * cd /path/to/backend && go run . schedule:run >> /dev/null 2>&1
```

> 提示：进程内的 `Schedule` 只在启动时读取一次 `sys_crontab`；修改任务规则或启用状态后需重启 `schedule:run` 对应的常驻/周期进程才能让调度器重新加载，而手动执行端点会即时读取数据库。

## 相关章节

- [5.2 命令行](command.md)：`ExecuteTarget` 与白名单 target 来源。
- [4.12 日志](../basic/log.md)：`sys_crontab_log` 与 ops 查询端点。
