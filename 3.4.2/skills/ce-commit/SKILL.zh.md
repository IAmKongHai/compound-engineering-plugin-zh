---
name: ce-commit
description: 创建一个具有清晰、价值传达信息的 git 提交。使用时用户说 "commit"、"commit this"、"save my changes"、"create a commit"，或想要提交已暂存或未暂存的工作。生成结构良好的提交信息，遵循仓库约定（如果存在），否则默认使用 conventional commit 格式。
---

# Git 提交

从当前工作树的更改中创建一个单一、精心制作的 git 提交。

## 上下文

**在 Claude Code 之外的平台**，跳到下面的 "Context fallback" 部分并在那里运行命令以收集上下文。

**在 Claude Code**，下面的五个标记部分（Git status、Working tree diff、Current branch、Recent commits、Remote default branch）包含预填充的数据。直接使用它们——不要重新运行这些命令。

**Git 状态:**
!`git status`

**工作树差异:**
!`git diff HEAD`

**当前分支:**
!`git branch --show-current`

**最近提交:**
!`git log --oneline -10`

**远程默认分支:**
!`git rev-parse --abbrev-ref origin/HEAD 2>/dev/null || echo '__DEFAULT_BRANCH_UNRESOLVED__'`

### 上下文回退

**在 Claude Code 中，跳过此部分——上述数据已可用。**

运行以下单个命令以收集所有上下文：

```bash
printf '=== STATUS ===\n'; git status; printf '\n=== DIFF ===\n'; git diff HEAD; printf '\n=== BRANCH ===\n'; git branch --show-current; printf '\n=== LOG ===\n'; git log --oneline -10; printf '\n=== DEFAULT_BRANCH ===\n'; git rev-parse --abbrev-ref origin/HEAD 2>/dev/null || echo '__DEFAULT_BRANCH_UNRESOLVED__'
```

---

## 工作流程

### 步骤 1：收集上下文

使用上述上下文（git status、working tree diff、current branch、recent commits、remote default branch）。此步骤所需的所有数据已可用——不要重新运行这些命令。

远程默认分支的值返回类似 `origin/main` 的内容。去掉 `origin/` 前缀以获取分支名称。如果返回 `__DEFAULT_BRANCH_UNRESOLVED__` 或裸 `HEAD`，请尝试：

```bash
gh repo view --json defaultBranchRef --jq '.defaultBranchRef.name'
```

如果两者都失败，回退到 `main`。

如果上述 git status 显示工作树干净（没有已暂存、已修改或未跟踪的文件），报告没有可提交的内容并停止。

如果上述上下文中的当前分支为空，仓库处于分离 HEAD 状态。解释在提交前需要分支（如果用户想将此工作附加到分支）。询问是否现在创建功能分支。使用平台的阻塞式提问工具：`AskUserQuestion`（在 Claude Code 中，如果其模式未加载，请先调用 `ToolSearch` 并使用 `select:AskUserQuestion`），`request_user_input`（在 Codex 中），`ask_user`（在 Gemini 中），`ask_user`（在 Pi 中，需 `pi-ask-user` 扩展）。仅在工具不存在或调用错误（例如 Codex 编辑模式）时才回退到聊天中呈现选项——不是因为模式加载需要。永不静默跳过问题。

- 如果用户选择创建分支，从更改内容派生名称，使用 `git checkout -b <branch-name>` 创建，然后再次运行 `git branch --show-current` 并将结果用作其余工作流程中的当前分支名称。
- 如果用户拒绝，继续进行分离 HEAD 提交。

### 步骤 2：确定提交信息约定

遵循以下优先顺序：

1. **已在上下文中的仓库约定** — 如果项目说明（AGENTS.md、CLAUDE.md 或类似文件）已加载并指定了提交信息约定，请遵循它们。不要重新读取这些文件；它们在会话开始时已加载。
2. **最近提交历史** — 如果没有明确记录的约定，请检查步骤 1 中的最近 10 次提交。如果出现明显模式（例如 conventional commits、工单前缀、表情符号前缀），请匹配该模式。
3. **默认：conventional commits** — 如果两者都未提供模式，请使用 conventional commit 格式：`type(scope): description`，其中 type 为 `feat`、`fix`、`docs`、`refactor`、`test`、`chore`、`perf`、`ci`、`style`、`build` 中之一。

在使用 conventional commits 时，选择最能准确描述更改的类型（上表中的类型）。如果 `fix:` 和 `feat:` 都适用，默认使用 `fix:`：修复破损或缺失行为的更改即使是通过添加代码实现也属于 `fix:`。将 `feat:` 保留给用户之前无法实现的功能。其他类型在更合适时保持优先。用户可以为特定更改覆盖此选择。

### 步骤 3：考虑逻辑提交

在一次性暂存所有更改之前，扫描已更改的文件以寻找自然的不同关注点。如果修改的文件明显分组为不同的逻辑更改（例如，一个目录中的重构和另一个目录中的新功能，或测试文件与源文件不同的更改），请为每个组创建单独的提交。

保持轻量级：

- 仅按**文件级别**分组——不要使用 `git add -p` 或尝试在文件内拆分补丁。
- 如果分离明显（不同功能、无关修复），请拆分。若模糊，则一个提交即可。
- 两到三个逻辑提交是最佳点。不要过度拆分成许多细小提交。

### 步骤 4：暂存并提交

如果上述上下文中的当前分支为 `main`、`master` 或步骤 1 中解析出的默认分支，请警告用户并询问是否继续在此提交或先创建功能分支。使用平台的阻塞式提问工具：`AskUserQuestion`（在 Claude Code 中，如果其模式未加载，请先调用 `ToolSearch` 并使用 `select:AskUserQuestion`），`request_user_input`（在 Codex 中），`ask_user`（在 Gemini 中），`ask_user`（在 Pi 中，需 `pi-ask-user` 扩展）。仅在工具不存在或调用错误（例如 Codex 编辑模式）时才回退到聊天中呈现选项——不是因为模式加载需要。永不静默跳过问题。若用户选择创建分支，从更改内容派生名称，使用 `git checkout -b <branch-name>` 创建，然后继续。

编写提交信息：

- **主题行**：简洁、祈使语气，聚焦 *为什么* 而非 *什么*。遵循步骤 2 确定的约定。
- **正文**（如有需要）：为非平凡更改添加正文，正文与主题行之间留空行。解释动机、权衡或未来读者需要的任何信息。对明显单一目的的更改省略正文。

对于每个提交组，使用单个调用进行暂存和提交。优先按文件名暂存特定文件，而不是 `git add -A` 或 `git add .`，以避免意外包含敏感文件（.env、凭据）或无关更改。使用 heredoc 以保留格式：

```bash
git add file1 file2 file3 && git commit -m "$(cat <<'EOF'
type(scope): subject line here

Optional body explaining why this change was made,
not just what changed.
EOF
)"
```

### 步骤 5：确认

提交后运行 `git status` 以验证成功。报告提交哈希（或哈希）和主题行。
