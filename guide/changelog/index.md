# 12.1 版本记录

本节如实说明仓库未提供 `CHANGELOG` 文件，并记录当前 `madong-forge` 的可核验基线；后续版本记录的维护约定与写法也一并给出。升级操作步骤见 [12.2 升级指南](upgrade.md)。

## 仓库现状

项目根目录与 `backend/` 下均**未提供 `CHANGELOG`、`CHANGELOG.md` 或等价的版本发布说明文件**。因此本节不虚构历史版本号、发布日期或变更条目，只记录可从源码直接核验的当前基线。

## 当前版本基线

| 项目 | 当前值 | 依据 |
| --- | --- | --- |
| Go module | `madong` | `backend/go.mod` 第一行 |
| Go 版本 | `go 1.27` | `backend/go.mod`、`backend/go.work`、`backend/plugin/go.mod` |
| 框架依赖 | `go.laravel.com v0.7.0` | `backend/go.mod`、`backend/plugin/go.mod` |
| MCP SDK | `github.com/modelcontextprotocol/go-sdk v1.9.1` | `backend/go.mod` |
| Go 工作区 | `use ( . ./plugin )`（主模块与插件子模块） | `backend/go.work` |
| 本地替换 | `replace madong/plugin => ./plugin`（根）、`replace madong => ..`（plugin 子模块） | `backend/go.mod`、`backend/plugin/go.mod` |
| 前端契约 | 共用契约前端 `template/admin` 的 315 个 `/adminapi` 接口条目 | `backend/AGENTS.md`、`backend/tests/fixtures/golden/route_contract.json`（315 条） |
| 应用形态 | 单租户，无 `platform` 或租户层；按应用分组的四层架构 | `backend/AGENTS.md` |
| 核心包 | `bootstrap/app.go` 安装 `install.New()`、`api.New()`、`admin.New()` | `backend/bootstrap/app.go` |
| API 前缀与健康检查 | `/adminapi`、`/up` | `backend/bootstrap/app.go` 的 `Routes` |
| 响应契约 | `{"code":0,"msg":"...","data":...}`；15 位以上整数转字符串 | `backend/core/foundation/envelope/envelope.go` |
| 项目配置 | `config/*.json` 内嵌默认值 → `config.local.json` → `MADONG_*` | `backend/config/config.go` |
| 插件模式 | `auto` / `source` / `binary`，编译期注册 | `backend/core/plugin/mode.go`、`backend/core/plugin/extensions.go`、`backend/bootstrap/plugin_imports.go` |
| 官方容器文件 | 未提供 Dockerfile / docker-compose.yml | 仓库文件清单，详见 [10.6 Docker 部署说明](../deploy/docker.md) |
| 队列/事件 | `jobs.All`、`listeners.All` 为空切片，仅预留 | `backend/apps/admin/jobs/jobs.go`、`backend/apps/admin/listeners/listeners.go` |
| MCP 扩展 | `core/mcp` 协议内核 + `apps/admin/mcp` 6 个内置工具 + 插件注册 + HTTP/STDIO | `backend/core/mcp/`、`backend/apps/admin/mcp/`、`backend/config/mcp.json`，详见 [6.1 MCP 工具现状](../backend/mcp/index.md) |
| 上传存储 | `StorageDriver` 抽象 + local / oss / cos / qiniu / s3 五种驱动、私有签名 URL | `backend/apps/admin/services/files/storage*.go`，详见 [5.6 文件上传](../backend/advanced/upload.md) |

> 提示：315 指的是接口契约快照 `backend/tests/fixtures/golden/route_contract.json` 中的条目数；`go run . route:list --json` 输出的是按框架路由表合并后的路由条目，两者统计口径不同。

## 已知未实现 / 未提供项

为避免误读，以下能力与文件在当前仓库中明确不存在：

- 无 `CHANGELOG` 发布日志。
- 无官方 `Dockerfile`、`docker-compose.yml`（[10.6 Docker 部署说明](../deploy/docker.md) 中的示例需自行维护）。
- 无已注册的队列 job 与事件 listener（[10.5 进程守护与定时任务](../deploy/supervisor.md)）。
- 无 Inertia/React 前端资源目录；后台前端为共用 `template/admin`，静态产物在 `backend/public/admin`（[10.3 前端静态资源](../deploy/frontend.md)）。

## 维护约定

后续如需建立版本记录，建议遵循以下约定：

1. **新增文件而非重写历史**：在 `backend/CHANGELOG.md`（或本手册对应版本页）追加新版本段落，不改写已发布条目；若本手册新增页面，按 `manual/AI-GUIDE.md` 的规则同步 `_sidebar.md` 与实际 `.md` 路径。
2. **按版本倒序，标注可核验事实**：每段以版本号与日期开头，区分「新增」「变更」「修复」「移除」，每条写明涉及的真实源码路径（如 `backend/apps/commands/schedule.go`）或命令。
3. **区分 madong-forge 与框架依赖版本**：分别记录 `madong` 自身变更与 `go.laravel.com` 依赖版本变更；框架升级按 [12.2 升级指南](upgrade.md) 与 `backend/.agents/skills/upgrading-laravel-go/SKILL.md` 的流程执行。
4. **记录契约与安全影响**：涉及 `/adminapi` 契约、权限码、JWT、迁移或配置项变更时，明确写出对部署与前端的影响，并链接到 [10.1 部署总览](../deploy/index.md) 或 [11.1 FAQ 总览](../faq/index.md)。
5. **发布前跑质量门禁**：执行 `bash scripts/check.sh`，并在记录中写明验证结果（`gofmt`、`go vet`、`go build`、`go test` 与依赖边界）。

### 版本记录写法示例

```markdown
## [vX.Y.Z] - YYYY-MM-DD

### 变更

- `backend/apps/commands/schedule.go`：说明变更点与影响。
- `backend/go.mod`：记录 `go.laravel.com` 版本从 vA.B.C 升级到 vD.E.F。

### 验证

- `bash scripts/check.sh`：通过 / 失败原因。
```

> 注意：上表与示例仅用于说明记录方式；当前仓库不存在 `vX.Y.Z` 发布记录，请勿将其当作已发布版本。

## 相关阅读

- [12.2 升级指南](upgrade.md)
- [9.2 目录与索引](../skills/catalog.md)
- [11.1 FAQ 总览](../faq/index.md)
