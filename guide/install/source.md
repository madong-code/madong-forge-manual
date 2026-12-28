# 3.2 源码获取与下载

本节给出 `madong-forge` 的源码获取地址、`D:\Work\go` 工作区的目录布局、`backend/` 与共用契约前端的关系，以及 `go.work` / `go.mod` 的模块组织方式，帮助确认源码完整后再进入安装流程。

## 源码获取

通过 `https://github.com/madong-code/madong-forge.git` 获取 `madong-forge` 源码。仓库中 `backend/` 是后端源码与运行目录，`template/*` 是共用契约前端（`template/admin`、`template/web`）。

## 工作区结构

当前工作区 `D:\Work\go` 的主要目录：

```text
D:\Work\go/
├── .tools/go/bin/          # 本机 Go 工具链
├── backend/                # 本手册覆盖的 Go 后端（module madong）
├── template/
│   ├── admin/              # 共用契约前端管理端（含 dist 构建产物）
│   └── web/                # 共用契约前端会员端
└── manual/                 # Docsify 手册目录
```

| 目录 | 说明 |
| --- | --- |
| `backend/` | `madong-forge` 后端源码与运行目录，是安装与启动的工作目录 |
| `template/admin` | 共用契约前端的管理端；开发期 `cd ../template/admin && pnpm dev`，生产构建产物在 `template/admin/dist` 并由后端 `/admin` 提供 |
| `template/web` | 共用契约前端的会员端，配合 `apps/api` 的 `/adminapi/web/*` 接口 |
| `.tools/go/bin` | 本机 Go 工具链路径，未加入系统 PATH 时需手动设置 |

> 注意：本手册只覆盖 `backend`；`template/*` 是共用契约前端（`template/admin`、`template/web`），仅说明与后端静态服务、配置路径的衔接。

## 模块与工作区文件

`backend/go.mod` 声明主模块 `madong` 与 `go 1.27`，并将插件模块替换为本地目录：

```go
module madong

go 1.27

require (
	github.com/go-sql-driver/mysql v1.10.1
	github.com/golang-jwt/jwt/v5 v5.4.0
	github.com/google/uuid v1.6.0
	github.com/mojocn/base64Captcha v1.3.8
	go.laravel.com v0.3.0
	golang.org/x/crypto v0.59.0
	madong/plugin v0.0.0
)

replace madong/plugin => ./plugin
```

`backend/go.work` 将两个模块纳入同一工作区：

```go
go 1.27

use (
	.
	./plugin
)
```

`backend/plugin/go.mod` 定义 `madong/plugin` 模块，内置示例插件 `madong_demo`。构建与质量检查脚本（如 `scripts/check.sh`）使用 `GOWORK=off` 分别测试主模块与 `plugin` 模块，避免工作区模式掩盖插件独立依赖问题。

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
| `backend/madong.exe` | `go build -o madong.exe .` | 直接编译的主程序，需配合同目录 `.env`、`public/`、`storage/` |
| 自包含发布包 | `bash scripts/build-binary.sh` | 扫描插件包生成 `bootstrap/plugin_imports.go`，同步插件前端资源到 `template/admin/src/plugin`，执行 `pnpm --dir ../template/admin build`，把产物打进 `backend/public/admin` 并构建二进制 |
| 插件导入清单 | `bash scripts/gen_plugin_imports.sh` | 生成 `backend/bootstrap/plugin_imports.go`（勿手工编辑） |

> 提示：若仅运行后端安装向导，不要求提前构建 `template/admin`；`backend/public/admin` 与 `backend/public/install` 已包含静态 SPA 产物，进入 [3.3 环境要求](./environment.md) 即可。
