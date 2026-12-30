# 5.5 SSE 流式响应

`backend/core/foundation/sse/sse.go` 定义 SSE 线格式，供插件安装/卸载、安装向导与 Web 终端等长连接场景推送进度与结果；`backend/apps/admin/routes.go` 为这些路由统一设置 `.Timeout(0)`。

## 帧格式与 Payload

每一帧为 `id: ...\nevent: ...\ndata: ...\n\n`，以空行结束；`id` 与 `event: <name>` 使用事件名对应的 UUID，`data` 是 JSON 对象：

```go
// backend/core/foundation/sse/sse.go
type Payload struct {
	Data   any            `json:"data"`
	Event  string         `json:"event"`
	UUID   string         `json:"uuid"`
	Extend map[string]any `json:"extend"`
	Key    any            `json:"key"`
	Date   string         `json:"date"` // "2006-01-02 15:04:05"
}
```

`Event.Frame()` 将 `Payload` 序列化并渲染成帧；若 JSON 编码失败则回退为 `{"error":"JSON encode error"}`。未传 `id` 时由 `newEvent` 生成 `uuid.NewString()`。

```text
id: 9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d
event: progress
data: {"data":{"status":"progress","message":"连接成功","progress":5,"data":{"stage":"connected"}},"event":"progress","uuid":"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d","extend":null,"key":null,"date":"2026-12-28 10:00:00"}

```

## 事件类型

| 事件 | 构造函数 | `data` 内容 | 前端语义 |
| --- | --- | --- | --- |
| `progress` | `Progress(message, progress, data, id, extend, key)` | `status:"progress"`、`message`、`progress`、`data` | 百分比步骤，保持连接 |
| `completed` | `Completed(message, data, id, extend, key)` | `status:"completed"`、`message`、`data` | 操作成功结束 |
| `error` | `Error(message, data, id, extend, key)` | `status:"error"`、`message`、`data`、`error_type:"connection"` | 连接级失败，前端关闭流 |
| `runtime_error` | `RuntimeError(message, data, id, extend, key)` | `status:"error"`、`message`、`data`、`error_type:"runtime"` | 运行期失败，不关闭连接 |
| `warning` | `Warning(message, data, id, extend, key)` | `status:"warning"`、`message`、`data` | 可恢复警告 |
| `heartbeat` | `Heartbeat(id)` | `status:"heartbeat"`、`message:"keep alive"` | 保活 |
| `retry` | `Retry(retryMs, id)` | `status:"retry"`、`retry_ms` | 重连提示 |

共用契约前端通过 `parseEvent(event.data)` 读取上述 JSON 结构，再按 `event` 与 `data.status` 分支处理。

## Writer

`Writer` 包装 `http.ResponseWriter` 与 `http.Flusher`：

```go
// backend/core/foundation/sse/sse.go
func NewWriter(w http.ResponseWriter) *Writer {
	header := w.Header()
	header.Set("Content-Type", "text/event-stream")
	header.Set("Cache-Control", "no-cache")
	header.Set("Connection", "keep-alive")
	header.Set("Access-Control-Allow-Origin", "*")
	header.Set("Access-Control-Allow-Headers", "X-Requested-With, Content-Type")
	header.Set("Access-Control-Allow-Methods", "GET, POST, OPTIONS")
	return &Writer{w: w, flusher: w.(http.Flusher)}
}
```

`Send(event Event)` 写入 `event.Frame()` 并立即 `Flush()`；`Retry(retryMs int)` 额外输出裸 `retry: <ms>` 行与 payload 帧后刷新。

> 注意：`NewWriter` 断言 `w.(http.Flusher)`，仅适用于支持刷新的 HTTP 响应器；业务 handler 目前多通过框架的 `web.EventStream` 发送 `web.Event{Name, Data, ID}`，由 `web.EventStream{WithoutEndEvent: true}` 控制是否追加结束事件。

## 长连接路由与令牌传递

SSE 端点必须关闭框架超时，否则长流会被取消：

- `backend/apps/admin/routes.go`：`/plugin/{rest...}`、`/terminal`、`/terminal/{rest...}` 与末尾 `/{rest...}` 通配均调用 `.Timeout(0)`。
- `backend/apps/api/routes/dispatch.go`：`/api/{rest...}` 同样使用 `.Timeout(0)`。
- `backend/apps/shared/middleware/auth.go`：`JWTAuth` 优先 `r.BearerToken()`，为空时回退 `r.URL.Query().Get("token")` 并去掉 `"Bearer "` 前缀，因此 `EventSource` 可传 `?token=Bearer%20<access_token>`。

实际使用点：

| 场景 | 源码 | 事件使用 |
| --- | --- | --- |
| Web 终端 | `backend/apps/admin/handlers/devtools/terminal/terminal.go` | `Progress`（connected/before/output/after）、`Error`、`Completed` |
| 插件安装/卸载 | `backend/apps/admin/handlers/plugin/install.go`、`backend/apps/admin/handlers/plugin/batch.go` | 通过 `commandSender` / `sendEvent` 转发 `core/plugin` 引擎的 `sse.Event` |
| 安装向导 | `backend/apps/install/handlers/install/install.go` | 将 `sse.Event.Payload` 作为 `web.Event.Data` 输出 |

## 相关章节

- [5.4 Web 终端](terminal.md)：`GET /terminal` 的事件序列。
- [4.7 认证与权限](../basic/permission.md)：`?token=` 与 JWTAuth。
- [4.9 路由与分发](../basic/route.md)：`.Timeout(0)` 的挂载位置。
