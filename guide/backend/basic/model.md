# 4.4 模型与枚举

`backend/apps/shared/models/` 提供跨应用共享的数据库行结构体与时间戳序列化，枚举能力由 `backend/apps/shared/enum/` 的注册表与 `backend/core/foundation/enums/catalog.go` 的生成式目录共同承担。

## 模型文件清单

| 文件 | 主要类型 | 对应表 / 用途 |
| --- | --- | --- |
| `backend/apps/shared/models/system.go` | `Admin`、`AdminMain`、`Menu`、`Role`、`RoleMenu`、`RoleScopeDept`、`AdminRole`、`AdminPost`、`Dept`、`Post`、`Config`、`Dict`、`DictItem`、`Upload`、`LoginLog` | `sys_*` 系统表行结构体，使用 `db:"..."` 标签映射列 |
| `backend/apps/shared/models/user.go` | `User`、`CurrentUser(ctx)` | 框架 `users` 表与 `go.laravel.com/auth` 身份接口 |
| `backend/apps/shared/models/plugin.go` | `Plugin`、`PluginLog` | `sys_plugin`、`sys_plugin_log` |
| `backend/apps/shared/models/timestamp.go` | `Timestamp` | Unix 秒 `bigint` 列，JSON 序列化为 Eloquent 风格 ISO-8601 |

```go
// backend/apps/shared/models/timestamp.go
type Timestamp int64

func (t Timestamp) MarshalJSON() ([]byte, error) {
	if t <= 0 {
		return []byte("null"), nil
	}
	stamp := time.Unix(int64(t), 0).UTC().Format("2006-01-02T15:04:05.000000Z")
	return []byte(`"` + stamp + `"`), nil
}
```

> 提示：`models.Admin.Password` 与 `BackendSetting` 标记 `json:"-"`，避免密码与原始 JSON 字符串直接外泄；`models.Upload` 对应表没有 `deleted_at`，删除时硬删行并清理物理文件。

## 行结构体与查询

结构体字段用 `db` 标签声明列名，可空列使用指针类型，供 `db.Table(...).Get[T](ctx)`、`First[T](ctx)`、`Value[T](ctx, col)` 直接扫描：

```go
// backend/apps/shared/models/system.go
type Admin struct {
	ID       int64      `db:"id" json:"id"`
	UserName string     `db:"user_name" json:"user_name"`
	Password string     `db:"password" json:"-"`
	IsSuper  int64      `db:"is_super" json:"is_super"`
	CreatedAt *Timestamp `db:"created_at" json:"created_at"`
	// ...
}
func (a *Admin) IsSuperAdmin() bool { return a.IsSuper == 1 }
```

`backend/apps/shared/models/user.go` 的 `User` 实现 `AuthIdentifier()`、`AuthPassword()`、`AuthRememberToken()`，并通过 `CurrentUser(ctx)` 封装 `auth.User[User](ctx)`。

## 枚举注册表

`backend/apps/shared/enum/registry.go` 在生成式目录之上提供应用级注册表，供插件注入枚举与兼容旧字典类型：

| 函数 | 作用 |
| --- | --- |
| `Register(code string, options []Option)` | 注册插件枚举选项，按 `code` 覆盖式写入 `extra` |
| `RegisterAlias(alias, code string)` | 将旧 `dict_type` 别名映射到规范枚举编码 |
| `ResolveAlias(code string) string` | 解析别名；内置别名有 `sys_enabled_status` → `common.EnabledStatus`、`sys_yes_no` → `common.YesNoStatus`、`sys_locked_status` → `system.LockedStatus` |
| `Lookup(code string) []Option` | 先查插件 `extra`，再回退 `coreenums.Lookup(canonical)` |
| `All() []Definition` | 合并目录定义与插件定义（分类 `plugin`，标签「插件枚举」），按 `Code` 排序 |

`Option` 与 `Definition` 是 `core/foundation/enums` 同名类型的别名；`Option` 含 `Label`、`Value`、`Color`、`Ext` 四个字段。

## 生成式目录与类型化枚举

`backend/core/foundation/enums/catalog.go` 由 `.qoder/gen_enums.php` 从 PHP 参考枚举生成，提供 `Lookup(code)`（忽略大小写）与 `All()`（按编码排序）。目录包含 `common`、`content`、`member`、`plugin`、`review`、`system`、`terminal`、`web` 等分类，例如 `common.EnabledStatus` 的「启用/禁用」、`system.MenuType` 的「目录/菜单/按钮/接口」、`system.TaskScheduleCycle` 的 8 种周期。

`backend/apps/shared/enum/<category>/` 下同时提供类型化枚举，例如 `backend/apps/shared/enum/common/enabledstatus.go` 的 `EnabledStatus` 带 `Code()`、`Label()`、`Color()`、`Ext()`、`Option()` 方法；`/system/dict/options/by-type` 与 `/system/dict/enum/list` 读取目录与注册表，未知编码时回退 `sys_dict_item` 表。

> 注意：目录与 `apps/shared/enum/` 下的类型化文件均标注生成来源，手工修改会在重新生成时被覆盖；插件自定义枚举应通过 `core/plugin.RegisterEnums` / `enum.Register` 注入。

## 相关章节

- [4.3 服务层](service.md)：模型在服务层查询中的用法。
- [4.6 查询协议与响应封装](schema.md)：列白名单与长整型 ID 的字符串化。
