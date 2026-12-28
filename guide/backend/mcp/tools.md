# 6.4 MCP 工具清单

本节列出 Go 后端当前注册的 6 个内置 MCP 工具与插件示例工具，参数、权限码与复用入口均对应 `backend/` 真实源码。

## 1. 内置工具（6 个）

| 工具名 | 权限码 | 读写 | 输入参数 | 复用入口 |
| --- | --- | --- | --- | --- |
| `cache_clear` | `mcp:cache:clear` | 写 | 无 | `backend/apps/commands/registry/registry.go` 的 `ExecuteTarget(ctx, "cache:clear")` |
| `config_read` | `mcp:config:read` | 读 | `group?`、`code?` | `backend/apps/admin/services/config/config.go` 的 `GetByCode` / `GetByGroup` / `GetAllGrouped` |
| `admin_account_query` | `mcp:admin:query` | 读 | `keyword?`、`page?`、`limit?` | `backend/apps/admin/services/system/admin_queries.go` 的 `FindAdminOptionPage` |
| `db_query` | `mcp:db:query` | 读 | `sql` | `backend/apps/admin/services/mcp/db_query.go` 的 `Query` |
| `job_trigger` | `mcp:job:trigger` | 写 | `id` | `backend/apps/admin/services/ops/crontab.go` 的 `CrontabExecute` |
| `tool_catalog` | 匿名可见 | 读 | `keyword?` | `backend/core/mcp/registry.go` 的 `Catalog` |

全部工具的注册入口在 `backend/apps/admin/mcp/tools.go`，来源标记为 `app:admin`。

### 1.1 `cache_clear`

无需参数，调用命令中心白名单目标 `cache:clear`，清理 `menu_tree`、`menu_list`、`rule_catalog`、`permissions`、`sys_menu`、`sys_rule`、`sys_dict`、`dict_options` 及按管理员 ID 生成的缓存键。输出：`{cleared, message}`。

### 1.2 `config_read`

- `code` 非空：按 `code` + `group` 读取单个配置项；
- 仅 `group` 非空：读取该分组配置；
- 均为空：读取全部分组。

输出 `{group?, code?, value, message?}`；对 `password`、`secret`、`token`、`private_key`、`app_key` 等键递归替换为 `******`。为兼容严格校验输出 schema 的 MCP 客户端，`value` 使用显式声明的 JSON 值联合 schema（`string`/`number`/`boolean`/`object`/`array`/`null`）。

### 1.3 `admin_account_query`

分页查询启用中的管理员，支持按用户名/真实姓名模糊搜索；`page` 默认 1，`limit` 默认 20、上限 100。输出 `{total, items}`，每项仅含 `id`、`user_name`、`real_name?`、`nick_name?`，不返回手机号与密码。

### 1.4 `db_query`

- 仅允许单条 `SELECT` 语句，禁止 `;` 与 `insert/update/delete/drop/alter/truncate/create/replace/grant/revoke/lock/unlock/set/load_file/into outfile/into dumpfile` 等关键字；
- `FROM` / `JOIN` 的逻辑表名必须符合 `mcp.db_query.allowed_prefixes`（默认 `sys_`）；
- 无 `LIMIT` 时自动追加 `LIMIT 100`，已有 `LIMIT` 超过 100 时拒绝。

输出 `{total, rows, message?}`；通过 `db.From(ctx).QueryContext` 扫描动态列，字符串字段按文本返回。

> 注意：本工具属于高风险读能力，务必通过 `mcp:db:query` 权限码限制使用范围，生产部署可设置 `MADONG_MCP_ALLOW_ANONYMOUS=false` 或 `tools.db_query=false` 关闭。

### 1.5 `job_trigger`

按 `id` 触发 `sys_crontab` 中已存在的定时任务，内部经 `CrontabExecute` → `ExecuteTarget` 白名单执行并写入 `sys_crontab_log`。输出 `{crontab_id, code, log}`；任务不存在时返回 `isError=true`。

### 1.6 `tool_catalog`

按 `keyword` 不区分大小写过滤已注册工具（按名称/标题/描述），输出 `{total, tools}`，每项含 `name`、`title`、`description`、`permission`（`anonymous` / `login` / `mcp:...`）、`source`、`read_only`。该工具可直观验证应用与插件的工具注册结果。

## 2. 插件示例工具

`backend/plugin/madong_demo/internal/mcp/notes_count.go` 注册 `demo_notes_count`（匿名可读、只读、`source=plugin:madong_demo`），调用 `plugin/madong_demo/internal/services/note.Count` 统计 `demo_notes` 记录数，输出 `{count}`。它演示了插件在不修改宿主代码的前提下注册 MCP 工具的方式，见 [6.3 接入与扩展指南](roadmap.md)。当前数据库若未安装 `madong_demo`，调用会返回 `Table '...demo_notes' doesn't exist`（工具已注册并到达服务层，属插件未安装的预期结果）。

## 3. 权限与验证

- 匿名身份仅可见 `tool_catalog` 与 `demo_notes_count`；
- 内置开发密钥 `dev-editor-key-local` 或超级管理员 JWT 可访问全部 7 个工具（6 内置 + 1 插件）；
- 普通管理员 JWT 仅可见其 `mcp:*` 权限码对应的工具；
- 端到端断言位于本地 `backend/tests/feature/mcp_test.go`（不随主仓库提交），核心协议与鉴权单测位于 `backend/core/mcp/mcp_test.go`。
