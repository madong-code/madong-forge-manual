# 5.6 文件上传

文件上传由 `backend/apps/admin/handlers/files/files.go` 与 `backend/apps/admin/services/files/` 实现，仅支持 `local` 本地驱动，文件写入 `backend/storage/app/public`，经 `GET /upload/{path...}` 静态提供服务，元数据记录在 `sys_upload`。

## 端点清单

`backend/apps/admin/routes.go` 中除 `POST /system/files/access-urls` 匿名外，其余端点均在 `JWTAuth` + `OperateLog` 分组内并带权限码：

| 方法 | 路径 | 权限码 | 行为 |
| --- | --- | --- | --- |
| `POST` | `/system/files/upload-image` | `upload:files:upload_image` | 图片上传，默认子目录 `image/` |
| `POST` | `/system/files/upload-file` | `upload:files:upload_file` | 通用文件上传，默认子目录 `file/` |
| `POST` | `/system/files/upload-image-base64` | `upload:files:upload_image_base64` | 仅返回 `data:<mime>;base64,...` 内联结果，不写 `sys_upload` |
| `POST` | `/system/files/fetch-and-save-image` | `upload:files:fetch_and_save_image` | 远程抓图并存本地，带 SSRF 防护 |
| `POST` | `/system/files/common/wangeditor` | `upload:files:wangeditor` | 富文本编辑器专用 `{"errno":0/1,...}` 响应 |
| `GET` | `/system/files/download-by-id/{id}` | `upload:files:download_by_id` | 按 ID 流式下载 |
| `GET` | `/system/files/download-by-hash/{hash}` | `upload:files:download_by_hash` | 按 hash 流式下载 |
| `POST` | `/system/files/access-urls` | 匿名 | 校验 `keys` 参数后返回 `[]any{}`（本地驱动无需签名 URL） |
| `GET` | `/system/files`、`/system/files/{id}` | `upload:files:list` / `read` | 通用 CRUD 列表与详情 |
| `DELETE` | `/system/files/{id}`、`/system/files` | `upload:files:delete` | 校验管理员密码后硬删行及物理文件 |
| `GET` | `/system/export/download-excel` | `upload:files:download_excel` | 导出文件下载，5 分钟后自毁 |

## 本地驱动与目录布局

`backend/apps/admin/services/files/files.go` 定义 `StorageRoot = "storage/app/public"` 与 `ExportRoot = "storage/exports"`；`backend/config/config.go` 的 `Upload.Root` 默认也是 `storage/app/public`（可由 `MADONG_UPLOAD_ROOT` 覆盖）。`sys_config` 中 `code=upload` 的行决定 `mode`（仅 `local` 支持，其他模式返回 `不支持的存储类型:<mode>`），`code=local` 的 `root_dir`/`dirname` 与 `domain` 决定目录名与域名。

```text
storage/app/public/<root_dir>/<sub_dir|image|file>/<md5>.<ext>
```

- `ServiceUpload` 计算文件 MD5 作为文件名，先把字节落盘，再按 `hash + platform + space + source` 去重；命中时返回旧 `sys_upload` 行。
- `sys_upload` 记录 `url`、`base_path`（`/<root_dir>/...`）、`path`（`storage/app/public/<root_dir>/...`）、`hash`、`ext`、`size`、`content_type` 等；`UploadRow.MarshalJSON` 对 `id`、`created_by`、`object_id`、`updated_by` 调用 `crud.StringifyJSON` 强制字符串化。
- `base64` 上传限制 `image/png`、`image/jpeg`、`image/gif` 且不超过 2 MB（`2 << 20`）。
- `Wangeditor` 以 `{errno:0, data}` 返回，`data["url"]` 指向 `base_path`。

> 注意：`sys_upload` 表没有 `deleted_at`；删除操作先 `VerifyAdminPassword` 校验当前管理员密码，再 `RemoveWithStorage` 硬删数据库行并清理物理文件，不可逆。

## /upload/* 静态服务与可执行扩展名过滤

`backend/apps/admin/web.go` 的 `uploadHandler` 处理 `GET /upload/{path...}`：

1. 仅允许 `GET`/`HEAD`，并用 `shared.SafeRelative` 拒绝路径穿越。
2. 扩展名排除表默认：`php`、`html`、`htm`、`jsp`、`asp`、`aspx`、`exe`、`bat`、`sh`、`cmd`、`js`；若 `sys_config` 的 `code=upload` 配置了 `exclude` 数组，则以该列表替换默认表。
3. 依次在 `absStorage`、`absStorage/<dirname>`、`absStorage/upload`、`absStorage/uploads`、`public/upload` 以及 `sys_upload` 记录的 `path` / `base_path`（必须落在公开存储根内）中查找。
4. 命中后用 `http.ServeFile`，否则 404。

> 提示：修改 `sys_config` 的 `upload.exclude` 时务必保留可执行扩展名，否则 `/upload/*` 静态服务可能直接返回脚本文件。

## 远程抓图与导出路径守卫

`SaveNetworkImage` 使用 `remoteClient`（15 秒超时、最多 3 次重定向、每跳主机必须解析到公网地址）防止 SSRF，仅按文件魔数接受 4 种图片格式，大小上限 5 MB（`5 << 20`）；`sys_upload.url` 在此流程保留相对路径。

`NormalizeExportPath` / `ResolveExportPath` / `SanitizeDownloadName` 要求导出路径为 `exports/...xlsx` 的相对路径，禁止盘符、URL 协议、`..` 与控制字符，解析后必须位于 `storage/exports` 内；`DownloadExcel` 下载后通过 `time.AfterFunc(300*time.Second, ...)` 删除文件。

## 当前未实现/仅预留

- 云存储驱动（OSS、COS、七牛、S3）**当前未实现/仅预留**：仅 `system.CloudStorage` 枚举列出这些选项，`ServiceUpload` 对 `mode != "local"` 直接报错。
- `AccessUrls` 对本地驱动始终返回空数组；外部签名 URL 解析**当前未实现/仅预留**。

## 相关章节

- [4.9 路由与分发](../basic/route.md)：`web.go` 的 SPA 与 `/upload/*` 注册。
- [4.10 通用 CRUD](../basic/crud.md)：`UploadOptions` 与 `InputFilter`。
