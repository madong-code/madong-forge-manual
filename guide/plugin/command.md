# 7.7 插件命令

插件生命周期命令集中在 `backend/apps/commands/plugin/`：`plugin.go` 承载单个插件的 list/install/uninstall/delete/migrate/install-deps，`batch.go` 承载同步源、导出与批量操作。各命令在 `init()` 中通过 `registry.Register(registry.Entry{Source: "framework", CLI: c})` 注册到命令中心，并按需注册同名进程内白名单 target，供 crontab 等内部调用。

## 命令清单

| 命令 | 参数 / 标志 | 作用 |
| --- | --- | --- |
| `madong-plugin:list` | 无 | 扫描本地插件包，输出 Key / Title / Version / Installed 表格 |
| `madong-plugin:install` | `KEY`（必填）、`--source local\|remote`（默认 `local`） | 调用 `coreplugin.Install` 执行安装流水线 |
| `madong-plugin:uninstall` | `KEY`（必填） | 调用 `coreplugin.Uninstall` 执行卸载流水线 |
| `madong-plugin:delete` | `KEY`（必填） | 调用 `coreplugin.Delete` 删除已卸载的插件包及数据库记录 |
| `madong-plugin:migrate` | 无 | 调用 `coreplugin.SyncPlugins`，把本地清单同步到 `sys_plugin` |
| `madong-plugin:install-deps` | `--key`（可选） | 调用 `coreplugin.ReinstallDependencies`，合并/补装依赖声明 |

### 同步、导出与批量命令（`plugin/batch.go`）

| 命令 | 参数 / 标志 | 进程内 target | 作用 |
| --- | --- | --- | --- |
| `madong-plugin:sync` | `--keys`（逗号分隔，默认全部） | 是 | `coreplugin.SyncSource`，同步本地插件清单到 `sys_plugin` |
| `madong-plugin:export` | `KEY`（必填）、`--out` | 否 | `coreplugin.ExportZip`，打包当前插件源码为 `storage/plugin/<key>.zip` |
| `madong-plugin:batch-build` | `--keys`、`--all` | 是 | `coreplugin.BatchBuild`，逐个 `Publish` 并生成 `storage/plugin/batch_<timestamp>.zip` |
| `madong-plugin:batch-install` | `--keys`、`--source local\|remote\|release` | 是 | `coreplugin.BatchInstall`，逐条执行安装流水线 |
| `madong-plugin:batch-uninstall` | `--keys` | 是 | `coreplugin.BatchUninstall`，逐条执行卸载流水线 |

对应后台 API 与 zip 产物说明见 [7.3 安装与卸载生命周期](lifecycle.md)。

> 提示：开发期可直接运行 `bash scripts/cli.sh <command>`（免构建 `madong.exe`），或 `go run . <command>`；发布二进制使用 `./madong.exe <command>`（见 `backend/AGENTS.md`）。

## CLI 与进程内目标

`backend/apps/commands/plugin/plugin.go` 的 `init()` 同时注册：

| 名称 | CLI 命令实现 | 进程内 `Target` Handler |
| --- | --- | --- |
| `madong-plugin:list` | `PluginListCommand` | `coreplugin.ScanLocalModules(p, "")` 输出 `code version` 行 |
| `madong-plugin:migrate` | `PluginMigrateCommand` | `coreplugin.SyncPlugins(ctx, cmdutil.PluginPaths())` |
| `madong-plugin:install-deps` | `PluginInstallDepsCommand` | 返回 `"dependency declarations merged"` |

进程内目标由 `backend/apps/commands/registry/registry.go` 的 `ExecuteTarget` 白名单调度，不接受 shell 字符串。

## 参数与事件输出

`PluginLifecycleCommand` 承载 `install` / `uninstall` / `delete` 三个动作：

```go
func (c *PluginLifecycleCommand) Flags(f *flag.FlagSet) {
	f.StringVar(&c.Source, "source", "local", "Install source: local or remote")
}

func (c *PluginLifecycleCommand) Arguments() []laravel.Argument {
	return []laravel.Argument{{Name: "KEY", Description: "Plugin key", Required: true}}
}
```

`commandSender(out)` 把 `coreplugin.Sender` 收到的 `sse.Event` 转成控制台输出：`error` → `out.Errorf`，`warning` → `out.Warnf`，其余 → `out.Linef("%s: %s", ev.Name, msg)`。消息文本取自 `ev.Payload.Data["message"]`。

## 常用示例

```bash
# 列出所有本地插件包及其安装状态
laravel madong-plugin:list

# 安装本地示例插件
laravel madong-plugin:install madong_demo --source local

# 从远程包安装（默认源为 local，install 时显式指定 remote）
laravel madong-plugin:install madong_demo --source remote

# 卸载插件
laravel madong-plugin:uninstall madong_demo

# 删除已卸载插件包
laravel madong-plugin:delete madong_demo

# 同步本地清单到 sys_plugin
laravel madong-plugin:migrate

# 仅处理某个插件的依赖声明
laravel madong-plugin:install-deps --key madong_demo

# 处理所有已安装插件的依赖声明
laravel madong-plugin:install-deps
```

## 插件自定义命令：demo:notes-count

示例插件在 `backend/plugin/madong_demo/register.go` 中通过 `coreplugin.RegisterCommands` 注册：

```go
coreplugin.RegisterCommands(coreplugin.CommandRegistration{
	Name:        "demo:notes-count",
	Description: "查看示例插件 demo_notes 记录数",
	Run: func(ctx context.Context, _ []string) error {
		count, err := svcn.Count(ctx)
		if err != nil {
			return err
		}
		fmt.Printf("demo_notes: %d\n", count)
		return nil
	},
})
```

`backend/bootstrap/plugin.go` 的 `ApplyPluginExtensions` 调用 `commands.RegisterPlugin(c)`，把该命令同时注册为 CLI 命令与进程内白名单目标：

```bash
laravel demo:notes-count
```

输出形如 `demo_notes: 1`（示例种子写入一条记录）。

> 注意：`backend/plugin/madong_demo/register.go` 的 `init()` 只有在插件被 `backend/bootstrap/plugin_imports.go` 静态导入时才执行；新增自定义命令后需运行 `bash scripts/gen_plugin_imports.sh` 并重新构建二进制。相关命令中心实现见 [8.4 编码规范与架构边界](../dev-guide/code-style.md)，安装流水线见 [7.3 安装与卸载生命周期](lifecycle.md)。
