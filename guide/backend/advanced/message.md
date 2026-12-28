# 5.7 站内消息

站内消息位于 `backend/apps/admin/handlers/content/message/` 与 `backend/apps/admin/services/content/message/`，覆盖通知、分类、定义、模板、订阅五大子域，通过 `backend/apps/admin/dispatch.go` 分发；消息消费采用 REST 轮询未读数，无 WebSocket 实时推送。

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

`content.PageLimit(r, 15)` 提供分页默认值，响应统一使用 `envelope.Success` / `envelope.SuccessMsg`；`NotifyIndex` 返回 `{"list": items,"total": total}`，并由 `attachNotifyRelations` 附加 `category_name`、`definition_name`、`module_name`、`sender` 信息。

前端通过定时调用 `GET /content/message/notify/unread-count` 轮询红点数字，再拉取 `/content/message/notify` 展示列表。

## 分类、模板与订阅

| 子域 | 典型端点 | 权限码 |
| --- | --- | --- |
| 分类 | `GET/POST/DELETE /content/message/category`、`GET/PUT/DELETE /content/message/category/{id}`、`GET /content/message/category/all`、`GET /content/message/category/{id}/definitions`、`/modules` | `message:category:*`（`definitions`/`modules` 为 ANON） |
| 管理 | `GET/POST/DELETE /content/message/manage`、`GET/PUT/DELETE /content/message/manage/{id}`、`GET/POST /content/message/manage/{id}/templates` | `message:manage:*` |
| 模板 | `GET/POST/DELETE /content/message/template`、`GET/PUT/DELETE /content/message/template/{id}`、`GET /content/message/template/registered`、`POST /content/message/template/preview`、`PUT /content/message/template/{id}/enabled`、`POST /content/message/template/{id}/restore` | `message:template:*` |
| 订阅 | `GET /content/message/subscribe`、`POST /content/message/subscribe/init`、`POST /content/message/subscribe/batch-set` | `message:subscribe:*` |

模板相关逻辑在 `backend/apps/admin/services/content/message/template.go`：后台创建的模板 `source=user`；种子模板首次修改会记录 `seed_snapshot` 且 `key`/`type` 不可变；`TemplateRegistered` 返回 `enabled=1` 且 `source` 非 `user` 的注册模板目录。

> 提示：枚举目录 `content.MessageTemplateType`（`system`/`sms`/`email`/`webhook`）与 `content.MessageTemplatePushRule`（`0` 即时、`1` 延迟）定义在 `backend/core/foundation/enums/catalog.go`，但模板类型选项并不等于对应通道已接通。

## 当前未实现 / 仅预留

- **无 WebSocket 实时推送**：`backend/apps/admin/` 下没有 WebSocket 服务或广播消费者实现；`backend/.env` 为 `BROADCAST_CONNECTION=log`，实时通知**当前未实现/仅预留**，现网以 REST 轮询未读数替代。
- `sys_message_template` 中的 `sms`、`email`、`webhook` 通道与延迟推送规则仅保留字段与模板配置，对应投递队列与 worker **当前未实现/仅预留**（见 [5.8 队列与事件现状](queue.md)）。

## 相关章节

- [5.8 队列与事件现状](queue.md)：队列与事件广播的空实现说明。
- [4.6 查询协议与响应封装](../basic/schema.md)：`envelope.Success` 与分页约定。
