# 4.7 认证与权限

认证由 `backend/core/foundation/jwt/` 的 HS256 双令牌体系与 `backend/apps/shared/middleware/auth.go` 的 `JWTAuth` / `Permission` 完成；授权沿用 RBAC 权限码链路，取代 PHP 版 casbin 策略，登录前还包含 RSA 密钥交换与验证码。

## JWT：HS256、Manager、Pair 与 Store

`jwt.Manager` 使用 `github.com/golang-jwt/jwt/v5` 的 `SigningMethodHS256` 签发令牌，密钥来自 `JWT_SECRET`（空密钥会在 `NewManager` 中 panic）。载荷字段为 `iss`、`id`（用户雪花 ID 字符串）、`client`（`admin` / `web` / `api`）、`jti`、`type`（`access` / `refresh`）、`iat`、`exp`、`nbf`，以及可选 `extra`；`iat`/`exp` 为纯 Unix 秒。

`jwt.Pair` 是登录与刷新接口的响应体：

| 字段 | 含义 |
| --- | --- |
| `token_type` | 固定 `"Bearer"` |
| `expires_in` | `accessTTL` 秒数，默认 `JWT_ACCESS_TTL=7200` |
| `access_token` / `refresh_token` | 一对令牌，默认刷新有效期 `JWT_REFRESH_TTL=604800` |
| `client_id` | 客户端标识 |
| `expires_time` | `now + accessTTL` 的 Unix 秒时间戳 |

`jwt.Store` 以 `jwt:` 为前缀把 JTI 注册表、黑名单与用户会话索引写入框架默认缓存（`cache.Put` / `cache.Get` / `cache.Forget`），用户索引键 `jwt:user:{id}` 保留 7 天。`Verify` 同时检查签名、有效期、黑名单、令牌类型、非空 `id` 与 JTI 是否在注册表中，因此自签名令牌无法通过校验。

| Manager 方法 | 行为 |
| --- | --- |
| `Generate(ctx, id, client, extra)` | 生成 access/refresh 一对并保存 JTI 与用户索引 |
| `Verify(ctx, token)` | 校验 access token，返回 `*Claims` |
| `Refresh(ctx, refreshToken)` | 校验 refresh token，将旧的一对加入黑名单并签发新对，保留原 `extra` |
| `Logout(ctx, token)` | 将当前 JTI 与配对的 refresh JTI 加入黑名单并删除注册 |
| `LogoutAll(ctx, userID)` | 踢出用户所有会话，返回撤销数量 |
| `Sessions(ctx, userID)` / `CountSessions` | 列出/统计活跃会话 |
| `Kickout(ctx, jti)` | 按 JTI 强制撤销单一会话 |

`jwt.WithClaims` / `FromContext` / `UserID` / `ClientType`（`backend/core/foundation/jwt/context.go`）把已验证的 claims 放入请求上下文供下游使用。

## JWTAuth 与 Permission 中间件

`backend/apps/shared/middleware/auth.go`：

- `JWTAuth.Handle`：优先 `r.BearerToken()`，为空时回退 `?token=` 并去除 `"Bearer "` 前缀（供 `EventSource` 流式端点使用，例如 `?token=Bearer%20...`）；缺失或校验失败返回 `envelope.FailCode(401, ...)`，成功后注入 `jwt.WithClaims`。
- `Permission{Codes []string, Any bool}`：空 `Codes` 直接放行；`jwt.UserID(ctx)` 缺失返回 401；`sys_admin.is_super == 1` 的超管直接放行；其余用户取 `svcadmin.PermissionCodes(ctx, adminID)`，按 `Any` 决定 OR（`Any=true`）或 AND（`Any=false`）匹配，不通过返回 `envelope.FailCode(403, "无权限访问")`。

```go
// backend/apps/shared/middleware/auth.go
if admin.IsSuper == 1 {
	return next(r)
}
granted := svcadmin.PermissionCodes(ctx, adminID)
// ... slices.Contains(granted, code)
if !passed {
	return envelope.FailCode(envelope.CodeForbidden, "无权限访问")
}
```

## 权限码链路与 5 分钟缓存

`backend/apps/admin/services/admin/rbac.go` 与 `backend/apps/admin/services/admin/auth.go` 实现从用户到权限码的完整链路：

```text
sys_admin.id
  -> sys_admin_role (admin_id, role_id)
  -> sys_role_menu (role_id, menu_id)
  -> sys_menu.code (enabled=1, code 非空)
  -> 去重后的 []string
```

- 超管 `GetCodesByUserRoles` 返回 `["*"]`，`Permission` 中间件中走 `IsSuper == 1` 短路分支。
- `PermissionCodes(ctx, adminID)` 读取缓存键 `perm_codes_{id}`，未命中时计算并缓存 **5 分钟**（`5*time.Minute`）。
- `ClearAdminCache(ctx, adminID)` 同时清除 `admin_user_{id}`（用户信息缓存，TTL 1 小时）与 `perm_codes_{id}`；`SaveRoleMenu`、`SaveAdminRolesDiff`、`SaveUserRoles`、`RemoveUserRoles` 与资料更新后都会调用，保证授权变更即时生效。

> 提示：路由守卫示例见 `backend/apps/admin/routes.go`，例如 `system:admin:list` / `system:admin:create`；通配分发表 `backend/apps/admin/dispatch.go` 中的 `"ANON"` 表示不做额外权限码检查，但仍处于 JWT 分组内。

## 登录：RSA 密钥交换与验证码

匿名登录面在 `backend/apps/admin/routes.go` 中注册（`/auth/get-captcha-open-flag`、`/auth/auth/public-key`、`/auth/captcha`、`/auth/send-sms`、`/auth/login`、`/auth/logout`、`/auth/third-party/login`、`/auth/site-info`、`/auth/site-mode`、`/auth/tenant-mode` 以及 `/system/auth/refresh-token`）：

1. `GET /auth/get-captcha-open-flag` 或 `GET /auth/auth/public-key` 调用 `issueRSAKeyPair`：`rsa.GenerateKeys(2048)` 生成 PKCS#1 私钥 PEM 与 PKIX 公钥 PEM，私钥以 `rsa_private_key_{key_id}` 为键缓存 **60 秒**（登录窗口），返回 `public_key` 与 `key_id`。
2. `backend/core/foundation/rsa/rsa.go` 提供 `Encrypt` / `Decrypt`（PKCS#1 v1.5，base64 密文）与 `Sign` / `Verify`（SHA-256 PKCS#1 v1.5）；登录密码由公钥加密后传输，服务端解密。
3. 图片验证码由 `backend/core/foundation/captcha/captcha.go` 渲染（120x36 PNG、4 字符、`#F2F3F5` 背景），答案以 `captcha:` 前缀存缓存，默认 300 秒；`CAPTCHA_ENABLED` 为 true 且 `grant_type=default` 时强制检查并消费。
4. `grant_type=sms` 时检查 `captcha:sms:{phone}` 短信码（6 位数字）并按手机号解析账号；`/auth/send-sms` 在开发模式下会随响应返回 `code`。
5. `svcadmin.Login` 检查 `enabled` / `is_locked`、bcrypt 密码、写 `sys_login_log`，再由 `GenerateTokenData` 更新 `login_ip`/`login_time` 并签发 `jwt.Pair`。

> 注意：`NormalizeLogin` 的默认 `GrantType` 为 `"deafult"`（保留 PHP 拼写），因此默认登录请求不会触发图片验证码；需要开启验证码时前端须显式传 `grant_type: "default"`。

## 相关章节

- [4.8 中间件](middleware.md)：中间件注册顺序与操作日志。
- [4.11 缓存](cache.md)：JWT 会话、黑名单与验证码的底层存储。
- [4.12 日志](log.md)：登录失败/成功日志。
