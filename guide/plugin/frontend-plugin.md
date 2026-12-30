# 7.6 共用契约前端与资源

插件的前端资源分为两类：**可落盘的插件前端资源目录**（`resource/template/{admin,web}`，仅源模式部署）与 **静态图标资源**（`public/`，随插件包发布）。`backend/core/plugin/templates.go` 与 `backend/core/plugin/deps.go` 负责前端资源复制、隔离、清理以及 npm 依赖声明合并。

## 源模式与二进制模式

模式由 `backend/core/plugin/mode.go` 的 `Paths.Mode()` 决定：

| 模式 | 判定条件 | 前端资源行为 |
| --- | --- | --- |
| `source` | `config.Get().Plugin.Mode == "source"`；或 `auto` 且 `template/admin`、`template/web` 均与 `backend/` 同级存在 | 部署 `resource/template/{admin,web}` 到共用契约前端，合并 npm 声明 |
| `binary` | `config.Get().Plugin.Mode == "binary"`；或 `auto` 且缺少同级共用契约前端 `template/` | 跳过前端资源落盘与 npm 合并，页面已烘焙进 `public/admin` |
| `auto` | `backend/config/app.json` 中 `plugin.mode` 默认值 | 按上述条件自动选择 |

`Paths.IsBinary()` 被 `CheckInstall`、`CopyTemplates`、`DeleteTemplates`、`mergeDependencies` 与 `removeDependencies` 共同调用。

## 前端资源落盘（CopyTemplates）

`CopyTemplates(p, key)` 按两个端点规划：

| endpoint | 源目录 | 目标目录 |
| --- | --- | --- |
| `admin` | `plugin/{key}/resource/template/admin` | `template/admin/src/plugin/{key}` |
| `web` | `plugin/{key}/resource/template/web` | `template/web/app/plugin/{key}` |

目标目录由 `backend/config/app.json` 的 `plugin.admin_template` 与 `plugin.web_template` 决定（经 `Paths.AdminTemplateDir` / `Paths.WebTemplateDir` 解析）。

插件可在 `config/info.json` 中声明独立模板默认位置（对齐 PHP `config/info.php` 覆盖 `core/business/config/plugin.php`）：

```json
{
  "template": {
    "admin": "template/standalone/plugin",
    "web": "template/web/app/plugin"
  },
  "resource": {
    "template": "resource/template"
  }
}
```

`template.<endpoint>` 为相对项目根目录的基准目录，落盘时追加 `{key}`；`resource.template` 覆盖插件内前端资源根目录（默认 `resource/template`）。优先级为：`backend/config.local.json` 或 `MADONG_PLUGIN_ADMIN_TEMPLATE` / `MADONG_PLUGIN_WEB_TEMPLATE` 显式部署覆盖 > 插件清单 `template` > `config/app.json` 默认；示例配置见插件包 `backend/plugin/demo/config/info.json`。

执行步骤：

1. 源目录不存在则跳过该端点；二进制模式直接返回空结果。
2. 目标目录已存在时调用 `quarantine(p, target, endpoint, key)`：重命名为 `storage/plugin/trash/{key}_{endpoint}_{YYYYMMDD-HHMMSS}`，跨设备失败时回退为「复制后删除」；`renameDir` 针对 Windows 文件句柄占用重试 4 次，每次间隔 250ms。
3. `copyDir` 递归复制源文件；随后比较源与目标普通文件数，若 `targetCount < sourceCount` 则置 `TemplateResult.Pending = true`。
4. `Install` 汇总所有 `Pending`，写入 `installed.json` 的 `templates_pending`；下次安装时以进度 2「检测到上次安装模板未完全落盘，重新部署模板」触发自愈。

`DeleteTemplates(p, key)` 在卸载时遍历同一端点集合删除目标目录（不存在则忽略）；二进制模式直接返回 `nil`。

## 独立客户端端点（cms / h5 / uniapp 等）

除内置的 `admin`、`web` 外，插件可自带独立客户端前端（对齐 PHP `madong-plugin:transfer` 与 `Install.php resolveExtraTarget`）：

```json
{
  "template": {
    "cms": "template/cms/src/plugin",
    "h5": "custom/h5/src/plugin"
  }
}
```

- **声明与自动发现**：`Paths.TemplateEndpoints` 返回 `admin`、`web` 加上 `manifest.template` 声明的额外端点，以及 `resource/template/<endpoint>` 下实际存在的目录（端点名仅允许字母、数字、`_`、`-`，拒绝路径穿越），额外端点按名称排序保证顺序确定。
- **默认目标**：未在 `template` 中声明的额外端点回退为 `template/{endpoint}/src/plugin/{key}`（例如 `resource/template/uniapp` → `template/uniapp/src/plugin/{key}`）；显式声明 `template.<endpoint>` 时以声明值为基准，仍追加 `{key}`。部署级覆盖 `MADONG_PLUGIN_ADMIN_TEMPLATE` / `MADONG_PLUGIN_WEB_TEMPLATE` 仅作用于 `admin` / `web`，不会误伤独立客户端端点。
- **安装与卸载**：`CopyTemplates` / `DeleteTemplates` / `CheckInstall` 均使用同一端点集合，安装时逐个落盘并校验文件数（`templates_pending`），卸载时逐个清理；源目录不存在的端点自动跳过。

> 提示：`quarantine` 采用「重命名隔离、永不直接删除」，便于安装失败时手工恢复。

## 配置来源与覆盖

`backend/config/app.json` 默认配置：

```json
{
  "plugin": {
    "mode": "auto",
    "root": "plugin",
    "runtime": "storage/plugin",
    "admin_template": "template/admin/src/plugin",
    "web_template": "template/web/app/plugin"
  }
}
```

`backend/config/config.go` 的加载优先级为：内嵌 `config/*.json` → `backend/config.local.json` → `MADONG_*` 环境变量（如 `MADONG_PLUGIN_MODE`、`MADONG_PLUGIN_ADMIN_TEMPLATE`）。`ProjectPath` 在非二进制模式下把相对路径锚定到包含共用契约前端 `template/` 的项目根目录（`backend/` 的上一级）；二进制模式下锚定在 `backend/` 内，避免路径逃逸。

## 依赖声明合并（deps.go）

> 注意：`MergeNpm` **只合并声明，不执行任何下载或包管理器子进程**；新增包状态为 `pending`（等待手动安装）。

`MergeNpm(p, manifest, endpoint, targetJSON)` 合并 `manifest.NpmRequire[endpoint]` 与 `manifest.NpmRequire.Common` 到 `template/{admin,web}/package.json` 的 `dependencies`：

| 场景 | 行为 | 状态 |
| --- | --- | --- |
| 目标不存在该包 | 写入声明并记录新增 | `pending` |
| 版本与现有相同 | 保留现有 | `installed`，`Error="已存在，无需安装"` |
| 版本冲突 | 默认跳过，保留目标版本 | `existing`，`Error` 记录「版本冲突已跳过: 现有 X, 插件要求 Y」 |

`RemoveNpm` 在卸载时优先取 `installed.AddedDependencies[endpoint]`；为空时回退到清单自身声明。逐个包检查 `Registry.IsUsedByOthers`，仅删除无其他插件占用的包，并保留 `dependencies` 与 `devDependencies` 两段中的其余项。

## 共用契约前端与示例资源

`template/admin`、`template/web` 是与 `backend/` 同级的共用契约前端（不在本手册范围内），插件前端资源落盘就是把包内文件复制到这些工程的插件目录。`backend/scripts/build-binary.sh` 在构建自包含发布二进制时，会读取 `bootstrap/plugin_imports.go` 中 `MarkBaked` 的插件 key，把 `backend/plugin/{key}/resource/template/admin` 复制到 `template/admin/src/plugin/{key}`，再执行 `pnpm --dir template/admin build`，产出 `backend/public/admin`。

示例插件 `backend/plugin/demo/` 的实际资源：`resource/template/admin/` 已从 PHP demo 插件复制 153 个前端模板资源，并保留 Go 专属文件：

```text
public/icon.png
public/cover.png
resource/template/admin/...                    # PHP demo 前端模板资源（153 个文件）
resource/template/admin/api/demo.ts            # Go 专属 API 封装
resource/template/admin/views/demo/index.vue   # Go 专属示例便签视图
```

菜单 `backend/plugin/demo/resource/data/menu/admin.json` 中 `component` 为 `/demo/views/demo/index`，权限码为 `plugin:demo:*`，与落盘后的视图路径对应。

## 与安装流程的衔接

前端资源落盘位于 `Install` 进度 68，依赖声明合并位于进度 80；`CheckInstall` 第 1、2 类检查会提前验证共用契约前端目录与可写性（源模式）或 `public/admin` 与 `IsBaked`（二进制模式）。详见 [7.3 安装与卸载生命周期](lifecycle.md) 与 [7.5 插件数据库与菜单](database.md)。
