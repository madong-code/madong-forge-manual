# 5.2 命令行

命令中心由 `backend/apps/commands/` 提供：`commands.go` 是门面，各分组包在 `init()` 中自注册到 `backend/apps/commands/registry/registry.go`，同时支持 CLI 命令与供定时任务使用的进程内白名单 target。

## 命令中心结构

```text
backend/apps/commands/
├── commands.go            # 门面：转发 registry 的 Register/Commands/ExecuteTarget 等
├── registry/registry.go   # 共享注册表：cliCommands + targets（两类均按首次注册优先）
├── internal/cmdutil/      # 分组共享小工具
├── config/menu.go         # 菜单迁移命令与 target
├── install/template_download.go  # 前端模板下载命令（PHP madong-download:template 移植）
├── make/make.go           # 脚手架命令
├── metadata/collect.go    # 权限码采集命令与 target
├── maintenance/maintenance.go  # JWT 密钥、语言包检查、缓存清理
├── plugin/plugin.go       # 插件生命周期命令与 target
├── plugin/batch.go        # 插件批量/同步/导出命令与 target
└── schedule.go            # sys_crontab 调度注册
```

`registry.Entry` 同时描述可选的 CLI 与进程内 target：

```go
// backend/apps/commands/registry/registry.go
type CommandHandler func(ctx context.Context, args []string) (string, error)

type Entry struct {
	Source  string          // "framework", "app:<name>" 或 "plugin:<key>"
	CLI     laravel.Command // 可选控制台命令
	Target  string          // 可选 crontab target 标识
	Handler CommandHandler  // Target 非空时必填
}
```

`Register` 对同名 CLI 或 target 采用「先注册者胜出」，避免应用或插件覆盖框架命令；`Commands()` 与 `RegisteredTargets()` 返回按名称排序的列表；`SourceOf(name)` 报告来源。`ExecuteTarget(ctx, target)` 接受精确标识符或 `command:<identifier> [args...]`，只查注册表并调用 `handler(ctx, fields[1:])`，**不启动 shell**；未注册时返回 `未注册的命令: <name>（允许: ...）`。

## 15 个框架 CLI 命令与对应进程内 target

下表对应 `backend/tests/feature/command_test.go` 中 `TestCommandsRegistered` 校验的 15 个核心框架 CLI 命令：

| 分组 | CLI 命令 | 对应进程内 target | 实现位置与行为 |
| --- | --- | --- | --- |
| config | `madong:migrate-admin-menu` | `madong:migrate-admin-menu` | `backend/apps/commands/config/menu.go`；`seeders.SyncMenus(ctx, "admin", --full)`，CLI 支持 `--full` / `--sync` |
| config | `madong:migrate-web-menu` | `madong:migrate-web-menu` | 同上，端点 `"web"` |
| metadata | `madong:permission:collect` | `madong:permission:collect` | `backend/apps/commands/metadata/collect.go`；从 `tests/fixtures/golden/route_contract.json` 采集权限码写入 `database/seeders/data/permissions.json`，CLI 支持 `--out` |
| maintenance | `jwt:secret` | 无（仅 CLI） | `backend/apps/commands/maintenance/maintenance.go`；生成 32 字节随机十六进制密钥写入 `.env`，支持 `--rotate` / `--print` |
| maintenance | `madong:lang:check` | `madong:lang:check` | 同上；校验嵌入的框架翻译包，返回 locale/文件/顶层键统计 |
| make | `make:controller` | 无（仅 CLI） | `backend/apps/commands/make/make.go`；在 `handlers/<name>/<name>.go` 生成 `Index` 模板 |
| make | `make:service` | 无（仅 CLI） | 同上；在 `services/<name>/<name>.go` 生成 `List` 模板 |
| make | `make:model` | 无（仅 CLI） | 同上；在 `models/<name>.go` 生成带 `ID` 的行结构体 |
| make | `make:enum` | 无（仅 CLI） | 同上；在 `apps/shared/enum/common/<name>.go` 生成 `int64` 类型化枚举 |
| plugin | `madong-plugin:list` | `madong-plugin:list` | `backend/apps/commands/plugin/plugin.go`；`coreplugin.ScanLocalModules` |
| plugin | `madong-plugin:install` | 无（仅 CLI） | 同上；`coreplugin.Install`，支持 `--source local|remote` 与必填参数 `KEY` |
| plugin | `madong-plugin:uninstall` | 无（仅 CLI） | 同上；`coreplugin.Uninstall` |
| plugin | `madong-plugin:delete` | 无（仅 CLI） | 同上；`coreplugin.Delete` |
| plugin | `madong-plugin:migrate` | `madong-plugin:migrate` | 同上；`coreplugin.SyncPlugins` 同步本地清单到 `sys_plugin` |
| plugin | `madong-plugin:install-deps` | `madong-plugin:install-deps` | 同上；CLI 调 `coreplugin.ReinstallDependencies`，target 返回 `dependency declarations merged` |

### 额外注册的命令与 target

除上表 15 项外，源码还注册了以下 CLI 与进程内目标：

| 名称 | CLI | target | 来源 |
| --- | --- | --- | --- |
| `madong-plugin:sync` | 是（`--keys`） | 是 | `backend/apps/commands/plugin/batch.go` |
| `madong-plugin:export` | 是（`KEY`、`--out`） | 否 | `backend/apps/commands/plugin/batch.go` |
| `madong-plugin:batch-build` | 是（`--keys`、`--all`） | 是 | `backend/apps/commands/plugin/batch.go` |
| `madong-plugin:batch-install` | 是（`--keys`、`--source`） | 是 | `backend/apps/commands/plugin/batch.go` |
| `madong-plugin:batch-uninstall` | 是（`--keys`） | 是 | `backend/apps/commands/plugin/batch.go` |
| `madong-download:template` | 是（`-a`、`-w`、`-s`、`--admin-variant`、`--mirror`、`--method`、`-b`、`-f`、`--repo`） | 是 | `backend/apps/commands/install/template_download.go`；移植 PHP `madong-download:template`，下载/更新 `template/admin`、`template/web`、`skills`，详见 [3.2 源码获取与下载](../../install/source.md) |
| `cache:clear` | 否（`CacheClearCommand` 类型已定义但 `init()` 未注册） | 是 | `backend/apps/commands/maintenance/maintenance.go` |
| `verify` | 否 | 是（兼容历史种子数据的 no-op，返回 `verify ok`） | `backend/apps/commands/registry/registry.go` |
| `demo:notes-count` | 是 | 是 | `backend/plugin/madong_demo/register.go`，通过 `RegisterPlugin` 注册，来源 `"plugin"`，打印 `demo_notes` 记录数 |

> 注意：`backend/apps/commands/maintenance/maintenance.go` 中定义了 `CacheClearCommand`（`Name()` 为 `cache:clear`），但 `init()` 没有把它注册到 `registry`，只注册了同名的进程内 target。因此 `cache:clear` 出现在 `RegisteredTargets()` 而不一定出现在命令中心的 `Commands()` 中；Web 终端的 `cache.clear` 键固定调用 `go run . cache:clear`（见 [5.4 Web 终端](terminal.md)）。编写新命令时请以 `registry.Commands()` 与 `registry.RegisteredTargets()` 的实际返回为准。

## 框架内置命令与运行方式

`backend/main.go` 仅调用 `laravel.Run(bootstrap.Options())`。`go.laravel.com` 自带框架级命令（如 `serve`、`route:list`、`list`、`migrate`、`migrate:status`、`db:seed`、`schedule:run`），与 `apps/commands` 注册的命令一起由 `backend/apps/admin/admin.go` 的 `app.Commands(commands.Commands()...)` 挂载：

开发期推荐用 `bash scripts/cli.sh <command>`（自动发现插件、自动识别 `../.tools/go/bin/go`，无需预构建 `madong.exe`）；`madong.exe` 仅由 `bash scripts/build-binary.sh` 的 `go build -o madong.exe .` 产出，名称与 Go `module` 名无关：

```bash
bash scripts/cli.sh list
bash scripts/cli.sh madong-download:template --admin
./madong.exe madong-plugin:sync --keys madong_demo   # 发布二进制也可用
go run . list
go run . route:list
go run . serve --port 8500
go run . migrate
go run . migrate:status
go run . db:seed
go run . schedule:run
go run . make:controller article
go run . jwt:secret --print
```

Web 终端目录中的 `migrate.status`、`cache.clear`、`lang.check` 三个 `custom` 命令分别固定调用 `go run . migrate:status`、`go run . cache:clear`、`go run . madong:lang:check`。

## 应用与插件扩展注册

- 应用模块：`commands.Register(commands.Entry{Source: "app:<name>", Target: "...", Handler: ...})`。
- 编译期插件：`coreplugin.RegisterCommands(coreplugin.CommandRegistration{Name, Description, Run})`，经 `backend/bootstrap/app.go` 的 `ApplyPluginExtensions()` 应用后由 `commands.RegisterPlugin` 同时登记为 CLI 与 target，不暴露任何 shell 执行。
- `commands.Schedule` 在 `backend/apps/admin/admin.go` 中通过 `app.Schedule(commands.Schedule)` 注册，见 [5.3 定时任务](crontab.md)。

## 相关章节

- [5.3 定时任务](crontab.md)：`ExecuteTarget` 白名单的调用方。
- [5.4 Web 终端](terminal.md)：与命令中心分离的 Golden 锁定固定 argv 目录。
