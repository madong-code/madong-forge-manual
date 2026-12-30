# 10.5 进程守护与定时任务

本节给出用 systemd 或 Supervisor 守护 `madong.exe serve` 的示例，以及通过系统 crontab 每分钟调用 `schedule:run` 驱动 `sys_crontab` 任务的配置与 `WithoutOverlapping` 缓存锁说明。

## 进程守护：systemd 示例

以下为**参考示例**，假设应用根目录为 `/opt/madong`，二进制位于该目录（不在 Go module 树内）：

```ini
[Unit]
Description=madong-admin-go Backend
After=network-online.target mysql.service
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/opt/madong
Environment=APP_ENV=production
Environment=MADONG_PLUGIN_MODE=binary
ExecStart=/opt/madong/madong.exe serve --host 0.0.0.0 --port 8500
Restart=always
RestartSec=3
KillSignal=SIGTERM
TimeoutStopSec=30
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now madong
sudo systemctl status madong
```

> 提示：`TimeoutStopSec` 应略大于 `.env` 中的 `SERVER_SHUTDOWN_TIMEOUT`（默认 20 秒），让框架有机会先完成进行中的请求与优雅关闭 SSE 连接，再被强制终止。

## 进程守护：Supervisor 示例

```ini
[program:madong]
command=/opt/madong/madong.exe serve --host 0.0.0.0 --port 8500
directory=/opt/madong
environment=APP_ENV="production",MADONG_PLUGIN_MODE="binary"
autostart=true
autorestart=true
startsecs=3
stopwaitsecs=30
stopsignal=TERM
stdout_logfile=/var/log/supervisor/madong.log
stderr_logfile=/var/log/supervisor/madong.err.log
```

```bash
supervisorctl reread
supervisorctl update
supervisorctl status madong
```

## 定时任务：schedule:run

`backend/apps/commands/schedule.go` 中的 `Schedule` 从 `sys_crontab` 读取 `enabled = 1` 的任务，按 `rule` 字段注册到框架调度器：

- 6 段（秒在前）cron 规则由进程内 `StartCrontabScheduler` 每秒匹配 `MatchesSixFieldCron` 执行，新增/修改/暂停任务无需重启；非 6 段规则被跳过。
- 每条任务通过 `s.Call("crontab:"+title, ...).Cron(expression)` 注册，执行时调用 `runScheduledCrontab`：更新 `last_running_time`、通过 `ExecuteTarget(ctx, task.Target)` 执行目标、把结果与耗时写入 `sys_crontab_log`（日志文本截断到 3000 字符）。
- `singleton = 1` 的任务额外调用 `job.WithoutOverlapping()`，避免上一轮未结束就被下一轮重入。

系统 crontab 每分钟调用一次（示例）：

```cron
* * * * * cd /opt/madong && ./madong.exe schedule:run >> /var/log/madong-schedule.log 2>&1
```

> 注意：`WithoutOverlapping` 依赖共享缓存锁。框架文档 `go.laravel.com/docs/scheduling.md` 指出，`memory` 驱动的锁只存活于单个进程内，下一个 `schedule:run` 进程看不到它；必须使用所有进程共享的 `CACHE_STORE=database`（对应 `cache_locks` 表）或 `redis`。本仓库 `backend/.env` 默认 `CACHE_STORE=database`，`backend/database/migrations/0000_01_01_000001_create_cache_table.go` 已通过 `cache.CreateTables(ctx)` 创建缓存与锁表。

部署新二进制后，若存在秒级任务，可执行 `./madong.exe schedule:interrupt` 让正在运行的旧版 `schedule:run` 尽快退出；否则旧进程可能继续按旧代码重复任务直到当前分钟结束（来自 `go.laravel.com/docs/deployment.md`）。

## 队列 Worker 说明

框架支持 `queue:work` / `queue:restart`，`backend/.env` 也包含 `QUEUE_CONNECTION=database` 与 `DB_QUEUE_TABLE=jobs`（由 `backend/database/migrations/0000_01_01_000002_create_jobs_table.go` 的 `queue.CreateTables` 建表）。

但当前 `backend/apps/admin/jobs/jobs.go` 中 `var All = []any{}`、`backend/apps/admin/listeners/listeners.go` 中 `var All = []laravel.Listener{}`，队列任务与事件监听器均为空——仅预留结构，尚未注册任何后台 job。因此现阶段部署无需强制运行 `queue:work`；若后续新增 job 并登记到 `jobs.All`，再按框架部署指南加护进程并随每次发布重启 worker。

## 运维命令速查

| 命令 | 用途 |
| --- | --- |
| `./madong.exe serve --host 0.0.0.0 --port 8500` | 启动 HTTP 服务 |
| `./madong.exe schedule:run` | 运行当前分钟到期的 `sys_crontab` 任务 |
| `./madong.exe schedule:list` | 查看已注册调度任务 |
| `./madong.exe schedule:clear-cache` | 清理调度重叠锁 |
| `./madong.exe schedule:interrupt` | 中断正在运行的旧版调度进程 |
| `./madong.exe cache:clear` | 清理菜单、权限、规则与字典缓存（`backend/apps/commands/maintenance/maintenance.go`） |
| `./madong.exe jwt:secret --rotate` | 轮换 `.env` 中的 `JWT_SECRET` |

## 相关阅读

- [10.2 后端部署与二进制构建](backend.md)
- [10.4 Nginx 配置](nginx.md)
- [10.6 Docker 部署说明](docker.md)
- [11.3 部署问题](../faq/deploy.md)
