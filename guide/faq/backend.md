# 11.2 后端问题

本节列出 `madong-forge` 后端开发与运行中常见的真实问题，逐项给出源码依据、现象原因与处理方式。部署与运维相关问题见 [11.3 部署问题](deploy.md)。

## JWT_SECRET 未配置导致启动 panic

**现象**：服务启动或首次签发 token 时 panic，输出：

```text
jwt: JWT_SECRET is empty; refusing to sign tokens with a blank secret
```

**原因**：`backend/core/foundation/jwt/jwt.go` 的 `NewManager` 对空白密钥直接 `panic`。`backend/.env` 中 `JWT_SECRET` 必须由部署环境或安装向导写入；`backend/apps/install/services/install/env.go` 的 `ensureJWTSecret` 还要求长度不少于 32 且不含 `please-change` 占位符才保留原值。

**处理**：

```bash
cd backend
# 查看当前密钥（仅打印，不改写 .env）
go run . jwt:secret --print
# 生成或轮换 .env 中的 JWT_SECRET
go run . jwt:secret --rotate
```

也可在容器/进程环境中直接提供 `JWT_SECRET`，生产务必使用与开发环境不同的随机值，详见 [10.2 后端部署与二进制构建](../deploy/backend.md)。

> 注意：轮换 `JWT_SECRET` 会使已有 token 签名校验失败，用户需重新登录。

## 雪花 ID 精度与 envelope 字符串化

**现象**：`/adminapi` 返回的 `id`、`dept_id` 等字段是字符串（例如 `"1930000000000000001"`），而不是 JSON 数字；前端JS 中如果按数字直接运算可能丢失精度。

**原因**：`backend/core/foundation/snowflake/snowflake.go` 生成的 64 位时间有序 ID 在百年内保持 19 位十进制数字，超过 JavaScript `Number.MAX_SAFE_INTEGER`（`2^53 - 1`）。`backend/core/foundation/envelope/envelope.go` 的 `normalize` / `convert` 会把 `data` 中**长度超过 15 位且不含小数点或指数符号**的 `json.Number` 转为字符串，键名保持不变。

**契约**：

| 项目 | 约定 |
| --- | --- |
| 成功响应 | HTTP 200 `{"code":0,"msg":"操作成功","data":...}`（`envelope.Success` / `SuccessMsg`） |
| 失败响应 | HTTP 200 `{"code":-1,"msg":"..."}`（`envelope.Fail` / `FailMsg`）或带 401/403 状态的 `FailCode` |
| 分页列表 | `data` 为 `{"items":[...],"total":n,"page":n,"limit":n}`（`envelope.List`） |
| 长数字 | 超过 15 位的纯整数 JSON 数字序列化为字符串 |

**处理**：前端按字符串保存并传递雪花 ID，不要 `parseInt` / `Number()` 后再回传；JWT 的 `Claims.ID` 本身也是用户雪花 ID 的字符串形式（`backend/core/foundation/jwt/jwt.go`）。

## 权限码缓存 5 分钟

**现象**：修改了角色菜单或管理员权限后，接口在一段时间内仍按旧权限判定 401/403 或菜单不刷新。

**原因**：`backend/apps/admin/services/admin/auth.go` 的 `PermissionCodes` 将权限码集合缓存在 `perm_codes_<adminID>`，TTL 为 `5*time.Minute`。`backend/apps/shared/middleware/auth.go` 的 `Permission` 中间件直接读取该集合判断 `sys_menu.code`；`AdminPayload` 另有 `admin_user_<adminID>` 缓存（1 小时）。

**处理**：

- 正常路径下，菜单更新（`backend/apps/admin/services/system/menu.go` 的 `syncMenuPermissionCache`）与角色/个人信息变更（`ClearAdminCache`）会主动删除相关缓存键。
- 若通过 SQL 直接改库或需要立即生效，执行缓存清理命令（来自 `backend/apps/commands/maintenance/maintenance.go`）：

```bash
cd backend
go run . cache:clear
```

该命令清理 `menu_tree`、`menu_list`、`rule_catalog`、`permissions`、`sys_menu`、`sys_rule`、`sys_dict`、`dict_options` 以及所有管理员的 `admin_user_<id>`、`perm_codes_<id>`。

## 接口返回 401/403

**现象**：调用 `/adminapi/*` 返回 HTTP 401 或 403，响应体 `code` 为 `401` 或 `403`。

**原因与排查**：`backend/apps/shared/middleware/auth.go` 定义了两道中间件：

| 中间件 | 触发条件 | 响应 |
| --- | --- | --- |
| `JWTAuth` | 缺少 Bearer token（SSE 可用 `?token=`）、token 解析失败、过期、不在 JTI 注册表、已入黑名单或 token 类型不是 `access` | `envelope.FailCode(401, "请先登录" / err.Error())` |
| `Permission` | 上下文中无 `jwt.UserID`、管理员不存在、权限码集合不含所需 code（超管 `IsSuper == 1` 直接放行） | `401` 或 `envelope.FailCode(403, "无权限访问")` |

排查顺序：

1. 检查请求头是否为 `Authorization: Bearer <access_token>`；SSE 的 `EventSource` 无法设置自定义请求头，改用 `?token=Bearer%20...`。
2. 确认使用的是 `access_token` 而非 `refresh_token`，且未过期（`JWT_ACCESS_TTL`）、未退出登录或被踢下线（`Manager.Logout` / `Kickout` 会把 JTI 写入黑名单）。
3. 确认 `JWT_SECRET` 未轮换，且缓存存储（`CACHE_STORE`）可用——JTI 注册表与黑名单依赖框架缓存。
4. 403 时核对管理员角色对应的 `sys_role_menu → sys_menu.code`，并参考上一节清理 `perm_codes_<id>` 缓存。

## 安装向导 install.lock

**现象**：访问 `/install` 时提示「系统已安装，请勿重复安装」，或 `/install/check` 返回 `{"installed":true,"install_time":...}`。

**原因**：`backend/apps/install/services/install/doc.go` 的 `IsInstalled()` 综合判断 `APP_INSTALLED` / `APP_ALLOW_INSTALL` 环境变量与锁文件；锁文件优先为应用根目录（优先 `APP_BASE_PATH`，默认 `.`）下的 `storage/install.lock` 普通文件，同时兼容旧版根目录 `install.lock`，防止重复迁移与播种。`backend/apps/install/services/install/agreement.go` 的 `Check()` 与 `install.go` 的 `Run()` 都据此锁定安装流程；安装完成时由 `WriteLock(installTime)` 写入 `storage/install.lock` 的安装时间。`backend/.gitignore` 仅忽略 `storage/install.lock`；旧版根目录锁已不再加入忽略规则。

**处理**：

- 已安装环境不要删除锁文件；需要重新初始化时，请同时评估数据库状态与 `.env` 配置，再按运维流程处理。
- 二进制根目录只读时可用 `APP_INSTALLED=true` 声明已安装（不返回 `install_time`）；需要重装时设 `APP_ALLOW_INSTALL=true`，优先级高于锁文件与 `APP_INSTALLED`。
- 旧版根目录标记曾备份为 `backend/install.lock.goldenbak`（内容为安装时间）；`storage/install.lock` 与根目录旧锁都不存在且未设 `APP_INSTALLED=true` 时，安装向导进入未安装状态。
- 若进程工作目录不是应用根目录，设置 `APP_BASE_PATH` 让 `basePath()` 指向包含 `.env` 与 `storage/` 的目录。

## 插件 Windows 无法 dlopen 故编译期注册

**现象**：新增插件的 Go 代码后，直接替换 `plugin/<key>/` 目录或运行中的二进制并不加载新的路由与命令；必须重新生成 `backend/bootstrap/plugin_imports.go` 并重新构建二进制。

**原因**：`backend/core/plugin/extensions.go` 的注释明确说明采用 gfast boot/register + mounter 编译期注册模式，因为「Windows cannot dlopen Go plugins」。插件注册流程为：

1. `backend/scripts/gen_plugin_imports.sh` 扫描 `plugin/` Go 子模块，找出同时含 `config/info.json`（兼容 `config/plugin.json`） 与 `register.go` 的包。
2. 生成 `backend/bootstrap/plugin_imports.go`，对每个插件写入 `_ "madong/plugin/<key>"` 空导入，并在 `init()` 中调用 `coreplugin.MarkBaked(...)`。
3. `backend/bootstrap/app.go` 的 `Options()` 调用 `ApplyPluginExtensions()`，把 `plugin.Collected()` 中的枚举、翻译与命令挂载到应用；插件路由由 `apps/admin` 挂载在 catch-all 之前。

**处理**：

```bash
cd backend
bash scripts/gen_plugin_imports.sh
bash scripts/build-binary.sh
```

> 提示：`backend/scripts/check.sh` 会用 `bash scripts/gen_plugin_imports.sh --check` 校验生成文件是否最新；提交前务必同步。二进制模式下还需把插件 Vue 页面烘焙进 `public/admin`，详见 [10.2 后端部署与二进制构建](../deploy/backend.md)。

## MCP 端点返回 404 或 401

**现象**：请求 `POST /mcp` 返回 404（或 401/403），MCP 客户端无法连接。

**原因**：
- 404：`backend/config/mcp.json` 或 `config.local.json` 中 `mcp.enable=false`，或环境变量 `MADONG_MCP_ENABLE=false`；也可能是 `mcp.endpoint` 改成了其他路径。
- 401：`mcp.auth.allow_anonymous=false` 且未提供有效的 `X-Mcp-Api-Key` 或 Bearer JWT。
- 403：请求未走豁免 CSRF 的中间件配置（确认 `backend/apps/shared/middleware/middleware.go` 的 `ValidateCSRFToken.Except` 与当前 `endpoint` 一致）。

**处理**：确认配置为 `enable=true` 并携带 `X-Mcp-Api-Key: dev-editor-key-local`（本地开发）或管理员 Bearer JWT；详见 [6.2 配置与鉴权](../backend/mcp/configuration.md) 与 [6.1 MCP 工具现状](../backend/mcp/index.md)。

**补充排查**：
- 客户端显示已连接但 `fetched 0 tools`（如报 `outputSchema.properties.value: Invalid input`）：通常是运行中的 `madong.exe` 早于 `core/mcp` 构建，或工具输出包含未显式声明的 `any` 字段。重新执行 `GOWORK=off go build -o madong.exe .` 并重启服务；自定义工具含 `any` 返回值时按 [6.3 接入与扩展指南](../backend/mcp/roadmap.md) 设置 `ToolSpec.OutputSchema`。
- 调用 `demo_notes_count` 报 `Table '...demo_notes' doesn't exist`：说明工具注册正常但示例插件未安装到当前数据库，安装 `madong_demo` 后即可返回计数。

## 队列/事件仅预留

**现象**：`QUEUE_CONNECTION=database` 且存在 `jobs` 表，但业务里没有异步任务执行；事件监听器也不触发。

**原因**：`backend/apps/admin/jobs/jobs.go` 为 `var All = []any{}`，`backend/apps/admin/listeners/listeners.go` 为 `var All = []laravel.Listener{}`，`backend/apps/admin/events/` 目录为空；`backend/apps/admin/admin.go` 仍通过 `app.Listeners(listeners.All...)` 与 `app.Jobs(jobs.All...)` 挂载，属于结构预留。框架侧的队列命令（`queue:work`、`queue:restart` 等）与迁移（`queue.CreateTables` 建 `jobs` / `failed_jobs` 等表）可用，但当前应用尚未注册任何 job 或 listener。

**处理**：业务确实需要异步任务时，按 `backend/.agents/skills/queues-and-workflows/SKILL.md` 编写 job/listener 并登记到对应 `All` 切片，再通过 `backend/scripts/check.sh` 验证；调度任务另由 `backend/apps/commands/schedule.go` 读取 `sys_crontab` 执行，详见 [10.5 进程守护与定时任务](../deploy/supervisor.md)。

## 相关阅读

- [11.1 FAQ 总览](index.md)
- [11.3 部署问题](deploy.md)
- [9.3 使用方式](../skills/usage.md)
- [12.1 版本记录](../changelog/index.md)
