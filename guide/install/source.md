# 3.2 源码获取与下载

本节给出 `madong-admin-go` 的源码获取地址、以项目根目录为起点的目录布局、`backend/` 与共用契约前端的关系，以及 `go.work` / `go.mod` 的模块组织方式，帮助确认源码完整后再进入安装流程。

## 源码获取

源码仓库地址：`https://github.com/madong-code/madong-admin-go.git`。获取 `madong-admin-go` 源码有两种方式，任选其一：

**方式一：Git 克隆（推荐，便于后续更新）**

```bash
git clone https://github.com/madong-code/madong-admin-go.git
cd madong-admin-go
```

**方式二：下载 ZIP 归档**

在浏览器打开 `https://github.com/madong-code/madong-admin-go`，点击 **Code → Download ZIP**，解压后得到项目根目录（如 `madong-admin-go-main/`）。

获取源码后，项目根目录下的 `backend/` 即本手册覆盖的 Go 后端；`template/*` 是共用契约前端（`template/admin`、`template/web`）。若仓库中不含 `template/*`，按下方「共用契约前端下载」补齐；**那个命令只下载共用契约前端，不下载后端源码**。

## 项目根目录结构

以项目根目录（获取源码后的顶层目录；下文所有路径均以此为起点）为例：

```text
<项目根目录>/
├── backend/                # 本手册覆盖的 Go 后端（module madong）
├── template/
│   ├── admin/              # 共用契约前端管理端（含 dist 构建产物）
│   └── web/                # 共用契约前端会员端
└── manual/                 # Docsify 手册目录
```

| 目录 | 说明 |
| --- | --- |
| `backend/` | `madong-admin-go` 后端源码与运行目录，是安装与启动的工作目录 |
| `template/admin` | 共用契约前端的管理端；开发期 `cd ../template/admin && pnpm dev`，生产构建产物在 `template/admin/dist` 并由后端 `/admin` 提供 |
| `template/web` | 会员端 Nuxt 前台，配合 `apps/api` 的 `/api/*` 接口（81 条，含会员 JWT） |

> 注意：本手册只覆盖 `backend`；`template/*` 是共用契约前端（`template/admin`、`template/web`），仅说明与后端静态服务、配置路径的衔接。若只下载了 `madong-admin-go` 后端源码而没有 `template/*`，可用下面的 `madong-download:template` 命令一键补齐。

## 共用契约前端下载

> 说明：本节的 `madong-download:template` 命令**不是获取 `madong-admin-go` 后端源码的方式**，仅用于补齐共用契约前端 `template/*`（及可选 `skills`）；执行前需先按上方步骤获取源码并进入 `backend/` 目录。

Go 后端在 `backend/apps/commands/install/template_download.go` 实现 `madong-download:template` 命令，同时注册为 CLI 与 crontab 进程内白名单 target。默认在项目根目录（即 `backend/` 的上一级，可用 `MADONG_WORKSPACE_ROOT` 覆盖）落盘：

| 模板 | 默认仓库（GitHub） | 落地目录 |
| --- | --- | --- |
| `single`（默认 admin 来源） | `https://github.com/madong-code/madong-single.git` | `template/admin` |
| `aura`（可选 admin 来源） | `https://github.com/madong-code/madong-aura.git` | `template/admin` |
| `web` | `https://github.com/madong-code/web-nuxt.git` | `template/web` |
| `skills`（可选） | `https://github.com/madong-code/madong-admin-saas-skills.git` | `skills` |

```bash
cd backend
bash scripts/cli.sh madong-download:template              # 下载 admin + web
bash scripts/cli.sh madong-download:template --admin      # 仅 admin
bash scripts/cli.sh madong-download:template --web -s     # web + skills
bash scripts/cli.sh madong-download:template --admin-variant=aura --mirror=gitee
bash scripts/cli.sh madong-download:template --method=zip --branch=main --force
bash scripts/cli.sh madong-download:template --admin --repo=file:///path/to/local.git
```

| 参数 | 说明 |
| --- | --- |
| `--admin` / `-a`、`--web` / `-w` | 只下载指定端；均不传时下载 admin + web |
| `--skills` / `-s` | 附加下载 skills 模板 |
| `--admin-variant` | `single`（默认）或 `aura`，两者统一重命名落到 `template/admin` |
| `--mirror` | `github`（默认）、`gitee`、`gitcode`；国内镜像强制绕过代理直连 |
| `--method` | `git`（默认，保留 `.git` 便于 `git pull` 更新）或 `zip`（下载归档并剥掉顶层目录，不含 `.git`） |
| `--branch` / `-b` | 分支，默认 `main` |
| `--force` / `-f` | 目标目录已存在时强制更新（默认跳过） |
| `--repo` | 单目标仓库地址覆盖，便于离线镜像/本地仓库验证 |

### 下载配置（根目录 `config/`）

命令内不硬编码仓库与镜像，默认配置来自 `backend/config/install.json` 的 `install.download` 段，由 `backend/config/config.go` 随 `app.json` 一起内嵌加载：

```json
{
  "install": {
    "download": {
      "default_branch": "main",
      "method": "git",
      "mirror": "github",
      "mirrors": { "github": { "repositories": { "single": "...", "aura": "...", "web": "...", "skills": "..." } } },
      "admin_variant": "single",
      "templates": { "admin": "template/admin", "web": "template/web" },
      "extra": { "skills": "skills" }
    }
  }
}
```

覆盖优先级（低→高）：`config/*.json` 内嵌默认 → `backend/config.local.json` 的 `install.download` → `MADONG_*` 环境变量；命令行参数最高。支持 `MADONG_INSTALL_DOWNLOAD_BRANCH`、`MADONG_INSTALL_DOWNLOAD_METHOD`、`MADONG_INSTALL_DOWNLOAD_MIRROR`、`MADONG_INSTALL_ADMIN_VARIANT`、`MADONG_INSTALL_DOWNLOAD_FALLBACK`。

下载方式：
- `git`：目标已是带 `origin` 的有效仓库时执行 `git pull origin <branch>`；否则先克隆到 `.template-tmp/`，再替换目标目录，避免半成品落盘。
- `zip`：按镜像归档模板生成地址（`github.com/{path}/archive/refs/heads/{branch}.zip` 等），用 `net/http` 下载后安全解压（剥离顶层目录、拒绝 `..` 穿越）；`gitee`/`gitcode` 强制直连。
- 补丁：修正 `tooling/node-utils`、`internal/node-utils` 的 `node ./scripts/build.mjs` → `pnpm exec tsdown`、根目录 `lefthook install` 追加 `|| exit 0`；web 端将构建脚本规范为 `nuxi generate && node scripts/ensure-index.mjs`（兼容上游已链式调用的新格式），仅在上游缺少 `scripts/ensure-index.mjs` 时写入内置脚本，不覆盖上游同名文件。

## 模块与 Go 工作区文件

`backend/go.mod` 声明主模块 `madong` 与 `go 1.27`，并将插件模块替换为本地目录：

```go
module madong

go 1.27

require (
	github.com/go-sql-driver/mysql v1.10.1
	github.com/golang-jwt/jwt/v5 v5.4.0
	github.com/google/uuid v1.6.0
	github.com/modelcontextprotocol/go-sdk v1.9.1
	github.com/mojocn/base64Captcha v1.3.8
	go.laravel.com v0.7.0
	golang.org/x/crypto v0.59.0
	madong/plugin v0.0.0
)

replace madong/plugin => ./plugin
```

`backend/go.work` 将两个模块纳入同一 Go 工作区：

```go
go 1.27

use (
	.
	./plugin
)
```

`backend/plugin/go.mod` 定义 `madong/plugin` 模块，内置示例插件 `demo`。构建与质量检查脚本（如 `scripts/check.sh`）使用 `GOWORK=off` 分别测试主模块与 `plugin` 模块，避免工作区模式掩盖插件独立依赖问题。

## 与安装前端的衔接

`/install` 向导使用共用契约安装前端，其构建产物已落盘在 `backend/public/install/`：

```text
backend/public/install/
├── assets/
├── config.json
├── favicon.ico
├── index.html
└── logo.png
```

- `backend/apps/install/web.go` 通过 `shared.SPAHandler(backend/public/install, "/install")` 提供 `/install` 与 `/install/*`。
- 界面通过 `/adminapi/install/*` 匿名接口读取协议、模式与版本信息，并通过 `EventSource`（GET）驱动 `/adminapi/install` SSE 安装流。

## 构建产物与发行包

| 产物 | 生成方式 | 说明 |
| --- | --- | --- |
| `backend/madong.exe` | `bash scripts/build-binary.sh` 中的 `go build -o madong.exe .` | 仅发布产物；可执行文件名由 `-o` 控制，与 Go `module` 名无关；需配合同目录 `.env`、`public/`、`storage/` |
| 开发命令入口 | `bash scripts/cli.sh <command>` | 自动发现插件并运行 `go run . "$@"`，未找到 `go` 时自动探测项目根目录下的 `../.tools/go/bin/go`，无需预先构建 `madong.exe` |
| 自包含发布包 | `bash scripts/build-binary.sh` | 扫描插件包生成 `bootstrap/plugin_imports.go`，同步插件前端资源到 `template/admin/src/plugin`，执行 `pnpm --dir ../template/admin build`，把产物打进 `backend/public/admin` 并构建二进制 |
| 插件导入清单 | `bash scripts/gen_plugin_imports.sh` | 生成 `backend/bootstrap/plugin_imports.go`（勿手工编辑） |

> 提示：若仅运行后端安装向导，不要求提前构建 `template/admin`；`backend/public/admin` 与 `backend/public/install` 已包含静态 SPA 产物，进入 [3.3 环境要求](./environment.md) 即可。
