# 6.3 接入规划

本章基于 `backend/` 现有真实能力，提出 Go 版 MCP 服务的可选接入方向与实施顺序，所有内容均标注为「规划中，尚未实现」。

> 提示：本章全部内容均为**规划中，尚未实现**。Go 后端当前没有 MCP 服务端，以下只是在现有真实能力之上提出的可选接入方向，不代表已存在的 API、端点或工具。

## 现状基线

规划必须基于 `backend/` 中已存在的能力，而非臆造接口：

| 现有能力 | 真实源码位置 | 在 MCP 接入中可承担的角色（规划） |
| --- | --- | --- |
| 命令中心白名单 | `backend/apps/commands/registry/registry.go` | 以 `registry.ExecuteTarget` / `RegisteredTargets` 暴露只读、受控的工具执行入口，避免 shell 执行 |
| JWT 与 RBAC 权限 | `backend/apps/shared/middleware/auth.go` | `JWTAuth` 支持 Bearer Token 与 `?token=`（EventSource 流使用）；`Permission{Codes}` 校验超级管理员或 `sys_role_menu → sys_menu.code` |
| SSE 事件格式 | `backend/core/foundation/sse/sse.go` | 复用 `progress` / `completed` / `error` / `runtime_error` / `warning` / `heartbeat` 帧格式 |
| 插件编译期扩展 | `backend/core/plugin/extensions.go`、`backend/bootstrap/plugin.go` | 后续可通过 `RegisterCommands` / `RegisterRoutes` 扩展工具，而非运行时 dlopen |
| 隐藏菜单与权限码 | `backend/database/seeders/data/menu/admin.json` | 5 个 `mcp:*` 权限码可作为工具级授权依据 |
| CORS 白名单 | `backend/apps/shared/middleware/middleware.go` | 已预留 `mcp/*` 路径匹配 |

PHP 参考实现位于 `.ref/madong-admin/core/communication/mcp/`、`.ref/madong-admin/config/mcp.php` 与 `.ref/madong-admin/core/communication/mcp/route.php`，可用于对齐协议语义；其中 `/mcp` 为 Streamable HTTP（POST JSON-RPC、GET SSE 流、DELETE 终止会话），鉴权采用 `X-Mcp-Api-Key` 优先于 `Bearer JWT` 的双通道设计。这些描述**仅针对 PHP 参考仓库**。

## 建议方向（规划中，尚未实现）

### 方向一：复用命令中心白名单做工具执行层

`backend/apps/commands/registry/registry.go` 已提供：

- `Entry{Source, CLI, Target, Handler}` 统一注册 CLI 命令与进程内白名单目标；
- `ExecuteTarget(ctx, target)` 只接受已注册名称或 `command:<identifier> [args...]`，拒绝 shell 字符串；
- `RegisteredTargets()` 返回允许的目标清单；
- `RegisterPlugin` 可将编译期插件命令同时注册到 CLI 与进程内目标。

规划中可把 MCP 工具映射到白名单目标，由 `Handler` 直接调用 `services/` 完成只读查询或受控操作，避免新开一条不受审计的命令执行通道。例如权限码 `mcp:cache:clear` 可关联 `backend/apps/commands/maintenance/maintenance.go` 中已有的 `cache:clear` 目标，该目标会清理 `menu_tree`、`menu_list`、`rule_catalog`、`permissions`、`sys_menu`、`sys_rule`、`sys_dict`、`dict_options` 及按管理员 ID 生成的 `admin_user_<id>`、`perm_codes_<id>` 缓存键。

> 注意：目前 `backend/database/seeders/data/permissions.json` 尚无 `mcp:*` 条目，若按权限码授权，需要先补全权限码种子并同步菜单/规则缓存。

### 方向二：鉴权与授权复用 JWTAuth / Permission

`backend/apps/shared/middleware/auth.go` 中：

- `JWTAuth` 从 `r.BearerToken()` 或 `?token=` 读取令牌，并通过 `services.From(r.Context()).JWT.Verify` 校验，把 claims 写入 `jwt.WithClaims`；
- `Permission{Codes, Any}` 对超级管理员直接放行，其他用户通过 `svcadmin.PermissionCodes(ctx, adminID)` 校验角色权限码（缓存 5 分钟）。

规划中可将 5 个 `mcp:*` 权限码与工具一一对应：

| 预留权限码 | 规划中的工具语义（未实现） | 建议复用的现有能力 |
| --- | --- | --- |
| `mcp:cache:clear` | 清理缓存 | `backend/apps/commands/maintenance/maintenance.go` 的 `cache:clear` |
| `mcp:db:query` | 只读数据库查询（需强制白名单表/参数绑定） | `backend/apps/admin/services/` 中现有查询服务 |
| `mcp:job:trigger` | 触发受控定时任务 | `backend/apps/commands/schedule.go` 与命令中心白名单 |
| `mcp:config:read` | 读取配置 | `backend/apps/admin/services/config/config.go` |
| `mcp:admin:query` | 查询管理员列表 | `backend/apps/admin/services/admin/helpers.go`、`backend/apps/admin/handlers/admin/` |

> 注意：`mcp:db:query` 与 `mcp:job:trigger` 属于高风险能力；若后续实现，必须沿用 `backend/.agents/skills/database-and-models/SKILL.md` 的参数绑定要求，禁止拼接不受信任输入到原始 SQL，并对可查询表与目标执行白名单约束。

### 方向三：SSE 与事件流复用

`backend/core/foundation/sse/sse.go` 定义了与 PHP `Sse` 工具字节级兼容的帧格式 `id: ...\nevent: ...\ndata: ...\n\n`，并提供 `Progress`、`Completed`、`Error`、`RuntimeError`、`Warning`、`Heartbeat`、`Retry` 等构造函数。`backend/apps/admin/handlers/plugin/install.go` 中的 `bridge` 与 `stream` 展示了如何把 `sse.Event` 桥接到 `web.EventStream`。

规划中若采用流式工具调用，可复用 `core/foundation/sse` 的帧结构与 `JWTAuth` 对 `?token=` 的支持，并与 `backend/apps/admin/routes.go` 中 `.Timeout(0)` 的长连接注册方式保持一致。

### 方向四：配置层与开关

`backend/config/config.go` 的分层优先级为：内嵌 `backend/config/app.json` 默认值 → `backend/config.local.json` 覆盖 → `MADONG_*` 环境变量覆盖。规划中若增加 MCP 配置段，应沿用该机制，例如增加总开关、端点路径与工具白名单，而不是在业务代码中硬编码。

## 实施顺序建议（规划中，尚未实现）

1. 在 `backend/database/seeders/data/permissions.json` 补齐 `mcp:*` 权限码，并通过 `madong:migrate-admin-menu --sync` 同步菜单（命令见 `backend/apps/commands/config/menu.go`）。
2. 在 `backend/config/app.json` 与 `backend/config/config.go` 中增加 MCP 开关与工具白名单配置。
3. 定义工具注册表与权限码映射，复用 `JWTAuth` / `Permission` 与 `apps/commands/registry` 白名单。
4. 实现 `/mcp` 路由与协议处理，并在 `backend/tests/feature/` 中以 HTTP feature 测试覆盖鉴权、越权与工具调用边界。
5. 更新 `backend/database/seeders/data/menu/admin.json` 的菜单可见性与前端页面。

> 注意：以上五步均未完成。当前若需要命令执行或查询能力，请使用 `backend/apps/commands/` 中已注册的命令与 `backend/apps/admin/routes.go` 中已存在的 `/adminapi/*` 接口。现状与证据见 [6.1 MCP 工具现状](index.md)、[6.2 预留配置与菜单](configuration.md)，插件扩展机制见 [7.4 后端扩展注册](../../plugin/backend-plugin.md)。
