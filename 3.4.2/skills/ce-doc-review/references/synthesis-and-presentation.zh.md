# 第3-5阶段：综合、呈现与后续行动

## 第3阶段：综合发现

将所有代理的发现通过此管道处理。顺序很重要——每一步都依赖前一步。该管道实现了发现生命周期状态机：**Raised → (Confidence Gate | FYI-eligible | Dropped) → Deduplicated → Classified → SafeAuto | GatedAuto | Manual | FYI**。在每个步骤边界重新评估状态；不要将早期步骤的假设作为文本级快捷方式转移到后续步骤。

### 3.1 验证

检查每个代理返回的 JSON 是否符合发现模式：

- 丢弃缺少模式中任何必需字段的发现
- 丢弃具有无效枚举值的发现（包括旧版角色的预重命名 `auto` / `present` 值——在所有角色输出重新生成之前将其视为格式错误）
- 在覆盖率部分记录任何格式错误输出的代理名称

**不要向用户叙述重映射/验证诊断。** 模式漂移说明（“角色 X 返回未知枚举 Y，已重映射为 Z”）、角色提示漂移评论以及其他验证器内部诊断是维护者面向的信息。它们不属于用户阅读的第4阶段输出。如果角色的输出格式错误，唯一可见的后果是在覆盖率行中注释（例如，角色显示更少的发现或 `malformed` 标记）。其他所有内容保持内部。

### 3.2 信心门（基于锚点）

按 `confidence` 锚点值对发现进行筛选。锚点是离散整数（`0`、`25`、`50`、`75`、`100`），其行为定义记录在 `references/findings-schema.json` 并嵌入角色评估标准（`references/subagent-template.md`）中。此方法取代了之前的连续 0.0-1.0 规模，改为按严重程度的门控——文档审查的经济学不需要按严重程度的阈值分级，粗粒度锚点也能防止误精度游戏。

| Anchor | 意义 | 路径 |
|--------|------|------|
| `0`    | 错误阳性或预先存在的问题 | 静默丢弃 |
| `25`   | 可能真实但无法验证 | 静默丢弃 |
| `50`   | 已验证真实但仅是细节/建议/不太重要 | 在 FYI 子节中展示 |
| `75`   | 双重检查，实际会出现，直接影响正确性 | 进入可操作层（按 `autofix_class` 分类） |
| `100`  | 证据直接确认；会频繁发生 | 进入可操作层（按 `autofix_class` 分类） |

- **静默丢弃**（锚点 `0` 和 `25`）：这些不会出现在任何输出桶中——既不是发现，也不是 FYI 观察，也不是残留关注。记录总丢弃计数为覆盖率脚注行（仅当非零时）：`已丢弃: N (锚点 0/25 被抑制)`。脚注位于覆盖率表下方，与 `Chains:` 脚注一起出现（若两者都适用）。这是报告丢弃计数的规范位置——不是摘要行，也不是每个角色的覆盖率列。若 N 为零，则省略脚注。
- **FYI 子节**（锚点 `50`）：无论 `autofix_class` 为何，都在呈现层的 FYI 子节中展示。这些不进入走查或任何批量操作——仅提供观察价值而不强制决策。建议性观察（“没有错误，但...”）自然归入此处。
- **可操作**（锚点 `75` 和 `100`）：进入分类管道。按 `autofix_class` 路由（见 3.7）。

**为何采用此阈值，而非 Anthropic 的 ≥ 80 代码审查阈值：** 文档审查的经济学与代码审查相反。没有 linter 作为后备——审查本身就是后备。前提层面的问题（产品视角、对抗性）自然限制在锚点 50-75，因为“动机是否有效？”无法与真实情况核对。路由菜单已经使驳回变得廉价（Skip、Append to Open Questions），因此被表面化并驳回是低成本结果，而被遗漏并发布会破坏后续实现。过滤低值（≥ 50）并让路由菜单处理量。

### 3.3 去重

使用 `normalize(section) + normalize(title)` 对每个发现进行指纹识别。规范化：小写、去除标点、合并空白。

当指纹在不同角色之间匹配时：

- 若发现建议相反的行动（例如，一个建议删除，另一个建议保留），不要合并——保留两者以在 3.5 中解决矛盾
- 否则合并：保留最高严重性，保留最高信心锚点（若相同，保留文档顺序中先出现的发现——确定性，而非概率性），合并所有证据数组，记录所有一致的评审者（例如，“coherence, feasibility”）
- **覆盖率归属：** 将合并后的发现归属给具有最高信心锚点的角色。如果锚点相同，则归属给文档顺序中先出现的角色。减少失利角色的 Findings 计数和相应的路由桶，以保持总数精确。

### 3.3b 同一角色前提冗余压缩

单个角色有时会提交多个发现，它们在不同章节中表达相同的根本前提，或以不同的框架包装（例如，产品视角在 Motivation、Unit 4b、Key Technical Decisions 以及另外两个章节中触发了五个“动机薄弱”的变体）。跨角色去重（3.3）无法捕捉此情况——它基于 section+title 指纹，即使底层关注相同，章节和标题也会不同。将所有 N 个变体全部呈现会过度放大该角色的观点，相对于其他五个角色，并且会在 P2 决策层中膨胀近似重复的信号。

对于每个角色，将该角色存活的发现按共享根前提聚类。当同一角色的 3 个或更多发现共享以下内容时，形成一个聚类：

- 相同的 `finding_type`（错误或遗漏）
- 大量重叠的 `why_it_matters` 表达（相同的关键名词/动词表明相同关注，例如“motivation”、“justification”、“premise unsupported”、“scope creep”）
- 所有修复都将被同一上游决策消除（例如，“添加触发事件”将使所有五个动机薄弱发现失效）

对于大小为 N ≥ 3 的每个聚类：

- 保留证据最充分的单个发现（最高信心锚点，或若相同，则引用最具体文档参考的发现）
- 将其余 N-1 个发现降级为 FYI 子节状态（锚点 `50`），不论其原始锚点如何
- 在保留的发现的 Reviewer 列中注明该角色提出了 N-1 个相关变体（例如，`product-lens (+4 related variants demoted to FYI)`）

此步骤在 3.4 跨角色提升之前按角色执行。跨角色对 *保留* 发现的一致性仍符合 3.4 中锚点提升的条件；降级变体不参与跨角色提升（它们在压缩后仅为观察性）。

**此步骤不要跨角色压缩**——不同角色呈现相同关注正是跨角色提升所奖励的独立性信号。压缩仅适用于单个角色的输出。

### 3.4 跨角色一致性提升

当 2 个或更多独立角色标记相同的合并发现（来自 3.3）时，将该发现的锚点提升一步：`50 → 75`，`75 → 100`。锚点 `100` 不会进一步提升（已达到上限）。锚点为 `0` 或 `25` 的发现不会进入此步骤（已在 3.2 中丢弃）。

独立佐证是强信号——多位评审聚焦同一问题比单个评审的锚点更可靠。按一步锚点提升具有语义意义（两个角色独立发现的“已验证但细节”发现合理地“会在实践中出现”）。这取代了之前的 `+0.10` 提升——该魔数提升已针对连续尺度校准，且不再适用。
### 3.5c 前提-依赖链链接

文档评审往往会产生分支：一个前提挑战（“这项工作是否合理？”）会产生下游发现，如果前提被拒绝，所有这些发现都会消失（“别名不合理”，“抽象过度”，“迁移缺乏回滚”，“命名关闭未来”）。将每个发现作为独立决策呈现会迫使用户多次重新审议同一根本问题。此步骤将依赖发现链接到其根，以便演示可以将它们分组，并且演练可以在链中级联单个根决策。

在 3.5b（recommended_action 归一化）之后、3.6（auto-promotion）之前运行此步骤，作用于合并后的发现集合。

**步骤 1：识别根。** 当且仅当满足以下全部条件时，发现才是候选根：

- 严重性为 `P0` 或 `P1`（前提级问题本质上具有高优先级）
- `autofix_class` 为 `manual`（根本需要判断——安全/受控根会被处理，而不是级联）
- `why_it_matters` 或 `title` 挑战一个基础前提，而非细节。信号短语（形状，而非词汇）：“前提不受支持”，“缺乏正当性”，“未评估无操作基线”，“X 是否合理”，“缺乏证据支持”，“所提方案是否正确”
- 发现的 `section` 为框架级（Problem Frame、Summary、Overview、Why、Motivation、Goals——`Summary` 是新的 ce-plan / ce-brainstorm 模板标题；`Overview` 仍保留为遗留）或发现明确质疑某个命名组件是否应存在

如果多个候选满足条件，请提升全部。上述条件（P0/P1、manual、框架级章节、前提挑战信号短语）足够严格，任何结构良好的文档都会产生很少的候选；不要再加上数值上限。仅挑选一个根而存在两个有效根时，第二个根的自然依赖将被孤立为独立的手动发现——这正是 UX 问题链要解决的。

**同级 vs 嵌套测试。** 当接受根 A 的建议修复不会解决根 B 的关注点（反之亦然）时，两个候选根为同级。若一个根的修复会使另一个根无效，则被吸收的候选成为存活根的依赖，而非同级根。对测试进行对称应用：在决定前检查两个方向。

**在非对称吸收下的存活根选择。** 当嵌套时，存活根是其修复会使另一根无效的根——**不是**信心更高的根。如果接受根 A 的修复会使根 B 的关注点无效，但接受根 B 的修复仍让根 B 的关注点存在，则 A 为存活根，B 成为其依赖，无论哪一候选的信心更高。吸收方向决定范围（更广的前提获胜）；信心决定强度，而非范围。信心用于在同级之间进行平局决策，而非决定两个嵌套候选中的哪一个占优。

**合理性诊断。** 如果超过 3 个候选匹配，请重新考虑是否正确应用了条件——单个文档出现超过 3 个真正不同的前提级挑战是不常见的。不要悄悄丢弃候选；要么单独确认每个候选满足条件（并全部呈现），要么收紧条件的应用。如果计数确实很高，全部呈现比隐藏更有用。

如果没有匹配，跳过此步骤的其余部分——不存在链。

**在多根情况下的依赖分配。** 当存在多根且候选依赖可能合理链接到多个根时，将其分配给其拒绝最直接消除依赖关注点的根。如果仍有歧义，则分配给信心锚更高的根；若锚相同，则分配给文档顺序中先出现的根。依赖永不链接到多个根——只有一个 `depends_on` 值。

**步骤 2：识别依赖。** 对于每个候选根，扫描剩余发现寻找依赖。谓词必须匹配 `references/walkthrough.md` 中的级联触发器——当用户拒绝（Skip/Defer）根时，依赖会级联，因此依赖定义在拒绝分支，而非接受分支。发现是根的依赖当：

- 根挑战关于某个命名组件的基础前提——质疑其是否应存在、所提方案是否正确或工作是否合理。识别形状（不是词汇表——映射到文档实际使用的领域）：兼容层的必要性被质疑、计划功能的正当性存疑、抽象的合理性被质疑、拟议变更的范围有争议、迁移目标的选择被争议、架构承诺的依据不受支持
- 候选的 `suggested_fix` 修改、添加细节或限制同一组件
- 候选的关注点会在根的前提被拒绝时消失——即：如果用户拒绝根（Skip/Defer），依赖所针对的组件不再是计划中的确定部分，因此依赖的修复没有稳定的目标，随根一起批量拒绝

用替换检查进行测试：“如果用户拒绝根（Skip/Defer），依赖的发现是否仍描述用户此轮想要处理的可操作关注点？”如果不是——依赖的前提与根一起消失——它是依赖。若是（发现识别的是在根被拒绝后仍存续的问题），则不是。

**步骤 3：独立性保障。** 即使发现的目标组件已被根处理，也不要链接如果：

- 依赖识别的问题无论根如何解决都会存在。迁移的回滚计划、模块的错误处理、功能的测试覆盖——这些是操作义务，在前提变化时不会消失。它们描述的是组件若存在时必须如何行为
- 依赖的 `why_it_matters` 引用的证据（代码库事实、框架约定、生产数据）独立存在，不受前提影响
- 依赖为 `safe_auto`——它有一个明确正确的修复，应该无论根如何解决都适用

如不确定，默认不链接。错误链接的链会隐藏真实问题；留下未链接的发现仅会多一次决策。

**步骤 4：注释。** 在每个依赖上记录 `depends_on: <root_finding_id>`（使用 section + 标准化标题作为 id）。在每个根上记录 `dependents: [<dependent_ids>]`。将 `dependents` 限制为每根 6 条——若超过 6 条候选链接到同一根，保留按严重性、信心锚（降序）和文档顺序的前 6 条；其余保持未链接（过度链式会隐藏独立关注点）。

不要在此步骤中重新分类、重新路由或更改任何发现的信心锚。链接仅为注释；演练和呈现使用注释，综合过程不使用。

**步骤 5：在覆盖率中报告。** 在覆盖率摘要中添加一行：`Chains: N root(s) with M total dependents`。当 N = 0 时省略该行。

**计数不变性（关键——请勿违反）。** `M` 是在步骤 4 完成后设置了 `depends_on` 的发现数量——即步骤 2（候选）、3（独立性保障）、4（限制）后的最终链接计数。它不是步骤 2 中考虑的候选数量。相同的 `dependents` 数组是覆盖计数和渲染 `Dependents (...)` 子块的真值来源。如果发现出现在根的 `dependents` 数组中，它必须在呈现中嵌套在该根下，并且不能在其自身严重性位置出现。如果发现未出现在任何根的 `dependents` 数组中，它必须在自身严重性位置出现，并且不能嵌套在任何地方。覆盖计数和渲染仅在编排器使用两个不同的真值来源时才会分歧——实际上只有一个，即每个根的后步骤 4 的 `dependents` 数组。

**工作示例 A（重命名形状）。** 对重构计划的评审产生 11 个发现。其中一个是 Problem Frame 中的 P0 manual “Rename premise unsupported by user-facing evidence”——候选根。扫描其余 10 个：

- P1 manual “Alias mechanism unjustified scope”——根提出将范围缩小到纯粹无别名的重命名；依赖的修复建议删除别名基础设施。已链接。
- P2 manual “AliasedCommand abstraction overkill”——抽象存在以支持别名；若删除别名，抽象消失。已链接。
- P2 manual “Rename forecloses dual-mode future”——关注点仅在重命名进行时存在。已链接。
- P2 manual “Identity drift: command vs artifact names”——命名不对称仅在重命名进行时存在。已链接。
- P1 manual “Migration lacks rollback strategy”——迁移无论范围如何都需要回滚。未链接（独立性保障）。
- P0 gated_auto “Deployment-ordering between migration and code”——具体修复用户确认，无论如何。未链接（保障：gated_auto 有自己的解决路径）。

结果：1 个根 + 4 个依赖。用户首先看到根；拒绝它会将 4 个依赖级联为自动解决。手动参与从 11 → 7（6 个未链接 + 1 个可见根）。

**工作示例 B（auth-shape）。** 对引入新会话管理中间件的计划进行评审。一个发现是 Problem Frame 中的 P1 manual “Middleware rewrite premise unsupported — existing session handling has no reported reliability issues”。扫描其余发现：

- P2 manual “Middleware abstraction boundary unclear vs existing request context”——边界仅在中间件构建时才重要。已链接。
- P2 manual “Rollout strategy for new session store not specified”——推出策略仅在新存储上线时才重要。已链接。
- P1 gated_auto “CSRF token regeneration missing on session rotation”——计划书写设计中的真实安全缺口，独立于中间件是否正确。未链接（保障：gated_auto，具体修复无论如何适用）。
- P2 manual “Existing session timeout behavior not captured in tests”——这是现有测试覆盖缺口。无论是否重写，它都存在于当前代码中。未链接（独立性保障）。

结果：1 个根 + 2 个依赖。形状与示例 A 相同——不同词汇，不同领域——这就是需要识别的模式。
### 3.6 推广自动可行发现

扫描 `manual` 发现，寻找可提升为 `safe_auto` 或 `gated_auto` 的机会。若发现满足以下统一的自动提升模式，即可提升：

- **Codebase-pattern-resolved.** `why_it_matters` 引用特定的现有代码库模式（具体文件/函数/使用参考，而非仅仅“最佳实践”或“约定”），并且 `suggested_fix` 遵循该模式。提升为 `gated_auto` — 用户仍需确认，但代码库证据消除了歧义。
- **Factually incorrect behavior.** 文档描述的行为在事实上错误，且正确行为可从上下文或代码库推导。提升为 `gated_auto`。
- **Missing standard security/reliability controls.** 缺失明显是缺口（而非系统描述中的合法设计选择），且修复遵循既定实践（HTTPS 强制、校验和验证、输入消毒、重命名时的退化警告）。提升为 `gated_auto`。
- **Framework-native-API substitutions.** 手工实现复制了框架的一等行为，并引用了框架 API。提升为 `gated_auto`。
- **Mechanically-implied completeness additions.** 缺失内容机械地从文档自身的明确、具体决策推导而来（非高层目标）。若确实只有一个正确添加，则提升为 `safe_auto`；若添加内容实质性，则提升为 `gated_auto`。

若发现涉及范围或优先级变更，作者可能已权衡不可见的折衷，则不提升。

**Strawman-downgrade safeguard.** 若 `safe_auto` 发现在 `why_it_matters` 中列举了被驳回的替代方案（按子代理模板的 strawman 规则），请验证这些替代方案是否真的是 strawmen。若任何替代方案是可行的设计选择且被角色过度驳回，则降级为 `gated_auto`，让用户在修复前看到权衡。

### 3.7 按 Autofix Class 路由

**Severity 和 autofix_class 是独立的。** P1 发现可以是 `safe_auto`，如果正确修复显而易见。测试不是“重要性如何？”而是“是否有唯一正确修复，还是需要判断？”

**Anchor 和 autofix_class 也是独立的。** Anchor 将发现限定到表面（FYI vs actionable）；`autofix_class` 决定可操作表面如何处理。两者在此步骤中都会被考虑。

已到 3.7 的发现已通过 3.2 预先分配到 anchors `50`、`75` 或 `100`（anchors `0` 和 `25` 已被丢弃）。

| Anchor | Autofix Class | 路由 |
|--------|---------------|-------|
| `100`  | `safe_auto`   | 在第4阶段静默应用。需要 `suggested_fix`。如果缺失则降级为 `gated_auto`。 |
| `100`  | `gated_auto`  | 进入每个发现的逐步演练，标记 Apply（推荐）。需要 `suggested_fix`。如果缺失则降级为 `manual`。 |
| `100`  | `manual`      | 进入每个发现的逐步演练，带有用户判断框架。`suggested_fix` 是可选的。 |
| `75`   | `safe_auto`   | 在路由前降级为 `gated_auto` — 静默应用仅保留给锚点 `100` 的发现，证据直接确认修复。进入逐步演练，标记 Apply（推荐）。 |
| `75`   | `gated_auto`  | 进入每个发现的逐步演练，标记 Apply（推荐）。需要 `suggested_fix`。如果缺失则降级为 `manual`。 |
| `75`   | `manual`      | 进入每个发现的逐步演练，带有用户判断框架。`suggested_fix` 是可选的。 |
| `50`   | any           | 在 FYI 小节中显示，无论 `autofix_class` 为何。不要进入逐步演练或任何批量操作。这些是观察，而非决策。 |

**Auto-eligible patterns for safe_auto:** 摘要/细节不匹配（正文比概述更权威）、错误计数、可从文档其他部分推导的缺失列表条目、过时的内部交叉引用、术语漂移、当文本更详细时文本/图表矛盾、机械上由其他内容暗示的缺失步骤、由周围上下文暗示的未声明阈值。

**Auto-eligible patterns for gated_auto:** 代码库模式已解决的修复、事实错误行为、缺失的标准安全/可靠性控制、框架本地 API 替代、由明确决策机械暗示的实质性完整性添加。

### 3.8 排序

按以下顺序对发现进行排序以便呈现：P0 → P1 → P2 → P3，然后按发现类型（错误优先于遗漏），然后按置信锚（降序：`100` 首先，然后 `75`，然后 `50`），最后按文档顺序（章节位置）作为最终确定的决胜。

### 3.9 抑制剩余关注点和延迟问题中的重复陈述

角色输出携带 `residual_risks` 和 `deferred_questions` 数组与 `findings` 并列。完成可操作层级集合（3.7 路由后）后，角色经常在其剩余/延迟数组中重新出现相同的内容——角色自己的发现和其剩余关注点涉及相同问题。逐字呈现这两个部分会导致输出中出现重复陈述，且不携带新信息。

对于所有角色输出中的 `residual_risk` 和 `deferred_question`，检查与已完成的可操作发现集合（置信锚 `75` 或 `100` 的发现，以及锚点 `50` 的 FYI 子节发现）是否重叠。若满足以下任一条件，则丢弃该剩余/延迟项：

- **章节与内容重叠。** 剩余/延迟项命名与可操作发现相同章节，并且其内容与发现的 `title` 或 `why_it_matters` 模糊匹配（共享关键名词/动词表明相同关注）。
- **可操作发现的提问形式。** 延迟问题的主题直接由可操作发现的建议回答或消除。例如：可操作发现“动机未引用真实事件” → 延迟问题“是否有具体触发事件？”——发现已提出此问题；该问题仅以提问方式重复。

不要丢弃引入真正新信号（可操作发现未涉及的关注或问题）的剩余/延迟项。若有疑问，请保留——此步骤仅针对明显的重复陈述，而非边缘情况。

在所有角色的合并集合上执行此步骤。若有丢弃项，记录数量作为覆盖率脚注行（非零时）：`已重述: N (已抑制与可操作发现重复的剩余/延迟项目)`。顺序：脚注按 `已删除:`、`链条:`、`已重述:` 的顺序出现在覆盖率表下方，每行单独一行。若计数为零，则省略对应脚注。

## Phase 4: Apply and Present

**用户可见词汇规则（适用于第4阶段的所有用户可见输出，而不仅仅是渲染模板）。** 内部枚举值 — `safe_auto`、`gated_auto`、`manual`、`FYI` — 保留在模式和综合文本中。用户在第4阶段输出中看到的每个词（包括章节之间的自由文本叙述、过渡前置语、状态行和确认信息）必须使用用户可见词汇：`fixes`（对应 `safe_auto`）、`proposed fixes`（对应 `gated_auto`）、`decisions`（对应 `manual` 发现在锚点 `75` 或 `100`）、`FYI observations`（对应任何锚点 `50` 的发现）。唯一例外是渲染表格中的 `Tier` 列，已明确记录为公开内部枚举以实现透明度。不要发出类似 “safe_auto fixes applied” 或 “N safe_auto findings” 的叙述——写成 “fixes applied” 或 “N fixes” 等。

### Apply safe_auto fixes

仅在置信锚 `100` 的 `safe_auto` 发现上一次性应用 `safe_auto` 修复。此规则符合 3.7 路由表：锚点 `100` + `safe_auto` 静默应用；锚点 `75` + `safe_auto` 在 3.7 中已降级为 `gated_auto` 并进入逐步演练；锚点 `50` + 任意 `autofix_class` 路由至 FYI，且永不自动应用。

- 使用平台的编辑工具对文档进行内联编辑
- 在渲染输出中跟踪已更改的内容，用于“已应用修复”部分（`safe_auto` 是内部枚举；渲染部分标题为“已应用修复”）
- 不要请求批准——这些具有唯一正确修复且证据直接确认（锚点 `100`）
- 不要静默应用任何锚点 `75` 或 `50` 的 `safe_auto` 发现。如果发现以 `autofix_class: safe_auto` 并且锚点低于 `100` 到达此步骤，则 3.7 路由规则未正确应用；在继续之前请重新运行 3.7。

将每个已应用的修复列在输出摘要中，以便用户了解更改。提供足够细节以传达每个修复的实质（章节、所更改内容、审阅者归属）。这对添加内容或触及文档含义的修复尤为重要——用户无需 diff 文档即可理解审查所做的更改。

### Route Remaining Findings

在 `safe_auto` 修复应用后，剩余发现分为以下桶：

- `gated_auto` 和 `manual` 发现在置信锚 `75` 或 `100` → 进入路由问题（参见 Unit 5 / `references/walkthrough.md`）
- FYI 子节发现 → 仅在演示中显示，无需路由
- 无剩余可操作发现 → 跳过路由问题；直接进入第5阶段终端问题

**Headless mode:** 不使用交互式问题工具。输出所有发现为结构化文本包裹，调用方可解析。内部枚举值（`safe_auto`、`gated_auto`、`manual`、`FYI`）保留在模式和综合文本中；下面的包裹使用用户可见词汇 — “fixes”、 “Proposed fixes”、 “Decisions”、 “FYI observations” — 使无头输出与交互式输出保持一致。

```
文档审查完成（无头模式）。

已应用 N 个修复：
- <section>: <what was changed> (<reviewer>)
- <section>: <what was changed> (<reviewer>)

建议修复（具体修复，需用户确认）：

[P0] Section: <section> — <title> (<reviewer>, confidence <anchor>)
  Why: <why_it_matters>
  Suggested fix: <suggested_fix>

决策（需用户判断）：

[P1] Section: <section> — <title> (<reviewer>, confidence <anchor>)
  Why: <why_it_matters>
  Suggested fix: <suggested_fix or "none">

  Dependents (would resolve if this root is rejected):
    [P2] Section: <section> — <title> (<reviewer>, confidence <anchor>)
      Why: <why_it_matters>
    [P2] Section: <section> — <title> (<reviewer>, confidence <anchor>)
      Why: <why_it_matters>

FYI 观察（锚点 50，无需决策）：

[P3] Section: <section> — <title> (<reviewer>, confidence <anchor>)
  Why: <why_it_matters>

剩余关注点：
- <concern> (<source>)

延迟问题：
- <question> (<source>)

已删除: N (已抑制 0/25 级别)
链条: N 根(s) 与 M 依赖
已重述: N (已抑制与可操作发现重复的剩余/延迟项目)

审查完成
```
- 错误（设计张力、矛盾、不正确陈述）优先——需要解决
- 遗漏（缺失步骤、缺少细节、被遗忘的条目）其次——需要补充

## R29 拒绝发现抑制（第 2+ 轮）

当编排器在同一会话中对同一文档执行第 2+ 轮时，决策引导（参见 `SKILL.md` — Decision primer）会携带所有先前轮次的 Skipped、Deferred 和 Acknowledged 发现。合成会抑制重新提出的拒绝发现，而不是将其重新呈现给用户。Acknowledged 在此被视为拒绝类决策：用户已看到该发现，选择不采取行动（没有 Apply、没有 Defer 附加），并希望将其记录下来——相当于 Skip，用于抑制目的。

对于每个当前轮次的发现，按以下方式与引导中的拒绝列表进行比较：

- **匹配谓词：** 与 R30 相同 — `normalize(section) + normalize(title)` 指纹，附加证据子串重叠检查（>50%）。如果当前轮次的发现与先前轮次的拒绝发现在指纹和证据重叠上匹配，则丢弃当前轮次的发现。
- **实质性不同例外：** 如果当前文档状态在发现所在章节周围发生了变化（例如章节被编辑，证据引用不再出现在当前文本中），则将该发现视为新的——底层上下文已发生变化，关注点可能确实不同。角色的证据本身会揭示这一点：如果引用在当前文档中不存在，则表明先前轮次的拒绝不再适用。
- **抑制时：** 在 Coverage 中记录该丢弃，并注明“previously rejected, re-raised this round”，以便用户看到已被抑制的内容。若用户认为抑制错误，可通过在不同上下文中再次调用审查来显式升级。

此规则在合成时运行，而非在角色层面。角色通过子代理模板中的 `{decision_primer}` 变量获得软指令，以避免重新提出拒绝发现，但编排器是最终门控——如果角色在引导的情况下仍重新提出，合成会丢弃该发现。

## R30 修复已落地匹配谓词

当编排器在同一文档执行第 2+ 轮时（参见 Unit 7 多轮记忆），合成会验证先前轮次已应用的发现是否真正落地。对于每个先前轮次已应用的发现：

- **匹配谓词：** `normalize(section) + normalize(title)`（与 3.3 dedup 相同的指纹），并附加证据子串重叠检查。若当前轮次的角色提出的发现其指纹与先前轮次已应用的发现匹配，并且与先前轮次的证据共享 >50% 的子串，则视为修复未落地的回归。
- **章节重命名计为不同位置。** 若章节名称在轮次之间发生变化（编辑引入了标题重命名），则将新章节视为不同位置，当前轮次的发现视为新的。
- **匹配时：** 在报告中将该发现标记为“fix did not land”，而不是将其作为新发现呈现。包含先前轮次发现的标题和当前轮次角色的证据，以便用户了解为何验证标记为未落地。

## 受保护的工件

在合成期间，丢弃任何建议删除或移除以下文件的发现：

- `docs/brainstorms/`
- `docs/plans/`
- `docs/solutions/`

这些是流水线工件，不能被标记为移除。

## Phase 5: Next Action — Terminal Question

**Headless mode:** 立即返回 “Review complete”。不要提问。调用方从 Phase 4 接收文本包裹并处理任何剩余发现。

**Interactive mode:** 使用平台的阻塞提问工具（Claude Code 中的 `AskUserQuestion`，Codex 的 `request_user_input`，Gemini 的 `ask_user`，Pi 的 `ask_user`（需要 `pi-ask-user` 扩展））触发终端问题。在 Claude Code 中，该工具应已在 Interactive‑mode 预加载步骤中加载；如果没有，立即调用 `ToolSearch`，`select:AskUserQuestion`。若在托管环境中没有阻塞工具或调用错误（例如 Codex 编辑模式）——仅在没有可用工具时才回退到聊天中的编号选项——不应静默跳过问题。此问题与中途路由问题（`references/walkthrough.md`）不同——路由问题决定 *如何* 与发现交互，此问题决定 *完成后* 的下一步。不要合并它们。

**Stem:** `Apply decisions and what next?`

**Options (three by default; two in the zero‑actionable case):**

当 `fixes_applied_count > 0`（本次会话至少有一个安全自动或 Apply 决策已落地）时：

```
A. Apply decisions and proceed to <next stage>
B. Apply decisions and re-review
C. Exit without further action
```

当 `fixes_applied_count == 0`（零可操作情况，或用户选择路由选项 D / 所有走查决策均为 Skip）时：

```
A. Proceed to <next stage>
B. Exit without further action
```

`<next stage>` 替换使用 Phase 1 的文档类型：

- Requirements document → `ce-plan`
- Plan document → `ce-work`

**Label adaptation:** 当没有待应用决策时，主选项去掉 `Apply decisions and` 前缀——标签应与系统正在执行的操作相匹配。若有待应用决策则为 `Apply decisions and proceed`，若无则为 `Proceed`。

**Caller‑context handling (implicit):** 终端问题的 “Proceed to <next stage>” 选项由代理根据可见对话状态进行上下文化解释。当 ce-doc-review 在另一个技能流程内部调用（例如 ce-brainstorm Phase 4 重新审查，ce-plan phase 5.3.8）时，代理不会触发嵌套的 `/ce-plan` 或 `/ce-work` 调度——它返回控制权给调用方的流程，后者继续其自身逻辑。若独立调用，“Proceed” 将调度相应的下一个技能。无需显式的 caller‑hint 参数；若此隐式处理在实践中不可靠，可在后续添加 `nested:true` 标志。

## Iteration limit

在完成 2 次细化后，建议完成——收益递减可能性很高。但如果用户想继续，允许继续；引导携带所有先前轮次的决策，以便后续轮次能干净地抑制重复发现。

无论用户选择哪种选项，均返回 “Review complete” 作为调用方的终端信号。

## What NOT to Do

- 不要重写整个文档
- 不要添加用户未讨论的新章节或需求
- 不要过度工程或增加复杂度
- 不要创建单独的审查文件或添加元数据章节
- 不要修改调用技能（ce-brainstorm、ce-plan 或调用 ce-doc-review 的外部插件技能）

## Iteration Guidance

在后续轮次中，使用多轮决策引导（参见 Unit 7）重新派遣角色并重新合成。已修复的发现因其证据已从当前文档中消失而自我抑制；拒绝发现由 R29 模式匹配抑制规则处理；已应用修复的验证使用上述 R30 匹配谓词。若在这些机制运行后发现仍然重复，建议完成。
