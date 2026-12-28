# 6.2 配置与鉴权

本节列出 MCP 服务的配置分层、鉴权通道、权限码与中间件适配，均对应 `backend/` 当前实现。

## 1. 配置文件 `backend/config/mcp.json`

`backend/config/config.go` 的 `//go:embed *.json` 会加载 `app.json`、`install.json`、`mcp.json`，因此 MCP 配置与项目其他配置共用一套优先级：

1. `backend/config/mcp.json` 内嵌默认
2. `backend/config.local.json` 的 `mcp` 段（字段级合并）
3. `MADONG_MCP_*` 环境变量（最高）

内嵌默认值：

```json
{
  "mcp": {
    "enable": true,
    "endpoint": "/mcp",
    "server_name": "madong",
    "server_version": "1.0.0",
    "stateless": false,
    "auth": {
      "api_key": true,
      "jwt": true,
      "allow_anonymous": true,
      "api_keys": {
        "dev-editor-key-local": { "name": "dev-editor", "permissions": ["*"] }
      }
    },
    "tools": {},
    "db_query": { "allowed_prefixes": ["sys_"] }
  }
}
```

| 字段 | 说明 | 默认 |
| --- | --- | --- |
| `enable` | 总开关；`false` 时 `/mcp` 返回 404，`madong-mcp:serve` 拒绝启动 | `true` |
| `endpoint` | Streamable HTTP 路径，注册在 `backend/apps/admin/web.go` | `/mcp` |
| `server_name` / `server_version` | `initialize` 返回的 `serverInfo` | `madong` / `1.0.0` |
| `stateless` | `true` 启用无状态模式（SDK 支持 `2026-07-28` 协议所必需，但 GET/DELETE 返回 405）；`false` 保留会话与 GET SSE/DELETE | `false` |
| `auth.api_key` / `auth.jwt` | 双通道认证开关 | `true` |
| `auth.allow_anonymous` | 无凭证请求是否允许；匿名仅可见 `permission=""` 的工具 | `true` |
| `auth.api_keys` | `key → {name, permissions}` 映射；`["*"]` 为通配权限 | 内置开发密钥 |
| `tools` | 按工具名启停，如 `{"db_query": false}`，被关闭的工具不出现在 `tools/list` | `{}` |
| `db_query.allowed_prefixes` | `db_query` 允许的逻辑表名前缀 | `["sys_"]` |

环境变量覆盖：`MADONG_MCP_ENABLE`、`MADONG_MCP_ENDPOINT`、`MADONG_MCP_STATELESS`、`MADONG_MCP_ALLOW_ANONYMOUS`、`MADONG_MCP_API_KEY`（追加一个权限为 `["*"]` 的密钥）。布尔值支持 `true`/`1` 与 `false`/`0`。

> 注意：`config.local.json` 的 `api_keys` 为字段级合并，不能删除内嵌的 `dev-editor-key-local`；生产环境应通过覆写该键为 `{"name":"disabled","permissions":[]}` 使其失效，并关闭 `allow_anonymous`。

## 2. 双通道鉴权与权限码

`backend/core/mcp/auth.go` 的 `Authenticate` 按以下顺序解析身份：

1. `X-Mcp-Api-Key`：命中 `auth.api_keys` 后直接使用其 `permissions`（`*` 表示全部）。
2. `Authorization: Bearer <token>` 或 `?token=`：由 `backend/apps/admin/mcp/auth.go` 的 `JWTVerifier` 调用 `services.From(ctx).JWT.Verify` 与 `svcadmin.FindAdminByID`，超级管理员获得 `["*"]`，其他管理员通过 `svcadmin.PermissionCodes` 获取角色权限码（与 `apps/shared/middleware/auth.go` 一致）。
3. 无凭证：仅当 `allow_anonymous=true` 时以 `anonymous` 身份继续；否则返回 HTTP 401 JSON-RPC 错误。

`coremcp.DefaultAuthorizer` 保证「可见即可执行」：`tools/list` 按当前身份过滤工具；`tools/call` 在 handler 内再次校验权限，`permission="login"` 要求已登录身份，`permission="mcp:..."` 要求对应权限码。

隐藏菜单 `backend/database/seeders/data/menu/admin.json` 中的 5 个 `mcp:*` 子菜单 code 与工具一一对应：

| 权限码 | 工具 | 复用入口 |
| --- | --- | --- |
| `mcp:cache:clear` | `cache_clear` | `apps/commands/registry.ExecuteTarget(ctx, "cache:clear")` |
| `mcp:config:read` | `config_read` | `apps/admin/services/config.GetByCode` / `GetByGroup` |
| `mcp:admin:query` | `admin_account_query` | `apps/admin/services/system.FindAdminOptionPage` |
| `mcp:db:query` | `db_query` | `apps/admin/services/mcp.Query` |
| `mcp:job:trigger` | `job_trigger` | `apps/admin/services/ops.CrontabExecute` |

> 提示：这 5 个编码已在菜单种子与 `sys_menu` 中，无需修改 `permissions.json` 或新增菜单即可对非超管授权；`backend/tests/feature/seed_test.go` 锁定的 `sys_menu=226` 与 golden 快照保持不变。

## 3. 中间件、CORS 与 CSRF

- `backend/apps/admin/web.go` 在 `Fallback` 之前以 `route.Match([]string{"GET","POST","DELETE"}, endpoint, ...).Timeout(0)` 挂载端点，因此 GET SSE 长连接不受请求超时限制；OPTIONS 由 `corsPreflight` 处理。
- `backend/apps/shared/middleware/middleware.go` 将 `mcp`（按配置的 `endpoint` 动态取值）加入 CORS 白名单与 `ValidateCSRFToken.Except`，并放行 `X-Mcp-Api-Key` 请求头。MCP 客户端使用 API Key 或 Bearer JWT 而非浏览器 CSRF Cookie，因此必须豁免 CSRF 校验，否则 POST 会返回 403。
- `backend/core/mcp/server.go` 在 `stateless=false` 时通过 `ServerOptions.SupportedProtocolVersions` 协商到 `2025-11-25`，以保留会话、GET SSE 与 DELETE；需要 `2026-07-28` 客户端时设置 `stateless=true`。

## 4. STDIO 鉴权

`madong-mcp:serve` 没有 HTTP 请求头，改由环境变量 `MADONG_MCP_API_KEY` 或 `MADONG_MCP_JWT` 传入凭证，经 `coremcp.AuthenticateStdio` 解析；未设置且 `allow_anonymous=true` 时以匿名身份运行。所有诊断信息写 stderr，stdout 仅供 JSON-RPC 帧使用（`backend/scripts/cli.sh` 的插件扫描输出已重定向到 stderr）。

> 注意：相关端到端断言见 `backend/tests/feature/mcp_test.go`（HTTP 鉴权、权限过滤、6 工具、插件工具、CLI 与 STDIO 传输）。
