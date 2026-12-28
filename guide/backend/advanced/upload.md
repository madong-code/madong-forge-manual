# 5.6 文件上传

文件上传由 `backend/apps/admin/handlers/files/files.go` 与 `backend/apps/admin/services/files/` 实现。上传后端按 `sys_config` 的 `code=upload` 行 `mode` 选择：`local` / `oss` / `cos` / `qiniu` / `s3` 五种驱动均已实现，标准库完成签名与对象操作，不依赖云厂商 SDK。本地模式保持原有行为：文件写入 `backend/storage/app/public`，经 `GET /upload/{path...}` 静态提供服务；云模式按配置直传对象存储，元数据统一记录在 `sys_upload`。

## 端点清单

`backend/apps/admin/routes.go` 中除 `POST /system/files/access-urls` 匿名外，其余端点均在 `JWTAuth` + `OperateLog` 分组内并带权限码：

| 方法 | 路径 | 权限码 | 行为 |
| --- | --- | --- | --- |
| `POST` | `/system/files/upload-image` | `upload:files:upload_image` | 图片上传，默认子目录 `image/` |
| `POST` | `/system/files/upload-file` | `upload:files:upload_file` | 通用文件上传，默认子目录 `file/` |
| `POST` | `/system/files/upload-image-base64` | `upload:files:upload_image_base64` | 仅返回 `data:<mime>;base64,...` 内联结果，不写 `sys_upload` |
| `POST` | `/system/files/fetch-and-save-image` | `upload:files:fetch_and_save_image` | 远程抓图并按当前驱动存储，带 SSRF 防护 |
| `POST` | `/system/files/common/wangeditor` | `upload:files:wangeditor` | 富文本编辑器专用 `{"errno":0/1,...}` 响应 |
| `GET` | `/system/files/download-by-id/{id}` | `upload:files:download_by_id` | 本地流式下载；云端重定向到公开/签名地址 |
| `GET` | `/system/files/download-by-hash/{hash}` | `upload:files:download_by_hash` | 同上，按 hash 查询 |
| `POST` | `/system/files/access-urls` | 匿名 | 校验 `keys` 后返回 `{key,url}[]`（单次最多 200 条，本地模式返回空数组） |
| `GET` | `/system/files`、`/system/files/{id}` | `upload:files:list` / `read` | 通用 CRUD 列表与详情 |
| `DELETE` | `/system/files/{id}`、`/system/files` | `upload:files:delete` | 校验管理员密码后硬删行及物理/云端对象 |
| `GET` | `/system/export/download-excel` | `upload:files:download_excel` | 导出文件下载，5 分钟后自毁 |

## StorageDriver 抽象与配置

`backend/apps/admin/services/files/storage.go` 定义 `StorageDriver` 接口：

```go
type StorageDriver interface {
    Mode() string
    Space() string // default 或 private
    Dirname() string
    Put(ctx context.Context, key string, data []byte, contentType string) error
    Delete(ctx context.Context, key string) error
    PublicURL(key string) string
    SignedURL(key string, ttl time.Duration) (string, error)
    ObjectPath(key string) string
}
```

`newStorageDriver` 读取 `sys_config`：

1. `code=upload` 的 `content.mode` 决定驱动（空值回落 `local`）；未知模式或云驱动配置行缺失时直接报错。
2. `code=<mode>` 的 `content` 提供该驱动参数；云驱动额外读取 `is_private` 决定空间是否为私有（默认 `default` 公开空间）。
3. 对象 key 统一为 `{dirname}/{sub_dir|image|file}/{md5}.{ext}`，由 `joinObjectKey` 规整斜杠并剔除穿越片段；`sys_upload.base_path` 记为 `/<key>`。

驱动实现与所需配置字段（`backend/database/seeders/data/config/config.json` 已内置全部配置行，可在后台「系统配置 → 上传配置」中切换和填写）：

| mode | 核心字段 | 签名 / 传输实现 | `sys_upload.path` |
| --- | --- | --- | --- |
| `local` | `dirname`、`domain`（可选） | `os.WriteFile` 写入 `StorageRoot` | `storage/app/public/<key>` |
| `oss` | `accessKeyId`、`accessKeySecret`、`bucket`、`endpoint`、`domain`、`dirname`、`is_private` | OSS Signature V1（HMAC-SHA1，上传带 `Content-MD5`），私有 URL 带 `OSSAccessKeyId`/`Expires`/`Signature` | `oss://<bucket>/<key>` |
| `cos` | `secretId`、`secretKey`、`bucket`、`region`、`endpoint`、`domain`、`dirname`、`is_private` | COS sha1 签名（`q-sign-algorithm=sha1`），签名 host 随下载地址（自定义 CDN 域名时自动匹配） | `cos://<bucket>/<key>` |
| `qiniu` | `accessKey`、`secretKey`、`bucket`、`domain`、`region`、`dirname`、`is_private` | 上传 token（putPolicy）+ multipart 直传；QBox 管理签名删除；私有下载 `e`/`token` 签名 | `qiniu://<bucket>/<key>` |
| `s3` | `key`、`secret`、`bucket`、`region`、`version`、`endpoint`、`acl`、`domain`、`dirname`、`is_private` | AWS SigV4（HMAC-SHA256，上传带 `X-Amz-Content-Sha256`），私有 URL 使用 `X-Amz-*` 查询签名 | `s3://<bucket>/<key>` |

> 说明：`endpoint` 为空时按各厂商默认区域域名拼接；S3 兼容服务（MinIO 等）填 `endpoint` 后自动使用 path-style（URI 含 bucket）。`is_private` 可为布尔或 `0/1`，前端私有空间配置以 `sys_config` 该驱动行的 `is_private` 为准。

`backend/apps/admin/services/admin/files.go` 的 `AppendUploadInfo` 从当前 `mode` 的配置行把 `upload_mode`、`cdn_url`、`static_url`、`cdn_url_params`、`is_private`、`storage_prefix`（即 `dirname`）注入站点配置，供前端 `private-storage.ts` 判断是否需要换取签名直链。

## 上传、去重、删除与私有 URL

- `ServiceUpload` 读取临时文件字节计算 MD5，按 `hash + platform + space + source` 查重，并用 `driver.Exists` 核验旧行指向的对象是否真实存在（本地 `os.Stat`，云端 HEAD/STAT）：**只有数据库记录与对象同时存在才算去重命中**，直接返回旧 `sys_upload` 行；若记录还在但对象已被外部清理，则重新 `driver.Put` 并就地更新该旧行（保持 ID 不变、不重复插行），避免「有记录无文件」导致同内容永远无法再上传。`url` 为 `driver.PublicURL(key)`，`platform` 为 `mode`，`space` 为 `default`/`private`。
- `SaveNetworkImage` 走同一驱动与「记录 + 对象」双重去重校验，抓图成功后按对象 key 落盘；其 `url` 列按 PHP 行为保留相对路径。
- `RemoveWithStorage` 先硬删数据库行，再调用 `purgeStorageObject`：本地按 `ResolveLocalPath` 清理物理文件；非 `local` 从 `base_path` 或 `<mode>://<bucket>/<key>` 推导对象 key，经对应驱动 `Delete` 移除云端对象，失败仅记日志不阻断删除。
- `POST /system/files/access-urls` 接受 `keys` 数组（或逗号分隔字符串），按当前驱动把属于 `dirname` 前缀或 CDN 主机下的 key 返回 `{key,url}[]`；本地模式返回空数组（前端保留相对路径），云公开空间返回访问域名拼接结果，私有空间返回 15 分钟有效的签名直链；非法主机、路径穿越、带签名参数的 key 会被忽略。
- `download-by-id` / `download-by-hash` 对本地文件流式响应，对云端记录按行内 `platform` 解析并 302 重定向到对应公开/签名地址。

## 本地驱动与目录布局

`backend/apps/admin/services/files/files.go` 定义 `StorageRoot = "storage/app/public"` 与 `ExportRoot = "storage/exports"`；`backend/config/config.go` 的 `Upload.Root` 默认也是 `storage/app/public`（可由 `MADONG_UPLOAD_ROOT` 覆盖）。`code=local` 的 `root_dir`/`dirname` 与 `domain` 决定目录名与域名；`domain` 为空时 `fullURL` 生成协议相对地址 `//<host>/<key>`。

```text
storage/app/public/<dirname|upload>/<sub_dir|image|file>/<md5>.<ext>
```

- `base64` 上传限制 `image/png`、`image/jpeg`、`image/gif` 且不超过 2 MB（`2 << 20`）。
- `Wangeditor` 以 `{errno:0, data}` 返回，`data["url"]` 指向 `base_path`。
- `UploadRow.MarshalJSON` 对 `id`、`created_by`、`object_id`、`updated_by` 调用 `crud.StringifyJSON` 强制字符串化。

> 注意：`sys_upload` 表没有 `deleted_at`；删除操作先 `VerifyAdminPassword` 校验当前管理员密码，再 `RemoveWithStorage` 硬删行并清理对象，不可逆。

## /upload/* 静态服务与可执行扩展名过滤

`backend/apps/admin/web.go` 的 `uploadHandler` 处理 `GET /upload/{path...}`：

1. 仅允许 `GET`/`HEAD`，并用 `shared.SafeRelative` 拒绝路径穿越。
2. 扩展名排除表默认：`php`、`html`、`htm`、`jsp`、`asp`、`aspx`、`exe`、`bat`、`sh`、`cmd`、`js`；若 `sys_config` 的 `code=upload` 配置了 `exclude` 数组，则以该列表替换默认表。
3. 依次在 `absStorage`、`absStorage/<dirname>`、`absStorage/upload`、`absStorage/uploads`、`public/upload` 以及 `sys_upload` 记录的 `path` / `base_path`（必须落在公开存储根内）中查找。
4. 命中后用 `http.ServeFile`，否则 404。

> 提示：修改 `sys_config` 的 `upload.exclude` 时务必保留可执行扩展名，否则 `/upload/*` 静态服务可能直接返回脚本文件。该过滤只作用于本地 `/upload/*` 静态服务；云存储请通过 Bucket 公网读权限与私有空间开关控制。

## 远程抓图与导出路径守卫

`SaveNetworkImage` 使用 `remoteClient`（15 秒超时、最多 3 次重定向、每跳主机必须解析到公网地址）防止 SSRF，仅按文件魔数接受 4 种图片格式，大小上限 5 MB（`5 << 20`）；`sys_upload.url` 在此流程保留相对路径。

`NormalizeExportPath` / `ResolveExportPath` / `SanitizeDownloadName` 要求导出路径为 `exports/...xlsx` 的相对路径，禁止盘符、URL 协议、`..` 与控制字符，解析后必须位于 `storage/exports` 内；`DownloadExcel` 下载后通过 `time.AfterFunc(300*time.Second, ...)` 删除文件。

## 相关章节

- [4.9 路由与分发](../basic/route.md)：`web.go` 的 SPA 与 `/upload/*` 注册。
- [4.10 通用 CRUD](../basic/crud.md)：`UploadOptions` 与 `InputFilter`。
- [10.1 部署总览](../../deploy/index.md)：`FILESYSTEM_DISK` 与 `MADONG_UPLOAD_ROOT` 说明。
