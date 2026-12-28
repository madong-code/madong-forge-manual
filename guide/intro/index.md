# 1.1 项目概述

本节介绍 Madong Admin Go 移植版的定位、单租户边界、与共用前端模板的关系，以及相对 PHP/Webman 原版的主要差异；阅读后续章节前建议先了解这些前提。

## 项目定位

`backend` 是 madong-admin PHP/Webman 平台的 Go 移植实现，Go module 名为 `madong`，兼容共用 `template/admin` Vue Vben 前端及约 315 个 `/adminapi/*` 接口契约。程序入口为 `backend/main.go`：

```go
package main

import (
	laravel "go.laravel.com"
	"madong/bootstrap"
)

func main() {
	laravel.Run(bootstrap.Options())
}
```

后端同时承担以下职责：

| 能力 | 路径 / 入口 | 说明 |
| --- | --- | --- |
| 管理端 JSON API | `/adminapi/*` | `apps/admin` 提供鉴权、系统管理、内容、会员、运维、开发等接口 |
| 前台站点 API | `/adminapi/web/*` | `apps/api` 提供站点配置、站点菜单、友情链接等接口 |
| 安装向导接口 | `/adminapi/install/*` | `apps/install` 提供匿名探针、校验与 SSE 安装流 |
| 安装向导页面 | `/install`、`/install/*` | 静态 SPA，资源位于 `backend/public/install` |
| 管理端静态页面 | `/admin`、`/admin/*` | 静态 SPA，资源位于 `backend/public/admin` |
| 上传文件访问 | `/upload/*` | 带路径与扩展名校验的本地存储文件服务 |
| 健康检查 | `/up` | 由 `bootstrap.Options()` 的 `laravel.Routes.Health` 配置 |

## 单租户定位

本项目是**单租户标准版**，不存在 `apps/platform` 或租户层：

- `backend/apps/install/services/install/meta.go` 的 `EditionInfo()` 返回 `edition: "standard"`、`saas_mode: false`。
- `FrameworkInfo()` 中 `framework.supports_tenant` 为 `false`，`framework.name` 为 `madong-go`、`version` 为 `1.0.0`。
- `backend/apps/admin/routes.go` 中 `GET /adminapi/auth/tenant-mode` 固定返回 404，使单租户登录页按「标准模式」处理，不出现租户选择器。
- 数据库表结构中保留的 `platform` 相关注释仅为原版字段兼容，不提供多租户隔离逻辑。

> 提示：所有业务查询默认作用于单一数据库（`.env` 中的 `DATABASE_URL`），不需要传递 `X-Tenant-Id` 做数据隔离；CORS 允许列表中保留了 `X-Tenant-Id` 头仅为兼容前端通用请求。

## 与共用 template/admin 的关系

工作区根目录 `D:\Work\go` 下并列放置 `backend/`、`template/admin/`、`template/web/`：

- `template/admin` 是共用的 Vue Vben 管理端前端模板，开发期通过 `pnpm dev`（`VITE_NITRO_MOCK=false`）将 `/adminapi` 指向 `127.0.0.1:8500`；构建产物在 `template/admin/dist`，后端通过 `/admin` 提供静态服务。
- `template/web` 是共用会员端模板，与 `apps/api` 的前台站点接口配套。
- `backend/public/admin` 与 `backend/public/install` 存放构建后的静态资源，用于脱离源码目录运行二进制。
- `backend/config/app.json` 中的 `plugin.admin_template`、`plugin.web_template`、`lang.admin_locales`、`lang.web_locales` 指向上述模板目录，插件引擎可据此同步前端插件资源。

> 注意：本手册只覆盖 `backend` 后端实现，`template/*` 是共用前端模板，不包含前端开发章节。

## 与 PHP/Webman 版的差异

| 维度 | PHP/Webman 版 | Go 移植版 |
| --- | --- | --- |
| 运行时 | PHP + Webman | Go 1.27 + `go.laravel.com` v0.3.0，`laravel.Run(bootstrap.Options())` |
| 应用装配 | 框架配置 + 应用插件 | `backend/bootstrap/app.go` 以 `laravel.Package` 安装 `install`、`api`、`admin` 三个包 |
| 分层结构 | `app/` 下 controller/service/dao/model/validate/schema | 四层：入口 / handlers / services / 数据与基础设施；不设 `dao/`、`schema/` 层 |
| 插件加载 | 动态加载 PHP 插件 | 编译期注册：`plugin/<key>/register.go` + `bootstrap/plugin_imports.go`，由 `ApplyPluginExtensions()` 应用 |
| 权限校验 | casbin | `middleware.Permission` 校验 `sys_role_menu` → `sys_menu.code` 权限码集合 |
| 配置分层 | `config/*.php` | 内嵌 `config/app.json` < `config.local.json` < `MADONG_*` 环境变量；框架 DB/JWT/LOG 仍在 `.env` |
| 市场授权配置 | `config/madong.php` | `sys_config` 表的 `madong` 行（`core/plugin/remote.go` 的 `LoadMarketConfig`/`SaveMarketConfig`），环境变量兜底 |
| 响应封装 | `Json::success/fail`，大整数转字符串 | `core/foundation/envelope` 保持同协议，超过 15 位的 JSON 整数序列化为字符串 |
| 安装流程 | PHP SSE 安装器 | `apps/install/services/install/install.go` 复刻 6 阶段 SSE 流程，最后写 `install.lock` |

## 阅读路径

| 顺序 | 文档 | 内容 |
| --- | --- | --- |
| 1 | [1.2 技术栈](./tech-stack.md) | 依赖、`.env` 分组与工具链 |
| 2 | [1.3 整体架构](./architecture.md) | 启动装配、四层边界与插件注册 |
| 3 | [1.4 目录结构](./directory.md) | `backend/` 完整目录树与逐项说明 |
| 4 | [1.5 核心特性](./features.md) | CRUD、JWT/RBAC、插件、SSE 等能力 |
| 5 | [2.1 快速开始](../getting-started/index.md) | 构建、启动与常用命令 |
| 6 | [3.1 安装总览](../install/index.md) | 安装步骤与向导流程 |
