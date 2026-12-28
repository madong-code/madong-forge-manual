# 文档维护约定

1. **一节一文件**：每个 Markdown 聚焦一个主题，避免超长文档。
2. **代码即文档**：示例代码、命令与配置项来自真实 `backend/` 源码，不臆造 API；未实现的能力明确标注「当前未实现 / 仅预留」。
3. **图片归资源区**：图片统一放 `assets/img/<板块>/`，正文用 `../../assets/img/<板块>/x.png` 引用；站点级共享图放 `assets/img/`。
4. **新增文件登记导航**：新增 `.md` 后必须在本手册 `_sidebar.md` 加链接，否则不出现在菜单；如需顶部入口再加 `_navbar.md`；新增章节同步更新 `home.md` 导航表。
5. **不改写既有正文**：仅追加或调整目录与导航时，既有正文保持原样；代码变更导致的文档更新按实际行为同步。
6. **命名规范**：`kebab-case` 文件名；章节目录与 `_sidebar.md` 编号保持一致（`intro/`、`getting-started/`、`install/`、`backend/basic/`、`backend/advanced/`、`backend/mcp/`、`plugin/`、`dev-guide/`、`skills/`、`deploy/`、`faq/`、`changelog/`）。
7. **范围约束**：仅维护 `backend` 部分文档；`template/*` 为共用契约前端，不纳入本手册；不引入社区门户或多手册注册表。
