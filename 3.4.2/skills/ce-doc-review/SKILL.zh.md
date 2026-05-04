---
name: ce-doc-review
description: 使用并行角色代理审查需求或计划文件，突出角色特定问题。当存在需求文档或计划文档且用户想要改进时使用。
argument-hint: "[mode:headless] [path/to/document.md]"
---

# 文档审查

通过多角色分析审查需求或计划文件。并行派遣专门的审查代理，自动应用 `safe_auto` 修复，并将剩余发现通过四选项交互（逐项走查、自动最佳判断解决、追加到开放问题、仅报告）供用户决策。

## 交互模式规则

- **在任何问题触发之前预加载平台问题工具。** 在 Claude Code 中，`AskUserQuestion` 是一个延迟工具——其模式在会话开始时不可用。在交互模式工作开始时（在路由问题、逐项走查问题、大批量预览 Proceed/Cancel 以及第 5 阶段终端问题之前），调用 `ToolSearch` 并使用查询 `select:AskUserQuestion` 来加载模式。一次性、主动地在交互流程顶部加载——不要等待第一个问题位置。在 Codex、Gemini 和 Pi 上不需要此预加载。

- **编号列表回退仅在工具箱确实缺少阻塞性问题工具时适用**——`ToolSearch` 无匹配、工具调用显式失败，或运行时模式未公开它（例如 Codex 编辑模式中 `request_user_input` 不可用）。待定模式加载不是回退触发器；请先按预加载规则调用 `ToolSearch`。在真正的回退情况下，以编号列表呈现选项并等待用户回复——永不静默跳过问题。将问题渲染为叙述文本因为工具不方便、模型处于报告格式化模式，或指令被埋在长技能中，都是错误。需要用户决策的问题必须要么触发工具，要么大声回退。

## 阶段 0：检测模式

检查技能参数中是否包含 `mode:headless`。参数可能包含文档路径、`mode:headless` 或两者。以 `mode:` 开头的令牌是标志，而非文件路径——从参数中移除它们，并将剩余的令牌（如果有）用作第 1 阶段的文档路径。

如果存在 `mode:headless`，则为整个工作流程设置 **无头模式**。

**无头模式** 更改交互模型，而非分类边界。ce-doc-review 仍然对每个发现所属层级做出相同判断。唯一区别在于非 `safe_auto` 发现的交付方式：

- `safe_auto` 修复会静默应用（与交互模式相同）
- `gated_auto`、`manual` 和 FYI 发现以结构化文本返回给调用者处理——无阻塞性问题提示，无交互式路由
- 第 5 阶段立即返回 “Review complete”（无路由问题，无终端问题）

调用者收到保持原始分类的发现，并决定如何处理。

调用者通过在技能参数中包含 `mode:headless` 来调用无头模式，例如：

```text
Skill("ce-doc-review", "mode:headless docs/plans/my-plan.md")
```

如果未包含 `mode:headless`，技能将以默认交互模式运行，使用路由问题、走查和批量预览行为，详见 `references/walkthrough.md` 和 `references/bulk-preview.md`。

## 阶段 1：获取并分析文档

**如果提供了文档路径**：读取后继续。

**如果未指定文档（交互模式）**：询问要审查的文档，或使用文件搜索/通配符工具（例如 Claude Code 中的 Glob）在 `docs/brainstorms/` 或 `docs/plans/` 中找到最近的文档。

**如果未指定文档（无头模式）**：输出 “Review failed: headless mode requires a document path. Re-invoke with: Skill(\"ce-doc-review\", \"mode:headless <path>\")” 并不派遣代理。

### 分类文档类型

读取后对文档进行分类：

- **requirements** -- 来自 `docs/brainstorms/`，关注要构建什么以及原因
- **plan** -- 来自 `docs/plans/`，关注如何构建以及实现细节

### 选择条件角色

分析文档内容以确定要激活哪些条件角色。检查以下信号：

**product-lens** -- 当文档对要构建的内容和原因提出可被挑战的主张，或提出的工作具有超出即时问题的战略重要性时激活。系统的用户可能是最终用户、开发者、运营者、维护者或任何其他受众——标准与领域无关。检查以下两条线：

Leg 1 — 前提主张：文档对要构建的内容或原因提出可被有知识的利益相关者合理挑战的立场——不仅仅是描述任务或重述已知需求：

- 问题框架：所述需求非显而易见或可争议，非从现有背景自明
- 方案选择：存在可行的替代方案（隐式或显式）
- 优先级决策：明确排名已构建与推迟的内容
- 目标陈述：预测具体用户结果，而非仅重述约束或描述交付物

Leg 2 — 战略重量：即使前提合理，所提工作也可能影响系统轨迹、用户感知或竞争定位：

- 改变系统的感知方式或其知名度
- 复杂性或简化的赌注影响采用、上手或认知负荷
- 开启或关闭未来方向（路径依赖、架构承诺）
- 机会成本影响——构建此项意味着不构建其他项

**design-lens** -- 当文档包含以下内容时激活：

- UI/UX 参考、前端组件或视觉设计语言
- 用户流程、线框图、屏幕/页面/视图提及
- 交互描述（表单、按钮、导航、模态）
- 对响应式行为或可访问性的引用

**security-lens** -- 当文档包含以下内容时激活：

- 身份验证/授权提及、登录流程、会话管理
- 对外部客户端公开的 API 端点
- 数据处理、PII、支付、令牌、凭证、加密
- 具有信任边界影响的第三方集成

**scope-guardian** -- 当文档包含以下内容时激活：

- 多重优先级层级（P0/P1/P2，必须/应该/可选）
- 大量需求计数（>8 个不同需求或实现单元）
- 拉伸目标、可选项或“未来工作”章节
- 与声明目标似乎不一致的范围边界语言
- 与需求不明确关联的目标

**adversarial** -- 当文档包含以下内容时激活：

- 超过 5 个不同需求或实现单元
- 明确的架构或范围决策及其理由
- 高风险领域（身份验证、支付、数据迁移、外部集成）
- 提出新的抽象、框架或重要架构模式

## 阶段 2：宣布并派遣角色

### 宣布审查团队

告知用户将审查的角色及其原因。对于条件角色，包含理由：

```
Reviewing with:
- ce-coherence-reviewer (always-on)
- ce-feasibility-reviewer (always-on)
- ce-scope-guardian-reviewer -- plan has 12 requirements across 3 priority levels
- ce-security-lens-reviewer -- plan adds API endpoints with auth flow
```

### 构建代理列表

始终包含：

- `ce-coherence-reviewer`
- `ce-feasibility-reviewer`

添加已激活的条件角色：

- `ce-product-lens-reviewer`
- `ce-design-lens-reviewer`
- `ce-security-lens-reviewer`
- `ce-scope-guardian-reviewer`
- `ce-adversarial-document-reviewer`

### 派遣

使用 **受限并行** 通过平台的子代理原语（例如 Claude Code 中的 `Agent`，Codex 中的 `spawn_agent`，Pi 通过 `pi-subagents` 扩展的 `subagent`）派遣代理。省略 `mode` 参数，以便使用用户配置的权限设置。遵守当前工具箱的活动子代理限制：排队已选择的审查者，仅派遣工具箱可接受的数量，并在审查者完成后填补空闲槽。将活动代理/线程/并发限制生成错误视为背压，而非审查者失败：保持审查者排队并在槽空闲后重试。仅在成功派遣超时/失败，或派遣因非容量原因失败时才将审查者记录为失败。

每个代理接收基于以下子代理模板构建的提示，并填充这些变量：

| 变量 | 值 |
|------|----|
| `{persona_file}` | Full content of the agent's markdown file |
| `{schema}` | Content of the findings schema included below |
| `{document_type}` | "requirements" or "plan" from Phase 1 classification |
| `{document_path}` | Path to the document |
| `{document_content}` | Full text of the document |
| `{decision_primer}` | Cumulative prior-round decisions in the current session, or an empty `<prior-decisions>` block on round 1. See "Decision primer" below. |

将完整文档传递给每个代理——不要拆分为章节。
### 决策引导

在第 1 轮（没有先前决策）时，将 `{decision_primer}` 设置为：

```
<prior-decisions>
Round 1 — no prior decisions.
</prior-decisions>
```

在第 2 轮及以后（当前交互会话中已有一轮或多轮先前决策）时，累积先前轮次的决策并按以下方式呈现：

```
<prior-decisions>
Round 1 — applied (N entries):
- {section}: "{title}" ({reviewer}, {confidence})
  Evidence: "{evidence_snippet}"

Round 1 — rejected (M entries):
- {section}: "{title}" — Skipped because {reason}
  Evidence: "{evidence_snippet}"
- {section}: "{title}" — Deferred to Open Questions because {reason or "no reason provided"}
  Evidence: "{evidence_snippet}"
- {section}: "{title}" — Acknowledged without applying because {reason or "no suggested_fix — user acknowledged"}
  Evidence: "{evidence_snippet}"

Round 2 — applied (N entries):
...
</prior-decisions>
```

每个条目都包含 `Evidence:` 行，因为综合 R29（被拒发现抑制）和 R30（修复已落地验证）都使用证据子串重叠检查作为其匹配谓词的一部分——没有 primer 中的证据片段，编排器无法计算 `>50%` 重叠测试，必须退回到仅指纹匹配，这会导致被拒发现重新出现或抑制过度。`{evidence_snippet}` 是发现中的第一个证据引用，截断为前约 120 个字符（保留完整单词边界）并转义内部引号。如果发现有多个证据条目，使用第一个；其余保留在运行工件中，不需要用于重叠检查。

在当前会话中跨所有轮次累积。跳过、推迟和确认操作都计为“被拒”以用于抑制——每个都表示用户决定该发现本轮不值得处理（确认是无修复保护变体：用户看到没有 `suggested_fix` 的发现，未明确推迟或跳过，而是记录了确认；在轮到轮抑制方面与跳过语义等价）。已应用的发现保留在已应用列表中，以便下一轮（N+1）角色验证修复已落地（参见 `references/synthesis-and-presentation.md` 中的 R30）。

跨会话持久化不在范围内。对同一文档的 ce-doc-review 的新调用始终以新的第 1 轮开始，并且不携带 primer，即使先前会话已将发现推迟到文档的 Open Questions 部分。

**错误处理：** 如果某个代理失败或超时，继续使用已完成代理的发现。将失败的代理记录在覆盖率部分。不要因单个代理失败而阻塞整个审查。

**调度限制：** 即使在最大（7 个代理）时，也使用受限并行调度。如果工具箱上限低于所选团队规模，则排队其余代理，并在活跃审阅者完成后启动。

## 第 3-5 阶段：综合、呈现与下一步行动

所有调度代理返回后，阅读 `references/synthesis-and-presentation.md` 以了解综合管道（验证、基于锚点的门控、去重、跨角色协议提升、解决矛盾、自动提升、按三层路由并包含 FYI 子节）、`safe_auto` 修复应用、无头信封输出，以及向路由问题的交接。

对于四选项路由问题和逐发现走查（交互模式），阅读 `references/walkthrough.md`。对于最佳判断路由、Append-to-Open-Questions 以及走查 `Auto-resolve with best judgment on the rest` 所使用的批量操作预览，阅读 `references/bulk-preview.md`。在代理调度完成前不要加载这些文件。

---

## 已包含的参考资料

### 子代理模板

@./references/subagent-template.md

### 发现模式

@./references/findings-schema.json
