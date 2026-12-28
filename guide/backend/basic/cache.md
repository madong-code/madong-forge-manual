# 4.11 缓存

缓存基于框架的 `go.laravel.com/cache`，默认 `CACHE_STORE=database`，落库到 `cache` 表（迁移 `backend/database/migrations/0000_01_01_000001_create_cache_table.go` 调用 `cache.CreateTables(ctx)`），承担 JWT 会话与黑名单、验证码、权限码及配置/用户信息缓存。

## 配置与存储

`backend/.env` 中的默认配置：

```dotenv
CACHE_STORE=database
DB_CACHE_CONNECTION=
DB_CACHE_TABLE=cache
DB_CACHE_LOCK_CONNECTION=
DB_CACHE_LOCK_TABLE=cache_locks
```

`backend/apps/install/services/install/env.go` 在安装向导生成的 `.env` 中同样写入 `CACHE_STORE=database`；单元测试在 `backend/tests/tests.go` 中覆盖为 `CACHE_STORE=memory`。在生产环境对接 Redis 时，框架缓存后端可切换，而应用代码仍统一使用 `cache.Put` / `cache.Get[T]` / `cache.Forget`。

> 提示：数据库缓存的 `cache` 表是全局共享存储，JWT 会话、验证码与权限码全部依赖它；清理缓存会导致登录会话失效，操作前需评估在线用户影响。

## 缓存键清单

| 键 | TTL | 写入/读取位置 | 用途 |
| --- | --- | --- | --- |
| `jwt:{jti}` | `accessTTL` 或 `refreshTTL` | `backend/core/foundation/jwt/store.go` | JTI 注册表与 TokenInfo（含配对 JTI 与 `extra`） |
| `jwt:blacklist:{jti}` | `accessTTL` 或 `refreshTTL` | `jwt.Store.Blacklist` | 已撤销令牌黑名单 |
| `jwt:user:{id}` | 7 天 | `jwt.Store.writeUserIndex` | 用户活跃会话索引，供 `Sessions` / `Kickout` / `LogoutAll` |
| `captcha:{uuid}` | `CAPTCHA_EXPIRE`（默认 300 秒） | `backend/core/foundation/captcha/captcha.go` | 图片验证码答案，校验后消费 |
| `captcha:sms:{phone}` | `CAPTCHA_EXPIRE` | `captcha.Service.GenerateSms` / `CheckSms` | 短信验证码，校验后消费 |
| `rsa_private_key_{key_id}` | 1 分钟 | `backend/apps/admin/handlers/auth/login.go` | 登录 RSA 私钥，匹配登录窗口 |
| `perm_codes_{id}` | 5 分钟 | `backend/apps/admin/services/admin/auth.go` | 管理员权限码集合，权限中间件读取 |
| `admin_user_{id}` | 1 小时 | `svcadmin.AdminPayload` / `ClearAdminCache` | `/system/auth/user-info` 聚合结果 |
| `menu_tree`、`menu_list`、`rule_catalog`、`permissions`、`sys_menu`、`sys_rule`、`sys_dict`、`dict_options` | 由 `cache:clear` 清理 | `backend/apps/commands/maintenance/maintenance.go` | 菜单、规则、字典与权限目录缓存 |

`ClearAdminCache(ctx, adminID)` 在角色授权、资料更新等场景同时清除 `admin_user_{id}` 与 `perm_codes_{id}`；`ClearAdminCachesByRole` 会按 `sys_admin_role` 找出持有该角色的所有管理员并逐一清理。

## cache:clear 命令

`backend/apps/commands/maintenance/maintenance.go` 注册了 `cache:clear` 进程内目标（以及 `CacheClearCommand`，供 CLI 输出相同摘要）。`clearCaches` 清理固定键集合与所有管理员的 `admin_user_{id}`、`perm_codes_{id}`：

```go
// backend/apps/commands/maintenance/maintenance.go
keys := []string{
	"menu_tree", "menu_list", "rule_catalog", "permissions",
	"sys_menu", "sys_rule", "sys_dict", "dict_options",
}
// 追加所有 sys_admin.id 对应的 admin_user_{id} 与 perm_codes_{id}
for _, key := range keys {
	_ = cache.Forget(ctx, key)
}
```

命令中心中 `cache:clear` 注册为进程内 target；Web 终端的 `cache.clear` 命令键以固定 argv `go run . cache:clear` 调用，见 [5.4 Web 终端](../advanced/terminal.md) 与 [5.2 命令行](../advanced/command.md)。

> 注意：`cache:clear` 不清理 `jwt:` 前缀的会话与黑名单键，也不清理 `captcha:` / `rsa_private_key_` 键；如需强制下线全部用户，应调用 `jwt.Manager.LogoutAll` 或按前缀清理对应缓存。

## Redis 监控与缓存观察

管理后台通过 `GET /adminapi/ops/redis`（权限 `monitor:redis:read`）读取 Redis 的 `INFO` 与最多 100 个键的采样值，包括 `uptime_in_seconds`、`connected_clients`、`used_memory`、`hit_rate`、`keyspace_hits`、`keyspace_misses` 等；Redis 不可用时返回零值负载而不报错，见 [5.9 性能与运维监控](../advanced/performance.md)。

## 相关章节

- [4.7 认证与权限](permission.md)：JWT 存储与权限码缓存链路。
- [5.2 命令行](../advanced/command.md)：`cache:clear` 目标与注册方式。
