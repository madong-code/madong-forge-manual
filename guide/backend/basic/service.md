# 4.3 服务层

服务层位于 `backend/apps/admin/services/<domain>/`，承担业务编排与数据库查询（`db.Table` / `models` / `database`），是 `commands`、`jobs`、`listeners` 与 HTTP 控制器共同调用的业务入口。

## 职责与边界

| 允许 | 禁止 |
| --- | --- |
| 导入 `go.laravel.com/db`、`go.laravel.com/cache` | 导入 `go.laravel.com/web` |
| 使用 `backend/apps/shared/models/` 中的行结构体 | 导入 `backend/apps/admin/handlers/` |
| 定义 `crud.Options[T]` / `crud.WriteOptions` 及业务函数 | 直接构造 `web.Response` 或 `envelope` |
| 事务、缓存失效、权限码计算、日志写入 | 解析 HTTP 请求参数 |

领域目录按业务划分，例如 `backend/apps/admin/services/system/`（admin、dept、dict、menu、post、role、rule、sysauth）、`backend/apps/admin/services/content/`、`backend/apps/admin/services/files/`、`backend/apps/admin/services/ops/`、`backend/apps/admin/services/devtools/terminal/`。

## Services 容器与 From(ctx)

`backend/apps/admin/services/services.go` 定义应用级共享服务容器，由 `backend/apps/admin/admin.go` 的 `Register` 经 `app.Services(services.Build(app.Env()))` 注册，处理器与中间件通过 `services.From(ctx)` 获取：

| 字段 | 来源配置 | 说明 |
| --- | --- | --- |
| `JWT *jwt.Manager` | `JWT_SECRET` / `JWT_ISSUER` / `JWT_ACCESS_TTL`(7200) / `JWT_REFRESH_TTL`(604800) / `JWT_REDIS_PREFIX`(`jwt:`) | 签发、校验、刷新与踢出 |
| `Captcha *captcha.Service` | `CAPTCHA_EXPIRE`(300) | 图片验证码与短信码 |
| `CaptchaEnabled bool` | `CAPTCHA_ENABLED`(false) | 登录验证码开关 |
| `ThirdPartyAcctID` / `ThirdPartyAppID` / `ThirdPartyAppSecret` | `APP_ACCT_ID` / `APP_APP_ID` / `APP_APP_SECRET` | 第三方登录校验 |

```go
// backend/apps/admin/services/services.go
func From(ctx context.Context) *Services {
	return laravel.ServicesOf[*Services](ctx)
}
```

典型调用如 `backend/apps/shared/middleware/auth.go` 中的 `services.From(r.Context()).JWT.Verify(...)`，以及 `backend/apps/admin/handlers/auth/login.go` 中的 `services.From(ctx).Captcha.Check(...)`。

> 注意：`jwt.NewManager` 在 `JWT_SECRET` 为空时直接 panic，避免以空密钥签发令牌；测试通过 `backend/tests/tests.go` 注入测试用环境变量。

## 业务编排示例

`backend/apps/admin/services/admin/auth.go` 中的 `Login` 完成状态检查（启用、未锁定）、bcrypt 密码比对、写入 `sys_login_log` 与签发令牌对；`backend/apps/admin/services/admin/rbac.go` 中的 `GetCodesByUserRoles` 由 `sys_admin_role` → `sys_role_menu` → `sys_menu.code` 解析权限码，并在 `SaveRoleMenu` 中用 `db.Transaction` 同步中间表后清理受影响管理员的缓存。

```go
// backend/apps/admin/services/admin/rbac.go
func GetCodesByUserRoles(ctx context.Context, admin *models.Admin) []string {
	if admin == nil {
		return []string{}
	}
	if admin.IsSuper == 1 {
		return []string{"*"}
	}
	roleIDs, err := AdminRoleIDs(ctx, admin.ID)
	// ... sys_role_menu -> sys_menu.code (enabled=1, code 非空)
	return dedupe(codes)
}
```

通用 CRUD 的列白名单也定义在服务层，如 `backend/apps/admin/services/files/files.go` 的 `UploadOptions` 与 `backend/apps/admin/services/ops/options.go` 的 `OperateLogOptions` / `LoginLogOptions`，供控制器直接传给 `crud.Index` / `crud.Show`。

## 命令、任务与监听器的并行入口

`backend/apps/admin/admin.go` 的 `Register` 挂载 `app.Listeners(listeners.All...)`、`app.Jobs(jobs.All...)`、`app.Commands(commands.Commands()...)` 与 `app.Schedule(commands.Schedule)`。这些入口不经过 `handlers/`，直接调用 `services/`：

- 定时任务：`backend/apps/commands/schedule.go` 通过 `ExecuteTarget` 执行白名单目标，写入 `sys_crontab_log`。
- 命令中心：`backend/apps/commands/registry/registry.go` 的 `CommandHandler` 接收 `context.Context` 与 `args []string`，内部调用领域服务。
- 当前 `backend/apps/admin/jobs/jobs.go` 与 `backend/apps/admin/listeners/listeners.go` 均为空切片，详见 [5.8 队列与事件现状](../advanced/queue.md)。

## 相关章节

- [4.2 控制器](controller.md)：表现层如何调用服务层。
- [4.4 模型与枚举](model.md)：服务层使用的行结构体与枚举目录。
- [4.10 通用 CRUD](crud.md)：服务层提供的 `Options[T]` 契约。
