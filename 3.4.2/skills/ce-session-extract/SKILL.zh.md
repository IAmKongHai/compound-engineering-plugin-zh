---
name: ce-session-extract
description: "从给定路径的单个会话文件中提取对话骨架或错误信号。由会话研究代理在选择要深入研究的会话后调用——不用于直接用户查询。"
user-invocable: false
context: fork
---

# 会话提取

代理面向的原语。 从单个 Claude Code、Codex 或 Cursor 会话文件中提取过滤后的内容——可以是对话骨架或错误信号。

该技能的存在是为了让代理不必将多兆字节的会话文件读入上下文。`scripts/` 下的脚本拥有 JSONL 结构知识，并输出可读的摘要。

## 参数

以空格分隔的位置参数：

1. `<file>` — 会话 JSONL 文件的绝对路径（通常是 `ce-session-inventory` 返回的 `file` 值）。
2. `<mode>` — `skeleton` 或 `errors`。
3. `<limit>` *(可选)* — `head:N` 或 `tail:N` 用于将输出限制为 N 行（例如 `head:200`）。省略则返回完整提取。

## 执行

**Skeleton 模式** — 用户消息、助手文本和压缩工具调用摘要的叙述：

```bash
cat <file> | python3 scripts/extract-skeleton.py
```

**Errors 模式** — 仅错误信号：

```bash
cat <file> | python3 scripts/extract-errors.py
```

如果 `<limit>` 为 `head:N`，则通过 `head -n N` 管道；如果为 `tail:N`，则通过 `tail -n N`。在 Python 脚本之后再应用限制，永远不要提前——`_meta` 行在最后输出，head 限制可能会丢失它；当调用者请求 head 限制时这是可以接受的。

以原样返回原始 stdout。不要改写、注释或合成——调用者会在多个会话之间进行综合。

## 每种模式返回的内容

### Skeleton

叙述输出，每个块包含一个逻辑事件，块之间用 `---` 分隔：

- 用户消息（仅文本，无工具结果，已去除框架包装标签）
- 助手文本（无思考/推理块——这些是内部或加密的）
- 工具调用摘要；连续 3 次以上相同名称的调用被压缩（例如 `[tools] 5x Read (file1, file2, +3 more) -> all ok`）

以 `_meta` 行结束：`{"_meta": true, "lines": N, "parse_errors": N, "user": N, "assistant": N, "tool": N}`。

### Errors

每行一个错误，块之间用 `---` 分隔：

- Claude Code：工具结果带 `is_error: true`
- Codex：`exec_command_end` 事件，退出码非零或 stderr 非空
- Cursor：始终为空——Cursor 代理转录不记录工具结果

以 `_meta` 行结束：`{"_meta": true, "lines": N, "parse_errors": N, "errors_found": N}`。

## 错误处理

如果文件无法读取，则让错误传递给调用者。如果 `_meta` 报告 `parse_errors > 0`，则按原样返回输出——部分提取仍然有用，调用者决定是否扩大搜索范围或进一步深入。
