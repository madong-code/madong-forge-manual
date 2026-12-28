# 4.6 查询协议与响应封装

`backend/core/foundation/query/query.go` 定义所有后台列表接口共享的查询协议，`backend/core/foundation/envelope/envelope.go` 定义 `/adminapi` 的响应封装与雪花 ID 字符串化规则，二者共同对齐 PHP 版 `QueryBuilderHelper` 与 `Json`。

## 查询协议：Parse / Params / Filter

`query.Parse(r *web.Request, allowed []string) Params` 从查询串读取参数，并在非 GET/HEAD 请求时补充读取 JSON 体中同名键（查询串优先）；`allowed` 为可排序/可过滤列白名单，空值跳过。

```go
// backend/core/foundation/query/query.go
type Operator string
const (
	OpEq Operator = "EQ"
	OpLike Operator = "LIKE"
	OpIn Operator = "IN"
	OpGt Operator = "GT"
	OpGte Operator = "GTE"
	OpLt Operator = "LT"
	OpLte Operator = "LTE"
	OpNe Operator = "NE"
	OpBetween Operator = "BETWEEN"
)

type Filter struct {
	Field string
	Op    Operator
	Value any
}

type Params struct {
	Page      int
	Limit     int
	SortField string
	SortOrder string // asc / desc
	Format    string // passthrough (menu formatting: vben/art/tree)
	Filters   []Filter
}
```

默认值：`Page: 1`、`Limit: 10`、`SortOrder: "asc"`。

### 保留参数

| 参数 | 别名 | 含义 |
| --- | --- | --- |
| `page` | - | 页码，非正数回退 `1` |
| `limit` | - | 每页条数，非正数回退 `10`；`crud.Index` 中树形格式未显式传时默认 `10000` |
| `field` | `orderby`、`sort` | 排序字段（列表展示时还需通过 `crud.SelectColumns` 列白名单） |
| `order` | `orderdirection` | `asc` / `desc` |
| `format` | - | 透传给格式分发，如 `normal`、`tree`、`table_tree`、`select`，菜单侧为 `vben`/`art`/`tree` |

### 过滤写法：OPERATOR_field 与 op: 前缀

| 写法 | 解析结果 | 说明 |
| --- | --- | --- |
| `user_name=admin` | `Field=user_name, Op=OpEq, Value="admin"` | 默认等值 |
| `LIKE_user_name=ad` | `OpLike`，值包装为 `"%ad%"` | 键前缀 |
| `IN_status=1,2` | `OpIn`，值拆分为 `[]string{"1","2"}` | 键前缀，逗号分隔 |
| `BETWEEN_created_at=1,100` | `OpBetween`，值拆分为 `[]string` | `crud.Apply` 转换为严格 `> low AND < high` |
| `GT_`、`GTE_`、`LT_`、`LTE_`、`NE_` | 对应比较运算符 | 键前缀 |
| `age=gt:30` | `Field=age, Op=OpGt, Value="30"` | 值前缀优先于键前缀 |
| `like:`、`in:`、`between:`、`eq:`、`ne:`、`gte:`、`lte:`、`lt:` | 对应运算符 | 值前缀集合 |

`parseFilter` 会检测同一字段的运算符冲突：若同一 `field` 先后出现不同运算符，后一条被丢弃；空值（nil、空白字符串、空数组）一律跳过。解析后的 `[]query.Filter` 由 `crud.Apply(q, filters)` 映射成 `db.Query` 的 `WhereEq` / `WhereLike` / `WhereIn` 等条件。

```text
GET /adminapi/system/admin?LIKE_user_name=zhang&IN_enabled=1,2&field=created_at&order=desc&page=1&limit=20
```

## 响应封装：envelope

| 函数 | 输出 | HTTP 状态 |
| --- | --- | --- |
| `Success(data)` | `{"code":0,"msg":"操作成功","data":...}`（data 为 nil 时不带 `data` 键） | 200 |
| `SuccessMsg(msg, data)` | `{"code":0,"msg":msg,"data":...}` | 200 |
| `Fail(err)` | `{"code":-1,"msg":err.Error() 或 "操作失败"}` | 200 |
| `FailMsg(msg)` | `{"code":-1,"msg":msg}` | 200 |
| `FailCode(code, msg)` | 自定义业务码；`code <= 0` 纠正为 `-1`；`401`/`403` 同时设置 HTTP 状态 | 200 / 401 / 403 |
| `List(items, total, page, limit)` | `{"code":0,"msg":"操作成功","data":{"items":[...],"total":n,"page":n,"limit":n}}` | 200 |

常量：`CodeSuccess = 0`、`CodeFail = -1`、`CodeUnauthorized = 401`、`CodeForbidden = 403`、`MsgSuccess = "操作成功"`、`MsgFail = "操作失败"`。

> 提示：401/403 除了业务码还设置对应 HTTP 状态，以便前端刷新令牌或登出流程识别；普通业务失败沿用 PHP `Json::fail` 的 HTTP 200 + `code:-1` 约定。

## 雪花 ID 字符串化

`envelope.normalize` 先对 `data` 做 `json.Marshal`，再用 `json.Decoder.UseNumber()` 解析，递归把**长度大于 15 位且不含小数点或指数符号**的 JSON 数字转为字符串，避免 19 位雪花 ID 在 JavaScript `Number` 中丢失精度；键名保持不变，对应 PHP 的 `Json::convertLongNumbersToString`。

```go
// backend/core/foundation/envelope/envelope.go
case json.Number:
	text := value.String()
	if len(text) > 15 && !strings.ContainsAny(text, ".eE") {
		return text
	}
	return value
```

> 注意：小于等于 15 位的数字（包括种子数据中的小 ID）在 `envelope` 层仍保持数字；需要强制字符串化时应使用 `crud.StringifyJSON`，例如 `backend/apps/admin/services/files/files.go` 的 `UploadRow.MarshalJSON` 对 `id`、`created_by`、`object_id`、`updated_by` 显式转字符串。

## 相关章节

- [4.5 参数校验](validate.md)：绑定与白名单的其余入口。
- [4.10 通用 CRUD](crud.md)：`query.Parse` 与 `envelope.List` 的调用方。
- [4.7 认证与权限](permission.md)：401/403 的产生位置。
