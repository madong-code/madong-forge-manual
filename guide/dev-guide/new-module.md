# 8.2 新增业务模块

Madong Go 后端按**应用分组 + 四层架构**组织代码。新增业务模块时，应在 `backend/apps/admin/` 下按 `handlers/<resource>/`、`services/<domain>/`、`apps/shared/models/`、`apps/shared/enum/` 分层落位，并补齐路由、权限码与菜单种子。

> 提示：本仓库没有 `dao/` 或 `schema/` 目录；服务层直接拥有查询，处理器层负责请求解析与响应封装。

本节的处理器写法对应手册基础篇 `controller.md`（控制器）、`service.md`（服务层）与 `crud.md`（通用 CRUD 辅助，源码位于 `backend/core/crud/`）所描述的主题；具体实现以 `backend/AGENTS.md` 和下面的真实源码为准。

## 分层与职责

| 层次 | 目录 | 职责 | 禁止 |
| --- | --- | --- | --- |
| 入口层 | `backend/apps/admin/routes.go`、`dispatch.go`、`web.go`、`backend/apps/shared/middleware/` | 路由注册、中间件、请求分发 | 业务逻辑 |
| 表现层 | `backend/apps/admin/handlers/<resource>/` | 请求解析、校验、`envelope` 响应 | 导入 `go.laravel.com/db`、调用 `db.Table` |
| 应用层 / 领域层 | `backend/apps/admin/services/<domain>/` | 业务编排、数据库查询（`db.Table` / `models` / `database`） | 导入 `go.laravel.com/web` 或 `handlers/` |
| 数据与基础设施 | `backend/apps/shared/models/`、`backend/apps/shared/enum/`、`backend/database/`、`backend/core/`、`backend/config/`、`backend/lang/` | 数据结构、枚举、框架迁移与种子 | 导入应用代码（`core/` 不导入 `apps/`） |

现有参考实现：`backend/apps/admin/handlers/post/post.go` 与 `backend/apps/admin/services/system/`（共享给多个资源处理器）。

## 步骤一：定义模型与枚举

在 `backend/apps/shared/models/` 添加行结构模型；字段带 `json` 标签，可空列使用指针，数据库默认值使用 `db:",default"`（见 `backend/.agents/skills/database-and-models/SKILL.md`）。在 `backend/apps/shared/enum/` 添加强类型枚举，需要字典选项时注册到 `core/foundation/enums`。

```bash
# 在 backend/ 下
laravel make:model blog_post
laravel make:enum blog_status
```

`make:model` 生成 `models/blog_post.go`，`make:enum` 生成 `apps/shared/enum/common/blog_status.go`（包含 `Disabled = 0`、`Enabled = 1` 常量）。

## 步骤二：编写服务层

在 `backend/apps/admin/services/<domain>/` 中编写业务函数，接收 `context.Context`，集中处理 `db.Table` 查询、权限/关联数据与错误返回。可参考 `backend/apps/admin/services/system` 中的 `PostOptions`、`PostWriteOptions`、`PostShow`、`PostInsert` 等组合方式。

标准 CRUD 动作由 `backend/core/crud/` 提供通用辅助，例如 `crud.Index`、`crud.Update`、`crud.Destroy`、`crud.InputFilter`、`crud.PathID`。服务层提供选项与业务函数，处理器层调用 `core/crud` 与 `core/foundation/envelope`。

> 注意：不要新建 `dao/` 或 `repository/` 抽象层；`backend/AGENTS.md` 明确要求「services own their queries, handlers own request parsing」。

## 步骤三：编写处理器层

在 `backend/apps/admin/handlers/<resource>/` 中采用资源式动作：`Index`、`Show`、`Create`、`Store`、`Edit`、`Update`、`Destroy`。若某操作不属于这些动词，应新建聚焦的子资源处理器包，而不是在既有资源中堆叠自定义动词函数。

`backend/apps/admin/handlers/post/post.go` 是最小示例：

```go
func Index(r *web.Request) *web.Response {
	return crud.Index(r, svcsystem.PostOptions)
}

func Store(r *web.Request) *web.Response {
	data, err := crud.InputFilter(r, svcsystem.PostWriteOptions)
	if err != nil {
		return envelope.Fail(err)
	}
	if len(data) == 0 {
		return envelope.FailMsg("插入失败")
	}
	uid, _ := shared.RequestUserID(r)
	id, err := svcsystem.PostInsert(r.Context(), data, uid)
	if err != nil {
		return envelope.Fail(err)
	}
	return envelope.SuccessMsg("ok", map[string]any{"id": strconv.FormatInt(id, 10)})
}
```

## 步骤四：注册路由与权限码

`backend/apps/admin/routes.go` 中按分组挂载 `middleware.JWTAuth{}`、`middleware.OperateLog{}`，并对需要鉴权的端点附加 `middleware.Permission{Codes: []string{"..."}}`：

```go
route.Middleware(middleware.JWTAuth{}, middleware.OperateLog{}).Group(func(route *routing.Router) {
	route.Get("/system/post", post.Index).
		Middleware(middleware.Permission{Codes: []string{"org:post:list"}})
	route.Post("/system/post", post.Store).
		Middleware(middleware.Permission{Codes: []string{"org:post:create"}})
})
```

对于未在 `routes.go` 显式注册的 PHP 业务域端点，由 `backend/apps/admin/dispatch.go` 的 `Dispatch` 按方法 + 路径分发；该表由 `.qoder/gen_dispatch.php` 从 PHP 权限扫描生成，不应手工编辑。

## 步骤五：同步菜单与权限种子

- 后台菜单：`backend/database/seeders/data/menu/admin.json`（目录 `type=1`、菜单 `type=2`、按钮 `type=3`）；
- 权限码清单：`backend/database/seeders/data/permissions.json`；
- 同步命令：`laravel madong:migrate-admin-menu --sync`（按 `code` 更新插入，不删除现有行）或 `--full`（用种子替换整表），实现见 `backend/apps/commands/config/menu.go` 与 `backend/database/seeders/menu_sync.go`。

> 注意：`backend/database/seeders/data/permissions.json` 与菜单种子需要保持一致；`Permission` 中间件对非超级管理员校验的是 `sys_role_menu → sys_menu.code` 集合（缓存在 `svcadmin.PermissionCodes`）。

## 步骤六：编写测试并跑门禁

在 `backend/tests/feature/` 中以 `tests.New(t)` 构建客户端，覆盖未登录、越权、非法输入与正常路径，再运行质量门禁：

```bash
go test ./tests/feature -run <ModuleName>
bash scripts/check.sh
```

## 延伸阅读

- 控制器、服务层与 CRUD 通用实现：直接阅读 `backend/AGENTS.md`、`backend/core/crud/` 与 `backend/apps/admin/handlers/post/post.go`。
- 脚手架命令：[8.3 代码生成与脚手架](codegen.md)
- 架构边界：[8.4 编码规范与架构边界](code-style.md)
- 测试指南：[8.5 测试指南](testing.md)
