# 11.1 FAQ 总览

本节汇总 `madong-admin-go` 在后端开发与部署运行中的常见真实问题，按「后端问题」与「部署问题」两类分别索引到 [11.2 后端问题](backend.md) 与 [11.3 部署问题](deploy.md)。

## 分类索引

| 分类 | 文档 | 覆盖问题 |
| --- | --- | --- |
| 后端问题 | [11.2 后端问题](backend.md) | `JWT_SECRET` 未配置启动 panic、雪花 ID 精度与 envelope 字符串化、权限码缓存 5 分钟、接口返回 401/403、安装向导 `install.lock`、插件在 Windows 无法 `dlopen` 故编译期注册、MCP 端点 404/401、队列/事件仅预留 |
| 部署问题 | [11.3 部署问题](deploy.md) | 端口 8500 占用或未监听、数据库连不上、`CACHE_STORE=database` 需先迁移、SSE 被代理缓冲、静态资源 404、二进制模式与源码模式差异、Go 工具链路径 |

## 快速定位

| 现象 | 先读 |
| --- | --- |
| 启动即 panic，提示 `JWT_SECRET is empty` | [11.2 后端问题](backend.md) |
| 前端拿到的 ID 是字符串而不是数字 | [11.2 后端问题](backend.md) |
| 改了角色菜单但权限不生效 | [11.2 后端问题](backend.md) |
| `/adminapi` 返回 401 或 403 | [11.2 后端问题](backend.md) |
| `/install` 提示系统已安装或重复安装失败 | [11.2 后端问题](backend.md) |
| 新插件代码编译进二进制后才生效 | [11.2 后端问题](backend.md) |
| 访问 `/mcp` 返回 404、401 或 403 | [11.2 后端问题](backend.md) |
| 队列任务或事件监听器不执行 | [11.2 后端问题](backend.md) |
| 服务没在 8500 端口监听 | [11.3 部署问题](deploy.md) |
| 数据库连接或迁移失败 | [11.3 部署问题](deploy.md) |
| 缓存或调度锁报缺表 | [11.3 部署问题](deploy.md) |
| 安装进度条或终端无实时输出 | [11.3 部署问题](deploy.md) |
| `/admin`、`/install` 或 `/js/*` 404 | [11.3 部署问题](deploy.md) |
| 二进制部署与源码部署行为不同 | [11.3 部署问题](deploy.md) |
| `go` 命令找不到或版本不对 | [11.3 部署问题](deploy.md) |

> 提示：所有回答均以 `backend/` 当前源码为依据；仓库不提供的能力（如官方 Dockerfile、CHANGELOG）会明确标注，详见 [12.1 版本记录](../changelog/index.md) 与 [10.6 Docker 部署说明](../deploy/docker.md)。
