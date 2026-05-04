# 每个发现的逐步演练

此参考定义了交互模式的逐步演练——用户通过在路由问题中选择选项 A（“逐一审查每个发现——接受建议或选择其他操作”）进入的路径，以及每个终端路径（演练、最佳判断、追加到开放问题、零发现）所产生的统一完成报告。

仅限交互模式。

---

## 路由问题（入口点）

在 `safe_auto` 修复生效并且合成产生剩余发现集后，主调度器会在任何逐步演练或批量操作之前提出一个四选项的路由问题。

使用平台的阻塞式问题工具（Claude Code 中的 `AskUserQuestion`，Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展））。在 Claude Code 中，该工具应已从 `SKILL.md` 的交互模式预加载步骤中加载——如果没有，请立即调用 `ToolSearch` 并使用查询 `select:AskUserQuestion`。仅在运行环境真正缺少阻塞工具时才回退到仅呈现编号列表——`ToolSearch` 返回无匹配、工具调用显式失败，或运行时模式不公开它（例如 Codex 编辑模式缺少 `request_user_input`）。挂起的模式加载不是回退触发器。永不静默跳过问题。将路由问题呈现为叙述文本而不使用编号列表回退是一个错误。

**Stem:** `剩余 N 个发现，代理应该怎么做？`

**选项（固定顺序；没有选项标记为 `(recommended)` — 路由选择取决于用户意图）：**

```
A. 一一审查每个发现 — 接受建议或选择其他操作
B. 自动使用最佳判断解决 — 应用代理可辩护的每个发现编辑，展示其余
C. 将发现追加到文档的开放问题部分并继续
D. 仅报告 — 不采取进一步行动
```

每个发现的 `(recommended)` 标记存在于逐步演练（选项 A）和批量预览（选项 B/C）中，在那里它基于合成步骤 3.5b 的 `recommended_action` 对每个发现进行标记。路由问题本身不推荐 A/B/C/D 中的任何一个，因为正确的路径取决于用户意图（参与 / 信任 / 分流 / 浏览），而不是发现集的形状 — 将发现集形状映射到路由建议（例如“大多数发现是 Apply 形状 → 推荐最佳判断”）会在与用户意图框架冲突的方式下逼迫用户走向自动化路径。

如果所有剩余发现仅为 FYI 子节（在置信锚 `75` 或 `100` 处没有 `gated_auto` 或 `manual` 发现），则完全跳过路由问题，直接进入第 5 阶段终端问题。

**追加可用性适配。**  
当 `references/open-questions-defer.md` 在第 4 阶段开始时缓存 `append_available: false`（例如只读文档、不可写文件系统）时，选项 C 在路由问题中被抑制，因为每个发现的 Defer 都会失败进入开放问题失败路径。菜单显示三个选项（A / B / D），并在 Stem 后追加一行说明原因（例如 `Append to Open Questions unavailable — document is read-only in this environment.`）。这与下面“适配”中描述的每个发现选项 B 的抑制相匹配——路由级别和每个发现 Defer 路径共享相同的可用性信号，因此用户在任何级别都不会看到 Defer 出现而在另一层被省略。

**按选择分派：**

- **A** — 加载此逐步演练（逐发现循环）。应用决策在内存中累积；开放问题 Defer 通过 `references/open-questions-defer.md` 内联执行；Skip 决策记录为无操作；`Auto-resolve with best judgment on the rest` 路由通过 `references/bulk-preview.md`。
- **B** — 加载 `references/bulk-preview.md`，范围限定为每个待处理的 `gated_auto` / `manual` 发现。在 Proceed 时执行计划：Apply → 批处理结束时的文档编辑；Open-Questions Defer → `references/open-questions-defer.md`；Skip → 无操作。在 Cancel 时返回路由问题。
- **C** — 加载 `references/bulk-preview.md`，包含每个待处理的发现在开放问题桶中（不论代理的自然推荐）。在 Proceed 时，将每个发现路由到 `references/open-questions-defer.md`；不执行文档编辑。在 Cancel 时返回路由问题。
- **D** — 不进入任何分派阶段。发出完成报告并进入第 5 阶段终端问题。

---

## 入口（逐步演练模式）

逐步演练从主调度器接收：

- 合并的发现列表按严重性顺序（P0 → P1 → P2 → P3）排列，过滤为可操作的发现（置信锚 `75` 或 `100` 且 `autofix_class` 为 `gated_auto` 或 `manual`）。FYI 子节发现（锚 `50`）不包含在内——它们仅在最终报告中出现，且没有逐步演练条目。
- 用于工件查找的运行 ID（如适用）。
- 来自合成步骤 3.5c 的前提-依赖链注释：每个发现可能携带 `depends_on: <root_id>` 或 `dependents: [<ids>]`。

每个发现的推荐操作已由合成步骤 3.5b 正规化（确定性推荐操作优先级，`Skip > Defer > Apply`）——逐步演练通过合并发现的 `recommended_action` 字段呈现该推荐，并不重新计算。

**根优先迭代顺序。**  
当发现具有 `dependents` 时，在链内任何依赖项之前迭代它，无论严重性顺序如何。根始终优先，以便用户的根决策可以级联。

**根级联决策。**  
当用户在根上选择 Skip 或 Defer 时：

1. 在触发下一个问题前，在终端宣布级联：“跳过/延迟此根将自动解决 N 个依赖发现：{titles}。继续？”
2. 使用平台的阻塞式问题工具，提供两个选项：`Cascade — apply same action to all dependents`（推荐）和 `Decide each dependent individually`。标签必须自包含，符合阻塞式问题工具设计规则。
3. 在级联时：将根的操作应用于每个依赖项，并跳过这些发现的逐步演练条目。持久化遵循“每个发现路由”下的每个操作路由规则——每个级联决策的规范位置是内存决策列表（标注为 `cascaded from {root_title}` 和级联操作），以及任何特定操作的副作用：
   - 级联 `Apply` — 将依赖项 ID 添加到 Apply 集合并记录在决策列表中。
   - 级联 `Defer` — 调用开放问题追加流程并记录追加结果在决策列表中。若追加失败，回退到每个发现的失败路径（Retry / Record only / Convert to Skip）再继续级联。
   - 级联 `Skip` — 仅在决策列表中记录；无 Apply 集合条目，无开放问题追加。

   在单独决策时：正常进行——根的每个依赖项各自获得自己的逐步演练条目。

当用户在根上选择 Apply 时，不要级联——前提成立，因此每个依赖项都需要自己的决策。正常进行逐步演练。

**孤立的依赖项。**  
如果一个依赖项的根在先前回合被拒绝且本轮被抑制（按 R29），则将该依赖项视为无链上下文的独立发现。不要引用缺失的根。

---

## 每个发现的呈现

每个发现以两部分呈现：一个终端输出块携带解释，另一个通过平台的阻塞式问题工具携带决策。永远不要合并两者——终端块使用 Markdown；问题使用纯文本。

### 终端输出块（在触发问题前打印）

```
## 发现 {N} of {M} — {severity} {plain-English title}

章节: {section}

**问题是什么**

{plain-English problem statement from why_it_matters}

**建议修复**

{suggested_fix — rendered per the substitution rules below: prose-first, intent-language}

**为什么有效**

{short reasoning, grounded in a pattern cited in the document or codebase when available}

{冲突上下文行（如适用）——见下文}
```

**替换：**

- **`{plain-English title}`** — 3–8 个词的摘要，适合作为标题。来源于合并发现的 `title` 字段，但重新表述为可观察的后果（例如“实现者将选择不同的层级”而不是“Section X-Y 列出了四个层级”）。对于文档审查发现，可观察后果是对读者、实现者或下游决策的 *影响*，而非运行

## State

Walk-through 状态仅为 **内存中**。Orchestrator 维护如下：

- 一个 Apply 集合（用户选择 Apply 的发现 ID）
- 决策列表（每个已回答的发现及其动作和任何元数据，例如 Deferred 的 `append_location` 或 Skipped 的 `reason`）
- 当前在发现列表中的位置

每个决策仅在文档内的 Open Questions 追加中写入（这是外部副作用——无法回滚）。中断的 Walk-through（用户取消提示、会话压缩、网络中断）会丢弃所有内存状态。Apply 决策尚未派发（它们在 Walk-through 结束时批量处理），因此在没有文档更改的情况下被干净地丢弃。

跨会话持久化不在范围内。遵循 `ce-code-review` 的 Walk-through 状态规则。

## End-of-walk-through execution

循环结束后——无论是所有发现已回答，还是用户选择了 `Auto-resolve with best judgment on the rest → Proceed`——Walk-through 将交给执行阶段：

1. **Apply 集合：** 在一次遍历中，Orchestrator 将每个累积的 Apply-set 发现的 `suggested_fix` 应用于文档。文档编辑通过平台的编辑工具内联完成——ce-doc-review 没有批量修复子代理（按范围边界）；Orchestrator 直接执行编辑，因为 `gated_auto` 和 `manual` 的文档修复是单文件 Markdown 更改，没有跨文件依赖。**防御性无修复检查：** 在为每个 Apply-set 条目派发编辑之前，验证合并后的发现是否携带 `suggested_fix`。如果没有（决策时的无修复保护在“Per-finding routing”中应当阻止，但请视为防御性回退），跳过编辑，将该发现记录在完成报告的失败部分，原因为 `Apply skipped — no suggested_fix available`，并继续批处理。不要因为单个 Apply-set 条目缺少修复而导致整个批次失败。

2. **Defer 集合：** 已在 Walk-through 期间通过 `references/open-questions-defer.md` 内联执行。此处无需派发。

3. **Skip：** 无操作。

执行完成后（或在 `Auto-resolve with best judgment on the rest → Cancel` 后，用户逐个处理剩余发现，或循环完成后），发出下文所述的统一完成报告。

## Unified completion report

Interactive 模式的每个终端路径都会发出相同的完成报告结构。涵盖：

- Walk-through 完成（所有发现已回答）
- Walk-through 通过 `Auto-resolve with best judgment on the rest → Proceed` 放弃
- 顶层最佳判断（路由选项 B）完成
- 顶层 Append-to-Open-Questions（路由选项 C）完成
- `safe_auto` 后无发现（路由问题被跳过——完成摘要是此结构的一行退化情况）

### Minimum required fields

Per-finding 条目：对于流程触及的每个发现，至少包含一行——标题、严重性、采取的动作（Applied / Deferred / Skipped / Acknowledged）、Deferred 条目的追加位置、Skipped 条目的单行原因（基于发现的置信度锚点或单行 `why_it_matters` 片段），以及 Acknowledged 条目的确认原因（例如 `Apply picked but no suggested_fix available`）。

Summary counts by action: 每个桶的总数（例如 `4 applied, 2 deferred, 2 skipped`）。当任何条目落入该桶时包含 `acknowledged` 计数；计数为零时省略标签。

Failures called out explicitly: 任何失败的 Apply（例如文档写入错误，或防御性无修复回退跳过 Apply-set 条目），任何 Open-Questions 追加失败。失败显示在 per-finding 列表之上，以免被遗漏。

End-of-review verdict: 来自第 4 阶段 Coverage 部分的判决。

### Report ordering

Failures first (above the per-finding list), then per-finding entries grouped by action bucket in the order `Applied / Deferred / Skipped / Acknowledged`, then summary counts, then Coverage (FYI observations, residual concerns), then the verdict. Omit any bucket whose count is zero.

### Zero-findings degenerate case

当路由问题被跳过，因为在 `safe_auto` 后没有剩余置信度锚点 `75` 或 `100` 的 `gated_auto` / `manual` 发现时，完成报告会折叠为其汇总计数 + 判决形式，并添加一行——已应用的 `safe_auto` 修复计数。摘要措辞：

```
无 FYI 或残留关注点：

所有发现已解决 — 已应用 3 次修复。

判决：已就绪。
```

```
FYI 或残留关注点仍然存在：

所有可操作发现已解决 — 已应用 3 次修复。（报告中仍有 2 条 FYI 观察，1 条残留关注点。）

判决：已就绪。
```

## Execution posture

Walk-through 在项目方面操作上是只读的，除非进行三种允许的写入：内存中的 Apply 集合 / 决策列表（由 orchestrator 管理）、文档内的 Open Questions 追加（由 `references/open-questions-defer.md` 管理的外部副作用），以及 Walk-through 结束时的批量文档编辑（orchestrator 的最终 Apply 通过）。Persona 代理严格保持只读。与 `ce-code-review` 不同，没有修复子代理——orchestrator 直接拥有文档编辑。
