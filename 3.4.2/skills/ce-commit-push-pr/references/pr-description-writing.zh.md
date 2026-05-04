# PR 描述撰写

如何确定正确的提交范围并撰写 PR 标题和正文。由 `ce-commit-push-pr` 调用时按需加载——请勿提前加载。

Step Pre-A 用于解析提交范围、差异，以及（针对已有 PR）当前 PR 正文。步骤 A 到 H 假设 Pre-A 的输出已在上下文中。

---

## 步骤 Pre-A：解析 PR 的提交范围和差异

确定描述应覆盖哪些提交和差异。请先执行此步骤；步骤 A 及之后的步骤假设提交列表和完整差异已在上下文中。

### 模式

- **当前分支模式。** 描述 HEAD 与仓库默认基准分支的差异。当调用者没有明确的 PR 引用时使用（ce-commit-push-pr 完整工作流的第 6 步；仅描述模式且无 PR 引用）。
- **PR 模式。** 描述特定 PR 的提交范围。由 DU-3（当前分支上的现有 PR）和仅描述模式（用户粘贴 PR URL/编号）使用。PR 引用可以是裸编号、`#NN`、`pr:NN` 或完整 URL——调用者直接将其传递给 `gh pr view <ref>`。(`gh pr view` 本身支持编号和 URL；`#NN` 与 `pr:NN` 需要在传递前去掉 `#` 或 `pr:`)。

### 解析 PR 元数据（PR 模式和当前分支已有 PR）

```bash
gh pr view [<ref>] --json baseRefName,headRefOid,baseRefOid,headRepository,headRepositoryOwner,isCrossRepository,url,body,state
```

如果返回的 `state` 不是 `OPEN`，请报告 `"PR <number> is <state>; cannot generate description"` 并优雅退出——不要伪造描述。

### 检测基准分支和远程仓库

在 PR 模式（或当前分支模式且已有 PR）下，使用上述元数据中的 `baseRefName`。在当前分支模式且无现有 PR 时，按优先级顺序解析：

1. **调用者提供的基准**（如果调用者传递了 `base:<ref>`）——按原样使用。引用必须在本地解析。
2. **仓库默认分支**——`git rev-parse --abbrev-ref origin/HEAD`，去掉 `origin/` 前缀。
3. **GitHub 元数据**——`gh repo view --json defaultBranchRef --jq '.defaultBranchRef.name'`。
4. **常见名称**——按顺序尝试 `main`、`master`、`develop`、`trunk`，使用 `git rev-parse --verify origin/<candidate>`。

如果都无法解析，请提示用户指定基准分支。

对于 **基准远程**，从 PR URL（或在当前分支模式且无 PR 时使用当前检出的仓库）解析 `owner/repo`，并与 `git remote -v` 的 fetch URL 进行匹配（同时处理 `git@github.com:owner/repo` 与 `https://github.com/owner/repo` 两种形式；去掉 `.git`）。匹配
### 视觉沟通

仅在更改结构复杂到审阅者难以仅凭文字重建心智模型时才包含视觉辅助。

**核心区别 — 结构 vs. 并行变化：**

- 当更改具有 **拓扑**（组件之间有向关系：调用、流、依赖、状态转换、数据路径）时使用 **Mermaid 图**。图表以表格无法表达的方式展示“A 与 B 对话，B 与 C 对话，C 不与 A 对话”。
- 当更改具有 **单一形状的并行变化**（N 项共享相同属性但值不同）时使用 **Markdown 表格**。表格能清晰表达“选项 1 成本 X，选项 2 成本 Y，选项 3 成本 Z”。

架构更改几乎总是拓扑（组件 + 边），因此 Mermaid 通常是正确的选择——“交互组件”表格失去边，变成平面列表。仅在真正并行数据（前后测量、选项权衡、标志矩阵、配置枚举）时保留表格。

**何时包含（优先使用 Mermaid，而不是表格，用于架构/流程）：**

| PR 更改... | 视觉辅助 |
|---|---|
| 架构涉及 3+ 个交互组件（组件具有*有向关系* — 谁调用谁，谁拥有什么，哪个技能委托给哪个） | **Mermaid** 组件或交互图。不要用表格替代 — 表格无法显示边。 |
| 多步工作流或数据流，顺序不明显 | **Mermaid** 流程图 |
| 具有 3+ 状态且转移非平凡的状态机 | **Mermaid** 状态图 |
| 具有 3+ 相关实体的数据模型更改 | **Mermaid** ERD |
| 前后性能或行为测量（相同指标，不同值） | **Markdown 表格** |
| 选项或标志权衡（相同属性跨变体评估） | **Markdown 表格** |
| 功能矩阵 / 兼容性网格 | **Markdown 表格** |

**当不确定时，问自己：“信息是有边（A → B）还是有行（属性 × 变体）？”** 有边 → Mermaid。行 → 表格。架构几乎总是有边。

**何时跳过任何视觉辅助：**

- 路由尺寸化为 “1-2 句”
- 文字已清晰传达
- 图表仅是差异的视觉重述
- 机械性更改（重命名、依赖升级、配置、格式化）

**格式细节：**

- **Mermaid**（默认用于拓扑）。典型 5-10 个节点，真正复杂的可达 15 个节点。使用 `TB` 方向。源代码应可读为回退。
- **ASCII 图** 用于需要丰富框内内容的注释流。80 列最大。
- **Markdown 表格** 仅用于并行变化数据。
- 放置在相关位置，而非单独章节。
- 当文字与视觉冲突时，文字为准。

在包含之前请验证生成的图表是否符合更改。

### 编号和引用

- 在 PR 描述中不要以 `#` 开头列表项 — GitHub 将 `#1`、`#2` 解释为 issue 引用并自动链接。
- 引用实际 GitHub issue 或 PR 时，使用 `org/repo#123` 或完整 URL。除非已验证，否则不要使用裸 `#123`。

### 应用用户关注点

- 如果用户提供了关注提示（例如 “强调基准”，“此内容应读作迁移而非功能”），请将其与 diff 派生的叙述一起整合。将关注视为引导，而非覆盖：不要发明 diff 不支持的内容，也不要因为关注未提及而抑制 diff 要求的重要内容。当关注与 diff 产生实质性冲突（例如关注说 “包含基准” 但 diff 没有基准）时，向用户提示冲突，而不是捏造内容。

## 步骤 F：撰写标题

标题格式：`type: description` 或 `type(scope): description`。

- **类型** 由意图决定，而非文件扩展名或 diff 形状。`feat` 为新增功能，`fix` 为 bug 修复，`refactor` 为行为保持更改，`docs` 为仅文档，`chore` 为工具/维护，`perf` 为性能，`test` 为仅测试。若 `fix` 与 `feat` 都适用，默认 `fix`：修复破损或缺失行为即为 `fix`，即使通过添加代码实现。将 `feat` 保留给用户之前无法完成的功能。用户可覆盖。
- **作用域**（可选）为最窄且有用的标签：技能/代理名称、CLI 区域或共享区域。若无单一标签能增加清晰度，则省略。
- **描述** 为祈使句，全部小写，长度不超过 72 字符。无句号结尾。
- 若仓库在最近提交中可见提交标题约定，请遵循之。
- 破坏性更改使用 `!`（例如 `feat!: ...`）或在正文中使用 `BREAKING CHANGE:` 页脚。未经明确用户确认，不要使用任何标记——它们会触发某些发布工具的自动主版本升级。

## 步骤 G：撰写正文

按以下顺序组装正文：

1. **开头** — 来自步骤 C 的叙事框架，按步骤 D 选择深度。在描述使用任何 `##` 标题时，放在 `## Summary` 标题下；否则直接写段落。
2. **正文部分** — 仅包含此更改所需的部分：更改内容与原因、设计决策、数据表格、必要时的视觉辅助。空章节请省略。
3. **测试计划** — 仅在非显而易见时才写。否则省略。
4. **证据块** — 仅保留或捕获的步骤 B 中的块（若存在）。不要捏造或占位符。
5. **Compound Engineering 徽章** — 在 `---` 规则后追加徽章页脚。若正在重写已有正文且已包含徽章，则省略。

**徽章：**

```markdown
---
[![复合工程](https://img.shields.io/badge/Built_with-Compound_Engineering-6366f1)](https://github.com/EveryInc/compound-engineering-plugin)
![测试平台](https://img.shields.io/badge/MODEL_SLUG-COLOR?logo=LOGO&logoColor=white)
```

**Harness lookup：**

| 测试平台 | LOGO | 颜色 |
|---------|------|------|
| Claude 代码 | claude | D97757 |
| Codex | (省略 logo 参数) | 000000 |
| Gemini CLI | googlegemini | 4285F4 |

**模型 slug：**

将空格替换为下划线。若已知上下文窗口和思考级别，在括号中追加。对 URL 中的字面括号进行 URL 编码为 `%28` 和 `%29` — 未编码的 `(` 和 `)` 在 Markdown 图像 URL 中会破坏某些提交信息解析器（尤其是 release-please 的 conventional-commits 解析器，遇到它们会导致整个提交失败并被悄悄跳过到变更日志）。示例：`Opus_4.6_%281M,_Extended_Thinking%29`、`Sonnet_4.6_%28200K%29`、`Gemini_3.1_Pro`。

## 步骤 H：压缩通道

在应用前重新阅读已编写的正文并执行以下裁剪：

- 若任何正文部分已在 `## Summary` 中重复，删除它。摘要加 diff 应足以引导读者。
- 若 “Testing” 或 “Test plan” 超过 2 段，压缩为项目符号。
- 若正文包含 “Commits” 部分列出提交日志，删除它——GitHub 在其自身标签中显示。
- 若正文有 5+ H3 子章节，每个描述一种机制，合并为单表格行，每个机制一行，放在一个标题下。仅保留 2-3 个真正的设计决策的 H3 文字呼叫。
- 若正文超过 sizing-table 目标 30% 以上，按一半压缩最长的非摘要部分。

**价值导向检查。** 重新阅读摘要的第一句。若其描述的是移动、重命名或添加（如 “This PR introduces three-tier autofix...”），请改写为以现在可能性或已修复的破损为导向（如 “Document reviews previously produced 14+ findings requiring user judgment; this PR cuts that to 4-6.”）。

大型 PR 更受选择性而非全面性的益处。
