---
name: ce-slack-research
description: "在 Slack 中搜索已解释的组织上下文——决定、约束和讨论弧线，塑造当前任务。生成带有横向分析和研究价值评估的研究摘要，而不是原始消息列表。在规划、头脑风暴或任何需要组织知识的任务中搜索 Slack 上下文时使用。触发短语：'search slack for'、'what did we discuss about'、'slack context for'、'organizational context about'、'what does the team think about'、'any slack discussions on'。与 slack:find-discussions 不同，后者返回单个消息结果而不进行综合。"
---

# /ce-slack-research

在 Slack 中搜索组织上下文并获得解释性研究摘要。

## Usage

在 Slack 中搜索组织上下文并获得解释性研究摘要。

```
/ce-slack-research [topic or question]
/ce-slack-research
```

## Examples

输入可以是关键词、自然语言问题，或包含 Slack 搜索修饰符，例如频道提示（`in:#channel`）和日期过滤器（`after:YYYY-MM-DD`）。代理会提取主题并根据输入的任何形式制定搜索。

```
/ce-slack-research free trial
/ce-slack-research What did we say about free trial recently?
/ce-slack-research free trial in #proj-reverse-trial
/ce-slack-research onboarding flow after:2026-03-01
```

## Execution

如果未提供参数，请询问要研究的主题。使用平台的阻塞式提问工具：Claude Code 中的 `AskUserQuestion`（如果其模式未加载，先调用 `ToolSearch` 并选择 `select:AskUserQuestion`），Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展）。仅在工具包中不存在阻塞工具或调用错误（例如 Codex 编辑模式）时才回退到纯文本提问——不是因为需要加载模式。永远不要静默跳过问题。

使用用户的主题作为任务提示，派遣 `ce-slack-researcher`。省略 `mode` 参数，以便使用用户配置的权限设置。

代理从此处处理所有内容——Slack MCP 发现、搜索执行、线程读取和综合。它返回一个摘要，包括：

- **Workspace identifier**（工作区标识符），以便用户验证已搜索正确的 Slack 实例
- **Research-value assessment**（高 / 中等 / 低 / 无），并给出理由
- **Findings organized by topic**（按主题组织的发现），并列出来源频道和日期
- **Cross-cutting analysis**（横向分析），揭示发现中的模式

如果代理报告 Slack 不可用（MCP 未连接或授权已过期），请将消息转发给用户。不要尝试其他研究方法。
