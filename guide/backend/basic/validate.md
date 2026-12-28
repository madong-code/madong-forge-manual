# 4.5 参数校验

本项目的请求校验不设独立验证层目录，而是分布在控制器绑定、`validation.For` 类型化规则、内联条件检查与服务层正则守护四处；所有校验失败最终经 `envelope.Fail` 或 `envelope.FailMsg` 返回统一的 `code:-1` 响应。

## 绑定与内联校验

| 方式 | 典型代码 | 场景 |
| --- | --- | --- |
| 结构体绑定 | `r.BindInto(&in)` | 登录、上传 multipart 等有明确字段集的请求 |
| 映射绑定 | `r.BindInto(&body)` | 动态字段、批量 ID、配置写入 |
| 查询串读取 | `r.URL.Query().Get("keywords")` | 列表筛选、分页、格式 |
| 路径参数 | `r.PathValue("id")` / `crud.PathID(r)` | 资源主键 |

`backend/AGENTS.md` 要求请求结构体与数据库模型分离，避免字段直接批量赋值到行。内联校验常见于 `backend/apps/admin/handlers/files/files.go`（`UploadImageBase64` 限制 MIME 与 2MB、`AccessUrls` 校验 `keys` 类型）与 `backend/apps/admin/handlers/admin/admin.go`（`lockIDs` 要求 `data` 或 `id` 非空）。

```go
// backend/apps/admin/handlers/files/files.go
switch mimeType {
case "image/png", "image/jpeg", "image/gif":
default:
	return envelope.FailMsg("只支持PNG、JPEG、JPG、GIF格式的图片")
}
const maxSize = 2 << 20
if in.File.Size > maxSize {
	return envelope.FailMsg("图片大小不能超过2MB")
}
```

## 类型化 Rules 与 validation.For

`backend/apps/admin/handlers/auth/login_request.go` 定义 `LoginInput` 与 `Rules()`，用 `validation.For` 与 `rule.Field` 声明字段长度上限；`backend/apps/admin/handlers/auth/login_validate.go` 提供 `NormalizeLogin` 与 `ValidateLogin`：

```go
// backend/apps/admin/handlers/auth/login_request.go
type LoginInput struct {
	UserName    string `json:"user_name"`
	Password    string `json:"password"`
	MobilePhone string `json:"mobile_phone"`
	Code        string `json:"code"`
	UUID        string `json:"uuid"`
	Type        string `json:"type"`
	GrantType   string `json:"grant_type"`
	KeyID       string `json:"key_id"`
}

func (f *LoginInput) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.UserName, rule.Max(64)),
		rule.Field(&f.Password, rule.Max(512)),
		rule.Field(&f.MobilePhone, rule.Max(32)),
		rule.Field(&f.Code, rule.Max(32)),
		rule.Field(&f.UUID, rule.Max(128)),
		rule.Field(&f.Type, rule.Max(32)),
		rule.Field(&f.GrantType, rule.Max(32)),
	)
}
```

`ValidateLogin(ctx, in)` 调用 `validation.Validate(ctx, in)` 返回 `error`；`NormalizeLogin` 在未传值时将 `Type` 设为 `"admin"`、`GrantType` 设为 `"deafult"`（该拼写是 PHP 原版的默认值，只有显式传入 `grant_type=default` 时才检查图片验证码）。

> 提示：登录流程为 `r.BindInto(&in)` → `NormalizeLogin` → `ValidateLogin` → 验证码检查 → `svcadmin.Login`，见 `backend/apps/admin/handlers/auth/login.go`。

## 服务层正则校验

涉及路径、表名、邮箱、手机号等安全敏感字段时，服务层用 `regexp.MustCompile` 做白名单约束，避免 SQL 注入、路径穿越或非法配置：

| 文件 | 正则 | 约束 |
| --- | --- | --- |
| `backend/apps/admin/services/recycle/recycle.go` | `^[a-z][a-z0-9_]*$` | 回收站 `safeTable` 表名白名单 |
| `backend/apps/admin/services/config/config.go` | `^[a-zA-Z0-9_-]+$` | 配置 `groupCodePattern` |
| `backend/apps/admin/services/config/config.go` | `^[^@\s]+@[^@\s]+\.[^@\s]+$`、`^1[3-9]\d{9}$` | 邮件/短信测试的地址与手机号 |
| `backend/apps/admin/services/files/files.go` | `^[A-Za-z]:`、`\.{2,}`、`(?i)^(https?://|([a-z]+:)?//|data:image/)` | 导出路径守卫与整段点号检测 |
| `backend/apps/install/services/install/doc.go` | `^[a-zA-Z_][a-zA-Z0-9_]*$`、`^[^@\s]+@[^@\s]+\.[^@\s]+$` | 安装向导的数据库名与邮箱 |
| `backend/apps/admin/services/ops/crontab.go` | 无正则，数值范围 + 秒级 60 因数检查 | 生成 6 段 cron 表达式 |

服务层还承担业务状态校验，例如 `backend/apps/admin/services/admin/auth.go` 的 `validateAdminStatus` 检查 `enabled == 0`（禁止登录）与 `is_locked == 1`（账号锁定），密码使用 `bcrypt.CompareHashAndPassword` 校验。

## 列白名单与 ID 解析

`core/crud` 在写入侧提供 `InputFilter`（见 [4.10 通用 CRUD](crud.md)），按 `Columns` 丢弃白名单外字段；`ParseIDList` / `DeleteIDs` 接受数组、逗号字符串或标量，忽略 `0` 与空值。查询侧 `query.Parse` 按 `allowed` 列白名单丢弃未知过滤字段。

> 注意：不要把 `db.Table` 的列名来自用户输入的字符串直接拼接；`query.Parse` 与 `crud.InputFilter` 的白名单是保持前端协议兼容与数据安全的关键边界。

## 相关章节

- [4.2 控制器](controller.md)：请求绑定的入口位置。
- [4.6 查询协议与响应封装](schema.md)：查询协议与响应码。
- [4.10 通用 CRUD](crud.md)：`InputFilter` 与 `DeleteIDs` 细节。
