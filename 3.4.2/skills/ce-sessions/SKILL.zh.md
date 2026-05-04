---
name: ce-sessions
description: "搜索并提问关于你的编码代理会话历史。使用时询问你做了什么、之前尝试过什么、问题在不同会话中如何被调查、最近发生了什么，或任何关于过去代理会话的问题。也在用户提及之前的会话、之前的尝试或过去的调查时使用——即使没有明确说 'sessions'。"
---

# /ce-sessions

搜索你的会话历史。

## Usage

```
/ce-sessions [question or topic]
/ce-sessions
```

## Pre-resolved context

**Git 分支（预解析）：** !`git rev-parse --abbrev-ref HEAD 2>/dev/null || true`

如果上面那行解析为一个普通分支名（例如 `feat/my-branch`），将其传递给代理。如果仍包含反引号命令字符串或为空，则未解析——省略它，让代理在运行时推导。

## Execution

如果未提供参数，询问用户想了解他们的会话历史的内容。使用平台的阻塞式提问工具：Claude Code 中的 `AskUserQuestion`（如果其模式未加载，先调用 `ToolSearch` 并选择 `AskUserQuestion`），Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展）。仅在工具不存在或调用错误（例如 Codex 编辑模式）时才回退到纯文本提问——不是因为需要加载模式。永不静默跳过提问。

将 `ce-session-historian` 调度，使用用户的问题作为任务提示。省略 `mode` 参数，以便使用用户配置的权限设置。在调度提示中包含：

- 用户的问题
- 当前工作目录
- 来自预解析上下文的仓库名称和 Git 分支（仅当它们解析为普通值时——不要传递字面命令字符串）
