# AI-GUIDE · 给 AI / 贡献者

本仓库是 `madong-forge` 的**单册后端开发手册**（Docsify 静态文档站），基于 `backend/` 真实源码编写，仅覆盖后端部分；`template/*` 为共用契约前端，不在本手册范围内。源码获取见 `https://github.com/madong-code/madong-forge.git`。本文件指导「如何在不动既有内容的前提下，追加或修订文档」。

## 一、目录约定（必读）

```text
manual/
├── index.html              # 手册入口（Docsify 实例）
├── home.md                 # 首页导航
├── _sidebar.md             # 左侧导航（单一事实来源）
├── _navbar.md              # 顶部导航
├── meta.json               # 手册元信息
├── assets/                 # 站点级共享：libs/(运行时) css/ js/ img/
└── guide/
    ├── intro/              # 1. 介绍
    ├── getting-started/    # 2. 入门指引
    ├── install/            # 3. 安装指南
    ├── backend/
    │   ├── basic/          # 4. 基础功能
    │   ├── advanced/       # 5. 高级功能
    │   └── mcp/            # 6. MCP 工具
    ├── plugin/             # 7. 插件开发
    ├── dev-guide/          # 8. 二开指南
    ├── skills/             # 9. Skills
    ├── deploy/             # 10. 部署
    ├── faq/                # 11. 常见问题
    └── changelog/          # 12. 更新日志
```

**关键约束**：
- 移动 / 新增 `.md` 时保持相对目录关系；`guide/` 内的相对链接与 `../../assets/img/...` 图片引用在整体搬迁后依然有效，**不要改写正文内的相对链接**。
- 图片统一放 `assets/img/<板块>/`，按板块分子目录。
- 正文内容（除新增 / 代码变更同步外）**字节级不变**，不要重写 / 合并既有文章。
- 不新增社区门户、多手册注册表或其他无关入口。

## 二、追加一个板块 / 小节

1. 在对应章节目录 `guide/<section>/` 下新建 `.md`（一节一文件，文件名 `kebab-case`）。
2. 在本手册 `_sidebar.md` 加对应条目（缩进表示层级，编号与所在章节一致）。
3. 如需在顶部导航出现，在 `_navbar.md` 加一项。
4. 图片放 `assets/img/<section>/`，正文用 `../../assets/img/<section>/x.png` 引用。
5. 同步更新 `home.md` 的「文档导航」表（如为新增章节）。

## 三、编写风格

与参考手册保持一致，并遵循「代码即文档」：

```md
# <章节编号与标题>

一句话说明本主题的范围与读者对象。

## 概述

背景、定位与核心概念。

## 用法

具体步骤、配置项与命令（来自真实源码）。

## 示例

来自真实源码的可运行示例。

> 提示：示例代码与配置项必须来自真实源码，不臆造 API。
```

- 源码路径统一写 `backend/...`（相对工作区根 `D:\Work\go`），并尽量点到具体文件与符号。
- 未实现 / 仅预留的能力必须明确标注，不得虚构端点、工具或配置项。
- 不使用 emoji；命令、配置、符号用反引号包裹。

## 四、密钥门禁

门禁由 `assets/js/gate.js` 控制，支持 `SHA-256(salt + 输入)` 哈希比对与明文 `key` 两种方式。当前手册 `index.html` 配置 `access: 'public'`（免密钥）。

如需局部保护，在 `window.__MANUAL__.access` 中使用对象式配置（`rules` 按 `match` 顺序命中首个，`match` 路径相对手册根目录且已去掉 `.md`）：

```js
access: {
  default: 'public',
  keyId: 'default',
  rules: [
    { match: 'guide/backend/internal/**', access: 'protected', keyId: 'vip' }
  ],
  policies: {
    vip: { salt: 'madong-docs', hash: '<摘要>', title: '内部资料', tip: '请输入内部资料密钥' }
  }
}
DocsifyGate.bind();
```

变更密钥后硬刷新（Ctrl/Cmd+Shift+R）即可生效。密钥仅前端弱校验，请勿在公开站点放置敏感内容。

## 五、本地预览与校验

```bash
python -m http.server 4000
# 浏览器 http://localhost:4000/
```

新增条目后请确认 `_sidebar.md`、首页导航表与实际 `.md` 文件路径一致，无死链；Go 后端源码变更时同步核对受影响的章节（尤其是配置、命令、路由与插件）。
