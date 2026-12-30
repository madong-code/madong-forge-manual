# 5.7 站内消息

站内消息位于 `backend/apps/admin/handlers/content/message/` 与 `backend/apps/admin/services/content/message/`，覆盖通知、分类、定义、模板、订阅五大子域，通过 `backend/apps/admin/dispatch.go` 分发；模板解析/渲染、邮件、短信、实时推送与配置连通性测试位于 `backend/apps/admin/services/communication/`。消息消费既支持 REST 轮询未读数，也通过进程内 Pusher 兼容 WebSocket 实时推送。

## 数据表与模块边界

`backend/apps/admin/services/content/message.go` 定义 6 张表常量与行结构体：

| 表常量 | 表名 | 用途 |
| --- | --- | --- |
| `TableMessageCategory` | `sys_message_category` | 消息分类（树形，`pid`、`key`、`sort`） |
| `TableMessageDefinition` | `sys_message_definition` | 消息定义（`category_id`、`key`、`default_on`、`nav_type`/`nav_value`） |
| `TableMessageDefinitionTemplate` | `sys_message_definition_template` | 定义与模板关联 |
| `TableMessageTemplate` | `sys_message_template` | 模板（`type`、`key`、`content_template`、`push_rule`、`source`） |
| `TableMessageSubscribe` | `sys_message_subscribe` | 用户订阅/退订（`user_id`、`definition_id`） |
| `TableMessage` | `sys_message` | 通知实例（`receiver_id`、`status` 为 `unread`/`read`、`priority`、`read_at`） |

种子数据位于 `backend/database/seeders/data/message/category.json`（6 个分类、17 个定义、12 个 `system` 模板），由 `database/seeders/messages.go` 的 `messages` seeder 幂等导入（`source=system`、`is_system=1`；已编辑 `is_modified=1` 的种子模板不覆盖，后台自建 `source=user` 数据不受影响，也不删除孤儿）。

## 通知端点与 REST 轮询

`backend/apps/admin/handlers/content/message/notify.go` 与 `backend/apps/admin/dispatch.go` 中通知端点的 `perm` 为 `"ANON"`（处于 JWT 分组内，只要求登录，不额外检查权限码）：

| 方法 | 路径 | 处理器 |
| --- | --- | --- |
| `GET` | `/content/message/notify` | `NotifyIndex`（默认 `limit=15`，支持 `category_id`、`definition_id`、`module_id`、`status`、`keyword`、`order`） |
| `GET` | `/content/message/notify/{id}` | `NotifyShow`（仅接收者本人） |
| `GET` | `/content/message/notify/unread-count` | `NotifyUnreadCount`（`{"total":n,"categories":[{"category_id","key","name","count"}]}`） |
| `PUT` | `/content/message/notify/{id}/read` | `NotifyMarkRead` |
| `PUT` | `/content/message/notify/batch-read` | `NotifyBatchRead`（body `ids` 或 `data`） |
| `PUT` | `/content/message/notify/read-all` | `NotifyReadAll` |
| `DELETE` | `/content/message/notify/{id}` | `NotifyDestroy` |
| `DELETE` | `/content/message/notify/batch-delete` | `NotifyBatchDelete` |

`content.PageLimit(r, 15)` 提供分页默认值，响应统一使用 `envelope.Success` / `envelope.SuccessMsg`；`NotifyIndex` 返回 `{"list": items,"total": total}`，并由 `attachNotifyRelations` 附加 `category_name`、`definition_name`、`module_name`、`sender` 信息。前端仍可定时调用 `GET /content/message/notify/unread-count` 轮询红点数字，再拉取 `/content/message/notify` 展示列表。

## 分类、模板与订阅

| 子域 | 典型端点 | 权限码 |
| --- | --- | --- |
| 分类 | `GET/POST/DELETE /content/message/category`、`GET/PUT/DELETE /content/message/category/{id}`、`GET /content/message/category/all`、`GET /content/message/category/{id}/definitions`、`/modules` | `message:category:*`（`definitions`/`modules` 为 ANON） |
| 管理 | `GET/POST/DELETE /content/message/manage`、`GET/PUT/DELETE /content/message/manage/{id}`、`GET/POST /content/message/manage/{id}/templates` | `message:manage:*` |
| 模板 | `GET/POST/DELETE /content/message/template`、`GET/PUT/DELETE /content/message/template/{id}`、`GET /content/message/template/registered`、`POST /content/message/template/preview`、`PUT /content/message/template/{id}/enabled`、`POST /content/message/template/{id}/restore` | `message:template:*` |
| 订阅 | `GET /content/message/subscribe`、`POST /content/message/subscribe/init`、`POST /content/message/subscribe/batch-set` | `message:subscribe:*` |

模板相关逻辑在 `backend/apps/admin/services/content/message/template.go`：后台创建的模板 `source=user`；种子模板首次修改会记录 `seed_snapshot` 且 `key`/`type` 不可变；`TemplateRegistered` 合并内置事件模板（`communication.EventTemplates()`）与 `enabled=1` 且 `source` 非 `user` 的数据库模板，按 `source|type|key` 去重（数据库行覆盖同键事件模板），供邮件配置页测试模板下拉与模板表单使用。

模板列表/预览的查询协议补齐了 `EQ_/NEQ_/NOTIN_/NOTBETWEEN_/NULL_/NOTNULL_` 等前缀与 `neq:/notin:/notbetween:` 值操作符。`TemplatePreview` 走统一解析器 `communication.Render`：`inline` 模式不落库直接渲染（`inline_template`/`content_template` + `title`/`url`/`payload_template`），`database`/`custom` 模式按 `source`（默认 `user`）解析已保存模板。

管理（消息定义）列表/表单兼容前端 `is_enabled` 字段：`crud.Options.Aliases` / `crud.WriteOptions.Aliases` 把请求里的 `is_enabled` 映射到真实列 `enabled`（筛选、排序与写入均生效，显式 `enabled` 优先），`DefinitionRow` 通过 `Decorate` 追加 `is_enabled` 镜像与 `category_name`（`db:"-"` 不参与 SELECT）。

## 统一模板解析与渲染

`backend/apps/admin/services/communication/template.go` 移植 PHP `core\communication\template\*`：

- **来源优先级**：`inline → user → plugin:* → system → operator`；上下文显式 `source` 时只取该来源。上下文白名单：`template, source, subject, title, gateway, definition_key, scene, tenant_id, url, payload_template`，`title` 会回退为 `subject`。
- **候选 code**：`source=inline` 取 `inline`；显式 `code` 非空只取该 code；否则依次尝试 `options.template`、`definition_key`、`channel+"."+scene`、`scene`、`defaults[channel]`（`system_notice`/`email_notice`/`sms_notice`/`webhook_notice`）。
- **四类 Provider**：`Inline`（仅显式 `source=inline` 生效，不落库）、`Event`（内置模板：email `auth.email_verification` 及 `register/login/third_party_register/reset_password/update_email`；sms `register/login/third_party_register`（`SMS_AUTH_*`）；`dypns.sms.*` 100001~100005 需 `gateway=dypns`）、`Database`（`sys_message_template` `type=channel AND enabled=1`，按 key、`definition_key` 关联或 `defaults` 命中；`source` 空视为 `user`）、`Operator`（仅 `source=operator`，aliyun `10001`、dypns `100001~100005`、tencent 无内置）。
- **渲染适配器**：`system` 普通 `{var}` 替换（缺失保留）、正文经 HTML 白名单清洗（`p/span/strong/b/em/i/br/ul/ol/li/a/code/pre/div/blockquote`，属性 `href/title/class`，丢弃 `script/style/iframe/object/embed/link/meta/form/input/button`，`href` 仅 `#`、`/`、`http(s):`、`mailto:`）；`email` 变量 HTML 转义（`& < > " '`），`raw_` 前缀变量原样放行（占位符仍为 `{raw_xxx}`）；`sms` 输出 `{template_id, data: 裸变量名, gateway}`；`webhook` payload 支持 JSON 字符串/对象/数组，键按点路径展开（`\.` 转义字面点），字符串值渲染 `{var}`，空 payload 回退归一化变量对象。
- **显式未命中**：显式指定 `code` 或 options 含 `template`/`source` 且未命中时，预览接口返回 `模板未命中，请检查类型、来源和模板标识`；非显式未命中返回空。

## 邮件发送与配置测试

`backend/apps/admin/services/communication/mail.go` 按 `sys_config` 的 `email/default`（`Host/Username/Password/Port/SMTPSecure/From/FromName`）通过 SMTP 发送 HTML 邮件：`ssl` 走隐式 TLS（`Port` 为 0 默认 465），`tsl`/`tls` 走 STARTTLS（服务端不支持则明文，`Port` 为 0 默认 25），`Password` 非空时 PLAIN 认证不受 host 限制，主题非 ASCII 用 MIME B 编码，正文 base64 每 76 字符折行，10s 超时。环境变量 `SMTP_HOST_OVERRIDE`/`SMTP_PORT_OVERRIDE` 指向本地中继（TLS `ServerName` 仍用配置 `Host`），中继不可达时回退配置主机重试一次；`MAIL_DRIVER=log` 时仅记日志不真实发送。

`backend/apps/admin/services/config/config.go` 的 `TestEmail` / `TestSms`（`POST /system/config/test/email`、`POST /system/config/test/sms`）保持一致契约：

- **TestEmail**：归一化邮箱（去零宽、全角 `＠→@`、`。→.`、trim）→ 空 `请输入测试邮箱` / 格式 `邮箱格式不正确` → 60 秒限流 `测试发送过于频繁，请 60 秒后再试`（key 为 `config_test:email:md5(email|templateKey)`）→ 读 `email/default`，缺 `Host`/`Username` 报 `邮件服务未配置，请先保存 SMTP 参数` → 候选链 `selected`（所选模板）→ `system`（首个 `type=email enabled=1 AND (is_system=1 OR source='system')`）→ `email_notice` → `fallback`（内置测试正文）；逐级渲染并发送，全失败报 `邮件发送失败：{lastError}`；成功返回 `{channel:'email', target:脱敏邮箱, template, template_source, message:'测试邮件已提交发送'}`。
- **TestSms**：`^1[3-9]\d{9}$` 校验 `手机号格式不正确` → 限流 → 读 `sms/default`（无 `access_key`/`app_id` 回退 `sms/setting`），`platform` 默认 `aliyun`，`platform!='tencent'` 且 `mode` 为 `dypns`/`dypns_test` 时走 `dypns` 路由，否则 `tencent` 或 `dysms` → 6 位随机 code → 候选链：`selected`（所选模板的启用 sms 模板 `template_id`，dypns 下必须在 `100001..100005`）；dypns 仅 `operator`（`dypns_template_code` 有效且在免申请列表或列表为空，否则首个免申请模板 `100001`）；非 dypns：`system`（首个系统 sms 模板 `template_id`）→ `operator`（`template_code`，为空按网关默认 aliyun `10001`/tencent 无）；无候选报 `未找到可用的短信模板，请先配置短信模板或运营商模板编码`；全失败报 `短信发送失败：{friendlySmsError(lastError)}`（空→`短信服务暂时不可用，请稍后重试`；含 `frequency`/`rate limit`→频控文案；含 `签名或者模版无效`/`invalid`→模板路线不匹配文案；中文原样返回；其他→`短信服务返回异常，请检查短信配置或稍后重试`）；成功返回 `{channel:'sms', target:脱敏手机号, route, template, template_source, message:'测试短信已提交发送'}`。

## 短信网关

`backend/apps/admin/services/communication/sms.go` 实现三个网关，均 20s 超时，端点可用环境变量覆盖便于本地假服务测试：

- **阿里云 dysms**（`SendDysms`）：`https://dysmsapi.aliyuncs.com/` `Action=SendSms&Version=2017-05-25`，RPC HMAC-SHA1 签名（`POST&%2F&percentEncode(sortedQuery)`，key 为 `secretKey+"&"`），`PhoneNumbers/SignName/TemplateCode/TemplateParam=JSON{code}`；`Code=="OK"` 为成功，否则取 `Message`；配置键 `access_key ?? app_id`、`secret_key ?? app_key`、`sign_name`；缺项报 `短信配置不完整：access_key/secret_key/sign_name`。端点覆盖 `ALIYUN_SMS_ENDPOINT`。
- **阿里云 dypns**（`SendDypns`）：`https://dypnsapi.aliyuncs.com/` `Action=SendSmsVerifyCode&Version=2017-05-25`，参数含 `PhoneNumber/CountryCode=86/SignName/TemplateCode/TemplateParam={code,min}/CodeType=1/CodeLength/ValidTime=validMinutes*60/Interval=60/DuplicatePolicy=1/ReturnVerifyCode=false`；配置键回退 `dypns_sign_name ?? sign_name`、`dypns_template_code ?? template_code`；缺项报 `短信认证配置不完整：access_key/secret_key/dypns_sign_name/dypns_template_code`；code 非 4~6 位数字报 `短信验证码必须是 4~6 位数字`。端点覆盖 `ALIYUN_DYPNS_ENDPOINT`。
- **腾讯云 SMS**（`SendTencent`）：`https://sms.tencentcloudapi.com` `Action=SendSms&Version=2021-01-11`，Header `X-TC-Action/X-TC-Timestamp/X-TC-Version/X-TC-Region=ap-guangzhou/Authorization`，TC3-HMAC-SHA256 签名；payload `PhoneNumberSet:["+86"+mobile]`、`SmsSdkAppId`、`SignName`、`TemplateId`、`TemplateParamSet:[code]`；成功判 `Response.SendStatusSet[0].Code=="Ok"`，否则取 `Response.Error.Message` 或首项 `Message/Code`；配置键 `sdk_app_id ?? app_id`、`secret_id ?? access_key`、`secret_key ?? app_key`、`sign_name`；缺项报 `腾讯云短信配置不完整：sdk_app_id/secret_id/secret_key/sign_name`。端点覆盖 `TENCENT_SMS_ENDPOINT`。

显式日志降级：`SMS_DRIVER=log` 时三个网关只记日志并返回成功（不影响 `SMS_SENDER`/`MAIL_MAILER` 等框架配置）。

## 消息推送与实时通道

`backend/apps/admin/services/communication/notify.go` 移植 PHP `MessagePusher`/`NotificationService`：

- `SendAndRecord`：规范化接收人 → 事件默认 `message`、频道 `backend-admin-*` → 每接收人写 `sys_message`（雪花 id、`unread`、`priority` 默认 3、`channel=backend-admin-*`、`message_uuid`、`expired_at=now+30天` 或 `now+expired_at*86400`）→ 逐接收人取 `UnreadCountFor` 生成 `{type:"unread_count", data:{total, categories}}` 置 `messages` 首位，其后本人已落库消息 → `Trigger` 到频道别名 `backend-admin-{uid}`、`backend-admin-*-{uid}`、`backend-admin-0-{uid}`；返回 `{push_count, messages}`。
- `NotifySend`：先用 `DefinitionID` / `MessageData["definition_id"]` / `category_key`+`module_key`（`resolveSubscribeDefinition`）解析定义，逐个 `content.ExistsSubscribe` 过滤（有 `sys_message_subscribe` 记录=已退订跳过），补回 `definition_id` 后调用 `SendAndRecord`。
- `Pusher.Send` / `SendWithTemplate`：定义不存在且非显式模板返回 `delivered:false`；`SendWithTemplate` 走 `communication.Render(ChannelSystem, ...)`，未命中且定义存在时回退 `title=options.title/subject ?? definition.Name`、`content=options.content ?? 定义关联的首选模板正文` 并渲染变量；`force=true` 绕过退订过滤（`SendAndRecord`），否则 `NotifySend`。
- **延迟推送**：模板 `push_rule=1` 且 `minute>0` 时 `SendWithTemplate` 不立即投递，`queue.Delay(minute).Dispatch` 入队 `communication.PushMessageJob`（已在 `apps/admin/jobs/jobs.go` 的 `jobs.All` 注册），返回 `{delivered:true, queued:true}`；`PushMessageJob.Handle` 调 `Pusher.Send` 同步投递。生产 `.env` 为 `QUEUE_CONNECTION=database`，需要 `php-webman` 等价命令 `go run . queue:work`（`backend/` 目录、`.tools/go/bin/go`）常驻消费 `jobs` 表。
- **菜单徽标**：`MenuBadgePush` 的 `PushBadgeUpdate/PushBadgeBatchUpdate/PushBadgeClear/PushBadgeReset` 向 `backend-admin-admin-{uid}` 等别名频道广播 `menu_badge` 事件，payload 为 `{type:"update"|"batch_update"|"clear"|"reset", data:...}`，与前端 `use-menu-badge-push.ts` 对齐。

### 进程内 Pusher 兼容 WebSocket

`backend/apps/admin/services/communication/push.go` 在主 HTTP 进程内承载 `/app/{app_key}`（`x/net/websocket`，默认 app key `60756ede2a9737a05384aad849e220f8`，可用 `WEBMAN_PUSH_APP_KEY`/`WEBMAN_PUSH_APP_SECRET` 覆盖），握手后按 `push-vue.js` 协议收发：首帧 `pusher:connection_established`（`data` 为 JSON 字符串含 `socket_id`/`activity_timeout`）、`pusher:ping` → `pusher:pong`、`pusher:subscribe` → `pusher_internal:subscription_succeeded`、`pusher:unsubscribe`、业务事件帧 `{event, channel, data}`（`data` 为 JSON 字符串），错误帧 `pusher:error` 的 `data` 同样为字符串。Hub 按频道维护连接，同一连接订阅多个别名频道只投递一次，支持按 `socketID` 排除。

`admin.Register` 通过 `coreplugin.RegisterRawHandlers` 把处理器挂在 `bootstrap.WrapHandler` 的 Root 入口（`/app/` 前缀匹配），不新增端口/进程。前端 `template/admin/.env.development` 已配置：

```dotenv
VITE_GLOB_ENABLE_WSS=true
VITE_GLOB_WSS_URL=ws://127.0.0.1:8500
VITE_GLOB_WSS_APPKEY=60756ede2a9737a05384aad849e220f8
```

私有/存在频道鉴权：匿名端点 `POST /adminapi/plugin/webman/push/auth`（`channel_name` + `socket_id`，表单或 JSON），返回裸 JSON `{"auth":"{app_key}:{hex(hmac_sha256(secret, socketID + ":" + channel))}"}`（非 envelope），对应 `communication.SocketAuth`。

> 提示：枚举目录 `content.MessageTemplateType`（`system`/`sms`/`email`/`webhook`）与 `content.MessageTemplatePushRule`（`0` 即时、`1` 延迟）定义在 `backend/core/foundation/enums/catalog.go`。

## 相关章节

- [5.8 队列与事件现状](queue.md)：队列驱动、`jobs.All` 与后台执行路径。
- [4.6 查询协议与响应封装](../basic/schema.md)：`envelope.Success` 与分页约定。
