# 6.2 预留配置与菜单

本节列出 Go 后端中与 MCP 相关的全部「预留」静态数据。它们均来自 PHP 版移植时保留的种子配置与中间件白名单，**没有任何一项对应 Go 路由或处理器**。

## 1. 隐藏菜单：code=mcp / path=/mcp

`backend/database/seeders/data/menu/admin.json` 末尾的目录节点：

```json
{
  "app": "admin",
  "title": "MCP 管理",
  "code": "mcp",
  "level": null,
  "type": 1,
  "sort": 9999,
  "path": "/mcp",
  "component": null,
  "icon": "ant-design:api-outlined",
  "is_show": 0,
  "is_link": 0,
  "enabled": 1,
  "methods": "GET",
  "children": []
}
```

| 字段 | 值 | 含义 |
| --- | --- | --- |
| `code` | `mcp` | 菜单与权限索引键 |
| `path` | `/mcp` | 菜单路径（仅前端路由语义，无后端路由） |
| `type` | `1` | 目录 |
| `is_show` | `0` | 隐藏菜单，不在后台导航显示 |
| `sort` | `9999` | 排序靠后 |
| `enabled` | `1` | 种子中启用，但无实现 |

该菜单由 `backend/database/seeders/menus.go` 写入 `sys_menu`，也可由 `backend/database/seeders/menu_sync.go` 的 `SyncMenus` 按 `--sync` / `--full` 两种模式同步。

## 2. 五个 MCP 权限码

`backend/database/seeders/data/menu/admin.json` 中 `mcp` 节点的 `children` 均为 `type: 3`、`is_show: 0`、`enabled: 1` 的操作项：

| code | title | methods | 对应 PHP 版工具参考（未移植） |
| --- | --- | --- | --- |
| `mcp:cache:clear` | 清理缓存（MCP） | POST | `.ref/madong-admin/core/communication/mcp/tool/ops/CacheClearTool.php` |
| `mcp:db:query` | 数据库查询（MCP） | GET | `.ref/madong-admin/core/communication/mcp/tool/ci/DbQueryTool.php` |
| `mcp:job:trigger` | 触发定时任务（MCP） | POST | `.ref/madong-admin/core/communication/mcp/tool/ci/JobTriggerTool.php` |
| `mcp:config:read` | 配置读取（MCP） | GET | `.ref/madong-admin/core/communication/mcp/tool/system/ConfigReadTool.php` |
| `mcp:admin:query` | 管理员查询（MCP） | GET | `.ref/madong-admin/core/communication/mcp/tool/system/AdminAccountQueryTool.php` |

> 注意：`backend/database/seeders/data/permissions.json` 目前是 203 个权限码的扁平数组，**并未包含上述 `mcp:*` 条目**；`.qoder/perms.txt` 中同样没有 `mcp:*`。因此这 5 个编码在 Go 版中只是菜单种子 code，并未进入独立权限码清单。

相关快照文件：`backend/tests/fixtures/golden/get_responses.json` 保留了这些菜单与权限项的响应快照。

## 3. CORS 白名单中的 mcp/*

`backend/apps/shared/middleware/middleware.go`：

```go
func Register(m *laravel.Middleware, cfg *config.Config) {
	m.Global = append(m.Global, Lang{})
	m.Replace(middleware.HandleCORS{
		Paths:            []string{"adminapi/*", "upload/*", "install/*", "mcp/*"},
		AllowedOrigins:   []string{"*"},
		AllowedMethods:   []string{"GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"},
		AllowedHeaders:   []string{"Authorization", "Content-Type", "Accept-Language", "X-Tenant-Id", "X-Requested-With"},
		ExposedHeaders:   []string{"Authorization"},
		AllowCredentials: false,
		MaxAge:           time.Hour,
	})
}
```

`mcp/*` 与 `adminapi/*`、`upload/*`、`install/*` 并列，仅用于跨域中间件匹配。

## 4. 项目配置中没有 MCP 配置段

`backend/config/app.json` 只定义了 `plugin`、`lang`、`upload` 三组配置：

```json
{
  "plugin": {
    "mode": "auto",
    "root": "plugin",
    "runtime": "storage/plugin",
    "admin_template": "template/admin/src/plugin",
    "web_template": "template/web/app/plugin"
  },
  "lang": { "...": "..." },
  "upload": { "root": "storage/app/public" }
}
```

`backend/config/config.go` 对应的 `Config` 结构体只有 `Plugin`、`Lang`、`Upload`、`BasePath` 四个字段；支持 `config.local.json` 覆盖与 `MADONG_*` 环境变量覆盖（`MADONG_PLUGIN_MODE`、`MADONG_LANG_DEFAULT` 等），**没有 MCP 开关或端点配置项**。

## 5. 路由核对结论

| 路由文件 | 是否出现 MCP 路由 |
| --- | --- |
| `backend/apps/admin/routes.go` | 否 |
| `backend/apps/api/routes.go` | 否 |
| `backend/apps/install/routes.go` | 否 |
| `backend/apps/admin/plugin_routes.go` | 否（仅挂载 `coreplugin.RoutesFor(coreplugin.GroupAdmin)`） |
| `backend/apps/api/plugin_routes.go` | 否（仅挂载 `coreplugin.RoutesFor(coreplugin.GroupAPI)`） |
| `backend/apps/admin/dispatch.go` | 否（按 PHP 权限扫描生成的业务分发表） |

> 提示：以上三类预留数据（隐藏菜单、权限码、CORS 白名单）均无对应路由，不应在客户端或文档中当作可调用的 MCP 能力使用。现状总览见 [6.1 MCP 工具现状](index.md)，后续接入方向见 [6.3 接入规划](roadmap.md)。
