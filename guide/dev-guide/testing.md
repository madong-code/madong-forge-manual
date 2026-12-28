# 8.5 测试指南

`backend/` 的测试以 HTTP feature 测试为主，依托 `backend/tests/tests.go` 提供的测试客户端与真实测试数据库，并使用 `backend/tests/fixtures/golden/` 中的接口契约基线快照核对接口契约。

## 测试入口与目录

| 路径 | 作用 |
| --- | --- |
| `backend/tests/tests.go` | 公共测试客户端构造：`New`、`NewUnseeded`、`IsolatedDB` |
| `backend/tests/feature/*_test.go` | HTTP feature 测试（`package feature_test`），按资源/主题组织，如 `auth_test.go`、`plugin_lifecycle_test.go`、`command_test.go` |
| `backend/tests/fixtures/golden/` | 接口契约基线快照：`get_responses.json`、`route_contract.json`、`dict_enum_options.json` |
| `backend/core/plugin/ignore_test.go`、`backend/apps/shared/middleware/lang_test.go` 等 | 单元测试 |

> 注意：`backend/.gitignore` 忽略 `tests/*`，主仓库仅保留框架测试基线 `tests/tests.go` 与 `tests/fixtures/`；`tests/feature/*_test.go` 属于本地回归测试脚本，不随主仓库提交（可用 `git show HEAD:backend/tests/feature/<file>` 找回历史用例）。插件代码测试与测试脚本归属对应插件目录 `backend/plugin/<key>/tests/plugin_test.go`，随插件包分发，不放主仓库 `backend/tests/`。

常用命令（`backend/AGENTS.md`）：

```bash
go test ./...
go test ./tests/feature -run Posts
go vet ./...
bash scripts/check.sh
```

## 测试客户端构造（tests/tests.go）

```go
func New(t testing.TB, with ...laraveltest.Option) *laraveltest.Client {
	return NewUnseeded(t, with...).Seed()
}
```

| 函数 | 行为 |
| --- | --- |
| `New(t, with...)` | 在 `NewUnseeded` 基础上调用 `.Seed()`，每个测试从已播种基线开始 |
| `NewUnseeded(t, with...)` | 追加测试环境变量（`APP_ENV=testing`、`CACHE_STORE=memory`、`QUEUE_CONNECTION=sync`、`MAIL_MAILER=log`、`SESSION_DRIVER=memory` 等），带 `laraveltest.RefreshDatabase`，调用 `laraveltest.New(t, bootstrap.Options(), with...)` |
| `IsolatedDB(suffix)` | 读取 `config.ReadTestingEnv(config.Root())` 的 `DATABASE_URL`，把库名后缀 `_test` 替换为 `_<suffix>`，返回 `laraveltest.Env(...)` 选项 |

> 提示：`RefreshDatabase` 只执行迁移；`madong` 种子在客户端事务中运行，因此每个测试都从一致的种子基线开始。

`IsolatedDB` 的作用是隔离会执行 DDL 的测试：`backend/tests/tests.go` 注释说明，MySQL DDL 会隐式提交当前事务，因此执行插件安装/卸载 SQL 的测试不能与 `TestSingleSeederRunsAlone` 等未播种基线测试共用默认库。实际用法：

```go
client := tests.New(t, tests.IsolatedDB("ddl"))
```

见 `backend/tests/feature/plugin_binary_mode_test.go`、`backend/tests/feature/plugin_demo_flow_test.go`。

## Feature 测试写法

`backend/.agents/skills/testing-laravel-go-apps/SKILL.md` 建议：

- 使用 `client.Get`、`client.Post`、`client.PostJSON`、`client.Put`、`client.Patch`、`client.Delete` 发送真实 HTTP 请求；
- 断言响应状态与数据库状态（如 `client.AssertDatabaseCount`、`client.AssertDatabaseHas`）以及派发的任务；
- 对每个新增或变更的端点覆盖四类边界：未认证（API 401）、未授权/越权（403 或 404）、非法输入（字段级校验错误）、正常路径（响应 + 持久化状态）；
- 直接测试 job、listener 与定时逻辑本身，不通过手动触发 `schedule:run` 验证框架机制；
- 用子系统 fakes 替代真实外部副作用，优先真实测试而非一次性验证脚本。

示例（`backend/tests/feature/seed_test.go`）：

```go
func TestSeedersPopulateMadongData(t *testing.T) {
	client := tests.New(t)
	client.Seed()

	ctx := client.Context()

	client.AssertDatabaseCount("sys_admin", 1).
		AssertDatabaseHas("sys_admin", db.Values{
			"id":        int64(1),
			"user_name": "admin",
			"is_super":  int64(1),
			"enabled":   int64(1),
		}).
		AssertDatabaseCount("sys_menu", 226)
}
```

## 禁止事项

| 禁止项 | 原因 | 依据 |
| --- | --- | --- |
| `time.Sleep` 等待异步结果 | 使用 `client.Travel` / `TravelTo` / `Freeze` / `FreezeSecond` 推进或冻结时间 | `backend/.agents/skills/testing-laravel-go-apps/SKILL.md` |
| mock query builder | 使用真实测试数据库验证可观察行为，避免只测桩 | 同上 |
| 测试框架自身行为 | 测试应用代码而非路由、校验、中间件管道等框架内部机制 | 同上 |
| 一次性临时脚本替代测试 | 变更须由真实测试验证 | `backend/AGENTS.md` |

> 注意：`backend/core/plugin/templates.go` 的 `renameDir` 在实现中包含用于 Windows 文件句柄重试的 `time.Sleep(250 * time.Millisecond)`，这是生产代码为兼容 Windows 的重试逻辑；测试代码中仍禁止使用 sleep 等待。

## 接口契约基线快照

`backend/tests/fixtures/golden/` 保存从运行中的 `http://127.0.0.1:8500/adminapi` 采集的接口契约基线：

| 文件 | 内容 |
| --- | --- |
| `get_responses.json` | GET 接口响应快照（含菜单、权限码等，例如 `mcp:*` 隐藏菜单项） |
| `route_contract.json` | 路由契约基线 |
| `dict_enum_options.json` | 字典与枚举选项基线 |

路由契约测试 `backend/tests/feature/route_contract_test.go` 校验 `install.API`、`api.API`、`admin.API` 注册无 ServeMux 冲突且覆盖约定端点。

## 插件测试示例

`backend/tests/feature/plugin_lifecycle_test.go` 中的 `writePluginFixture` 动态构造临时插件包（清单、迁移、种子、菜单、前端资源），`collectEvents` 收集 `coreplugin.Sender` 的事件名序列，用于验证安装/卸载的 SSE 事件契约；配合 `backend/tests/feature/plugin_demo_flow_test.go`、`plugin_binary_mode_test.go`、`plugin_batch_test.go` 覆盖源模式、二进制模式与批量流程。

相关章节：[8.1 开发流程](index.md)、[8.4 编码规范与架构边界](code-style.md)、[7.3 安装与卸载生命周期](../plugin/lifecycle.md)。
