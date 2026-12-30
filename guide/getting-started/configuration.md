# 2.4 配置体系

本节说明 `backend` 的两类配置来源：项目级路径配置（`backend/config/` 的三层覆盖与 `MADONG_*` 环境变量）和框架级运行配置（`backend/.env`），并列出全部 `MADONG_*` 变量名、默认值及 `market` 授权配置。

## 配置分层与优先级

`backend/config/config.go` 通过 `//go:embed *.json` 内嵌 `config/app.json`、`config/install.json`、`config/mcp.json` 与 `config/review.json`，在 `bootstrap.Options()` 的第一步 `config.Load()` 中按以下顺序解析（**从低到高**）：

```text
1. config/*.json 内嵌默认（app.json / install.json / mcp.json / review.json）
2. backend/config.local.json（可选，本地覆盖）
3. MADONG_* 环境变量（最高优先级）
```

`LoadFrom(base)` 先用 `loadEmbedded()` 载入默认 `Config`，再读取 `base/config.local.json`（若存在且 JSON 可解析）通过 `merge()` 合并非空字段，随后执行 `applyEnv(cfg)` 与 `normalize(cfg)`，最后缓存到 `current` 供 `config.Get()` 读取。相对路径由 `Config.Abs` 解析到 backend 根目录，共用契约前端路径由 `Config.ProjectPath` 解析（非 `binary` 模式且存在同级 `template` 目录时锚定到项目根目录，即 `backend/` 的上一级）。

> 提示：`config.local.json` 为可选文件，不在源码仓库中跟踪；适合本地覆盖路径而不改动 `config/app.json`。`config/review.json` 是审核多态配置本身（对应 PHP `config/morph_map.php` + `config/review.php`），直接反序列化到 `cfg.Review`，不是根 `Config` 的字段。

## 内嵌默认配置

`backend/config/app.json` 内容：

```json
{
  "plugin": {
    "mode": "auto",
    "root": "plugin",
    "runtime": "storage/plugin",
    "admin_template": "template/admin/src/plugin",
    "web_template": "template/web/app/plugin"
  },
  "lang": {
    "default": "zh_CN",
    "locales": ["zh_CN", "en"],
    "framework_root": "lang",
    "admin_locales": ["template/admin/src/locales/langs", "template/admin/src/lang"],
    "web_locales": ["template/web/src/locales"]
  },
  "upload": {
    "root": "storage/app/public"
  }
}
```

`normalize()` 保证上述核心字段即使被清空也回落到同一组默认值（`MADONG_LANG_LOCALES` 按逗号分割并去除空白项）。

## 全部 MADONG_* 环境变量

### 项目级路径与语言（`config/config.go` 的 `applyEnv`）

| 环境变量 | 对应字段 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `MADONG_PLUGIN_MODE` | `plugin.mode` | `auto` | 插件模式：`auto` / `source` / `binary`；`auto` 由 `core/plugin/mode.go` 检测同级 `template/admin` 与 `template/web` |
| `MADONG_PLUGIN_ROOT` | `plugin.root` | `plugin` | 插件源码根目录 |
| `MADONG_PLUGIN_RUNTIME` | `plugin.runtime` | `storage/plugin` | 插件运行时可写目录 |
| `MADONG_PLUGIN_ADMIN_TEMPLATE` | `plugin.admin_template` | `template/admin/src/plugin` | 管理端共用契约前端的插件资源目录 |
| `MADONG_PLUGIN_WEB_TEMPLATE` | `plugin.web_template` | `template/web/app/plugin` | 会员端共用契约前端的插件资源目录 |
| `MADONG_LANG_DEFAULT` | `lang.default` | `zh_CN` | 默认语言；`core/lang.DefaultLocale()` 读取此值 |
| `MADONG_LANG_LOCALES` | `lang.locales` | `["zh_CN", "en"]` | 逗号分隔的可用语言列表，例如 `MADONG_LANG_LOCALES=zh_CN,en` |
| `MADONG_UPLOAD_ROOT` | `upload.root` | `storage/app/public` | 上传文件根目录 |

> 注意：`lang.framework_root`、`lang.admin_locales`、`lang.web_locales` 有内嵌默认值，但 `applyEnv` 未提供对应的 `MADONG_*` 覆盖变量。

### 应用市场与授权（`core/plugin/remote.go` 的 `LoadMarketConfig`）

| 环境变量 | 对应字段 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `MADONG_MARKET_HOST` | `MarketConfig.MarketHost` | `https://madong.tech` | 市场服务主机 |
| `MADONG_COMPANY_NAME` | `MarketConfig.CompanyName` | `-` | 授权企业名称 |
| `MADONG_DOMAIN` | `MarketConfig.Domain` | `-` | 授权域名 |
| `MADONG_AUTH_CODE` | `MarketConfig.AuthCode` | 空字符串 | 授权码 |
| `MADONG_AUTH_SECRET` | `MarketConfig.AuthSecret` | 空字符串 | 授权密钥，用于 `HMAC-SHA256` 签名 |

`LoadMarketConfig` 先以以上环境变量为兜底配置，再读取 `sys_config` 表中 `code='madong'` 行的 `content` JSON；该行中非空字段会覆盖环境变量。`SaveMarketConfig` 将配置 upsert 到 `sys_config` 的 `madong` 行，使后台修改无需重启即可生效。当 `AuthCode` 或 `AuthSecret` 为空时，市场列表类请求降级为空结果，远程下载地址请求返回「授权配置缺失」错误。

### 安装环境与下载配置（`config/config.go` 的 `applyEnv`）

| 环境变量 | 对应字段 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `MADONG_INSTALL_ENVIRONMENT` | `install.env.environment` | `auto` | `auto` / `development` / `production`；`auto` 由 `APP_ENV` 推导 |
| `MADONG_INSTALL_BASE_PATH` | `install.env.base_path` | 空 | 锚定 `.env` 与 `storage/install.lock` 所在应用根目录 |
| `MADONG_INSTALL_AUTO_CREATE_DIRS` | `install.env.auto_create_dirs` | `false` | 环境检测是否自动创建目录与 `.env` |
| `MADONG_INSTALL_ALLOW_IN_PRODUCTION` | `install.env.allow_in_production` | `true` | 生产环境是否允许安装/卸载/更新插件 |
| `MADONG_INSTALL_DOWNLOAD_BRANCH` | `install.download.default_branch` | `main` | 下载默认分支 |
| `MADONG_INSTALL_DOWNLOAD_METHOD` | `install.download.method` | `git` | 下载方式 |
| `MADONG_INSTALL_DOWNLOAD_MIRROR` | `install.download.mirror` | `github` | 镜像源（`github`/`gitee`/`gitcode`） |
| `MADONG_INSTALL_ADMIN_VARIANT` | `install.download.admin_variant` | `single` | 管理端模板变体 |
| `MADONG_INSTALL_DOWNLOAD_FALLBACK` | `install.download.fallback_enabled` | `false` | 是否启用镜像回退 |

`backend/apps/install/services/install/doc.go` 的 `basePath()` 优先级为 `APP_BASE_PATH`（非 `MADONG_*` 前缀） > `install.env.base_path` > `Config.BasePath` > 自动向上探测项目根。安装锁优先写入 `storage/install.lock`（可写运行时目录），同时兼容旧版根目录 `install.lock`；二进制只读部署可用 `APP_INSTALLED=true` 声明已安装，用 `APP_ALLOW_INSTALL=true` 显式开放重装。详见 [3.5 安装向导](../install/wizard.md)。

## 框架级 .env 配置分组

框架配置（数据库、JWT、日志、缓存、队列等）由 `go.laravel.com/config` 从 `backend/.env` 读取，详见 [1.2 技术栈](../intro/tech-stack.md) 中的分组表。核心连接项：

```dotenv
APP_URL=http://127.0.0.1:8500
DATABASE_URL=mysql://root:root@127.0.0.1:3306/madong_go
JWT_SECRET=99d2b7afa8037adc14d05e1cfa30dcfb7836ce3d9dde12882ec441b9807f2d7f
JWT_ISSUER=webman
JWT_ACCESS_TTL=7200
JWT_REFRESH_TTL=604800
CACHE_STORE=database
QUEUE_CONNECTION=database
REDIS_URL=redis://127.0.0.1:6379
```

> 提示：安装向导在 6/6 阶段通过 `SaveDatabaseConfig` 更新 `.env` 的 `DB_*`、`DATABASE_URL`、`REDIS_*`、`REDIS_URL`，并由 `ensureJWTSecret` 确保 `JWT_SECRET` 为足够强度的随机值。

## 相关文档

- [2.6 国际化](./i18n.md)：`MADONG_LANG_DEFAULT` / `MADONG_LANG_LOCALES` 的实际使用
- [2.5 数据库操作](./database.md)：`DATABASE_URL` 与迁移/种子命令
- [3.4 后端安装](../install/backend.md)：`.env` 的配置与启动流程
