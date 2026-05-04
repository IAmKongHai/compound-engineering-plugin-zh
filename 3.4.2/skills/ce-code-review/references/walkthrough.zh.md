
### 适配

- **无 `suggested_fix`（Apply 被抑制）：** 当发现没有具体的 `suggested_fix`（`gated_auto` 或 `manual` 且 `suggested_fix == null`）时，选项 A（`Apply`）**从菜单中省略**。Stage 5 步骤 6b 已经将这些映射为 `Defer` 推荐，因此 `(recommended)` 标记落在仍然可见的选项上。菜单显示三个选项：`Defer` / `Skip` / `Auto-resolve with best judgment on the rest`（并在与无 sink 适配结合时减少为 `Skip` / `Auto-resolve with best judgment on the rest`）。当与 advisory 变体结合时，因选项 A 已被替换为 `Acknowledge`，同样的抑制变得无效。此规则与 `SKILL.md` 第 2 步 Interactive 选项 B 的后续运行 `Walk through these one at a time` 重新进入时的抑制相同，因此无论用户通过哪个入口路径，处理方式相同。

- **仅 advisory 的发现：** 当发现的 `autofix_class` 为 `advisory`（无可执行修复）时，选项 A 被替换为 `Acknowledge — mark as reviewed`。其余三个选项保持不变。advisory 变体是菜单中唯一出现 `Acknowledge` 的情况。

- **N = 1（恰好一个待处理发现）：** 终端块的标题省略 `Finding N of M`，呈现为 `## {severity} {plain-English title}`。stem 的第一行去掉位置计数器，变为 `{severity} {short handle}.` 选项 D（`Auto-resolve with best judgment on the rest`）被抑制，因为没有后续发现——菜单显示三个选项：Apply / Defer / Skip（或 advisory 的 Acknowledge）。

- **无 sink（Defer 选项不可用）：** 当 tracker‑detection 元组报告 `any_sink_available: false`（回退链中的每个层级——命名 tracker 和通过 `gh` 的 GitHub Issues——都不可达）时，选项 B（`Defer`）被省略。stem 追加一行说明此检出未配置问题跟踪器（已探测 Linear、GitHub Issues 等但不可用）。用面向开发者的措辞——避免 `tracker sink` 行话，避免使用 `platform`，因为缺失的是项目级而非代理平台级。菜单显示三个选项：Apply / Skip / Auto-resolve with best judgment on the rest（advisory‑only 发现时用 Acknowledge 替代 Apply）。**在渲染选项之前，将 Stage 5 步骤 7b 产生的每个发现的 `Defer` 推荐重新映射为 `Skip`**，以便 `(recommended)` 标记始终落在菜单中实际存在的选项上。当重新映射触发时，在 R15 冲突上下文行中显示——说明降级了什么以及原因（让读者看到跨评审者的 Defer 推荐并未悄悄消失）。这是渲染时的运行时步骤；Stage 5 步骤 7b 并不了解 sink 可用性，仅对冲突的评审者推荐进行排序。

- **N = 1 + 无 sink 组合：** 菜单显示两个选项：Apply / Skip（或 advisory 的 Acknowledge / Skip）。

仅当 `ToolSearch` 明确返回无匹配或工具调用错误——或在没有阻塞问题工具的平台上——才回退为以编号列表呈现选项并等待用户的下一条回复。

## 每个发现的路由

- **应用建议修复** — 将发现的 id 添加到内存中的 Apply 集合。前进到下一个发现。不要立即派发修复器——Apply 在走完全部后批量派发。

- **确认 — 标记为已审阅**（advisory 变体）——在内存决策列表中记录 Acknowledge。前进到下一个发现。无副作用。

- **推迟 — 创建 [TRACKER] 工单** — 调用 `tracker-defer.md` 中的 tracker‑defer 流程。走查的当前位置指示器在任何失败路径子问题（Retry / Fall back / Convert to Skip）期间保持在当前发现。成功时，在内存决策列表中记录 tracker URL / 参考并前进。若从失败路径转换为 Skip，则前进并在完成报告中记录失败。

- **跳过 — 不应用，也不跟踪** — 在内存决策列表中记录 Skip。前进。无副作用。

- **自动解决其余问题（最佳判断）** — 退出走查循环，立即派发修复子代理（`SKILL.md` 第 3 步）到剩余动作集：当前发现加上所有尚未决定的。无 Stage 5b 预处理。无批量预览批准门。修复器对具有具体 `suggested_fix` 的条目执行修复，对 advisory 条目无操作，并将无法干净修复（或证据不再匹配代码）的条目路由到 `failed` 桶，附上一行原因。用户在走查期间已选择 Apply 的发现将在同一次修复器调用中派发——剩余集合加入内存 Apply 集合，使修复器接收并合并所有更改，统一在一致的树上执行。修复器返回后，按 `SKILL.md` 第 2 步 Interactive 选项 B 的后运行失败处理逻辑——当 `failed` 桶非空时，触发一个包含三选项的问题（创建工单 / 走查 / 忽略）。当 `failed` 桶为空时，直接发出统一完成报告。

## 覆盖规则

覆盖意味着用户选择不同的预设动作（将 Defer 或 Skip 替代 Apply，或将 Apply 替代代理的推荐）。不允许内联自由形式的自定义修复编写——走查是决策循环，而非配对编程界面。想要使用建议修复变体的用户会选择 Skip 并在流程之外手动编辑；如果他们还想跟踪该发现，则手动创建工单。此权衡在 v1 的范围边界中明确说明。

## 状态

走查状态仅为**内存**。编排器维护：

- 一个 Apply 集合（用户选择 Apply 的发现 id）
- 一个决策列表（每个已回答的发现及其动作和任何元数据，例如 Deferred 的 `tracker_url` 或 Skipped 的 `reason`）
- 在发现列表中的当前位置

每个决策均不写入磁盘。走查被中断（用户取消提示、会话压缩、网络中断）时，所有内存状态被丢弃。已执行的 Defer 操作保留在 tracker 中——这些是外部副作用，无法回滚。Apply 决策尚未派发（在走查结束时批量处理），因此在没有代码更改的情况下被干净地丢弃。

正式的跨会话恢复超出 v1 的范围。

## 走查结束派发

本节仅涵盖完整运行路径——所有发现已被回答 Apply / Defer / Skip / Acknowledge，循环自然结束。`Auto-resolve with best judgment on the rest` 路径提前退出走查，并在（累积 Apply 集合 ∪ 剩余未决定发现）的并集中派发自己的修复器调用；参见上方“每个发现的路由”中的该条目。在该分支中没有第二次派发。

当循环完成后，走查交给派发阶段：

1. **Apply 集合：** 为完整累积的 Apply 集合生成一个修复子代理。修复器将该集合作为其输入队列，在当前工作树上一次性应用所有更改。这保留了现有的“一个修复器，统一树”机制，并一次性为修复器提供完整集合，以处理相互依赖的修复（两个 Apply 触及重叠区域）。现有的第 3 步修复器提示需要小幅更新，以承认此队列可能是异构的（`gated_auto` 与 `manual` 混合，而非仅 `safe_auto`）——与此参考一起编写。

2. **Defer 集合：** 已在走查期间内联执行。此处无需派发。

3. **Skip / Acknowledge：** 无操作。

派发完成后，发出下面描述的统一完成报告。

## 统一完成报告

交互模式的每个终端路径都会发出相同的完成报告结构。涵盖：

- 走查完成（所有发现已回答）
- 通过 `Auto-resolve with best judgment on the rest` 放弃走查
- 顶层最佳判断（路由选项 B）完成
- 顶层创建工单（路由选项 C）完成
- `safe_auto` 后无发现（路由问题被跳过——完成摘要是此结构的单行退化情况）

### 最低必需字段（按 R12）

- **每个发现条目：** 对流程触及的每个发现，至少包含一行——标题、严重性、采取的动作（Applied / Deferred / Skipped / Acknowledged）、Deferred 条目的 tracker URL 或会话内任务引用，以及 Skipped 条目的单行原因（基于发现的置信度或单行 `why_it_matters` 片段）。

- **按动作汇总计数：** 每个桶的总数（例如 `4 applied, 2 deferred, 2 skipped`）。

- **明确列出失败：** 任何修复应用失败、任何工单创建失败（附带 tracker 返回的原因）。失败信息显示在每个发现列表之上，以免被遗漏。

- **审查结束判定：** 现有的 Stage 6 判定（Ready to merge / Ready with fixes / Not ready），基于所有动作完成后的残留状态计算。
### 覆盖部分

继续保留现有的 Coverage 数据（已抑制的发现计数、剩余风险、测试缺口、失败的评审者），并添加一个新元素：

- **Framing-enrichment gaps:** 发现中 artifact 查找未返回匹配项的计数（合并合成发现，或 persona artifact 写入失败）。列出导致这些缺口的 persona 名称，以便数据支持未来的 persona 升级决策。每次运行的缺口轨迹告诉团队哪些 persona 代理仍需关注。

### 报告排序

报告在所有执行完成后出现。报告内部的排序：先显示失败（位于每个发现列表之上），然后按动作桶顺序 `Applied / Deferred / Skipped / Acknowledged` 对每个发现条目进行分组，接着是摘要计数，然后是 Coverage，最后是判决。

### 零发现退化情况

当路由问题被跳过，因为在 `safe_auto` 之后没有剩余的 `gated_auto` / `manual` 发现时，完成报告会简化为仅包含摘要计数 + 判决的形式，并添加一行——已应用的 `safe_auto` 修复计数。摘要措辞与 `SKILL.md` 第 2 步交互模式的零剩余情况相同：未限定的 `All findings resolved` 形式仅在没有顾问或预先存在的发现时才准确。当报告中仍有顾问和/或预先存在的发现时，使用限定形式，说明已清除的内容以及仍然存在的内容。示例：

没有剩余的顾问或预先存在的发现：

```
All findings resolved — 3 safe_auto fixes applied.

Verdict: Ready with fixes.
```

报告中仍有顾问和/或预先存在的发现：

```
All actionable findings resolved — 3 safe_auto fixes applied. (2 advisory, 1 pre-existing findings remain in the report.)

Verdict: Ready with fixes.
```

---

## 执行姿态

此演练在操作上是只读的，除非进行两项允许的写入：内存中的 Apply 集/决策列表（由 orchestrator 管理）以及 tracker-defer 调度（外部工单创建，详见 `tracker-defer.md`）。Persona 代理严格保持只读。演练结束时的修复调度是文件修改的唯一点——受现有 Step 3 修复合同（`SKILL.md`）的约束。
