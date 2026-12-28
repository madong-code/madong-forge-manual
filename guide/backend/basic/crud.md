# 4.10 通用 CRUD

`backend/core/crud/crud.go` 与 `backend/core/crud/formats.go` 复刻 PHP `Crud` 基类，提供列表、详情、写入、状态变更、软删除恢复与四种输出格式；`backend/core/foundation/tree/tree.go` 提供通用树组装能力。

## Options[T] 与 WriteOptions

资源通过 `crud.Options[T]` 声明表、列白名单与身份提取函数，服务层导出后供控制器复用：

```go
// backend/core/crud/crud.go
type Options[T any] struct {
	Table      string
	Columns    []string
	ID         func(*T) int64
	Pid        func(*T) int64 // nil for flat resources
	Name       func(*T) string
	SoftDelete bool
	Decorate   func(ctx context.Context, rows []*T) ([]*T, error)
	PreQuery   func(q *db.Query, filters []query.Filter) (*db.Query, []query.Filter)
	ForceOrder string
}

type WriteOptions struct {
	Table   string
	Columns []string
	Keep    []string
}
```

| 字段 | 用途 |
| --- | --- |
| `Columns` | `InputFilter` 写入白名单、`SelectColumns` 字段白名单与 `query.Parse` 过滤白名单 |
| `ID` / `Pid` / `Name` | 树形与 `select` 格式的节点身份、父 ID 与显示名 |
| `SoftDelete` | 为 true 时 `Index`/`Show` 加 `WhereNull("deleted_at")`，`Destroy` 写 `deleted_at` |
| `Decorate` | 分页后加载关联（部门/岗位/角色或时间字段） |
| `PreQuery` | 在过滤前改写构建器并消费关联过滤条件（如 `dept_id`） |
| `ForceOrder` | 固定排序，忽略 `field`/`order`（如菜单按 `sort` 排序） |
| `Keep` | 写入时除模型列外保留的额外键（如 `role_id_list` 供服务层拆分） |

## 动作清单

| 函数 | 对应动作 | 关键行为 |
| --- | --- | --- |
| `Index[T](r, opts)` | `GET/POST` 列表 | 调用 `query.Parse`，`Count` 后 `ForPage`+`Get[T]`，再按 `format` 分发；树形格式未传 `limit` 时默认 `10000`，其余默认 `10` |
| `Show[T](r, opts)` | `GET /{id}` | `Find[T](ctx, PathID(r))`，`*db.NotFoundError` 转为 `envelope.FailMsg("数据未找到")` |
| `Store(r, WriteOptions)` | `POST` | `InputFilter` → `InsertGetID` → `SuccessMsg("ok", {"id": "..."})`；空数据返回 `插入失败` |
| `Update(r, WriteOptions)` | `PUT /{id}` | `InputFilter` + 路由 ID 优先（回退 body `id`），补 `updated_at`，成功返回 `[]any{}` |
| `Destroy(r, WriteOptions)` | `DELETE /{id}` 或 `DELETE` 批量 | `DeleteIDs` 取 ID 集合（空则 `删除参数不能为空`），跳过已软删行，逐条写 `deleted_at`，返回删除 ID 字符串数组 |
| `ChangeStatus(r, WriteOptions)` | `PUT /{id}/change-status` | 校验未软删行存在、删除 `id`、补 `updated_at` 后更新状态字段 |
| `Recovery(r, WriteOptions)` | 恢复软删 | `RecoveryIDs`（路由 ID 或 body `data`，忽略 `ids`），写 `deleted_at = nil` |

`Apply(q, filters)` 把 `query.Filter` 映射到 `db.Query`；`OpBetween` 解析为两个元素的字符串切片时生成严格 `WhereGt(low).WhereLt(high)`。

## InputFilter 列白名单与密码处理

```go
// backend/core/crud/crud.go
func InputFilter(r *web.Request, opts WriteOptions) (db.Values, error) {
	var body map[string]any
	if err := r.BindInto(&body); err != nil { return nil, err }
	// 仅保留 Columns 与 Keep 中的键
	// 删除空白的 created_at / updated_at
	// 若 password 非空，使用 bcrypt.GenerateFromPassword(..., bcrypt.DefaultCost) 哈希
	// 若 created_at / updated_at 缺失，填充 time.Now().Unix()
	return data, nil
}
```

`FilterMap(values, columns)` 对已解码的 map（如批量菜单写入）执行同样的列白名单与空时间戳裁剪；`StringifyJSON(v, keys...)` 将指定键的数字序列化为字符串，用于对齐 PHP Eloquent casts。

> 注意：`password` 字段只要非空就会被 bcrypt 哈希，空字符串则被删除，因此更新其他字段时不会意外清空密码。

## ID 集合与路径参数

`DeleteIDs(r)` 按「路由 ID（非 `"0"`）→ body `ids` → body `data`」顺序取值，`ParseIDList` 支持数组、逗号字符串与标量；`RecoveryIDs(r)` 只读路由 ID 或 body `data`。`PathID(r)` 读取 `r.PathValue("id")` 并转 `int64`，`routeID(r)` 额外把显式 `"0"` 视为缺失。

## 四种输出格式

`crud.Index` 的 `format` 参数（大小写不敏感，默认 `normal`）：

| format | 行数/分页 | 输出结构 |
| --- | --- | --- |
| `normal` | 正常分页 | `envelope.List`：`{"items":[...],"total":n,"page":n,"limit":n}` |
| `select` | 树形默认 limit 10000 | 扁平 `[{"label": name 或 id,"value": id 字符串}]` |
| `tree` | 树形默认 limit 10000 | 精简节点 `[{"name","value","id","pid","children"}]` |
| `table_tree` | 树形默认 limit 10000 | 保留行的全部列，附加 `id`、`pid`、`children` |

`assembleWithIDs` 用预先算好的字符串 `id`/`pid` 组装父子关系，避免 snowflake 经 JSON 往返丢失精度；叶子节点 `children` 为空数组，父节点未出现在结果集中的行作为根节点返回。

> 提示：在 `backend/apps/admin/services/admin/menus.go` 与 `backend/apps/admin/handlers/sysauth/auth.go` 中，菜单另有 `vben` / `art` / `tree` 等前端格式，`format` 参数由 `query.Parse` 透传。

## core/foundation/tree

`backend/core/foundation/tree/tree.go` 提供泛型 `Build[T](items, idOf, pidOf, attach)`：按 `pidOf` 分桶、按 `idOf` 收集已见 ID，父 ID 为空或不存在时作为根节点，保持每层输入顺序，并为每项挂上 `children`（无子节点为 nil）。用于菜单、部门、文件夹与插件菜单注入。

```go
// backend/core/foundation/tree/tree.go
func Build[T any](items []*T, idOf func(*T) string, pidOf func(*T) string, attach func(*T, []*T)) []*T
```

`crud.FormatTreeRows([]TreeRow)` 则直接把 `TreeRow{ID, Pid, Name}` 渲染为 `tree` 格式的精简节点，供角色部门范围等独立树接口使用。

## 相关章节

- [4.6 查询协议与响应封装](schema.md)：`query.Parse` 与 `envelope` 的完整定义。
- [4.2 控制器](controller.md)：控制器如何调用 `crud.Index` / `crud.Show`。
