# 4.12 日志

日志体系包含两类自动写入的业务表（`sys_operate_log`、`sys_login_log`）、定时任务执行日志（`sys_crontab_log`）以及框架运行日志（`.env` 的 `LOG_CHANNEL` / `LOG_LEVEL`），由 `ops` 域提供查询与清理端点。

## 运行日志配置

`backend/.env` 中的框架日志配置：

```dotenv
LOG_CHANNEL=stderr
LOG_LEVEL=info
```

> 提示：默认输出到标准错误流，容器化部署时由运行时收集；`LOG_LEVEL` 控制记录级别，未配置时按框架默认值处理。

## OperateLog 中间件与 sys_operate_log

`backend/apps/shared/middleware/operatelog.go` 的 `OperateLog` 挂载在 `backend/apps/admin/routes.go` 的 JWT 分组中，记录 `POST`、`PUT`、`DELETE`、`PATCH` 请求到 `sys_operate_log`（表结构见 `backend/database/migrations/0000_01_01_000003_create_system_tables.go`）：

| 字段 | 内容 | 截断长度 |
| --- | --- | --- |
| `id` | `snowflake.Next()` | - |
| `name` / `app` | `r.URL.Path` / `"admin"` | 50 |
| `ip` / `browser` | `r.IP()` / `r.UserAgent()` | 255 |
| `url` / `class_name` / `action` | `RequestURI()` / `path` / `METHOD + " " + path` | 500 |
| `method` | `r.Method` | - |
| `param` / `result` | 请求体与响应体 JSON | 4000 |
| `user_name` | 由 `jwt.UserID` 关联 `sys_admin.user_name` | 50 |
| `created_at` / `updated_at` | `time.Now().Unix()` | - |

写入为 best-effort，任何数据库错误都被忽略，不影响接口响应。GET 请求与未通过 `JWTAuth` 的匿名请求不会写入该表。

## 登录日志 sys_login_log

`backend/apps/admin/services/admin/auth.go` 的 `writeLoginLog` 在 `svcadmin.Login` 的密码校验失败与成功两处调用，写入 `sys_login_log`：

| 字段 | 成功 | 失败 |
| --- | --- | --- |
| `status` | `0` | `-1` |
| `message` / `remark` | `"登录成功"` | `"登录失败"` |
| `key` | `md5(accessToken)` | `md5("")` |
| `user_id` / `ip` / `ip_location` / `os` / `browser` | 登录账号与 User-Agent 指纹（`Browser`、`OS`、`IPLocation`） | 同左 |

`models.LoginLog` 对应 `backend/apps/shared/models/sys_login_log.go`，`sys_login_log` 建了 `user_id` 索引。

## ops 日志查询端点

`backend/apps/admin/dispatch.go` 的 `domainTargets` 与 `backend/apps/admin/handlers/ops/` 暴露以下查询/删除端点，均使用 `crud.Index` / `crud.Show` 或 `opscommon.HardDestroy`：

| 路径 | 权限码 | 说明 |
| --- | --- | --- |
| `GET /ops/operate-log` | `logs:operate:list` | 操作日志分页，列白名单 `svcops.OperateLogOptions` |
| `GET /ops/operate-log/{id}` | `logs:operate:read` | 单条操作日志 |
| `DELETE /ops/operate-log`、`DELETE /logs/operate/{id}` | `logs:operate:delete` | 硬删除操作日志 |
| `GET /ops/login-log` | `logs:login:list` | 登录日志分页，`DecorateLoginLogs` 附加 `account` 关联 |
| `GET /ops/login-log/{id}` | `logs:login:read` | `LoginLogShow` 将 `account` 展平到顶层 |
| `DELETE /ops/login-log`、`DELETE /ops/login-log/{id}` | `logs:login:delete` | 硬删除登录日志 |
| `GET /ops/crontab-log` | `crontab:log:list` | 定时任务日志分页 |
| `GET /ops/crontab-log/{id}`、`DELETE /ops/crontab-log...` | `crontab:log:read` / `crontab:log:delete` | 单条查询与删除 |

`backend/apps/admin/services/ops/options.go` 中的 `OperateLogOptions`、`LoginLogOptions`、`CrontabLogOptions` 为这些端点提供 `crud.Options[T]` 与 `Decorate` 函数。

## sys_crontab_log

定时任务执行结果由两处写入 `sys_crontab_log`：

- `backend/apps/commands/schedule.go` 的 `runScheduledCrontab`：更新 `sys_crontab.last_running_time`，调用 `ExecuteTarget` 后写入 `id`、`crontab_id`、`target`、`log`、`return_code`、`running_time`、`created_at`、`updated_at`。
- `backend/apps/admin/services/ops/crontab.go` 的 `CrontabExecute`：手动执行时递增 `running_times`、更新 `last_running_time`（`singleton == 0` 时置 `enabled = 0`），执行白名单 target 并写入含 `source` 的日志行。

日志文本格式为 `任务 <title> 执行完成 (return_code=<n>, running_time=<x.xx>)`，后接 stdout/stderr，最长 3000 字符；未注册的 target（如 shell 字符串）会被拒绝并记录 `return_code=1` 与「未注册的命令」字样，详见 [5.3 定时任务](../advanced/crontab.md)。

> 注意：`sys_operate_log` 与 `sys_login_log` 是业务审计表，不是 Go 标准库 `log` 输出；运维排障需同时关注 `LOG_CHANNEL=stderr` 的进程日志与 `ops` 页面中的审计日志。

## 相关章节

- [4.8 中间件](middleware.md)：`OperateLog` 的挂载位置。
- [5.3 定时任务](../advanced/crontab.md)：`sys_crontab_log` 的产生链路。
- [5.9 性能与运维监控](../advanced/performance.md)：ops 监控端点总览。
