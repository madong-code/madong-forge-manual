# 8.1 开发流程

本节介绍 `backend/` 的日常开发入口：通过 `scripts/dev.sh` 自动烘焙插件并启动 Air 热重载，通过 `scripts/check.sh` 执行统一质量门禁与架构边界检查。所有路径相对 `D:\Work\go`。

## 本地开发启动

`backend/scripts/dev.sh`：

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT="$(cd "$(dirname "$0")/.." && pwd)"
cd "$ROOT"

bash scripts/gen_plugin_imports.sh

if ! command -v air >/dev/null 2>&1; then
  echo "air is required for hot reload (go install github.com/air-verse/air@latest)" >&2
  exit 1
fi

exec air -c .air.toml
```

在 `backend/` 下执行：

```bash
bash scripts/dev.sh
```

执行顺序：

1. 生成 `backend/bootstrap/plugin_imports.go`（自动发现带 `config/plugin.json` 与 `register.go` 的插件包）；
2. 检查 `air` 是否可用，缺失时提示 `go install github.com/air-verse/air@latest`；
3. 以 `air -c .air.toml` 启动热重载。

`backend/.air.toml` 关键配置：

| 配置项 | 值 |
| --- | --- |
| `tmp_dir` | `storage/framework/air` |
| `include_ext` | `["go"]` |
| `include_file` | `go.mod`、`go.sum`、`go.work`、`plugin/go.mod`、`plugin/go.sum`、`bootstrap/plugin_imports.go`、`.env`、`config/app.json`、`config.local.json` |
| `exclude_dir` | `bootstrap/ssr`、`node_modules`、`public`、`resources`、`storage` |
| `delay` | `300` 毫秒 |
| `send_interrupt` / `kill_delay` | `true` / `"20s"` |

> 提示：修改插件 Go 代码或新增插件后，`scripts/gen_plugin_imports.sh` 会更新静态导入；`bootstrap/plugin_imports.go` 已在 Air 的 `include_file` 中，因此会自动触发重建。

## 质量门禁：scripts/check.sh

在 `backend/` 下执行：

```bash
bash scripts/check.sh
```

门禁按以下顺序执行，任一步失败即退出：

| 步骤 | 检查内容 |
| --- | --- |
| `gofmt` | `gofmt -l .` 必须无输出 |
| `plugin imports` | `bash scripts/gen_plugin_imports.sh --check`，确认烘焙文件未过期 |
| `go vet` | `GOWORK=off go vet ./...` 与子模块 `(cd plugin && GOWORK=off go vet ./...)` |
| `go build` | `GOWORK=off go build ./...` 与 `(cd plugin && GOWORK=off go build ./...)` |
| `go test` | `GOWORK=off go test -count=1 ./...` 与 `(cd plugin && GOWORK=off go test -count=1 ./...)` |
| `dependency boundaries` | 四层架构与插件边界的静态导入检查（详见 [8.4 编码规范与架构边界](code-style.md)） |
| `.gitignore / layout` | 必备文件、忽略项、命令中心目录与遗留目录检查 |

> 注意：门禁统一使用 `GOWORK=off` 分别检查主模块与 `plugin` 子模块，确保两个 `go.mod` 都能独立构建；不要只依赖 `go.work` 联合构建通过。

## 常用开发命令

`backend/AGENTS.md` 列出的常用命令：

```bash
# 运行测试（可按名称过滤）
go test ./...
go test ./tests/feature -run Posts

# 运行应用命令
laravel route:list
laravel list
laravel migrate
go run . route:list        # 未安装 laravel CLI 时

# 静态检查与格式化
go vet ./...
gofmt -w .
```

## 最小开发闭环

1. 阅读同类既有实现（handler / service / model / enum）与 `backend/AGENTS.md`，匹配现有风格。
2. 按需使用 `make:*` 脚手架或手工新增文件（见 [8.3 代码生成与脚手架](codegen.md)）。
3. 注册路由与权限码，同步菜单种子（见 [8.2 新增业务模块](new-module.md)）。
4. 编写 HTTP feature 测试并运行 `go test ./tests/feature -run <Name>`（见 [8.5 测试指南](testing.md)）。
5. 提交前运行 `bash scripts/check.sh`，确认格式、构建、测试与架构边界全部通过。
6. 若涉及依赖升级或数据库迁移，参见 [8.6 升级与合并](upgrade.md)。

## 相关手册

- 插件开发总览：[7.1 插件开发总览](../plugin/index.md)
- 手册本身的使用方式：[使用文档](../../使用文档.md)
