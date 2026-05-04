---
name: ce-setup
description: "诊断并配置 compound-engineering 环境。检查 CLI 依赖、插件版本和仓库本地配置。为缺失工具提供引导式安装。用于排查缺失工具、验证设置或在入职前使用。"
disable-model-invocation: true
---

# Compound Engineering 设置

## 交互方式

使用平台的阻塞式提问工具向用户提问以下每个问题：Claude Code 中的 `AskUserQuestion`（如果其模式未加载，先调用 `ToolSearch` 并选择 `AskUserQuestion`），Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展）。仅在工具包中不存在阻塞工具或调用错误（例如 Codex 编辑模式）时，才回退到在聊天中以编号列表呈现每个问题——不是因为需要加载模式。永不静默跳过或自动配置。对于多选问题，接受逗号分隔的数字（例如 `1, 3`）。

针对 compound-engineering 的交互式设置——诊断环境健康，清理过时的仓库本地 CE 配置，并帮助配置所需工具。审查代理选择由 `ce-code-review` 自动处理；项目特定的审查指导应放在 `CLAUDE.md` 或 `AGENTS.md` 中。

## 阶段 1：诊断

### 步骤 1：确定插件版本

通过读取插件元数据或清单来检测已安装的 compound-engineering 插件版本。这是平台特定的——使用可用的任何机制（例如，从插件根目录或缓存目录读取 `plugin.json`）。如果无法确定版本，请跳过此步骤。

### 步骤 2：运行健康检查脚本

在运行脚本之前，显示：`Compound Engineering -- checking your environment...`

运行捆绑的检查脚本。不要执行手动依赖检查——脚本会一次性处理所有 CLI 工具、代理技能、仓库本地 CE 文件检查以及 `.gitignore` 指导。

```bash
bash scripts/check-health --version VERSION
```

或在步骤 1 无法确定版本时：

```bash
bash scripts/check-health
```

脚本参考：`scripts/check-health`

将脚本输出显示给用户。

### 步骤 3：评估结果

**插件根（预解析）：** !`echo "${CLAUDE_PLUGIN_ROOT}"`

如果上述行解析为绝对路径（以 `/` 开头且不包含 `${`），则表示这是 Claude Code 会话，且 `/ce-update` 可用。否则——为空、字面 `${CLAUDE_PLUGIN_ROOT}` 令牌，或未解析的命令字符串（如 `echo "${CLAUDE_PLUGIN_ROOT}"`）——表示不是 Claude Code；请在输出中省略任何 `/ce-update` 引用。

在诊断报告后，检查以下情况：

- 是否缺少任何 CLI 工具（在 Tools 部分以黄色报告）
- 是否缺少任何代理技能（在 Skills 部分以黄色报告）
- `compound-engineering.local.md` 是否存在且需要清理
- `.compound-engineering/config.local.yaml` 是否不存在或未安全 gitignore
- `.compound-engineering/config.local.example.yaml` 是否缺失或过时

如果所有内容已安装，无需仓库本地清理，且 `.compound-engineering/config.local.yaml` 已存在且已 gitignore，显示工具和技能列表以及完成信息。解析脚本输出中的工具和技能名称，并以绿色圆点列出。若脚本输出中缺少 Skills 部分，则省略 Skills 行：

```
 ✅ Compound Engineering setup complete

    Tools:  🟢 agent-browser  🟢 gh  🟢 jq  🟢 vhs  🟢 silicon  🟢 ffmpeg  🟢 ast-grep
    Skills: 🟢 ast-grep
    Config: ✅

    Run /ce-setup anytime to re-check.
```

如果这是 Claude Code 会话（上述 **插件根** 解析为非空路径），请在消息末尾追加：`Run /ce-update to grab the latest plugin version.`

此处停止。

否则继续进行阶段 2，解决任何问题。先处理仓库本地清理（步骤 4），然后进行配置引导（步骤 5），最后处理缺失依赖（步骤 6）。

## 阶段 2：修复

### 步骤 4：解决仓库本地 CE 问题

解析仓库根目录（`git rev-parse --show-toplevel`）。如果 `compound-engineering.local.md` 存在于仓库根目录，说明它已过时，因为审查代理选择已自动化，CE 现在使用 `.compound-engineering/config.local.yaml` 来保存任何剩余的机器本地状态。询问是否现在删除它。删除时使用仓库根路径。

### 步骤 5：引导项目配置

解析仓库根目录（`git rev-parse --show-toplevel`）。以下所有路径均相对于仓库根目录，而非当前工作目录。

**示例文件（始终刷新）：** 将 `references/config-template.yaml` 复制到 `<repo-root>/.compound-engineering/config.local.example.yaml`，如有需要创建目录。此文件已提交到仓库，并始终使用最新模板覆盖，以便团队成员查看可用设置。

**本地配置（仅创建一次）：** 如果 `.compound-engineering/config.local.yaml` 不存在，询问是否创建：

```
Set up a local config file for this project?
This saves your Compound Engineering preferences (like which tools to use and how workflows behave).
Everything starts commented out -- you only enable what you need.

1. Yes, create it (Recommended)
2. No thanks
```

如果用户批准，复制 `references/config-template.yaml` 到 `<repo-root>/.compound-engineering/config.local.yaml`。如果 `.compound-engineering/config.local.yaml` 尚未被 `.gitignore` 覆盖，提供添加条目的选项：

```text
.compound-engineering/*.local.yaml
```

如果本地配置已存在，检查其是否已安全 gitignore。若未覆盖，提供添加 `.gitignore` 条目的选项。

### 步骤 6：提供安装

使用多选问题展示缺失的工具和技能，所有项目默认已选中。使用脚本诊断输出中的安装命令和 URL。将项目分组为 `Tools:` 和 `Skills:`，以便用户查看每个项目对应的运行时；若某组全部已安装，则省略该组。

```
The following items are missing. Select which to install:
(All items are pre-selected)

Tools:
  [x] agent-browser - Browser automation for testing and screenshots
  [x] gh - GitHub CLI for issues and PRs
  [x] jq - JSON processor
  [x] vhs (charmbracelet/vhs) - Create GIFs from CLI output
  [x] silicon (Aloxaf/silicon) - Generate code screenshots
  [x] ffmpeg - Video processing for feature demos
  [x] ast-grep - Structural code search using AST patterns

Skills:
  [x] ast-grep - Agent skill for structural code search with ast-grep
```

仅显示实际缺失的项目。省略已安装的项目。

### 步骤 7：安装所选依赖

对于每个已选依赖，按顺序执行：

1. **显示安装命令**（来自诊断输出）并请求批准：

   ```
   Install agent-browser?
   Command: CI=true npm install -g agent-browser --no-audit --no-fund --loglevel=error && agent-browser install && npx skills add https://github.com/vercel-labs/agent-browser --skill agent-browser -g -y

   1. Run this command
   2. Skip - I'll install it manually
   ```

2. **若批准**：使用 shell 执行工具运行安装命令。命令完成后，验证安装：
   - 对于 CLI 工具，运行依赖的检查命令（例如 `command -v agent-browser`）。
   - 对于代理技能，优先使用 `npx --yes skills list --global --json | jq -r '.[].name' | grep -qx <skill-name>`（当 `npx` 可用时）；否则回退到检查 `~/.claude/skills/<skill-name>`、`~/.agents/skills/<skill-name>` 或 `~/.codex/skills/<skill-name>` 是否存在（文件、目录或符号链接）。

3. **若验证成功**：报告成功。

4. **若验证失败或安装错误**：显示项目 URL 作为后备，并继续下一个依赖。

### 步骤 8：总结

显示简短总结：

```
 ✅ Compound Engineering setup complete

    Installed: agent-browser, gh, jq
    Skipped:   rtk

    Run /ce-setup anytime to re-check.
```

如果这是 Claude Code 会话（根据步骤 3 的平台检测），请追加：`Run /ce-update to grab the latest plugin version.`
