---
name: ce-update
description: |
  检查 compound-engineering 插件是否已更新，并在未更新时推荐更新命令。使用场景包括用户说“update compound engineering”、“check compound engineering version”、“ce update”、“is compound engineering up to date”、“update ce plugin”，或报告可能由旧版 compound-engineering 插件导致的问题。本技能仅在 Claude Code 中工作——它依赖插件托管缓存布局。
disable-model-invocation: true
ce_platforms: [claude]
allowed-tools: Bash(bash *upstream-version.sh), Bash(bash *currently-loaded-version.sh), Bash(bash *marketplace-name.sh)
---

# 检查插件版本

验证已安装的 compound-engineering 插件版本是否与 `main` 分支上的 upstream `plugin.json` 匹配，并在不匹配时推荐更新命令。仅适用于 Claude Code。

上游版本来自 `plugins/compound-engineering/.claude-plugin/plugin.json` 在 `main` 分支，而不是最新的 GitHub 发布标签，因为市场会从 `main` HEAD 安装插件内容。与发布标签比较会在 `main` 超前最后一个标签时产生误报（这是发布之间的正常状态）。

## 第 1 步：探测版本

使用 Bash 工具并行运行这三个脚本。每个脚本只打印一行输出；请捕获这些值以供下面的决策逻辑使用。使用 `${CLAUDE_SKILL_DIR}`，以便在 `claude --plugin-dir` 本地开发会话和标准市场缓存安装中都能正确解析路径。

```bash
bash "${CLAUDE_SKILL_DIR}/scripts/upstream-version.sh"
bash "${CLAUDE_SKILL_DIR}/scripts/currently-loaded-version.sh"
bash "${CLAUDE_SKILL_DIR}/scripts/marketplace-name.sh"
```

`scripts/upstream-version.sh` 通过 `gh api` 读取 `main` 分支上的 `plugin.json`。它会打印版本字符串，或者在 `gh` 不可用或速率受限时打印哨兵 `__CE_UPDATE_VERSION_FAILED__`。

`scripts/currently-loaded-version.sh` 和 `scripts/marketplace-name.sh` 解析 `${CLAUDE_SKILL_DIR}` 与市场缓存布局
`~/.claude/plugins/cache/<marketplace>/compound-engineering/<version>/skills/ce-update` 的对应关系。它们会打印版本段 / 市场段，或者在路径不匹配时打印哨兵 `__CE_UPDATE_NOT_MARKETPLACE__`（这在 `claude --plugin-dir` 本地开发中很常见）。

## 第 2 步：应用决策逻辑

### 处理失败情况

如果 `scripts/upstream-version.sh` 打印了 `__CE_UPDATE_VERSION_FAILED__`：告诉用户无法获取上游版本（gh 可能不可用或速率受限），并停止。

如果 `scripts/currently-loaded-version.sh` 打印了 `__CE_UPDATE_NOT_MARKETPLACE__`：说明技能是从标准市场缓存之外加载的。两种情况合并为相同处理：`claude --plugin-dir` 本地开发会话，或非 Claude-Code 平台（此技能仅适用于 Claude Code，因为它依赖插件托管缓存布局）。告诉用户：

> "技能已从市场缓存之外加载，位于 `~/.claude/plugins/cache/`。在使用 `claude --plugin-dir` 进行本地开发时这是正常的。此会话无需任何操作。您的市场安装（如果有）不受影响 — 在常规 Claude Code 会话（不带 `--plugin-dir`）中运行 `/ce-update` 来检查缓存。"

然后停止。

### 比较版本

**已更新** — `currently_loaded == upstream`：

> "compound-engineering **v{version}** 已安装并且是最新的。"

**已过期** — `currently_loaded != upstream`：

> "compound-engineering 目前是 **v{currently_loaded}**，但 **v{upstream}** 可用。
>
> 使用以下命令更新：
> ```
> claude plugin update compound-engineering@{marketplace_name}
> ```
> 然后重启 Claude Code 以应用。"

`claude plugin update` 命令随 Claude Code 本身提供，用于将已安装的插件更新到最新版本；它取代了之前手动清理缓存 / 市场刷新等变通方法。市场名称是从技能路径派生的，而不是硬编码的，因为此插件在多个市场名称下分发（例如，公共安装使用 `compound-engineering-plugin`，或内部/团队市场使用其他名称）。
