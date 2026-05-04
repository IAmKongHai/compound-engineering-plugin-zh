# IDE 检测用于浏览器交接

Polish 尝试将正在运行的 dev-server URL 交给 IDE 的嵌入式浏览器，以便用户无需切换上下文即可测试。检测采用尽力而为的方式——若失败，则回退到在交互式摘要中打印 URL。

## 检测顺序

按此顺序探测环境变量，并在首次正向匹配时停止。较早的条目更具体；较晚的条目是通用回退。

| 顺序 | 信号 | IDE | 交接方法 |
|-------|------|-----|-------------|
| 1 | `CLAUDE_CODE` 环境变量已设置（任意值） | Claude Code 桌面版 | 打印 `claude-code://browser?url=http://localhost:<port>` 作为可点击提示；Claude Code 的桌面应用会拦截 `claude-code://` URLs。 |
| 2 | `CURSOR_TRACE_ID` 环境变量已设置 | Cursor | 如果 Cursor 的 URL 方案在用户版本中稳定，发出 `cursor://anysphere.cursor-retrieval/open?url=...`；否则打印 URL 并附注说明在 Cursor 的 simple-browser 视图中打开。 |
| 3 | `TERM_PROGRAM=vscode` 且无 Cursor/Claude Code 信号 | 普通 VS Code | 打印 URL 并提示：`在 VS Code 中打开：Ctrl+Shift+P → "简单浏览器：显示" → 粘贴 URL`。 |
| 4 | 以上皆不满足 | 终端 / 未知 IDE | 打印 URL。不尝试交接。 |

## 为什么使用 env-var 探测，而不是更复杂的方法

- 环境变量跨平台（macOS、Linux、Windows/WSL）
- 它们是“失败开放”的——如果探测返回空，Polish 仍能工作
- 它们不需要任何 IDE API 或套接字连接
- 它们编码了“此 shell 是否在已知 IDE 内运行”，无需猜测

## Codex 与其他平台

Codex（Claude Agent SDK、Gemini CLI 等）尚未公开嵌入式浏览器交接功能。对于这些平台，Polish 会回退到终端分支（打印 URL）。当出现约定时，请在上方的检测表中添加新行。

## 检测失败永不致命

如果环境探测失败或返回模糊结果，Polish 会原样打印 URL 并继续。此时 dev-server 已在运行——用户始终可以将 URL 复制粘贴到任何浏览器。IDE 交接仅是便利功能，而非门槛。

## 探测模式（参考）

该功能直接在脚本中使用这些探测，而非通过 shell 脚本（无状态、无解析、一次性读取）。典型用法：

```bash
if [ -n "${CLAUDE_CODE:-}" ]; then
  IDE="claude-code"
elif [ -n "${CURSOR_TRACE_ID:-}" ]; then
  IDE="cursor"
elif [ "${TERM_PROGRAM:-}" = "vscode" ]; then
  IDE="vscode"
else
  IDE="none"
fi
```

切勿使用 `||` 链接不同变量的探测——缺失的 env var 必须解析为 “无信号”，而非 “错误”。`${VAR:-}` 的默认空模式在 `set -u` 下是强制的。
