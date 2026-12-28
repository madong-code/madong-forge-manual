# 5.9 性能与运维监控

运维监控由 `backend/apps/admin/handlers/ops/*` 与 `backend/apps/admin/services/ops/*` 提供，覆盖 Redis 与服务器指标、操作日志、登录日志、定时任务日志及网关限流规则；列表分页默认 `limit=10`，缓存与 JWT 过期由 `.env` 与缓存键控制。

## ops 端点总览

`backend/apps/admin/dispatch.go` 的 `domainTargets` 与 `backend/apps/admin/routes.go` 暴露：

| 路径 | 权限码 | 数据来源 |
| --- | --- | --- |
| `GET /ops/redis` | `monitor:redis:read` | `svcops.RedisMonitor`（`backend/apps/admin/services/ops/monitor.go`） |
| `GET /ops/server` | `monitor:server:read` | `svcops.ServerMonitor` |
| `GET /ops/operate-log`、`/ops/operate-log/{id}`、`DELETE /ops/operate-log`、`DELETE /logs/operate/{id}` | `logs:operate:*` | `sys_operate_log` |
| `GET /ops/login-log`、`/ops/login-log/{id}`、`DELETE /ops/login-log...` | `logs:login:*` | `sys_login_log` |
| `GET /ops/crontab-log`、`/ops/crontab-log/{id}`、`DELETE /ops/crontab-log...` | `crontab:log:*` | `sys_crontab_log` |
| `GET/POST/DELETE /ops/crontab`、`GET/PUT/DELETE /ops/crontab/{id}`、`PUT /ops/crontab/{id}/execute|pause|resume` | `crontab:task:*` | `sys_crontab`、`sys_crontab_log` |
| `GET/POST/DELETE /ops/rate-limiter`、`GET/PUT/DELETE /ops/rate-limiter/{id}`、`PUT /ops/rate-limiter/{id}/change-status` | `gateway:limiter:*` | `sys_rate_limiter` |
| `GET/POST/DELETE /ops/rate-restrictions`、`GET/PUT/DELETE /ops/rate-restrictions/{id}`、`PUT /ops/rate-restrictions/{id}/status` | `gateway:blacklist:*` | `sys_rate_restrictions` |

## Redis 监控

`RedisMonitor(ctx)` 通过 `redis.From(ctx)` 调用 `client.Info(infoCtx)`（400ms 超时）解析 `INFO` 字段，输出：

| 字段 | 含义 |
| --- | --- |
| `uptime_in_seconds`、`connected_clients`、`total_commands_processed`、`total_connections_received` | 运行时与连接统计 |
| `used_memory`（格式化为 `x.xx B/KB/MB/...`）、`memory_fragmentation_ratio` | 内存占用与碎片率 |
| `keyspace_hits`、`keyspace_misses`、`hit_rate` | 命中率（`hits/(hits+misses)*100`） |
| `variable` | 原始 `INFO` 键值表 |
| `data` | `Scan` 最多 100 个键的采样值 |

`defaultClient` 用 `recover` 保护 `redis.From`；Redis 不可用时返回全零负载而非 500，保证监控页面可用。

## 服务器监控

`ServerMonitor(ctx)` 返回 `{cpu, memory, disk, php}`：

- Windows 通过固定 PowerShell 命令（`Get-CimInstance Win32_Processor` 等，1500ms 超时）采集 CPU、内存与逻辑盘；Linux 读取 `/proc/cpuinfo`、`/proc/stat`（两次采样间隔 150ms 计算使用率）、`/proc/meminfo` 与 `df -h`。
- `php` 段为共用契约前端约定的运行信息字段，`php_version` 实际返回 Go 版本（`"Go " + runtime.Version()`），`loaded_extensions` 为 `goroutines=<n>; heap_alloc=<n>`，`memory_limit` 为 `"unlimited"`。
- 指标不可用时降级为 0 或空数组，不导致端点失败。

## 缓存与 JWT 过期

| 项 | 默认 | 位置 |
| --- | --- | --- |
| `CACHE_STORE` / `DB_CACHE_TABLE` | `database` / `cache` | `backend/.env` |
| `JWT_ACCESS_TTL` | 7200 秒（2 小时） | `backend/.env`、`backend/apps/admin/services/services.go` |
| `JWT_REFRESH_TTL` | 604800 秒（7 天） | 同上 |
| 验证码 / RSA 私钥 | `CAPTCHA_EXPIRE=300` 秒 / 60 秒 | `backend/apps/admin/services/services.go`、`backend/apps/admin/handlers/auth/login.go` |
| 权限码 / 用户信息缓存 | `perm_codes_{id}` 5 分钟 / `admin_user_{id}` 1 小时 | `backend/apps/admin/services/admin/auth.go` |
| JWT 用户会话索引 | 7 天 | `backend/core/foundation/jwt/store.go` |

JWT 使用服务端 JTI 注册表与黑名单，过期或撤销令牌会被 `Verify` 拒绝；`cache:clear` 清理菜单、规则、字典与用户权限缓存，但不清 `jwt:` 会话键（见 [4.11 缓存](../basic/cache.md)）。

## 数据库索引与分页策略

`backend/database/migrations/0000_01_01_000003_create_system_tables.go` 为高频查询列建立索引，例如：

| 表 | 索引 |
| --- | --- |
| `sys_admin` | `user_name` 唯一索引 |
| `sys_config` | `code`、`group_code` |
| `sys_crontab` | `title`、`enabled`、`first_started`、`(enabled, source)` |
| `sys_crontab_log` | `created_at`、`crontab_id` |
| `sys_login_log` | `user_id` |
| `sys_menu` | `code`、`app` |
| `sys_rule` / `sys_rate_limiter` | `(enabled, priority)`、`(methods, path)` / `(enabled, priority)`、`(ip, methods, path)` |
| `sys_upload` | `space`、`source` |
| 关联中间表 | `sys_admin_role`、`sys_role_menu`、`sys_role_scope_dept` 等以复合主键建立索引 |

列表分页由 `query.Parse` 默认 `limit=10`、`page=1`，`crud.Index` 对 `tree`/`table_tree`/`select` 格式在未显式传递 `limit` 时使用 `10000`；`content/message` 的通知/订阅列表默认 `15`。筛选与排序仅接受 `allowed` 列白名单，且 `envelope.List` 先 `Count` 再 `ForPage` 查询。

> 提示：大表未建索引的过滤字段（如 `sys_operate_log` 的 `created_at`、`user_name`）在列表查询时会走全表扫描；生产环境按实际查询条件补充索引，同时避免将 `limit` 设置得过大。

## 相关章节

- [4.6 查询协议与响应封装](../basic/schema.md)：分页、过滤白名单与响应结构。
- [4.11 缓存](../basic/cache.md)：缓存键与 `cache:clear`。
- [4.12 日志](../basic/log.md)：操作/登录/定时任务日志表。
