# 6.1 MCP 工具现状

本节说明 madong-forge Go 后端当前 MCP（Model Context Protocol）能力的真实实现：基于官方 `github.com/modelcontextprotocol/go-sdk/mcp`，协议内核位于 `backend/core/mcp/`，业务工具在应用与插件中各自注册。

## 结论一览

| 项目 | 当前实现 | 证据路径 |
| --- | --- | --- |
| 协议内核与工具注册中心 | 已实现（`core/mcp`，不依赖 `apps/`） | `backend/core/mcp/registry.go`、`server.go`、`auth.go` |
| Streamable HTTP 端点 | `/mcp`（支持 POST JSON-RPC、GET SSE、DELETE 终止会话） | `backend/apps/admin/web.go`、`backend/apps/admin/mcp/http.go` |
| STDIO 传输 | `madong-mcp:serve`，另提供 `madong-mcp:list` / `madong-mcp:call` | `backend/apps/admin/mcp/stdio.go` |
| 内置工具 | 6 个，对齐 5 个 `mcp:*` 菜单权限码 + `tool_catalog` | `backend/apps/admin/mcp/tools.go` |
| 插件工具注册 | 支持；`madong_demo` 注册 `demo_notes_count` | `backend/plugin/madong_demo/internal/mcp/notes_count.go`、`register.go` |
| 配置文件 | `backend/config/mcp.json`（内嵌默认 + `config.local.json` + `MADONG_MCP_*`） | `backend/config/config.go` |
| 隐藏菜单与权限码 | `mcp` 目录 + 5 个 `mcp:*` 子菜单 code | `backend/database/seeders/data/menu/admin.json` |

## 三层结构

1. **协议内核 `backend/core/mcp/`**：提供泛型 `Register[In, Out]` 工具注册表、JSON Schema 自动推断、双通道鉴权抽象、权限过滤（可见即可执行）、Streamable HTTP 与 STDIO 传输。按 `check.sh` 四层边界约束，内核不导入任何 `madong/apps/*` 或插件包。
2. **应用注册 `backend/apps/admin/mcp/`**：`init()` 注册 6 个内置工具，并注入基于 `apps/admin/services` 的 JWT 身份解析与 `mcp:*` 权限码校验；`apps/admin/web.go` 在路由兜底之前挂载 `/mcp`。
3. **插件注册 `backend/plugin/<key>/internal/mcp/`**：插件包在 `init()` 中调用 `coremcp.Register`，由 `plugin/<key>/register.go` blank import 触发，随 `bootstrap/plugin_imports.go` 自动烘焙，无需改动宿主代码。

> 提示：工具发现与权限边界详见 [6.4 MCP 工具清单](tools.md)；配置与鉴权见 [6.2 配置与鉴权](configuration.md)；接入客户端与编写新工具见 [6.3 接入与扩展指南](roadmap.md)。

## 快速验证

```bash
# 启动服务（默认 8500 端口）
bash scripts/cli.sh serve --port 8500

# 列出已注册工具（含插件工具）
bash scripts/cli.sh madong-mcp:list

# 进程内调用单个工具
bash scripts/cli.sh madong-mcp:call tool_catalog '{"keyword":"demo"}'

# 通过 Streamable HTTP 调用 initialize
curl -X POST http://127.0.0.1:8500/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'X-Mcp-Api-Key: dev-editor-key-local' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"1"}}}'
```

> 注意：`dev-editor-key-local` 是内嵌的默认开发密钥，仅用于本地联调；生产环境请在 `backend/config.local.json` 中覆盖其权限或移除，见 [6.2 配置与鉴权](configuration.md)。
