---
name: ce-session-inventory
description: "在 Claude Code、Codex 和 Cursor 中发现仓库的会话文件，并提取会话元数据（时间戳、分支、cwd、大小、平台）。由会话研究代理调用——不用于直接用户查询。"
user-invocable: false
context: fork
---

# 会话清单

面向代理的原语。发现会话文件并以 JSONL 格式输出会话元数据，涵盖 Claude Code、Codex 和 Cursor。

此技能存在的目的是让研究会话历史的代理无需了解磁盘上会话存储的布局或各个平台的 JSONL 结构。`scripts/` 目录下的脚本掌握了这些知识。

## 参数

空格分隔的位置参数：

1. `<repo>` — 仓库文件夹名称（例如 `my-project`）。用于 Claude Code 和 Cursor 的目录匹配，以及 Codex 会话的 CWD 过滤。
2. `<days>` — 扫描窗口（天数，例如 `7`）。比此时间更旧的会话文件将被跳过。
3. `<platform>` *(可选)* — `claude`、`codex` 或 `cursor` 之一。省略则搜索全部三者。
4. `--keyword K1[,K2,...]` *(可选)* — 过滤文件内容至少匹配逗号分隔关键词之一（不区分大小写子串）的会话。每个输出的会话行将增加 `match_count` 和 `keyword_matches`（{K: N, ...}）字段，`_meta` 行则增加 `files_matched`。在按主题相关性对大量会话进行排名时，使用此选项代替逐文件 `grep -l` 调用。

## 执行

在技能自身的 `scripts/` 目录下运行发现加元数据管道：

```bash
bash scripts/discover-sessions.sh <repo> <days> [--platform <platform>] \
  | tr '\n' '\0' \
  | xargs -0 python3 scripts/extract-metadata.py --cwd-filter <repo>
```

要按关键词过滤，请在 `extract-metadata.py` 调用中追加 `--keyword K1[,K2,...]`。关键词扫描会读取完整文件（而非仅头部元数据窗口），因此比仅元数据运行更耗费资源——仅在需要跨多会话按主题对候选项进行排名时使用，而非默认。

按原样返回原始 stdout——每个会话一条 JSON 对象，随后是最终的 `_meta` 行。调用方直接解析 JSONL，因此请勿改写、重新格式化或摘要。

如果发现未找到文件，管道仍会输出干净的 `_meta` 行（`files_processed: 0`）。请原样返回。

## 输出格式

每个会话行都是一个 JSON 对象。跨平台的公共字段：

- `platform` — `claude`、`codex` 或 `cursor`
- `file` — 会话 JSONL 的绝对路径
- `size` — 文件大小（字节）
- `ts` — 会话开始时间戳（ISO 8601）
- `session` — 会话标识符

平台特定字段：

- Claude Code 添加 `branch`（git 分支）和 `last_ts`（最后消息时间戳）
- Codex 添加 `cwd`（工作目录）、`source`、`cli_version`、`model`、`last_ts`
- Cursor 没有文件内时间戳或元数据——`ts` 来源于文件修改时间，`session` 来源于所在目录名称

最终的 `_meta` 行包含 `files_processed`、`parse_errors`，以及可选的 `filtered_by_cwd`（被 CWD 过滤器丢弃的 Codex 会话计数）和 `files_matched`（被关键词过滤器保留的会话计数，仅在设置 `--keyword` 时出现）。

当设置 `--keyword` 时，每个会话行还携带：

- `match_count` — 所有关键词的总出现次数
- `keyword_matches` — 每个关键词的计数，例如 `{"middleware": 4, "auth": 12}`

`match_count: 0` 的会话将被排除在输出之外。

## 错误处理

如果发现脚本出错（例如无法读取主目录、权限失败），请让错误传递给调用方。不要替代 git 日志、文件列表或其他来源——此技能的契约仅为会话元数据，其他无关。

如果 `_meta` 报告 `parse_errors > 0`，请原样返回 JSONL。调用方决定如何处理部分数据。
