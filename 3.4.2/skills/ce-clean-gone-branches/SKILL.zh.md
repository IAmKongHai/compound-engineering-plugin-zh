---
name: ce-clean-gone-branches
description: 清理本地分支，其远程跟踪分支已被删除。使用场景包括用户说“clean up branches”“delete gone branches”“prune local branches”“clean gone”，或想要删除不再存在于远程的陈旧本地分支。还会处理具有关联工作树的分支的工作树删除。
---
# 清理已消失的分支

删除本地分支，其远程跟踪分支已被删除，包括任何关联的工作树。

## 工作流程

### 步骤 1：发现已消失的分支

运行发现脚本以获取最新的远程状态并识别已消失的分支：

```bash
bash scripts/clean-gone
```

[scripts/clean-gone](./scripts/clean-gone)

脚本首先运行 `git fetch --prune`，然后解析 `git branch -vv`，寻找标记为 `: gone]` 的分支。

如果脚本输出 `__NONE__`，则报告未找到陈旧分支并停止。

### 步骤 2：展示分支并询问确认

向用户展示将被删除的分支列表。以简单列表格式呈现：

```
These local branches have been deleted from the remote:

  - feature/old-thing
  - bugfix/resolved-issue
  - experiment/abandoned

Delete all of them? (y/n)
```

使用平台的阻塞式提问工具等待用户回答：Claude Code 中的 `AskUserQuestion`（如果其模式未加载，先调用 `ToolSearch` 并选择 `AskUserQuestion`），Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展）。如果工具不可用或调用出错（例如 Codex 编辑模式），则回退到仅在聊天中呈现列表——不是因为需要加载模式。永不静默跳过问题。

这是对整个列表的是/否决策——不要提供多选或逐分支选择。

### 步骤 3：删除已确认的分支

如果用户确认，删除每个分支。对于每个分支：

1. 检查是否有关联的工作树 (`git worktree list | grep "\\[$branch\\]"`)
2. 如果存在工作树且不是主仓库根目录，先移除它：`git worktree remove --force "$worktree_path"`
3. 删除分支：`git branch -D "$branch"`

边删除边报告结果：

```
Removed worktree: .worktrees/feature/old-thing
Deleted branch: feature/old-thing
Deleted branch: bugfix/resolved-issue
Deleted branch: experiment/abandoned

Cleaned up 3 branches.
```

如果用户拒绝，确认并停止，不删除任何内容。
