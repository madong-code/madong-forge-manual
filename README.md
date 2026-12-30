# madong-admin-go 开发手册

`madong-admin-go` 开发手册（单册独立 Docsify 文档站），基于 `backend/` 真实源码编写；`template/*` 为共用契约前端，不纳入本手册。源码获取：`https://github.com/madong-code/madong-admin-go.git`。

## 章节结构

| 章节 | 目录 |
| --- | --- |
| 1. 介绍 | `guide/intro/` |
| 2. 入门指引 | `guide/getting-started/` |
| 3. 安装指南 | `guide/install/` |
| 4. 基础功能 | `guide/backend/basic/` |
| 5. 高级功能 | `guide/backend/advanced/` |
| 6. MCP 工具 | `guide/backend/mcp/` |
| 7. 插件开发 | `guide/plugin/` |
| 8. 二开指南 | `guide/dev-guide/` |
| 9. Skills | `guide/skills/` |
| 10. 部署 | `guide/deploy/` |
| 11. 常见问题 | `guide/faq/` |
| 12. 更新日志 | `guide/changelog/` |

## 资源与图片约定

- **静态图片**：放在本手册 `assets/img/<板块>/` 目录，按板块分子目录。
- **文档引用**（在 `guide/` 下的 `.md` 中用相对路径）：
  ```md
  ![说明](../../assets/img/backend/example.png)
  ```
- 站点运行时（Docsify）由 `assets/libs/` 共享，请勿在手册内放置。

## GitHub Pages 部署

仓库根即发布根，含 `.nojekyll` 与 `.github/workflows/pages.yml`，无需构建。任选一种方式启用：

- `Settings → Pages → Source: Deploy from a branch → main / (root)`
- 或 `Settings → Pages → Source: GitHub Actions`（推送 `main` 触发工作流）

发布地址：`https://madong-code.github.io/madong-forge-manual/`。详见 [使用文档](使用文档.md) 第 5.3 节。

## 本地预览

```bash
python -m http.server 4000
# 浏览器访问 http://localhost:4000/
```

> Docsify 使用 hash 路由（`#/...`），直接打开 `file://` 可能因跨目录 fetch 受限，请使用本地静态服务预览。

## 许可证

本手册基于 [Apache License 2.0](LICENSE) 开源。
