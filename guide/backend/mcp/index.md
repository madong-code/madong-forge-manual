# 6.1 MCP 工具现状

本节如实说明 Madong Admin Go 移植版中 MCP（Model Context Protocol）能力的当前状态：**Go 后端目前没有 MCP 服务端实现，也不存在任何 MCP 端点、工具注册或 MCP 专用配置**。当前代码中只保留了 PHP 版遗留的三类静态痕迹：隐藏菜单、权限码与 CORS 白名单。

## 结论一览

| 项目 | Go 后端现状 | 证据路径 |
| --- | --- | --- |
| MCP 服务端 / 协议实现 | 未实现 | `backend/core/` 下无 MCP 包；`backend/apps/` 下无 MCP 路由或处理器 |
| `/mcp` 端点 | 无对应路由 | `backend/apps/admin/routes.go`、`backend/apps/api/routes.go`、`backend/apps/install/routes.go` 均未注册 `/mcp` |
| 隐藏菜单 | 存在（仅数据种子） | `backend/database/seeders/data/menu/admin.json` |
| 权限码 | 存在（仅菜单子项 code） | `backend/database/seeders/data/menu/admin.json`；`backend/database/seeders/data/permissions.json` 中没有 `mcp:*` 条目 |
| CORS 白名单 | 含 `mcp/*` | `backend/apps/shared/middleware/middleware.go` |
| PHP 参考实现 | 仅存在于参考仓库，未移植 | `.ref/madong-admin/core/communication/mcp/`、`.ref/madong-admin/config/mcp.php` |

> 注意：不要依据隐藏菜单 `path=/mcp` 或 CORS 中的 `mcp/*` 推断存在可用的 MCP 服务。Go 版中二者都只是历史遗留数据，调用 `/adminapi/mcp` 或 `/mcp` 不会命中 MCP 处理器。

## 真实证据路径

### 1. 隐藏菜单与权限码

`backend/database/seeders/data/menu/admin.json` 中有一条 `code=mcp`、`path=/mcp`、`is_show=0`、`type=1` 的目录项，其 `children` 为 5 个 `type=3`、`is_show=0` 的按钮项：

| code | title | methods |
| --- | --- | --- |
| `mcp` | MCP 管理 | GET |
| `mcp:cache:clear` | 清理缓存（MCP） | POST |
| `mcp:db:query` | 数据库查询（MCP） | GET |
| `mcp:job:trigger` | 触发定时任务（MCP） | POST |
| `mcp:config:read` | 配置读取（MCP） | GET |
| `mcp:admin:query` | 管理员查询（MCP） | GET |

这 5 个 `mcp:*` 权限码同时出现在 `backend/tests/fixtures/golden/get_responses.json` 的菜单与规则快照中，用于保持与 PHP 版响应契约一致。

> 提示：`backend/database/seeders/data/permissions.json` 是扁平的权限码字符串数组，经核对其中**不包含**任何 `mcp:*` 条目；上述 5 个权限码仅定义在 `backend/database/seeders/data/menu/admin.json` 的子菜单 `code` 字段中。

### 2. CORS 白名单

`backend/apps/shared/middleware/middleware.go` 的 `Register` 函数替换了框架 `middleware.HandleCORS`，其 `Paths` 为：

```go
Paths: []string{"adminapi/*", "upload/*", "install/*", "mcp/*"},
```

白名单只决定跨域响应头是否下发，不创建路由；`mcp/*` 在这里是 PHP 版残留配置。

### 3. 路由与源码核对

- `backend/apps/admin/routes.go`：注册 `/version`、`/auth/*`、`/system/*`、`/plugin/*`、`/terminal/*`、编译期插件路由与 `/{rest...}` 兜底分发；无 MCP 路由。
- `backend/apps/api/routes.go`：仅注册插件路由与 `/web/{rest...}` 分发。
- `backend/apps/install/routes.go`：安装流程路由。
- `backend/core/plugin/`：声明式插件引擎，与 MCP 协议无关。

## PHP 参考实现（未移植）

工作区 `.ref/madong-admin/` 保留了 PHP 原版的 MCP 实现，可供后续移植参考，但不属于 Go 后端运行代码：

| PHP 参考路径 | 作用 |
| --- | --- |
| `.ref/madong-admin/config/mcp.php` | PHP 版 MCP 总开关、端点、会话、双通道鉴权与工具发现配置 |
| `.ref/madong-admin/core/communication/mcp/route.php` | PHP 版 `Route::any('/mcp', [McpEndpointController::class, 'handle'])` |
| `.ref/madong-admin/core/communication/mcp/endpoint/McpEndpointController.php` | PHP 版 MCP 端点控制器 |
| `.ref/madong-admin/core/communication/mcp/tool/` | PHP 版工具目录（catalog / ci / dev / ops / system） |

关于后续接入建议，见 [6.2 预留配置与菜单](configuration.md) 与 [6.3 接入规划](roadmap.md)。
