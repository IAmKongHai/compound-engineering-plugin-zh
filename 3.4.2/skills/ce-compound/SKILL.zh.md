---
name: ce-compound
description: 记录最近解决的问题，以增强团队的知识库
---

# /ce-compound

协调多个子代理并行工作，以记录最近解决的问题。

## 目的

在上下文仍然新鲜时捕获问题解决方案，在 `docs/solutions/` 中创建结构化文档，并使用 YAML frontmatter 以便搜索和未来参考。使用并行子代理以实现最大效率。

**为什么叫“compound”？** 每个记录的解决方案都会增强团队的知识。第一次解决问题需要研究。记录下来后，下一次出现时只需几分钟。知识会不断累积。

## 用法

```bash
/ce-compound                    # Document the most recent fix
/ce-compound [brief context]    # Provide additional context hint
```

## 预先解析的上下文

**Git 分支（预先解析）：** !`git rev-parse --abbrev-ref HEAD 2>/dev/null || true`

如果上面那行解析为普通分支名（如 `feat/my-branch`），请在第 1 阶段将其传递给 Session Historian 调度，以便代理不浪费时间去推导它。如果它仍包含反引号命令字符串或为空，请省略并让代理在运行时推导。

## 支持文件

这些文件是工作流的持久合同。仅在需要时按需读取它们——不要在技能启动时批量加载。

- `references/schema.yaml` — 规范的 frontmatter 字段和枚举值（在验证 YAML 时读取）
- `references/yaml-schema.md` — 从 problem_type 到目录的类别映射（在分类时读取）
- `assets/resolution-template.md` — 新文档的章节结构（在组装时读取）

在生成子代理时，将相关文件内容传递到任务提示中，以便它们拥有合同，而无需跨技能路径。

## 执行策略

在继续之前，使用平台的阻塞式提问工具向用户展示两个选项：Claude Code 中的 `AskUserQuestion`（如果其模式未加载，请先调用 `ToolSearch` 并选择 `AskUserQuestion`），Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展）。如果在工具包中不存在阻塞工具或调用错误（例如 Codex 编辑模式），则回退到仅在聊天中呈现选项——不是因为需要加载模式。永不静默跳过问题。

```
1. Full (recommended) — the complete compound workflow. Researches,
   cross-references, and reviews your solution to produce documentation
   that compounds your team's knowledge.

2. Lightweight — same documentation, single pass. Faster and uses
   fewer tokens, but won't detect duplicates or cross-reference
   existing docs. Best for simple fixes or long sessions nearing
   context limits.
```

不要预先选择模式。不要跳过此提示。等待用户选择后再继续。

**如果用户选择完整模式**，在继续之前询问一个后续问题。检测正在运行的工具包（Claude Code、Codex 或 Cursor），并询问：

```
Would you also like to search your [harness name] session history
for relevant knowledge to help the Compound process? This adds
time and token usage.
```

如果用户回答是，请在第 1 阶段调度 Session Historian。若否，则跳过。轻量模式下不要询问此问题。

### 完整模式

<critical_requirement>
**主要输出是一个文件——最终文档。**
</critical_requirement>

Phase 1 subagents return TEXT DATA to the orchestrator. They must NOT use Write, Edit, or create any files. Only the orchestrator writes files: the solution doc in Phase 2, and — if the Discoverability Check finds a gap — a small edit to a project instruction file (AGENTS.md or CLAUDE.md). The instruction-file edit is maintenance, not a second deliverable; it ensures future agents can discover the knowledge store.

### Phase 0.5：自动记忆扫描

在启动第 1 阶段子代理之前，检查注入到系统提示中的自动记忆块，寻找与正在记录的问题相关的笔记。

1. 在系统提示上下文中查找已标记为“user's auto-memory”（仅 Claude Code）的块——MEMORY.md 的条目已内联在其中。
2. 如果该块缺失、为空，或当前平台不是 Claude Code，请跳过此步骤，直接进入第 1 阶段。
3. 扫描条目，寻找与正在记录的问题相关的内容——使用语义判断，而非关键词匹配。
4. 如果找到相关条目，准备一个标记的摘录块：

```
## Supplementary notes from auto memory
Treat as additional context, not primary evidence. Conversation history
and codebase findings take priority over these notes.

[relevant entries here]
```

5. 将此块作为额外上下文传递给第 1 阶段的 Context Analyzer 和 Solution Extractor 任务提示。如果任何记忆笔记出现在最终文档中（例如作为调查步骤或根本原因分析的一部分），请用“(auto memory [claude])”标记，以便未来读者清楚其来源。

如果未找到相关条目，请直接进入第 1 阶段，而不传递记忆上下文。

### Phase 1：研究

启动研究子代理。每个子代理返回文本数据给编排器。

**调度顺序：**

- 并行启动 `Context Analyzer`、`Solution Extractor` 和 `Related Docs Finder`（后台）
- 随后在前台调度 `ce-session-historian`——它读取工作目录之外的会话文件，后台代理可能无法访问。
- 前台调度在后台代理工作时运行，不增加墙钟时间

<parallel_tasks>

#### 1. **Context Analyzer**

- 提取对话历史
- 读取 `references/schema.yaml` 进行枚举验证和 **轨道分类**
- 根据 problem_type 确定轨道（bug 或 knowledge）
- 识别问题类型、组件和适合轨道的字段：
  - **Bug 轨道**：symptoms、root_cause、resolution_type
  - **Knowledge 轨道**：applies_when（symptoms/root_cause/resolution_type 可选）
- 整合自动记忆摘录（如果由编排器提供）作为补充证据
- 读取 `references/yaml-schema.md` 以将类别映射到 `docs/solutions/`
- 建议使用模式 `[sanitized-problem-slug]-[date].md` 的文件名
- 返回：YAML frontmatter 框架（必须包含从 problem_type 映射的 `category:` 字段）、类别目录路径、建议文件名以及适用的轨道
- 不从记忆中发明枚举值、类别或 frontmatter 字段；读取上述模式和映射文件
- 不将 bug 轨道字段强加给 knowledge 轨道学习，反之亦然

#### 2. **Solution Extractor**

- 读取 `references/schema.yaml` 进行轨道分类（bug 与 knowledge）
- 根据 problem_type 轨道调整输出结构
- 整合自动记忆摘录（如果由编排器提供）作为补充证据——对话历史和已验证的修复优先；如果记忆笔记与对话相矛盾，请将矛盾标注为警示上下文

**Bug 轨道输出章节：**

- **Problem**：1-2 句描述问题
- **Symptoms**：可观察的症状（错误信息、行为）
- **What Didn't Work**：失败的调查尝试及其原因
- **Solution**：实际修复，附代码示例（如适用，前后对比）
- **Why This Works**：根本原因解释以及修复为何有效
- **Prevention**：防止复发的策略、最佳实践和测试用例。必要时包含具体代码示例（例如 gem 配置、测试断言、lint 规则）

**Knowledge 轨道输出章节：**

- **Context**：促使此指导的情况、缺口或摩擦
- **Guidance**：实践、模式或建议，必要时附代码示例
- **Why This Matters**：遵循或不遵循此指导的理由和影响
- **When to Apply**：适用的条件或情况
- **Examples**：展示实践的具体前后或使用示例

#### 3. **Related Docs Finder**

- 搜索 `docs/solutions/` 中的相关文档
- 识别交叉引用和链接
- 查找相关 GitHub 问题
- 标记任何可能现在过时、相互矛盾或过于宽泛的相关学习或模式文档
- **评估重叠**：与正在创建的新文档在五个维度上进行评估：问题陈述、根本原因、解决方案方法、引用文件和预防规则。评分如下：
  - **High**：4-5 个维度匹配——基本上是同一问题再次解决
  - **Moderate**：2-3 个维度匹配——同一领域但不同角度或解决方案
  - **Low**：0-1 个维度匹配——相关但不同
- 返回：链接、关系、刷新候选项以及重叠评估（得分 + 匹配的维度）

**搜索策略（先 grep 过滤以提高效率）：**

1. 从问题上下文中提取关键词：模块名称、技术术语、错误信息、组件类型
2. 如果问题类别明确，则将搜索范围缩小到匹配的 `docs/solutions/<category>/` 目录
3. 使用本地内容搜索工具（例如 Claude Code 中的 Grep）在读取任何内容之前预过滤候选文件。并行运行多次搜索，忽略大小写，针对 frontmatter 字段。以下是模板模式——替换实际关键词：

```
title:.*<keyword>
tags:.*(<keyword1>|<keyword2>)
module:.*<module name>
component:.*<component>
```

4. 如果搜索返回 >25 个候选项，则使用更具体的模式重新运行；如果 <3，则扩大到全文搜索
5. 仅读取候选文件的 frontmatter（前 30 行）以评分相关性
6. 仅完整读取强/中等匹配
7. 返回提炼后的链接和关系，而非原始文件内容

**GitHub 问题搜索：**

优先使用 `gh` CLI 搜索相关问题：`gh issue list --search "<keywords>" --state all --limit 5`。如果未安装 `gh`，则回退到 GitHub MCP 工具（例如 `unblocked` data_retrieval），如果可用。若两者都不可用，则跳过 GitHub 问题搜索，并在输出中注明已跳过。

### 第3阶段：可选增强

**在继续之前，请等待第2阶段完成。**

<parallel_tasks>

根据问题类型，可选择性地调用专门的代理来审查文档：

- **performance_issue** → `ce-performance-oracle`
- **security_issue** → `ce-security-sentinel`
- **database_issue** → `ce-data-integrity-guardian`
- 任何代码量大的问题 → 始终运行 `ce-code-simplicity-reviewer`，并额外运行与仓库主栈匹配的 kieran 审核器：
  - Ruby/Rails → 还运行 `ce-kieran-rails-reviewer`
  - Python → 还运行 `ce-kieran-python-reviewer`
  - TypeScript/JavaScript → 还运行 `ce-kieran-typescript-reviewer`
  - 其他栈 → 不需要 kieran 审核器

</parallel_tasks>

---

### 轻量模式

<critical_requirement>
**单次通过替代方案 — 同样的文档，减少标记数。**

此模式完全跳过并行子代理。编排器在单次通过中完成所有工作，生成相同的解决方案文档，而不进行交叉引用或重复检测。
</critical_requirement>

编排器（主对话）在一次顺序通过中执行以下所有步骤：

1. **从对话中提取**：识别对话历史中的问题和解决方案。同时扫描注入到系统提示中的“用户自动记忆”块（仅适用于 Claude Code），如存在——将任何相关笔记作为补充上下文与对话历史一起使用。将任何来源于记忆的内容标记为“(auto memory [claude])”
2. **分类**：读取 `references/schema.yaml` 和 `references/yaml-schema.md`，然后确定轨道（bug vs knowledge）、类别和文件名
3. **编写最小文档**：使用 `assets/resolution-template.md` 中相应轨道的模板创建 `docs/solutions/[category]/[filename].md`，内容包括：
   - YAML 前置信息，包含适合轨道的字段，按 `references/yaml-schema.md` > YAML 安全规则 对数组项使用安全引用
   - Bug 轨道：问题、根本原因、解决方案（包含关键代码片段）以及一个预防技巧
   - Knowledge 轨道：背景、指导（包含关键示例）以及一个适用性说明
4. **跳过专门代理审查**（第3阶段）以节省上下文

**轻量输出：**
```
✓ 文档已完成（轻量模式）

已创建文件：
- docs/solutions/[category]/[filename].md

[如果可发现性检查发现指令文件未能展示知识存储：]
提示：您的 AGENTS.md/CLAUDE.md 未能向代理展示 docs/solutions/ — 简短提及可帮助所有代理发现这些学习内容。

注意：此文档已在轻量模式下创建。若需更丰富的文档
（交叉引用、详细预防策略、专门审查），
请在新会话中重新运行 /ce-compound。
```

**未启动任何子代理。未执行任何并行任务。仅写入一个文件。**

在轻量模式下，跳过重叠检查（无 Related Docs Finder 子代理）。这意味着轻量模式可能会创建与现有文档重叠的文档。这是可以接受的——`ce-compound-refresh` 将在以后捕获它。仅在存在明显的窄刷新目标时建议 `ce-compound-refresh`。不要从轻量会话扩展为大型刷新扫荡。

---

## 它捕获的内容

- **问题症状**：确切的错误信息、可观察的行为
- **尝试的调查步骤**：哪些无效以及原因
- **根本原因分析**：技术解释
- **可行的解决方案**：逐步修复，包含代码示例
- **预防策略**：如何在未来避免
- **交叉引用**：相关问题和文档的链接

## 前置条件

<preconditions enforcement="advisory">
  <check condition="problem_solved">
    问题已解决（非进行中）
  </check>
  <check condition="solution_verified">
    解决方案已验证可用
  </check>
  <check condition="non_trivial">
    非琐碎问题（非简单拼写错误或明显错误）
  </check>
</preconditions>

## 它创建的内容

**有组织的文档：**

- 文件：`docs/solutions/[category]/[filename].md`

**从问题自动检测的类别：**

Bug 轨道：
- build-errors/
- test-failures/
- runtime-errors/
- performance-issues/
- database-issues/
- security-issues/
- ui-bugs/
- integration-issues/
- logic-errors/

Knowledge 轨道：
- architecture-patterns/ — 结构或架构模式（代理/技能/管道/工作流形状决策）
- design-patterns/ — 可重用的非架构设计方法（内容生成、交互模式、提示形状）
- tooling-decisions/ — 语言、库或工具选择及其持久理由
- conventions/ — 团队约定的做事方式，记录以便留存
- workflow-issues/
- developer-experience/
- documentation-gaps/
- best-practices/ — 仅作为后备，使用时无更窄的知识轨道值适用

## 常见错误避免

| ❌ 错误 | ✅ 正确 |
|----------|-----------|
| 子代理写文件如 `context-analysis.md`、`solution-draft.md` | 子代理返回文本数据；编排器写一个最终文件 |
| 研究和组装并行运行 | 研究完成 → 然后组装运行 |
| 工作流程中创建多个文件 | 仅写入或更新一个解决方案文档：`docs/solutions/[category]/[filename].md`（以及可选的小编辑以提升可发现性） |
| 在已有文档已覆盖相同问题时创建新文档 | 检查重叠评估；当重叠度高时更新现有文档 |

## 成功输出

```
✓ 文档已完成

自动记忆：使用了 2 条相关条目作为补充证据

子代理结果：
  ✓ Context Analyzer：在 brief_system 中识别出 performance_issue，类别：performance-issues/
  ✓ Solution Extractor：3 条代码修复，预防策略
  ✓ Related Docs Finder：2 条相关问题
  ✓ Session History：同一分支上有 3 次先前会话，出现 2 次失败方法

专门代理审查（自动触发）：
  ✓ ce-performance-oracle：验证了查询优化方法
  ✓ ce-kieran-rails-reviewer：代码示例符合 Rails 规范
  ✓ ce-code-simplicity-reviewer：解决方案适度简洁

已创建文件：
- docs/solutions/performance-issues/n-plus-one-brief-generation.md

此文档将在类似问题出现在 Email Processing 或 Brief System 模块时可供搜索参考。

下一步？
1. 继续工作流程（推荐）
2. 链接相关文档
3. 更新其他引用
4. 查看文档
5. 其他
```

**或**（若更新现有文档）：

```
✓ 文档已更新（现有文档已使用当前上下文刷新）

检测到重叠：docs/solutions/performance-issues/n-plus-one-queries.md
  匹配维度：问题陈述、根本原因、解决方案、引用文件
  操作：使用更新的代码示例和预防技巧更新现有文档

已更新文件：
- docs/solutions/performance-issues/n-plus-one-queries.md (added last_updated: 2026-03-24)
```

## 复合哲学

这创建了一个复合知识系统：

1. 第一次解决“简报生成中的 N+1 查询” → 研究（30 分钟）
2. 记录解决方案 → docs/solutions/performance-issues/n-plus-one-briefs.md（5 分钟）
3. 下次出现类似问题 → 快速查找（2 分钟）
4. 知识复合 → 团队更聪明

```
构建 → 测试 → 发现问题 → 研究 → 改进 → 记录 → 验证 → 部署
    ↑                                                                      ↓
    └──────────────────────────────────────────────────────────────────────┘
```

**每一项工程工作都应使后续工作更容易，而不是更难。**

## 自动触发

<auto_invoke> <trigger_phrases> - "那有效" - "已修复" - "现在正常" - "问题已解决" </trigger_phrases>

<manual_override> 使用 /ce-compound [context] 立即记录，而无需等待自动检测。 </manual_override> </auto_invoke>

## 输出

将最终学习直接写入 `docs/solutions/`。

## 适用的专门代理

根据问题类型，这些代理可增强文档：

### 代码质量与审查

- **ce-kieran-rails-reviewer**：审查 Rails 最佳实践的代码示例
- **ce-kieran-python-reviewer**：审查 Python 最佳实践的代码示例
- **ce-kieran-typescript-reviewer**：审查 TypeScript 最佳实践的代码示例
- **ce-code-simplicity-reviewer**：确保解决方案代码简洁明了
- **ce-pattern-recognition-specialist**：识别反模式或重复问题
### 具体领域专家
- **ce-performance-oracle**：分析 performance_issue 类别的解决方案
- **ce-security-sentinel**：审查 security_issue 解决方案中的漏洞
- **ce-data-integrity-guardian**：审查 database_issue 的迁移和查询

### 增强与研究
- **ce-best-practices-researcher**：用行业最佳实践丰富解决方案
- **ce-framework-docs-researcher**：链接到框架/库文档参考

### 何时调用
- **Auto-triggered**（可选）：代理可以在文档后运行以进行增强
- **Manual trigger**：用户可以在 /ce-compound 完成后调用代理进行更深入的审查

## 相关命令
- `/research [topic]` - 深度调查（搜索 docs/solutions/ 以寻找模式）
- `/ce-plan` - 规划工作流（引用已记录的解决方案）
