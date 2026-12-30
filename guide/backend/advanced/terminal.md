# 5.4 Web 终端

Web 终端位于 `backend/apps/admin/handlers/devtools/terminal/` 与 `backend/apps/admin/services/devtools/terminal/`，使用 `sys_config` 中的固定 argv 白名单执行命令，并通过 SSE 实时推送输出；用户输入永远不进入 shell。

## 端点与权限

`backend/apps/admin/routes.go` 注册 `GET /terminal` 与 `Match("GET","POST","PUT","DELETE", "/terminal/{rest...}")` 并加 `.Timeout(0)`；`backend/apps/admin/handlers/devtools/terminal/dispatch.go` 按 `domainTargets` 分发：

| 方法 | 路径 | 权限码 | 处理器 |
| --- | --- | --- | --- |
| `GET` | `/terminal` | `terminal:exec` | `Index`（SSE 事件流，需 `?command=<key>&uuid=<uuid>`） |
| `POST` | `/terminal/execute` | `terminal:exec` | `Execute`（返回 JSON 结果） |
| `GET` | `/terminal/commands` | `terminal:config:commands` | `Commands`（分组命令目录） |
| `GET` | `/terminal/config` | `terminal:config:read` | `Config` |
| `POST` / `PUT` | `/terminal/config` | `terminal:config:update` | `SaveConfig` |

`Exec` 与 `UpdateConfig` 保留兼容方法名别名。

## sys_config 固定 argv 白名单

`backend/apps/admin/services/devtools/terminal/terminal.go` 中 `catalog = buildCatalog()` 定义 13 个固定命令键，按 `commandGroups` 分 4 组展示：

| 分组 | 命令键与固定 argv |
| --- | --- |
| `test` | `check.go`: `go version`；`check.node`: `node --version`；`check.npm`: `npm --version`；`check.pnpm`: `pnpm --version` |
| `install` | `install.server`: `go mod download`；`install.admin`: `pmTemplates[pm]["install"]`（如 `pnpm install`） |
| `build` | `build.server`: `go build ./...`；`build.admin`: `pmTemplates[pm]["build"]`（如 `pnpm run build:integrated`） |
| `custom` | `custom.test`: `echo Hello, World!`（Windows 为 `cmd /c echo Hello, World!`）；`custom.list-files`: `dir` 或 `ls -la`；`migrate.status`: `go run . migrate:status`；`cache.clear`: `go run . cache:clear`；`lang.check`: `go run . madong:lang:check` |

工作目录由 `Cwd` 模板解析：`{backend_root}` 为 `config.From(r).App.BasePath` 或 `os.Getwd()`，`{project_root}` 为其父目录；`install.admin` 与 `build.admin` 指向 `{project_root}/template/admin`。

`backend/config/terminal.json` 中 `build.admin` 声明了 `publish_dist`：构建成功后，终端服务用纯 Go 文件复制把 `{project_root}/template/admin/dist` 替换为 `{backend_root}/public/admin`（对齐 PHP 版本构建后复制到 `public/*` 的行为），并在输出末尾打印「已同步构建产物到 ...」；若 dist 缺失或无 `index.html` 则命令判失败，无需手工复制或重启服务。

配置持久化在 `sys_config` 的 `group_code="terminal"`、`code="config"` 行，`defaultConfig()` 中 `Enabled: true`、`NpmPackageManager: "pnpm"`、`Timeout: 300`、`Whitelist` 为 catalog 全部键。`SaveConfig` 只允许把 catalog 中存在的键写入 `Whitelist`，`npm_package_manager` 必须在 `pmTemplates`（`npm`/`cnpm`/`pnpm`/`yarn`）内，因此配置写入无法授权新命令。非法键触发整表重置为默认白名单。

## 5 分钟 execTimeout 与无 shell 插值

```go
// backend/apps/admin/services/devtools/terminal/terminal.go
const execTimeout = 5 * time.Minute
```

`Resolve` 校验 `cfg.Enabled`、基础命令键（含 `.npm`/`.pnpm`/`.cnpm`/`.yarn` 后缀剥离）、白名单、工作目录存在性，超时取 `cfg.Timeout` 秒，但大于 `execTimeout` 或非正数时一律回退 5 分钟。`ExecuteResolved` 使用 `exec.CommandContext(runCtx, resolved.Args[0], resolved.Args[1:]...)` 直接执行固定 argv，不经过 `sh -c` / `cmd /c`（除 `custom.test` 在 Windows 的既有固定 argv 外），用户提交的字符串仅作为目录键查询，不存在命令插值。

输出总量截断为 16000 字符，`ExecResult` 包含 `success`、`message`、`exitCode`、`output`。

> 提示：`POST /terminal/execute` 读取 `command_key`（回退 `command`）和 `session_uuid`，失败时也以 `envelope.SuccessMsg` 返回 `success:false` 与 `exitCode:1` 的结果对象。

## GET /terminal 的 SSE 流式执行

`Index` 返回 `web.EventStream{WithoutEndEvent: true}`，`sendEvent` 把 `sse.Event.Payload` 序列化为 `event.data`：

1. 缺少 `command` 或 `uuid`：`sse.Error("参数错误：缺少command或uuid参数", ...)`。
2. `sse.Progress("连接成功", 5, {"stage":"connected"})`，前端据此把任务从连接中切换为执行中。
3. `Resolve` 失败：`sse.Error("执行失败：...")`；否则 `sse.Progress(resolved.Display, 10, {"stage":"before","command":...})`。
4. 执行过程中每个 stdout/stderr 块触发 `sink`，发出 `sse.Progress(chunk, min(90, 15+chunks*2), {"stage":"output"})`。
5. `sse.Progress("退出代码: <n>", 95, {"stage":"after","exitCode":n})`。
6. `sse.Completed("Success" 或 "执行失败，退出代码: <n>", {"success","exitCode","command"})`。

事件帧格式与事件类型见 [5.5 SSE 流式响应](sse.md)；`JWTAuth` 支持 `?token=Bearer%20...` 以便浏览器 `EventSource` 携带令牌。

## 相关章节

- [5.5 SSE 流式响应](sse.md)：帧格式与 `Writer`。
- [5.2 命令行](command.md)：命令中心与 Web 终端目录的区别。
- [4.9 路由与分发](../basic/route.md)：`.Timeout(0)` 长连接路由。
