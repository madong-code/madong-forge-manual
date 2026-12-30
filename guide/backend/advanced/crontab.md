# 5.3 定时任务

定时任务以 `sys_crontab` 表为配置源，由进程内秒级调度器 `backend/apps/admin/services/ops/scheduler.go` 的 `StartCrontabScheduler` 每秒扫描并执行到期任务；执行时通过 `ExecuteTarget` 白名单调用进程内处理函数，结果写入 `sys_crontab_log`。新增、修改、暂停或删除任务后无需重启服务。

## 进程内秒级调度

`backend/bootstrap/http.go` 的 `Serve` 在 HTTP 服务启动后拉起调度器：

```go
go svcops.StartCrontabScheduler(app.Context(ctx))
```

调度器每 1 秒读取一次 `sys_crontab` 中 `enabled = 1` 的行，用 `MatchesSixFieldCron(rule, now)` 判断当前秒是否命中 6 段 cron（秒在前，与 PHP workerman/crontab 一致），并按 `fired["<id>:<rule>"]` 去重避免同一秒重复触发；`pruneFiredKeys` 每 10 分钟清理过期键。命中的任务在 goroutine 中执行：

- `first_started == 0`：按 PHP 首次启动行为只将 `first_started` 置 1 并更新 `updated_at`，本轮不执行 target；
- `first_started == 1`：调用 `CrontabExecute(ctx, id)`，递增 `running_times`、更新 `last_running_time`、执行白名单 target 并写入 `sys_crontab_log`；
- 非 6 段表达式直接跳过，不降级为 5 段；`singleton = 1` 的任务由 `CrontabExecute` 防止并发重入。

> 提示：不再依赖操作系统 crontab 每分钟调用 `schedule:run` 驱动任务；`backend/apps/commands/schedule.go` 的 `Schedule` 仍保留作为框架调度入口（将 6 段丢弃秒字段转为 5 段），但秒级精度与动态 reload 由 `StartCrontabScheduler` 提供。

## 6 段 cron 与周期文案

| 字段 | 说明 |
| --- | --- |
| `rule` | 6 段 cron 表达式（秒 分 时 日 月 周），由 `backend/apps/admin/services/ops/crontab.go` 的 `generateRule` 按 `task_cycle` 与 `cycle_rule` 生成 |
| `singleton` | 为 `1` 时防止上轮未结束前重入 |
| `enabled` | `1` 才由调度器执行 |
| `first_started` | 首次命中只标记已启动，之后才真正执行 target |
| `target` | 白名单进程内目标，例如 `verify`、`cache:clear`、`madong-plugin:list` |

`generateRule` 支持 `task_cycle` 1~8（每天、每小时、每周、每月、每年、N 小时、N 分钟、N 秒），例如 30 秒周期生成 `*/30 * * * * *`；N 秒要求 `second` 是 60 的因数，各周期字段做范围检查（minute 59、hour 23、day 31、week 6、month 12、second 59）。

列表展示字段由 `backend/apps/admin/services/ops/rows.go` 按 PHP `getDateText` / 周期文案口径填充：`FormatDateText` 将 `last_running_time` 格式化为「刚刚 / N秒前 / N分钟前 / N小时前 / 昨天 HH:MM / 前天 HH:MM / MM月DD日 HH:MM / MM月DD日 / YYYY年MM月DD日」，未执行时为 `--`；`DescribeRule` 输出「30秒」「每小时第N分」「每天H点M分」等可读 `rule_name`，避免把原始 Unix 秒或 cron 表达式直接展示给前端。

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

调度触发执行 `runScheduledCrontab(ctx, id)` 与手动执行共用 `CrontabExecute`，写入 `sys_crontab_log`：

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

## 相关章节

- [5.2 命令行](command.md)：`ExecuteTarget` 与白名单 target 来源。
- [5.9 性能与运维监控](performance.md)：网关限流/限访 enforcement 与 ops 端点。
- [4.12 日志](../basic/log.md)：`sys_crontab_log` 与 ops 查询端点。
