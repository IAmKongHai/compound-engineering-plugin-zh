---
name: ce-commit-push-pr
description: 提交、推送并打开 PR，使用自适应、以价值为先的描述。使用时用户说 “commit and PR”、 “push and open a PR”、 “ship this”、 “create a PR”、 “open a pull request”、 “commit push PR”，或想要一次性将工作更改推送并打开一个 PR。也可在用户说 “update the PR description”、 “refresh the PR description”、 “freshen the PR”、 “rewrite the PR body”、 “write a PR description”、 “draft a PR description” 或 “describe this PR” 时使用——如果用户只想生成描述而不提交或推送，技能将仅生成描述。生成的 PR 描述会根据更改的复杂性进行深度扩展，避免使用模板化的固定格式。
---

# Git 提交、推送与 PR

将工作更改推送到一个打开的拉取请求，重写现有 PR 描述，或在不触及 git 状态的情况下生成描述。

**询问用户：** 当此技能说 “ask the user” 时，使用平台的阻塞式提问工具：Claude Code 中的 `AskUserQuestion`（如果其模式未加载，先调用 `ToolSearch` 并选择 `select:AskUserQuestion`），Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展）。仅在工具包中不存在阻塞工具或调用错误（例如 Codex 编辑模式）时才回退到在聊天中呈现问题——不是因为需要加载模式。永远不要静默跳过问题。

## 模式检测

有三种意图类型。选择一种并遵循相应路径；否则默认使用完整工作流。

- **仅描述生成。** 如果用户只请求一个 PR 描述且没有提交或推送意图（例如 “write a PR description”、 “draft a PR description for this branch”、 “describe this PR” 或仅粘贴 PR URL/编号），跳过步骤 4–5 并跳过步骤 1 的决策树（其停止门仅适用于完整工作流，且会终止常见情况，如 “功能分支，全部推送，已打开 PR → 停止”）。改用上方 Context 部分的数据。然后进入步骤 6 进行撰写。如果用户粘贴了 PR URL/编号，将其作为 PR 引用传递给步骤 6，以便 Pre-A 解析正确的提交范围（否则 Pre-A 默认使用当前分支模式）。将结果返回给用户；仅在用户请求时通过 `gh pr edit`/`gh pr create` 应用。

- **在现有 PR 上更新描述。** 如果用户想要更新、刷新或重写现有 PR 描述（未提及提交或推送），请遵循下面的描述更新工作流。用户也可以提供焦点（例如 “update the PR description and add the benchmarking results”）。为 DU-3 记录任何焦点。

- **完整工作流。** 否则，请遵循下面的完整工作流。

## 上下文

**在非 Claude Code 平台上**，跳转到下面的 “Context fallback” 部分并运行那里的命令以收集上下文。

**在 Claude Code 中**，下面的六个标记部分包含预填充的数据。直接使用它们——不要重新运行这些命令。

**Git status:**
!`git status`

**Working tree diff:**
!`git diff HEAD`

**Current branch:**
!`git branch --show-current`

**Recent commits:**
!`git log --oneline -10`

**Remote default branch:**
!`git rev-parse --abbrev-ref origin/HEAD 2>/dev/null || echo 'DEFAULT_BRANCH_UNRESOLVED'`

**Existing PR check:**
!`gh pr view --json url,title,state 2>/dev/null || echo 'NO_OPEN_PR'`

### 上下文回退

**在 Claude Code 中，跳过此部分——上述数据已可用。**

运行以下单个命令以收集所有上下文：

```bash
printf '=== STATUS ===\n'; git status; printf '\n=== DIFF ===\n'; git diff HEAD; printf '\n=== BRANCH ===\n'; git branch --show-current; printf '\n=== LOG ===\n'; git log --oneline -10; printf '\n=== DEFAULT_BRANCH ===\n'; git rev-parse --abbrev-ref origin/HEAD 2>/dev/null || echo 'DEFAULT_BRANCH_UNRESOLVED'; printf '\n=== PR_CHECK ===\n'; gh pr view --json url,title,state 2>/dev/null || echo 'NO_OPEN_PR'
```

---

## 描述更新工作流

### DU-1：确认意图

询问用户：“更新此分支的 PR 描述？”如果拒绝，则停止。

### DU-2：查找 PR

使用上下文中的当前分支和现有 PR 检查。如果当前分支为空（分离 HEAD），报告无分支并停止。如果 PR 检查返回 `state: OPEN`，记录 PR `url` 并继续到 DU-3。否则，报告无打开的 PR 并停止。

### DU-3：编写并应用更新后的描述

**现在一次性读取 `references/pr-description-writing.md`** — DU-3 通过 Pre-A 并按顺序执行步骤 A 到 H，而不重新读取。使用 DU-2 中的现有 PR URL 在 PR 模式下运行 Pre-A（它会解析提交范围、差异和当前正文）。然后继续使用已加载的参考文档中的步骤 A 到 H 来撰写标题和正文。如果用户提供了焦点（例如 “include the benchmarking results”），将其作为引导——不要让它覆盖写作原则或制造 diff 不支持的内容。

**证据决策：** 写作参考默认保留当前正文中任何现有的 `## Demo` 或 `## Screenshots` 块。如果用户的焦点要求刷新或删除证据，请遵守。如果不存在证据块且添加一个会使读者受益，请单独调用 `ce-demo-reel` 进行捕获，然后将捕获的 URL/路径拼接进去重新撰写。

**比较并确认。** 简要说明新描述与旧描述的不同之处。请用户在应用前确认。如果用户提供了焦点，请确认已处理。

如果确认，使用 `gh pr edit` 应用。按原样替换 `<TITLE>`；如果包含 `"`、`` ` ``、`$` 或 `\`，请转义它们或改用单引号。

正文 **必须** 写入临时文件并通过 `--body-file <path>` 传递。不要使用 `--body-file -`、stdin 管道、heredoc-to-stdin 或 `--body "$(cat ...)"` — 包装器和 stdin 处理可能会悄无声息地生成空的 PR 正文，而 `gh` 仍然返回 0 并给出 URL。

```bash
BODY_FILE=$(mktemp "${TMPDIR:-/tmp}/ce-pr-body.XXXXXX") && cat > "$BODY_FILE" <<'__CE_PR_BODY_END__'
<the composed body markdown goes here, verbatim>
__CE_PR_BODY_END__
```

引用的 sentinel 保留 `$VAR`、反引号以及正文中任何字面 `EOF`，防止被展开。

```bash
gh pr edit --title "<TITLE>" --body-file "$BODY_FILE"
```

报告 PR URL。

---

## 完整工作流

### 步骤 1：收集上下文

使用上方的上下文。此步骤和步骤 3 所需的所有数据已可用——不要重新运行这些命令。

远程默认分支值返回类似 `origin/main` 的字符串。去掉 `origin/` 前缀。如果返回 `DEFAULT_BRANCH_UNRESOLVED` 或裸 `HEAD`，请尝试：

```bash
gh repo view --json defaultBranchRef --jq '.defaultBranchRef.name'
```

如果两者都失败，回退到 `main`。

如果当前分支为空（分离 HEAD），说明需要分支。询问是否现在创建功能分支。

- 如果是，基于更改内容推导分支名，使用 `git checkout -b <branch-name>` 创建，并在后续工作流中使用该分支。
- 如果否，停止。

如果工作树干净（无已暂存、已修改或未跟踪文件），确定下一步操作：

1. 运行 `git rev-parse --abbrev-ref --symbolic-full-name @{u}` 检查上游。
2. 如果存在上游，运行 `git log <upstream>..HEAD --oneline` 查看未推送的提交。

决策树：

- **在默认分支，未推送提交或无上游** — 询问是否创建功能分支（直接推送默认分支不受支持）。如果是，创建并从步骤 5 继续；如果否，停止。
- **在默认分支，全部已推送，无打开 PR** — 报告无功能分支工作。停止。
- **功能分支，无上游** — 跳过步骤 4，继续到步骤 5。
- **功能分支，未推送提交** — 跳过步骤 4，继续到步骤 5。
- **功能分支，全部已推送，无打开 PR** — 跳过步骤 4-5，继续到步骤 6。
- **功能分支，全部已推送，已打开 PR** — 报告已是最新。停止。

### 步骤 2：确定约定

提交信息和 PR 标题的优先顺序：

1. **上下文中的仓库约定** — 如果项目说明指定了约定，请遵循。不要重新读取；它们在会话开始时已加载。
2. **最近的提交历史** — 匹配最近 10 次提交中的模式。
3. **默认** — `type(scope): description`（约定式提交）。

使用约定式提交时，选择最能准确描述更改的类型。若 `fix:` 与 `feat:` 都适用，默认使用 `fix:`：即使通过添加代码实现，修复破损或缺失的行为也归为 `fix:`。将 `feat:` 保留给 **功能**，用户 **能够** **不** **之前** **实现**。其他类型（`chore:`、`refactor:`、`docs:`、`perf:`、`test:`、`ci:`、`build:`、`style:`）在更合适时仍为首选。**用户** 可 **覆盖** 以满足 **特定** **更改**。

### 步骤 3：检查是否已有 PR

使用当前分支和上下文中的现有 PR 检查。如果分支为空，报告分离 HEAD 并停止。
### 步骤 4：分支、暂存和提交

1. 如果在默认分支上，创建分支需要处理三种条件情况：本地 `<base>` 已过期、在本地 `<base>` 上未推送的提交（在未询问的情况下意图不明确），以及与新的远程基底冲突的未提交更改。阅读 `references/branch-creation.md` 并遵循其决策流程，然后继续下面的步骤 2。
2. 扫描已更改的文件，寻找自然分离的关注点。如果文件明显分组为不同的逻辑更改，创建单独的提交（最多 2-3 个）。仅按文件级别分组（不使用 `git add -p`）。如果不确定，单个提交即可。
3. 将每个分组一次性暂存并提交。避免使用 `git add -A` 或 `git add .`。遵循步骤 2 的约定：

   ```bash
   git add file1 file2 file3 && git commit -m "$(cat <<'EOF'
   commit message here
   EOF
   )"
   ```

### 步骤 5：推送

```bash
git push -u origin HEAD
```

### 步骤 6：生成 PR 标题和正文

步骤 1 的工作树差异仅显示调用时的未提交更改。PR 描述必须涵盖 PR 中的 **所有提交**。

**一次性阅读 `references/pr-description-writing.md`** — 步骤 6 按顺序（Pre-A 到 H）逐步进行，并在下方有一次中断（证据决策）。不要在之后再次阅读该文件；按步骤字母引用。

**解析提交范围和差异**。按参考中的步骤 Pre-A 运行（默认当前分支模式；如果从仅描述模式传入 PR 引用，则为 PR 模式）。Pre-A 处理基底检测、使用 `refs/pull/N/head` 回退的仓库内 SHA 获取，以及 fork-PR 和任何本地 git 失败的仅 API 回退。使用 Pre-A 的提交列表和差异（而不是步骤 1 的工作树差异或 `git log -10`）来做下方的证据决策和参考的其余部分。

**证据决策（在组合之前）**。在执行完整决策之前，有两个短路：

1. **用户明确要求证据**。如果用户的调用请求了它（“带演示一起发布”，“包含截图”），直接进行捕获。如果捕获不可行（无可运行表面、缺少凭证、仅文档差异）或明显无用，请简要说明并继续不使用证据——不要强行捕获。
2. **代理对已编写更改的判断**。如果你在本次会话中编写了提交，并且知道更改明显不可观察（内部管线、后端重构无用户可见效果、类型级更改等），则无需询问，直接跳过提示。下面的分类跳过列表并不完整——请信任你对刚写的更改的判断。

否则，执行完整决策：如果分支差异改变了可观察行为（UI、CLI 输出、API 行为与可运行代码、生成的工件、工作流输出），且证据未被其他因素阻止（凭证不可用、付费服务、仅部署基础设施、硬件），则询问：'此 PR 有可观察行为。为 PR 描述捕获证据吗？'

- **立即捕获**——使用 `ce-demo-reel` 技能加载目标描述（从分支差异推断）。ce-demo-reel 返回 `Tier`、`Description`、`URL` 和 `Path`。`URL` 或 `Path` 仅有一个包含真实值；另一个为 `"none"`。如果捕获返回公共 URL，则将其插入正文为 `## Demo` 部分。如果捕获返回本地 `Path`（用户选择本地保存），在正文中说明已记录演示但未嵌入，因为用户选择本地保存。如果捕获返回 `Tier: skipped` 或 `URL` 与 `Path` 均为 `"none"`，则继续不使用证据。

- **使用现有证据**——询问 URL 或 Markdown 嵌入，然后将其插入为 `## Demo` 部分。

- **跳过**——继续不使用证据部分。

当证据不可行（仅文档、仅 Markdown、仅变更日志、发布元数据、仅 CI/配置、仅测试或纯内部重构）时，直接跳过，不询问。

**组合标题和正文**。继续使用已加载参考中的步骤 A 到 H（提交分类、证据处理、叙事框架、尺寸、写作语气与原则、视觉沟通、标题格式、正文组装、Compound Engineering 徽章和压缩通道）。对于现有 PR，当前正文已在 Pre-A 中读取。

### 步骤 7：创建或更新 PR

通过 `gh pr create`（新 PR）或 `gh pr edit`（现有 PR）应用。逐字替换 `<TITLE>`；如果包含 `"`、`` ` ``、`$` 或 `\`，请转义它们或**切换**为单引号。

正文 **必须** 写入临时文件并通过 `--body-file <path>` 传递。不要使用 `--body-file -`、stdin 管道、heredoc-to-stdin 或 `--body "$(cat ...)"`——包装器和 stdin 处理可能会悄无声息地生成空正文，而 `gh` 仍然返回 0 并给出 URL。

```bash
BODY_FILE=$(mktemp "${TMPDIR:-/tmp}/ce-pr-body.XXXXXX") && cat > "$BODY_FILE" <<'__CE_PR_BODY_END__'
<the composed body markdown goes here, verbatim>
__CE_PR_BODY_END__
```

引用的哨兵保持 `$VAR`、反引号以及正文中任何字面 `EOF` 不被展开。

#### 新 PR（步骤 3 中无现有 PR）

```bash
gh pr create --title "<TITLE>" --body-file "$BODY_FILE"
```

保持标题不超过 72 个字符；写作参考已在该范围内输出符合约定的提交标题。

#### 现有 PR（在步骤 3 中找到）

新提交已在步骤 5 的 PR 上。报告 PR URL，然后询问是否重写描述。

- 如果 **否**——完全跳过步骤 6 并结束。用户拒绝重写时不要运行组合或证据捕获。
- 如果 **是**，按顺序执行以下三项。它们是独立步骤，之间有交接边界——不要在动作之间停止。

  1. 运行步骤 6 组合新的标题和正文。
  2. **预览并确认**。阅读摘要的前两句以及总行数。按本技能顶部的“询问用户”约定询问：'新标题：`<title>`（`<N>` 字符）。摘要以：`<first two sentences>` 开头。正文总行数：`<L>` 行。是否应用？' 摘要的前两句最能吸引审阅者的注意。如果用户拒绝，他们可以返回焦点文本进行重新生成；不要应用。
  3. 若确认，使用 `gh pr edit`：

     ```bash
     gh pr edit --title "<TITLE>" --body-file "$BODY_FILE"
     ```

     然后报告 PR URL（步骤 8）。

### 步骤 8：报告

输出 PR URL。
