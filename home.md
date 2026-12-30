# madong-admin-go 开发手册

本手册覆盖 **backend** 部分的源码架构、开发、扩展与部署说明。`template/*`（`template/admin`、`template/web`）为共用契约前端，不在本手册范围内。文档基于 `backend/` 真实源码编写，示例命令与字段均可在源码中定位。

## 一、文档导航

| 序号 | 板块 | 说明 | 入口 |
| --- | --- | --- | --- |
| 01 | 介绍 | 项目定位、技术栈、整体架构、目录结构、核心特性 | [进入](guide/intro/index.md) |
| 02 | 入门指引 | 快速开始、架构概览、模块结构、配置体系、数据库操作、国际化 | [进入](guide/getting-started/index.md) |
| 03 | 安装指南 | 源码获取、环境要求、后端安装、安装向导 | [进入](guide/install/index.md) |
| 04 | 基础功能 | 控制器、服务层、模型与枚举、校验、查询协议、权限、中间件、路由、CRUD、缓存、日志 | [进入](guide/backend/basic/index.md) |
| 05 | 高级功能 | 命令行、定时任务、Web 终端、SSE、文件上传、站内消息、队列与事件现状、运维监控 | [进入](guide/backend/advanced/index.md) |
| 06 | MCP 工具 | 实现现状、配置与鉴权、接入与扩展、工具清单 | [进入](guide/backend/mcp/index.md) |
| 07 | 插件开发 | 目录结构、安装卸载生命周期、扩展注册、数据库与菜单、共用契约前端与资源、插件命令 | [进入](guide/plugin/index.md) |
| 08 | 二开指南 | 开发流程、新增业务模块、代码生成、编码规范、测试、升级与合并 | [进入](guide/dev-guide/index.md) |
| 09 | Skills | `.agents/skills` 技能包目录、使用方式与自定义编写 | [进入](guide/skills/index.md) |
| 10 | 部署 | 部署总览、二进制构建、静态资源、Nginx、进程守护与定时任务、Docker 说明 | [进入](guide/deploy/index.md) |
| 11 | 常见问题 | FAQ 总览、后端问题、部署问题 | [进入](guide/faq/index.md) |
| 12 | 更新日志 | 版本记录与升级指南 | [进入](guide/changelog/index.md) |
| — | 文档站使用 | 本地预览、部署、新增文档、图片约定 | [使用文档](使用文档.md) |

## 二、快速开始（安装）

从零跑通本地后端环境的顺序：

1. [3.2 源码获取与下载](guide/install/source.md) — 确认以项目根目录为起点的 `backend/` 与共用 `template/` 目录结构
2. [3.3 环境要求](guide/install/environment.md) — Go 1.27、MySQL、Redis 可选、Node/pnpm（共用前端）
3. [3.4 后端安装](guide/install/backend.md) — 配置 `.env`、构建并以 `--port 8500` 启动
4. [3.5 安装向导](guide/install/wizard.md) — 通过 `/install` 建表、初始化数据、创建管理员

## 三、按角色推荐阅读路径

### 新成员

1. [项目概述](guide/intro/index.md)
2. [目录结构](guide/intro/directory.md)
3. [快速开始](guide/getting-started/index.md)
4. [配置体系](guide/getting-started/configuration.md)

### 后端开发

1. [架构概览](guide/getting-started/architecture.md)
2. [控制器](guide/backend/basic/controller.md)
3. [服务层](guide/backend/basic/service.md)
4. [通用 CRUD](guide/backend/basic/crud.md)
5. [认证与权限](guide/backend/basic/permission.md)

### 插件开发

1. [插件开发总览](guide/plugin/index.md)
2. [插件目录结构](guide/plugin/directory.md)
3. [后端扩展注册](guide/plugin/backend-plugin.md)
4. [插件数据库与菜单](guide/plugin/database.md)

### 运维部署

1. [部署总览](guide/deploy/index.md)
2. [后端部署与二进制构建](guide/deploy/backend.md)
3. [Nginx 配置](guide/deploy/nginx.md)
4. [进程守护与定时任务](guide/deploy/supervisor.md)

## 四、资源与图片约定

- 静态图片统一放在 `assets/img/<板块>/` 目录，按板块分子目录存放。
- 文档中用相对路径引用：`![说明](assets/img/backend/example.png)`。
- `assets/libs/` 存放 Docsify 运行时依赖，由站点自动加载，**不要手动编辑**。
- 站点基于 Docsify 构建，`.md` 源文件直接渲染，无需打包；部署时把整个目录放到静态服务器根下即可。

---

## 五、文档维护约定

1. **一节一文件**：新增 `.md` 后同步登记 `_sidebar.md`，否则不会出现在导航中。
2. **代码即文档**：示例命令与配置项必须来自真实源码，不臆造 API。
3. **改代码同步改文档**：涉及目录结构、配置项、接口约定的改动需同步更新。
4. **图片归资源区**：图片统一放 `assets/img/`，不在文档目录散落。
