# 文档审查输出模板

使用此 **完全相同的格式** 在交互模式下呈现综合审查结果。发现按严重程度分组，而不是按审阅者。

**重要提示：** 使用管道分隔的 Markdown 表格（`| 列 | 列 |`）。不要使用 ASCII 盒式绘图字符。

此模板描述了第 4 阶段的交互式呈现——用户在路由问题（`references/walkthrough.md`）触发之前看到的内容。无头模式的封装在 `references/synthesis-and-presentation.md`（第 4 阶段“路由剩余发现”部分）中记录，并与此模板分开。

**词汇说明。** 内部枚举值（`safe_auto`、`gated_auto`、`manual`、`FYI`）位于模式和综合管道中。面向用户的渲染文本使用简明标签：`safe_auto` 为 **修复**，`gated_auto` 为 **建议修复**，`manual` 为 **决策**，`FYI` 为 **FYI 观察**。表格中的 `Tier` 列仍然显示内部枚举值，以便用户看到综合决策；其余内容均为简明语言。

**置信度列。** `Confidence` 列显示整数锚值（`50`、`75` 或 `100`）——永不使用小数或百分比。锚值 `50` = 建议（路由到 FYI）；锚值 `75` = 已验证，实际会触发；锚值 `100` = 确定，证据直接确认。锚值 `0` 和 `25` 在此层之前已被综合丢弃，永不出现在渲染输出中。跨角色一致性提升一个锚步；当发生时，Reviewer 列会注明（例如 `coherence, feasibility (+1 anchor)`）。

## 示例

```markdown
## Document Review Results

**Document:** docs/plans/2026-03-15-feat-user-auth-plan.md
**Type:** plan
**Reviewers:** coherence, feasibility, security-lens, scope-guardian
- security-lens -- plan adds public API endpoint with auth flow
- scope-guardian -- plan has 15 requirements across 3 priority levels

Applied 5 fixes. 4 items need attention (2 errors, 2 omissions). 2 FYI observations.

### Applied fixes

- Standardized "pipeline"/"workflow" terminology to "pipeline" throughout (coherence)
- Fixed cross-reference: Section 4 referenced "Section 3.2" which is actually "Section 3.1" (coherence)
- Updated unit count from "6 units" to "7 units" to match listed units (coherence)
- Added "update API rate-limit config" step to Unit 4 -- implied by Unit 3's rate-limit introduction (feasibility)
- Added auth token refresh to test scenarios -- required by Unit 2's token expiry handling (security-lens)

### P0 — Must Fix

#### Errors

| # | Section | Issue | Reviewer | Confidence | Tier |
|---|---------|-------|----------|------------|------|
| 1 | Requirements Trace | Goal states "offline support" but technical approach assumes persistent connectivity | coherence | 100 | manual |

### P1 — Should Fix

#### Errors

| # | Section | Issue | Reviewer | Confidence | Tier |
|---|---------|-------|----------|------------|------|
| 2 | Scope Boundaries | 8 of 12 units build admin infrastructure; only 2 touch stated goal | scope-guardian | 75 | manual |

#### Omissions

| # | Section | Issue | Reviewer | Confidence | Tier |
|---|---------|-------|----------|------------|------|
| 3 | Implementation Unit 3 | Plan proposes custom auth but does not mention existing Devise setup or migration path | feasibility | 100 | gated_auto |

### P2 — Consider Fixing

#### Omissions

| # | Section | Issue | Reviewer | Confidence | Tier |
|---|---------|-------|----------|------------|------|
| 4 | API Design | Public webhook endpoint has no rate limiting mentioned | security-lens | 75 | gated_auto |

### FYI Observations

Low-confidence observations surfaced without requiring a decision. Content advisory only.

| # | Section | Observation | Reviewer | Confidence |
|---|---------|-------------|----------|------------|
| 1 | Naming | Filename `plan.md` is asymmetric with command name `user-auth`; could go either way | coherence | 50 |
| 2 | Risk Analysis | Rollout-cadence decision may benefit from monitoring thresholds, though not blocking | scope-guardian | 50 |

### Residual Concerns

Residual concerns are issues the reviewers noticed but could not confirm at confidence anchor `50` or higher. These are not actionable; they appear here for transparency only and are not promoted into the review surface.

| # | Concern | Source |
|---|---------|--------|
| 1 | Migration rollback strategy not addressed for Phase 2 data changes | feasibility |

### Deferred Questions

| # | Question | Source |
|---|---------|--------|
| 1 | Should the API use versioned endpoints from launch? | feasibility, security-lens |

### Coverage

| Persona | Status | Findings | Auto | Proposed | Decisions | FYI | Residual |
|---------|--------|----------|------|----------|-----------|-----|----------|
| coherence | completed | 5 | 3 | 0 | 1 | 1 | 0 |
| feasibility | completed | 3 | 1 | 1 | 0 | 0 | 1 |
| security-lens | completed | 2 | 1 | 1 | 0 | 0 | 0 |
| scope-guardian | completed | 2 | 0 | 0 | 1 | 1 | 0 |
| product-lens | not activated | -- | -- | -- | -- | -- | -- |
| design-lens | not activated | -- | -- | -- | -- | -- | -- |

Dropped: 3 (anchors 0/25 suppressed)
Chains: 1 root with 2 dependents
Restated: 2 (residual/deferred items suppressed as duplicates of actionable findings)
```

## 节规则

- **摘要行**：始终在审阅者列表后出现。格式为“Applied N fixes. K items need attention (X errors, Y omissions). Z FYI observations.” 仅在零时省略任何子句，除非 FYI 子句为零（此时仍需显示，说明没有出现）。
- **已应用修复**：列出所有已自动应用的修复（`safe_auto` 级别）。每个修复提供足够细节以传达实质——尤其是添加内容或触及文档含义的修复。若无，则省略该节。
- **P0-P3 节**：仅包含具有可操作发现（`gated_auto` 或 `manual`）的节。若某严重级别为空，则省略。每个严重级别内部再分为 **Errors** 与 **Omissions** 子标题。若某严重级别没有该类型，则省略子标题。`Tier` 列显示发现是 `gated_auto`（存在具体修复，建议在走查中应用）还是 `manual`（需要用户判断）。
- **FYI 观察**：置信锚值为 `50` 的发现，无论 `autofix_class` 如何，均在此处呈现。此类发现不可操作，不进入走查。若无，则省略该节。
- **残留关注**：审阅者注意到但未达到置信锚值 `50` 或更高的关注点。仅用于透明度，不会进入审查表面（跨角色一致性提升仅在已通过门槛的发现上运行，见综合步骤 3.4）。若无，则省略该节。
- **推迟问题**：后续工作流程阶段的问题。若无，则省略。
- **紧凑渲染（FYI / 残留 / 推迟，计数模式）**：当这三节合计计数 **≥5** 时，将每节压缩为一行摘要，随后以紧凑列表呈现（无表格，无逐项 `Why` 说明）。原因：这些节为观察性，不是决策驱动——当它们较长时会掩盖上方可操作级别。P0/P1/P2 可操作发现始终完整呈现，无论 FYI/残留/推迟项数量。若合计计数 ≤4，则按常规渲染。
- **覆盖**：始终包含。所有计数均为 **后综合**。`Findings` 必须等于 Auto + Proposed + Decisions + FYI 的总和——若在不同审阅者之间合并发现，则归属置信锚值最高的审阅者，并减少其他审阅者计数。`Residual` = 该审阅者原始输出中的 `residual_risks` 数量（非已提升的子集）。`Auto` 列计数 `safe_auto` 发现（锚值 `100`），`Proposed` 计数 `gated_auto` 发现（锚值 `75` 或 `100`），`Decisions` 计数 `manual` 发现（锚值 `75` 或 `100`），`FYI` 计数置信锚值 `50` 的发现（无论 `autofix_class`）。不出现 `0` 或 `25` 的发现已在综合前被丢弃。**不要添加额外列**（如 `Dropped`、`Surviving`）。上述列模式即为规范。
- **覆盖脚注行**（可选，出现于表格下方，计数非零时）：`Dropped: N (anchors 0/25 suppressed)` 当综合 3.2 丢弃任何发现时。`Chains: N root(s) with M dependents` 当前提-依赖链存在时。`Restated: N (residual/deferred items suppressed as duplicates of actionable findings)` 当综合 3.9 抑制任何重复声明时。脚注——非摘要行，也非每个审阅者列——是跨切面计数的规范位置。顺序：`Dropped:`、`Chains:`、`Restated:`，每行单独。若计数为零，则省略。

## 链渲染规则

综合步骤 3.5c 的前提-依赖链标注根和从属。渲染遵循与综合参考中相同的计数不变性；此模板重述规则，以便交互输出不偏离无头封装。

- **从属仅在其根下渲染**。当发现具有 `dependents` 时，在其正常严重级别位置（P 级别的 Errors 或 Omissions 表格）渲染根。根表格行下方立即发出缩进的 `Dependents (N)` 子块，列出每个从属的 `# | Section | Issue | Reviewer | Confidence | Tier` 条目。**从属不得在其自身严重级别位置出现**。无 `depends_on` 且无 `dependents` 的发现按常规渲染。
- **计数不变性**。覆盖表中的 `Findings` 列仍等于 Auto + Proposed + Decisions + FYI。每个发现仅计数一次：从属计入其分配的桶（Auto / Proposed / Decisions / FYI），但**不在其自身严重级别位置渲染**。真相来源是后综合 `dependents` 数组，头部封装读取同一数组，因此覆盖计数与渲染不能漂移。
- **链行（可选）**。若存在一个或多个链，添加覆盖块末尾的最终行：`Chains: N root(s) with M dependents`，其中 N 为根数，M 为所有根的从属总数。省略无链时。此行与头部封装在 `references/synthesis-and-presentation.md` 中的 `Chains:` 行相同，以便审阅者在两种模式下获得相同链可见性。
