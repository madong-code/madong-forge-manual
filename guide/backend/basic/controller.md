# 4.2 控制器

控制器位于 `backend/apps/admin/handlers/<resource>/`，负责解析 HTTP 请求、做必要的内联校验、调用服务层并把结果渲染为 `envelope` 响应；按资源组织的标准 CRUD 动作是 `Index`、`Show`、`Store`、`Edit`、`Update`、`Destroy`。

## 职责与边界

- 只导入 `go.laravel.com/web`、`madong/core/foundation/envelope`、必要的 `core/crud` 与服务层包。
- 不导入 `go.laravel.com/db`，不直接调用 `db.Table`；数据访问全部下沉到 `backend/apps/admin/services/<domain>/`。
- 响应统一经 `envelope.Success`、`envelope.SuccessMsg` 或 `envelope.Fail` / `envelope.FailMsg` / `envelope.FailCode` 返回，保证 `/adminapi` 的 `{"code","msg","data"}` 契约。
- 当某个操作不符合标准动词时，建立聚焦的子资源 handler 包（如 `backend/apps/admin/handlers/devtools/terminal/`），而不是在既有资源里堆自定义动词函数。

> 注意：`backend/AGENTS.md` 明确禁止表现层调用 `db.Table`；`backend/apps/admin/handlers/content/message/` 等目录同理通过 `services/content/message/` 访问数据。

## 标准 CRUD 动作

以 `backend/apps/admin/handlers/admin/admin.go` 为例，动作与 HTTP 方法、路径的对应关系如下：

| 动作 | 典型路由 | 请求读取 | 服务层调用 |
| --- | --- | --- | --- |
| `Index` | `GET /system/admin` | `crud.Index(r, opts)` 解析 `page/limit/field/order/format` 与过滤参数 | `svcsystem.AdminOptions` |
| `Show` | `GET /system/admin/{id}` | `crud.PathID(r)` 读取 `{id}` | `crud.Show(r, svcsystem.AdminOptions)` |
| `Store` | `POST /system/admin` | `crud.InputFilter(r, svcsystem.AdminWriteOptions)` | `svcsystem.AdminStore(r.Context(), data)` |
| `Edit` | 按需提供 | `r.PathValue("id")` | 服务层查询 |
| `Update` | `PUT /system/admin/{id}` | `crud.InputFilter` + `crud.PathID(r)` | `svcsystem.AdminUpdate(r.Context(), id, data)` |
| `Destroy` | `DELETE /system/admin/{id}` | `crud.DeleteIDs(r)` | `svcsystem.AdminBatchDelete(r.Context(), ids)` |

```go
// backend/apps/admin/handlers/admin/admin.go
func Store(r *web.Request) *web.Response {
	data, err := crud.InputFilter(r, svcsystem.AdminWriteOptions)
	if err != nil {
		return envelope.Fail(err)
	}

	id, err := svcsystem.AdminStore(r.Context(), data)
	if err != nil {
		return envelope.Fail(err)
	}

	return envelope.SuccessMsg("ok", map[string]any{"id": strconv.FormatInt(id, 10)})
}
```

## 请求绑定与路径参数

- `r.BindInto(&in)`：把 JSON 请求体或 multipart 表单绑定到结构体或 `map[string]any`；框架会回退请求体，因此 `crud.bodyValue` 等辅助函数可以多次调用。
- `r.PathValue("id")`：读取路由参数；`crud.PathID(r)` 将其转为 `int64`，缺失、空值或 `"0"` 返回 `0`。
- `r.URL.Query().Get(key)`：读取查询串参数，例如 `Options` 中的 `keywords`、`dept_id`、`ids`、`page`、`limit`。
- `r.Context()`：向下传递请求上下文，供 `services.From(ctx)`、JWT claims 与缓存作用域使用。

```go
// backend/apps/admin/handlers/admin/admin.go
func Options(r *web.Request) *web.Response {
	page := queryInt(r, "page", 1)
	limit := queryInt(r, "limit", 20)
	keywords := r.URL.Query().Get("keywords")
	deptID := queryInt(r, "dept_id", 0)
	ids := r.URL.Query().Get("ids")

	items, total, err := svcsystem.AdminSelector(r.Context(), keywords, int64(deptID), ids, page, limit)
	if err != nil {
		return envelope.Fail(err)
	}
	return envelope.SuccessMsg("ok", map[string]any{"items": items, "total": total})
}
```

## 响应形态

成功响应默认消息 `操作成功`；多数兼容 PHP 的端点显式传 `"ok"` 以对齐前端文案。列表使用 `envelope.List(items, total, page, limit)` 输出 `{"items","total","page","limit"}`。

> 提示：控制器中常见的 `envelope.SuccessMsg("ok", []any{})` 对应 PHP 的 `Json::success('ok', [])`，不是空响应；错误则通过 `envelope.Fail(err)` 以 HTTP 200 + `code:-1` 返回，401/403 使用 `FailCode`。

## 相关章节

- [4.3 服务层](service.md)：业务编排与数据库查询的落点。
- [4.5 参数校验](validate.md)：绑定之后的校验方式。
- [4.6 查询协议与响应封装](schema.md)：`query.Parse` 与 `envelope` 完整契约。
- [4.10 通用 CRUD](crud.md)：`crud.Index/Show/Store/Update/Destroy` 的复用方式。
