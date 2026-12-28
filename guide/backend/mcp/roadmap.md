# 6.3 接入与扩展指南

本节说明如何把 MCP 接入客户端，以及如何在应用或插件中注册新工具；末尾保留后续演进方向。实现基于 `github.com/modelcontextprotocol/go-sdk/mcp`（`backend/go.mod`）。

## 1. 客户端接入

### Streamable HTTP

在 MCP 客户端（Trae、Cursor、Claude Desktop 等）配置：

```json
{
  "mcpServers": {
    "madong": {
      "url": "http://127.0.0.1:8500/mcp",
      "headers": { "X-Mcp-Api-Key": "dev-editor-key-local" }
    }
  }
}
```

也可改用后台管理员的 Bearer JWT（`Authorization: Bearer <access_token>`），此时工具可见性由该管理员的 `mcp:*` 权限码决定。无凭证时仅能调用匿名工具。

CodeBuddy IDE 在用户级 `%USERPROFILE%\.codebuddy\mcp.json` 中显式声明 `type`：

```json
{
  "mcpServers": {
    "madong-project": {
      "type": "streamableHttp",
      "url": "http://127.0.0.1:8500/mcp",
      "headers": { "X-Mcp-Api-Key": "dev-editor-key-local" },
      "timeout": 60000,
      "disabled": false
    }
  }
}
```

保存后在「我的 MCP」查看连接状态与工具数量；`madong.exe serve --port 8500` 需使用包含 `core/mcp` 的最新构建。

### STDIO

```json
{
  "mcpServers": {
    "madong": {
      "command": "bash",
      "args": ["scripts/cli.sh", "madong-mcp:serve"],
      "cwd": "D:/Work/go/backend",
      "env": { "MADONG_MCP_API_KEY": "dev-editor-key-local" }
    }
  }
}
```

二进制部署可将 `command` 改为 `madong.exe`、`args` 改为 `["madong-mcp:serve"]`。CLI 诊断命令：`madong-mcp:list` 列出注册表、`madong-mcp:call <tool> [json-args]` 进程内调用单个工具。

## 2. 在应用中注册工具

工具按「编译期 `init()` 注册 + `core/mcp` 统一消费」模式接入，与 [7.4 后端扩展注册](../../plugin/backend-plugin.md) 的插件扩展一致。示例目录为 `backend/apps/admin/mcp/tools.go`：

```go
package mcp

import (
	"context"
	coremcp "madong/core/mcp"
)

type PingIn struct {
	Message string `json:"message,omitempty" jsonschema:"要回显的消息"`
}
type PingOut struct {
	Echo string `json:"echo"`
}

func init() {
	coremcp.Register[PingIn, PingOut](coremcp.ToolSpec{
		Name: "ping", Title: "Ping", Description: "回显消息",
		Permission: "",          // 匿名可访问；"login" 需登录；"mcp:xxx" 校验权限码
		Source: "app:admin",
		ReadOnly: true,
	}, func(ctx context.Context, _ *coremcp.CallToolRequest, in PingIn) (*coremcp.CallToolResult, PingOut, error) {
		return nil, PingOut{Echo: in.Message}, nil
	})
}
```

`coremcp.Register` 内部调用 `mcp.AddTool`，根据 `In`/`Out` 泛型自动推断 JSON Schema、校验入参并序列化结构化结果；业务错误返回 `error` 后由 SDK 打包为 `isError=true` 的工具结果，不会污染 HTTP 状态码。

若输出结构含 `any` 字段，自动推断会产生布尔 `true` 属性 schema，部分严格 MCP 客户端（如 CodeBuddy IDE）会拒绝整批工具。此时可通过 `coremcp.ToolSpec.OutputSchema` 显式提供 JSON Schema，例如 `backend/apps/admin/mcp/tools.go` 中 `config_read` 的 `value` 字段声明为六类 JSON 值联合类型。

> 注意：工具实现属于入口层，应调用 `apps/<app>/services/` 或命令中心白名单；需要原始 SQL 的查询请下沉到 `services/mcp` 之类的服务包，遵守 `backend/scripts/check.sh` 的四层边界门禁。

## 3. 在插件中注册工具

插件工具放在 `backend/plugin/<key>/internal/mcp/`，并由插件根目录 `register.go` blank import；`bootstrap/plugin_imports.go` 只烘焙纳入主仓库管理（未被 `.gitignore` 忽略）的插件包，新增内置插件后需重新运行 `gen_plugin_imports.sh`。完整示例见插件包 `backend/plugin/madong_demo/internal/mcp/notes_count.go`：

```go
package mcp

import (
	"context"
	coremcp "madong/core/mcp"
)

type notesCountOut struct{ Count int `json:"count"` }

func init() {
	coremcp.Register[struct{}, notesCountOut](coremcp.ToolSpec{
		Name: "demo_notes_count", Title: "Demo Notes Count",
		Description: "查看示例插件 demo_notes 记录数",
		Permission: "", Source: "plugin:madong_demo", ReadOnly: true,
	}, func(ctx context.Context, _ *coremcp.CallToolRequest, _ struct{}) (*coremcp.CallToolResult, notesCountOut, error) {
		count, err := svcn.Count(ctx) // madong/plugin/madong_demo/internal/services/note
		if err != nil {
			return nil, notesCountOut{}, err
		}
		return nil, notesCountOut{Count: count}, nil
	})
}
```

在 `backend/plugin/madong_demo/register.go` 的 import 块追加 `_ "madong/plugin/madong_demo/internal/mcp"` 即可。插件只需导入 `madong/core/mcp`，不必直接依赖 MCP SDK；`tools/list` 与 `tool_catalog` 都会显示 `source=plugin:madong_demo` 的工具。

## 4. 安全约束与测试

- 所有写操作与敏感读操作必须设置 `mcp:*` 权限码，不得依赖默认匿名身份；`db_query` 仅允许单条 `SELECT`、拒绝 `;` 与写关键字、强制 `LIMIT <= 100`、表名前缀白名单（默认 `sys_`）。
- `config_read` 对 `password` / `secret` / `token` / `private_key` / `app_key` 字段递归脱敏；`admin_account_query` 不返回手机号与密码字段。
- 新增工具时在本地 `backend/tests/feature/mcp_test.go`（不随主仓库提交）补充匿名/越权/合法输入/非法输入四类断言，并运行 `bash scripts/check.sh`。

## 5. 后续方向

- 引入持久化会话存储与事件重放，支持跨请求恢复长时间工具调用。
- 为 `db_query` 增加按角色配置的表/列级白名单与审计日志。
- 增加 `resources` / `prompts` 能力及工具级速率限制。

> 提示：现有工具清单、参数与权限码见 [6.4 MCP 工具清单](tools.md)，配置项见 [6.2 配置与鉴权](configuration.md)。
