---
name: ce-report-bug
description: 报告 compound-engineering 插件中的错误
argument-hint: "[可选：错误的简短描述]"
disable-model-invocation: true
---

# 报告 Compound Engineering 插件错误

报告在使用 compound-engineering 插件时遇到的错误。本技能会收集结构化信息并为维护者创建 GitHub issue。

## 第 1 步：收集错误信息

使用平台的阻塞式提问工具向用户提出以下问题：Claude Code 中的 `AskUserQuestion`（如果其 schema 未加载，先调用 `ToolSearch` 并选择 `select:AskUserQuestion`），Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展）。仅在工具不存在或调用错误（例如 Codex 编辑模式）时才回退到聊天中的编号选项——不是因为需要加载 schema。永远不要静默跳过问题：

**问题 1：错误类别**
- 您遇到的是什么类型的问题？
- 选项：Agent 未工作、Command 未工作、Skill 未工作、MCP 服务器问题、安装问题、其他

**问题 2：具体组件**
- 哪个具体组件受影响？
- 询问 agent、command、skill 或 MCP 服务器的名称

**问题 3：实际发生了什么（实际行为）**
- 询问：“使用该组件时发生了什么？”
- 获取对实际行为的清晰描述

**问题 4：本应发生什么（预期行为）**
- 询问：“您期望发生什么？”
- 获取对预期行为的清晰描述

**问题 5：重现步骤**
- 询问：“在错误发生前您采取了哪些步骤？”
- 获取重现步骤

**问题 6：错误信息**
- 询问：“您是否看到任何错误信息？如果有，请分享。”
- 捕获任何错误输出

## 第 2 步：收集环境信息

自动收集环境细节。检测编码代理平台并收集可用信息：

**操作系统信息（所有平台）：**
```bash
uname -a
```

**插件版本：** 读取插件清单或已安装插件元数据。常见位置：
- Claude Code：`~/.claude/plugins/installed_plugins.json`
- Codex：`.codex/plugins/` 或项目配置
- 其他平台：检查平台的插件注册表

**Agent CLI 版本：** 运行平台的版本命令：
- Claude Code：`claude --version`
- Codex：`codex --version`
- 其他平台：使用相应的 CLI 版本标志

如果任何命令失败，请记录为“unknown”并继续——不要阻止报告。

## 第 3 步：格式化错误报告

使用以下内容创建结构良好的错误报告：

```markdown
## 错误描述

**组件：** [Type] - [Name]
**摘要：** [Brief description from argument or collected info]

## 环境

- **插件版本：** [from plugin manifest/registry]
- **Agent 平台：** [e.g., Claude Code, Codex, Copilot, Pi, Kilo]
- **Agent 版本：** [from CLI version command]
- **操作系统：** [from uname]

## 实际发生了什么

[Actual behavior description]

## 预期行为

[Expected behavior description]

## 重现步骤

1. [Step 1]
2. [Step 2]
3. [Step 3]

## 错误信息

[Any error output]

## 其他上下文

[Any other relevant information]

---
*通过 `/ce-report-bug` 技能报告*
```

## 第 4 步：创建 GitHub Issue

使用 GitHub CLI 创建 issue：

```bash
gh issue create \
  --repo EveryInc/compound-engineering-plugin \
  --title "[compound-engineering] Bug: [Brief description]" \
  --body "[Formatted bug report from Step 3]" \
  --label "bug,compound-engineering"
```

**注意：** 如果标签不存在，请不带标签创建：

```bash
gh issue create \
  --repo EveryInc/compound-engineering-plugin \
  --title "[compound-engineering] Bug: [Brief description]" \
  --body "[Formatted bug report]"
```

## 第 5 步：确认提交

issue 创建后：

1. 向用户显示 issue URL
2. 感谢他们报告错误
3. 告知维护者（Kieran Klaassen）将收到通知

## 输出格式

```
错误报告提交成功！

Issue: https://github.com/EveryInc/compound-engineering-plugin/issues/[NUMBER]
Title: [compound-engineering] Bug: [description]

感谢您帮助改进 compound-engineering 插件！
维护者将审查您的报告并尽快回复。
```

## 错误处理

- 如果 `gh` CLI 未安装或未认证：请先安装/认证
- 如果 issue 创建失败：显示已格式化的报告，以便用户手动创建 issue
- 如果缺少必要信息：重新提示该特定字段

## 隐私声明

此技能不收集：
- 个人信息
- API 密钥或凭据
- 项目中的私有代码
- 除基本 OS 信息外的文件路径

仅包含有关错误的技术信息。
