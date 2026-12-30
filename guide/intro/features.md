# 1.5 核心特性

本节概括 `backend` 的主要能力：四层分层、通用 CRUD、JWT 与 RBAC 权限、插件化、SSE、国际化、命令中心及基础构件，并给出每项能力对应的真实源码位置。

## 四层分层与质量门禁

后端以应用分组划分四层，边界由 `backend/scripts/check.sh` 强制检查：

| 层 | 位置 | 约束 |
| --- | --- | --- |
| 入口 | `bootstrap/app.go`、`apps/<app>/routes.go`、`web.go`、`dispatch.go`、`apps/shared/middleware/` | 路由注册、全局/分组中间件、SPA 与静态资源 |
| 表现 | `apps/<app>/handlers/<resource>/` | 参数解析、`envelope` 响应；禁止 `go.laravel.com/db` 与 `db.Table` |
| 应用/领域 | `apps/<app>/services/<domain>/` | 业务编排与数据库查询；禁止 `go.laravel.com/web` 与 `handlers/` |
| 数据与基础设施 | `apps/shared/models/`、`apps/shared/enum/`、`database/`、`core/`、`config/`、`lang/` | 行模型、枚举、迁移种子与公共构件 |

`commands/`、`jobs/`、`listeners/` 作为平行入口直接调用 `services/`，不经过 HTTP handlers。详见 [2.2 架构概览](../getting-started/architecture.md)。

## 通用 CRUD

`backend/core/crud/crud.go` 与 `core/crud/formats.go` 提供通用列表与写入协议：

| 能力 | 实现要点 |
| --- | --- |
| `Options[T]` | 描述表名、字段白名单 `Columns`、主键/父键/名称取值函数、`SoftDelete`、`Decorate`、`PreQuery`、`ForceOrder` |
| `Index[T]` | 支持 `normal`（`{items,total,page,limit}`）、`select`、`tree`、`table_tree` 四种输出格式；树形格式默认 `limit=10000`，普通格式默认 `limit=10` |
| 查询过滤 | `core/foundation/query` 解析 `OPERATOR_` 过滤协议，`crud.Apply` 映射到 `WhereEq/WhereNe/WhereGt/WhereGe/WhereLt/WhereLe/WhereLike/WhereIn/WhereGt+WhereLt` |
| `Show[T]` | 主键查询，`db.NotFoundError` 映射为 `数据未找到`，业务码 `-1` |
| `Store` / `Update` | `InputFilter` 按 `Columns` 白名单过滤、明文 `password` 自动 `bcrypt`、自动补 `created_at`/`updated_at` Unix 秒时间戳 |
| `Destroy` / `Recovery` | 软删除时写 `deleted_at`，`DeleteIDs` 兼容路由 `{id}`、`ids` 数组、逗号分隔字符串与 `data` 字段；`Recovery` 还原软删除行 |
| `ChangeStatus` | 状态字段局部更新，保证 `deleted_at IS NULL` |

`core/foundation/envelope` 统一响应：`HTTP 200` + `{"code":0,"msg":"...","data":...}`；失败 `code:-1`，鉴权失败 `401`、`403`；超过 15 位的 JSON 整数转为字符串以保留雪花 ID 精度。

## JWT + RBAC 权限

| 组件 | 位置 | 说明 |
| --- | --- | --- |
| JWT 管理 | `core/foundation/jwt/jwt.go`、`store.go` | HS256，`{iss,id,client,jti,type,iat,exp,extra}`；`access`/`refresh` 成对签发，JTI 登记与黑名单缓存，支持 `Generate`/`Verify`/`Refresh`/`Logout`/`LogoutAll`/`Kickout`/`Sessions` |
| 鉴权中间件 | `apps/shared/middleware/auth.go` 的 `JWTAuth` | 读取 `Authorization: Bearer <jwt>` 或 `?token=Bearer%20...`（SSE 使用），校验后写入请求上下文 |
| 权限中间件 | `apps/shared/middleware/auth.go` 的 `Permission` | `is_super=1` 放行，其余按 `sys_role_menu` → `sys_menu.code` 缓存 5 分钟的权限码集合校验；`Any` 控制 OR/AND |
| 操作日志 | `apps/shared/middleware/operatelog.go` 的 `OperateLog` | 与 `JWTAuth` 成组挂载到管理端路由 |
| 响应配置 | `backend/.env` | `JWT_ISSUER=webman`、`JWT_ACCESS_TTL=7200`、`JWT_REFRESH_TTL=604800`、`JWT_LOGIN_MODE=multi`、`JWT_REDIS_PREFIX=jwt:` |

前端传入的 `Authorization: Bearer <jwt>` 与 SSE 的 `?token=` 形式均由 `JWTAuth` 统一解析；`GET /adminapi/system/auth/refresh-token` 独立于 JWT 分组，使用 refresh token 本身换取新令牌对。

## 插件化

- `plugin/<key>/register.go` 在 `init()` 中通过 `core/plugin` 注册路由（`RegisterAdminRoutes` / `RegisterAPIRoutes`）、枚举（`RegisterEnums`）、翻译（`RegisterTranslations`）与命令（`RegisterCommands`）。
- `scripts/gen_plugin_imports.sh` 生成 `bootstrap/plugin_imports.go`，导入插件包并调用 `coreplugin.MarkBaked`；`bootstrap.ApplyPluginExtensions()` 在三个 `laravel.Package` 构造前应用扩展。
- 插件 Go 代码放在 `plugin/<key>/internal/`，跨插件通信走 `core/plugin` 注册或共享表；运行时可写状态放在 `backend/storage/plugin/`。
- 模式由 `core/plugin/mode.go` 支持 `auto`、`source`、`binary`；`core/plugin/remote.go` 提供市场签名请求（`HMAC-SHA256`）、授权校验与远程下载解压，配置从 `sys_config` 的 `madong` 行读取并以 `MADONG_*` 环境变量兜底。

## SSE 事件流

`backend/core/foundation/sse/sse.go` 输出 `id:\nevent:\ndata:\n\n` 帧，事件名包括 `progress`、`completed`、`error`、`runtime_error`、`warning`、`heartbeat`、`retry`。当前使用 SSE 的场景：

| 场景 | 路由 / 实现 |
| --- | --- |
| 安装向导 | `GET|POST /adminapi/install`，`apps/install/handlers/install/install.go` + `apps/install/services/install/install.go` |
| 插件安装/卸载/升级 | `/adminapi/plugin/{rest...}`，`apps/admin/routes.go` 中注册 `.Timeout(0)` |
| Web 终端 | `/adminapi/terminal`、`/adminapi/terminal/{rest...}`，`apps/admin/routes.go` 中注册 `.Timeout(0)` |

长连接路由均显式调用 `.Timeout(0)` 防止请求被框架超时取消。

## 国际化

- 请求语言由 `core/lang.DetectLocale` 从 `Accept-Language` 解析（支持 `q` 权重与 `zh-CN` → `zh_CN` 规范化），`apps/shared/middleware/middleware.go` 将 `Lang{}` 加入全局中间件栈。
- 翻译键命名空间包括框架 `lang/{zh_CN,en}/*.json`、应用 `app.<app>.*` 与插件 `plugin.<key>.*`；非默认语言时 `localizeResponse` 会本地化已知 `envelope.msg` 文案，默认语言响应保持逐字节一致。
- 配置见 `backend/config/app.json` 与 `MADONG_LANG_DEFAULT`、`MADONG_LANG_LOCALES`。详见 [2.6 国际化](../getting-started/i18n.md)。

## 命令中心与调度

`backend/apps/commands/` 是纯命令中心，`config/`、`make/`、`metadata/`、`maintenance/`、`plugin/` 各组通过 `init()` 自注册到 `apps/commands/registry/`，由 `admin.New()` 挂载到框架。插件命令通过 `ApplyPluginExtensions()` 调用 `commands.RegisterPlugin` 注入同一注册表。

`apps/admin/services/ops/scheduler.go` 的 `StartCrontabScheduler` 每秒读取 `sys_crontab` 中 `enabled=1` 的任务并按 6 段（秒在前）cron 规则匹配到期执行，支持秒级周期、动态 reload 与 `first_started` 首次标记；执行结果写入 `sys_crontab_log`，`last_running_time` 按 PHP 口径格式化。`apps/commands/schedule.go` 保留框架 `schedule.Schedule` 入口，target 仅允许白名单进程内命令。

## 其他基础构件

| 包 | 用途 |
| --- | --- |
| `core/foundation/snowflake` | 雪花 ID |
| `core/foundation/rsa` | RSA 加解密（登录公钥等） |
| `core/foundation/captcha` | base64 验证码 |
| `core/foundation/tree` | 菜单/部门等树形结构组装 |
| `core/foundation/enums` | 枚举目录与别名 |
| `core/foundation/query` | `OPERATOR_` 查询参数解析 |

构建、启动与配置细节继续阅读 [2.1 快速开始](../getting-started/index.md) 与 [2.4 配置体系](../getting-started/configuration.md)。
