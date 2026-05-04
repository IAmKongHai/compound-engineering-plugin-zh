# 跟踪器检测与延迟执行

此参考文档说明了 Defer 操作如何在项目的跟踪器中创建工单。它在 `SKILL.md` 中被加载，当交互模式的路由问题需要决定是否提供选项 C（创建工单）、当走查的 Defer 选项执行时，以及当显示选项 C 的批量预览时。它也被自主调用者（例如 `lfg`）加载，这些调用者需要在没有用户提示的情况下提交剩余的可操作发现——请参阅下面的执行模式。

## 执行模式

Tracker-defer 有两种执行模式。调用者选择其中一种；检测、回退链和工单组成是共享的。

### 交互模式（默认）

`ce-code-review` 交互模式的路由问题、走查 Defer 操作以及批量预览选项 C 所使用。所有面向用户的提示都会触发：

- 会话中的第一次 Defer 使用通用（非命名）标签来确认实际的跟踪器选择。
- 执行失败时提示重试 / 回退到下一个 sink / 转为跳过。
- 路由问题中的标签反映 `named_sink_available`（命名跟踪器）与回退通用标签。

### 非交互模式

由像 `lfg` 这样的自主调用者使用，必须不提示。所有阻塞性问题都被跳过；回退链按顺序静默执行。行为：

- 第一次通用标签 Defer 不会确认；直接进行。
- 执行失败时自动回退到下一个层级而不提示。记录失败。
- 当链条耗尽（所有层级失败或没有可用 sink）时，将发现返回到 `no_sink` 桶，以便调用者将其路由到其他表面（例如，将其内联到 PR 描述中）。
- 返回结构化结果：`{ filed: [{ finding_id, tracker, url }], failed: [{ finding_id, tracker, reason }], no_sink: [{ finding_id, title, severity, file, line }] }`。

调用者决定如何向用户展示结果。非交互模式将“无可用 sink”视为数据产生结果，而不是提示触发器。

## 检测

代理从任何明显的文档中确定项目的跟踪器。主要来源：仓库根目录及相关子目录下的 `CLAUDE.md` 和 `AGENTS.md`。补充信号（当主要文档不明确时）：`CONTRIBUTING.md`、`README.md`、`.github/` 下的 PR 模板、仓库中可见的跟踪器 URL。

跟踪器可以通过 MCP 工具（例如 Linear MCP 服务器）、CLI（例如 `gh`）或直接 API 提供。所有方式都可接受。检测输出是一个包含两个可用性标志的元组——一个专门针对命名跟踪器（在交互模式中驱动标签置信度），另一个针对完整回退链（决定是否提供 Defer）：

```
{ tracker_name, confidence, named_sink_available, any_sink_available }
```

其中：

- `tracker_name` — 可读名称（“Linear”、“GitHub Issues”、“Jira”），或在检测无法识别特定跟踪器时为 `null`
- `confidence` — 当跟踪器在文档中明确命名（或通过链接到特定项目/工作区的 URL）且无疑是项目的官方跟踪器时为 `high`；当信号薄弱、冲突或仅暗示时为 `low`
- `named_sink_available` — 仅当代理能够实际调用检测到的跟踪器（MCP 工具已加载、CLI 已认证或 API 凭证已在环境中）时为 `true`；当跟踪器已记录但没有工具可访问，或根本未找到跟踪器时为 `false`。此标志驱动标签置信度：内联跟踪器命名需要此值为 `true`。
- `any_sink_available` — 当回退链中的任何层级（命名跟踪器或通过 `gh` 的 GitHub Issues）在本次会话中可调用时为 `true`。此标志决定交互模式中是否提供 Defer，并决定非交互模式中的 `no_sink` 桶。

检测基于推理。不要维护文件读取的枚举清单。阅读明显来源并形成自信结论；当明显来源无法解决时，标签回退为通用措辞，代理在执行前（仅交互模式）与用户确认。

## 探测时机与缓存

可用性探测 **每个会话最多运行一次**，且仅在 Defer 执行即将发生时运行。绝不在评审开始时进行推测性探测，绝不针对每一次 Defer 或每一次走查发现进行探测。缓存的元组在同一次运行中的每个 Defer 操作中重复使用。

典型探测序列：

1. 读取 `CLAUDE.md` / `AGENTS.md` 中的跟踪器引用。如果未找到任何内容，设置 `tracker_name = null`，`confidence = low`。
2. **探测已找到的命名跟踪器。** 对于 GitHub Issues，运行 `gh auth status` 和 `gh repo view --json hasIssuesEnabled`。对于 Linear 或其他 MCP 支持的跟踪器，验证相关 MCP 工具已加载并可响应。对于 API 支持的跟踪器，验证环境中的凭证。根据探测结果设置 `named_sink_available`。
3. **探测 GitHub Issues 回退以计算 `any_sink_available`。** 即使已找到并探测到命名跟踪器，`gh` 对 `no_sink` 桶决策仍然重要，以便在没有记录跟踪器但 `gh` 可用的运行中仍提供 Defer。
   - 如果 `named_sink_available = true`：`any_sink_available = true`（不需要进一步探测）。
   - 否则，通过 `gh auth status` + `gh repo view --json hasIssuesEnabled` 探测 GitHub Issues（如果在步骤 2 已探测则跳过）。如果可用，`any_sink_available = true`。
   - 否则，`any_sink_available = false`。

当交互模式的路由问题完全被跳过（R2 零发现情况）时，不会运行任何探测。当缓存的元组在整个会话中重复使用时，来自会话首次探测的任何 `named_sink_available = true` 将保持缓存——不要针对每一次 Defer 重新探测。

## 标签逻辑（交互模式）

- 当 `confidence = high` 且 `named_sink_available = true` 时，路由问题的选项 C 以及走查的每发现 Defer 选项都将完整包含跟踪器名称。例如：`File a Linear ticket per finding`、`Defer — file a Linear ticket`。
- 当 `any_sink_available = true` 但 `confidence = low` 或 `named_sink_available = false`（回退层级正在工作）时：标签使用通用措辞——`File an issue per finding`、`Defer — file a ticket`。在执行会话中的第一次 Defer 之前，代理使用平台的阻塞式问题工具与用户确认实际的跟踪器选择。
- 当 `any_sink_available = false` 时：路由问题中省略选项 C，走查每发现选项中省略选项 B（Defer），并在路由问题的提示中向用户说明原因。

非交互模式完全跳过标签决策——它对检测到的 sink 静默操作。

## 回退链

当命名跟踪器不可用或未命名跟踪器时，按以下顺序回退。优先使用项目检测到的跟踪器；仅在未找到命名跟踪器或命名跟踪器不可达时使用 `gh`。

1. **命名跟踪器**（代理可直接调用的 MCP 工具、CLI 或 API，已在上文检测中识别）
2. **通过 `gh` 的 GitHub Issues** — 当 `gh auth status` 成功且当前仓库已启用 Issues（`gh repo view --json hasIssuesEnabled` 返回 `true`）时
3. **无 sink** — 发现保留在评审报告的 residual-work 部分（交互模式）或返回到 `no_sink` 桶供调用者路由（非交互模式）。代理不会通过临时表面重新显示它们。

此前该链包含第三个会话内回退层级。该层级已被移除，因为会话内任务在会话结束后不再存在，因而不符合 Defer 操作的“持久提交”意图。当不存在持久跟踪器时，正确的行为是将发现保留在报告中（交互模式）或返回给调用者（非交互模式）。

## 工单组成

每个 Defer 操作都会创建一个包含以下内容的工单，内容根据跟踪器的功能进行调整：

- **标题：** 合并发现的 `title`（最多 10 个单词）。

- **正文：**
  - 纯英文问题陈述——从贡献者审阅者的工件文件 `/tmp/compound-engineering/ce-code-review/<run-id>/{reviewer}.json` 中读取 persona 生成的 `why_it_matters`，使用相同的 `file + line_bucket(line, +/-3) + normalize(title)` 匹配无头模式所用（参见 SKILL.md Stage 6 详细增强）。如果没有工件匹配，则回退到合并发现的 `title`、`severity`、`file` 和 `suggested_fix`（如存在）——这些字段在 merge-tier 紧凑返回中保证存在。
  - 建议修复（如发现的 `suggested_fix` 中存在）。
  - 证据（来自审阅者工件的直接引用）。
  - 元数据块：`Severity: <level>`、`Confidence: <score>`、`Reviewer(s): <list>`、`Finding ID: <fingerprint>`。

- **标签**（当跟踪器支持标签时）：严重性标签（`P0`、`P1`、`P2`、`P3`）以及（当跟踪器约定支持时）来源于审阅者名称的类别标签。

- **长度限制：** 当组合正文超过跟踪器的正文长度限制时，用 `... (continued in ce-code-review run artifact: /tmp/compound-engineering/ce-code-review/<run-id>/)` 截断，并在截断正文和元数据块中包含 `finding_id`，以便可发现该工件。

`finding_id` 是一个稳定的指纹，按 `normalize(file) + line_bucket(line, +/-3) + normalize(title)` 组合而成——与合并管道使用的相同指纹。
## 失败路径

当票据创建在执行时失败（API 错误、会话中途授权失效、速率限制、格式错误的请求体被拒绝、4xx/5xx 响应）：

**交互模式：** 以内联方式呈现失败，并使用平台的阻塞式提问工具询问用户。

Stem:
> Defer failed: <tracker name> returned <error summary>. How should the agent handle this finding?

Options:
- `Retry on <tracker>` — 重新尝试同一追踪器一次（适用于瞬时错误）
- `Fall back to next sink` — 将此 Defer 移至回退链中的下一层（例如，从 Linear 回退到 GitHub Issues）
- `Convert to Skip — record the failure` — 放弃此 Defer，在完成报告的失败部分记录该失败，并继续走访或批量流程

**非交互模式：** 不提示。自动回退到下一层。如果每一层都失败，将该发现记录在结构化返回的 `failed` 桶中并继续。如果链条耗尽且从未有可用 sink，发现最终进入 `no_sink` 桶。

当高置信度的命名追踪器在执行时失败，缓存的 `named_sink_available` 在整个会话中被设为 `false`。后续的 Defer 操作将直接回退到下一层，而不会重试已确认失效的 sink。`any_sink_available` 仅在所有层都已确认失效时才降为 `false` —— 通过 `gh` 成功的 Linear 调用仍保持 `any_sink_available = true`。

仅当 `ToolSearch` 明确返回无匹配或工具调用错误——或在缺少阻塞式提问工具的平台上——才回退到编号选项并等待用户回复（仅交互模式）。

---

## 每个追踪器的行为

执行时每个追踪器的具体行为。代理可以通过适当的接口（MCP、CLI 或 API）调用这些操作——选择取决于当前环境中可用的接口。

| Tracker | Interface | Invocation sketch | Body format | Labels |
|---------|-----------|-------------------|-------------|--------|
| Linear | MCP (preferred) or API | 在文档中标识的项目/工作区创建 issue；如果 MCP 工具公开了用户上下文，则分配给报告者 | Markdown | 若 MCP 暴露 Severity priority 字段，则使用该字段；否则在正文中包含 severity |
| GitHub Issues | `gh issue create` | Repo 默认使用当前仓库。若存在标签，使用 `--label` 指定 severity 标签；若仓库无标签 fixture，省略 `--label`。首次失败时回退到无标签 issue。 | Markdown | `--label P0` / `--label P1` / 等（当标签存在时） |
| Jira | MCP or API | 在文档中标识的项目创建 issue；Jira 的 markdown 方言与 GitHub 不同——当 MCP 未处理 markdown 转换时，在正文中使用纯文本 | 当 MCP 未处理 markdown 时使用纯文本 | Severity priority 字段 |
| No sink available | — | 交互式：省略 Defer 选项，发现保留在报告的 residual-work 部分。非交互式：发现返回 `no_sink` 桶供调用方路由。 | — | — |

在不确定时，优先选择“带显式用户提示地丢弃”而不是“悄无声息地通过并祈祷”。一个产生无持久化产物且无用户信息的 Defer 就是数据丢失。

---

## 跨平台说明

问题工具的名称因平台而异。在交互模式下，使用平台的阻塞式提问工具（Claude Code 中的 `AskUserQuestion`，Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展））。在 Claude Code 中，工具应已从交互模式预加载步骤加载——如果没有，立即调用 `ToolSearch` 并使用查询 `select:AskUserQuestion`。仅当运行环境真正缺少阻塞工具时才在聊天中回退到编号选项——`ToolSearch` 返回无匹配、工具调用显式失败或运行时模式未公开该工具（…）。待定的模式加载不是回退触发器 … .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. ....
