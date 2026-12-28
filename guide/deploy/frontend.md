# 10.3 前端静态资源

本节说明 `madong-forge` 后台与安装向导的静态 SPA 如何由 Go 后端提供，包括 `/admin/*`、`/install/*`、`/upload/*` 的路由归属、`shared.SPAHandler` 与 `ServeWithGzip` 的行为，以及 `template/*` 共用契约前端与 `public/` 构建产物的关系。

## 静态路由映射

| URL | 源文件目录 | 注册位置 | 处理方式 |
| --- | --- | --- | --- |
| `/admin`、`/admin/{path...}` | `backend/public/admin` | `backend/apps/admin/web.go` | `shared.SPAHandler(adminDir, "/admin")` |
| `/_app.config.js`、`/js/{path...}`、`/css/{path...}` | `backend/public/admin` | `backend/apps/admin/web.go` | `shared.AssetDirHandler(adminDir)` |
| `/install`、`/install/{path...}` | `backend/public/install` | `backend/apps/install/web.go` | `shared.SPAHandler(dir, "/install")` |
| `/upload/{path...}` | `backend/storage/app/public`（及 `public/upload`） | `backend/apps/admin/web.go` | `uploadHandler(base, storageRoot)` |
| `/logo`、`/logo.png`、`/favicon.ico` | `backend/public/` 回落 `backend/public/install/` | `backend/apps/admin/web.go` | `shared.AssetHandler(...)` |
| `/` | 无静态文件 | `backend/apps/admin/web.go` | `web.JSON({"app":"madong-admin","mode":"api"})` |
| `/up` | 无 | `backend/bootstrap/app.go` | 框架健康检查 |
| `/adminapi/*` | 无 | `backend/bootstrap/app.go` 的 `APIPrefix` | JSON API 与 SSE |

> 提示：`apps/admin/web.go` 的注释指出，构建后的 admin bundle 使用根相对资源路径（`/js/*`、`/css/*`、`/_app.config.js`），即使页面挂在 `/admin` 下也是如此，因此这些路径由 `AssetDirHandler` 直接从 `public/admin` 提供，而不是走 SPA 的 `index.html` 回落。

## shared.SPAHandler 行为

`backend/apps/shared/static.go` 中的 `SPAHandler(dir, urlPrefix)` 负责提供 SPA 文件：

1. 只接受 `GET` 与 `HEAD`，其他方法返回 `405 Method Not Allowed`。
2. 去掉 `urlPrefix` 与首尾 `/` 得到相对路径 `rel`；`rel` 为空时设为 `index.html`。
3. 用 `SafeRelative(rel)` 拒绝路径穿越、`\`、盘符、`://` 与 NUL 字节，不合法返回 `400 Bad Request`。
4. 用 `IsInside(file, absDir)` 与 `IsRegularFile(file)` 确保文件位于目录内且为普通文件；不存在或越界时回落到 `index.html`，并以 `text/html; charset=utf-8` 返回。
5. 命中文件时通过 `ServeWithGzip` 输出，MIME 类型由 `ContentTypeOf` 按扩展名推导，缺省为 `text/html; charset=utf-8`。

## ServeWithGzip 预压缩

`ServeWithGzip(w, r, file, contentType)` 的逻辑：

- 若请求头 `Accept-Encoding` 包含 `gzip` 且同目录存在 `<file>.gz` 普通文件，则设置 `Content-Encoding: gzip`、`Vary: Accept-Encoding` 与推导出的 `Content-Type`，通过 `http.ServeFile` 输出 `.gz` 文件。
- 否则直接输出原始文件。

`AssetDirHandler` 同样使用 `ServeWithGzip`，MIME 缺省值为 `application/octet-stream`；`AssetHandler` 则在多个候选文件中取第一个存在的普通文件。

## /upload 文件访问

`uploadHandler` 位于 `backend/apps/admin/web.go`，提供本地存储的上传文件：

- 仅允许 `GET` / `HEAD`；`rel` 为空或 `!shared.SafeRelative(rel)` 返回 `400`。
- 扩展名黑名单默认包含 `php`、`html`、`htm`、`jsp`、`asp`、`aspx`、`exe`、`bat`、`sh`、`cmd`、`js`；可通过 `sys_config` 中 `code='upload'` 的 `exclude` 配置覆盖，命中时返回 `403`。
- 依次在以下候选路径查找（并校验 `IsInside` 与 `IsRegularFile`）：
  1. `storage/app/public/<rel>`
  2. `storage/app/public/<dirname>/<rel>`（`dirname` 来自 `sys_config` 中 `code='local'` 的 `root_dir`/`dirname`，默认 `upload`）
  3. `storage/app/public/upload/<rel>`
  4. `storage/app/public/uploads/<rel>`
  5. `public/upload/<rel>`
  6. 回退查询 `sys_upload` 表中 `base_path='/upload/'+rel` 的记录，按 `path` / `base_path` 解析，且必须仍位于 public storage root 内
- 找到后 `http.ServeFile` 输出，否则 `404`。

> 注意：上传目录默认是 `backend/storage/app/public`（`backend/config/app.json` 的 `upload.root`，可由 `MADONG_UPLOAD_ROOT` 覆盖）。部署时该目录必须可写并做持久化，否则重启或重新发布后已上传文件会丢失。

## 共用契约前端 template/* 与 public/* 的关系

| 目录 | 角色 | 部署时需要吗 |
| --- | --- | --- |
| `template/admin` | Vue Vben Admin 共用契约前端（`../template/admin`，含 `src/plugin`、`dist`） | 源码模式与构建机需要；二进制模式运行时不需要 |
| `template/web` | 共用契约前端（前台），`Paths.Mode()` 的 `auto` 检测会看它是否存在 | 源码模式按需；二进制模式不需要 |
| `backend/public/admin` | `pnpm --dir ../template/admin build` 后的 `dist` 拷贝，由 `/admin/*` 提供 | 必需 |
| `backend/public/install` | 共用 madong install 前端静态 SPA，由 `/install/*` 提供 | 必需 |

`backend/config/app.json` 中的共用契约前端路径配置：

```json
{
  "plugin": {
    "mode": "auto",
    "admin_template": "template/admin/src/plugin",
    "web_template": "template/web/app/plugin"
  }
}
```

对应环境变量 `MADONG_PLUGIN_ADMIN_TEMPLATE`、`MADONG_PLUGIN_WEB_TEMPLATE`，以及 `config.local.json` 中的 `plugin.admin_template` / `plugin.web_template`。`backend/scripts/build-binary.sh` 会把各插件的 `plugin/<key>/resource/template/admin` 拷贝到 `template/admin/src/plugin/<key>` 后再执行前端构建，因此二进制模式下的插件页面已经包含在 `public/admin/js` 中。

## 仅下载后端源码时补齐前端

若拿到的是纯后端源码（没有 `template/admin`、`template/web`），在 `backend/` 下执行 Go 版模板下载命令即可补齐（移植自 PHP `madong-download:template`）：

```bash
bash scripts/cli.sh madong-download:template              # admin + web
bash scripts/cli.sh madong-download:template --mirror=gitee --method=zip --force
```

支持 `git`（默认，保留 `.git`）与 `zip` 归档两种方式、`github`/`gitee`/`gitcode` 镜像、`single`/`aura` 管理端来源与上游构建补丁；详见 [3.2 源码获取与下载](../install/source.md)。二进制发布包只需 `backend/public/admin` 与 `backend/public/install`，不要求目标机存在 `template/*` 或 Go 源码。

## 相关阅读

- [10.1 部署总览](index.md)
- [10.2 后端部署与二进制构建](backend.md)
- [10.4 Nginx 配置](nginx.md)
- [11.3 部署问题](../faq/deploy.md)
