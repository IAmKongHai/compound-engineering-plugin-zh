# 批量操作预览

此参考文档定义了交互模式在执行文件票据路由选项（选项 C）之前显示的紧凑计划预览。预览为用户提供单屏视图，展示代理即将执行的操作，并提供两个选项：Proceed（继续）或 Cancel（取消）。

仅适用于交互模式。仅适用于选项 C。

最佳判断路径（路由选项 B 以及演练中的 `Auto-resolve with best judgment on the rest`）**不**使用批量预览。最佳判断路径会立即派发修复程序，并在运行后通过问题展示失败情况，参见 `SKILL.md` 第 2 步交互模式中的 `(B)` 处理程序。提交票据是唯一受益于预览的批量操作，因为提交会产生持久的外部状态，撤销成本高——在未提交的编辑上应用本地修复则不需要预览。

## 当预览触发

调用点：

- **路由选项 C（顶层文件票据）** — 在用户选择 `File a [TRACKER] ticket per finding without applying fixes` 后，但在任何票据提交之前。作用域：所有待处理的 `gated_auto` / `manual` 发现。每个发现都会出现在 `Filing [TRACKER] tickets (N):` 下，无论代理的自然推荐为何，因为选项 C 是批量延迟。

用户通过 `Proceed` 确认，或通过 `Cancel` 退出。预览中不做逐项决策——逐项决策是演练（选项 A）的职责。

## 预览结构

预览按代理打算执行的操作分组。仅当桶非空时才出现桶标题。

```markdown
<Path label> — <scope summary>[ (tracker: <name>)]:

应用 (N):
  [P0] <file>:<line> — <one-line plain-English summary>
  [P1] <file>:<line> — <one-line plain-English summary>

提交 [TRACKER] 票据 (N):
  [P2] <file>:<line> — <one-line plain-English summary>

跳过 (N):
  [P2] <file>:<line> — <one-line plain-English summary>

确认 (N):
  [P3] <file>:<line> — <one-line plain-English summary>
```

工作示例，针对路由选项 C（文件票据）：

```markdown
文件计划 — 8 个发现作为 Linear 票据：

提交 Linear 票据 (8):
  [P0] orders_controller.rb:42 — 缺少订单查询的所有权保护
  [P1] webhook_handler.rb:120 — Webhook 中未处理的错误被吞掉
  [P2] user_serializer.rb:14 — 序列化响应中泄露 internal_id
  [P2] billing_service.rb:230 — 退款批处理出现 N+1
  [P2] session_helper.rb:12 — 会话重置行为不明确
  [P2] report_worker.rb:55 — 高负载下工作器超时
  [P3] string_utils.rb:8 — 模糊的助手名称
  [P3] readme.md:14 — 文档缺失
```

## 作用域摘要措辞

- **路由选项 C（顶层文件票据）**：标题为 `文件计划 — N 个发现作为 [TRACKER] 票据：`。每个发现都落在 `Filing [TRACKER] tickets (N):` 桶中。选项 C 是批量延迟——预览中不渲染 Apply / Skip / Acknowledge 桶，因为所有发现都在提交。

当检测到的跟踪器低置信度或通用（参见 `tracker-defer.md`）时，标题中的 `(tracker: <name>)` 注释被省略，`Filing [TRACKER] tickets` 桶标题使用通用形式（`Filing tickets (N):`）。

## 每个发现行格式

每行使用计划中框架质量条的压缩形式（R22-R25 — 先观察行为，除非需要定位，否则不包含函数/变量名）。单行摘要取自 persona 生成的 `why_it_matters`，取第一句话（如果第一句话过长以适应预览宽度，则紧凑地改写以适配）。

- **形状：** `[<severity>] <file>:<line> — <one-line summary>`
- **宽度目标：** 保持行宽约 80 列，以便预览在窄终端中清晰渲染。必要时使用省略号截断。
- **不在行内包含函数/变量名**，除非读者需要它们来定位问题。
- **建议桶措辞：** `Acknowledging (N):` 桶以一句话描述建议内容。没有“修复”短语——建议发现没有具体修复。

当发现没有可用的 `why_it_matters`（例如，Unit 2 的模板升级尚未完全传播到 persona 运行，或工件文件不可读）时，直接使用发现的标题。若同一运行中影响多项发现，请注意完成报告的 Coverage 部分出现的缺口。

## 问题与选项

预览正文渲染后，使用平台的阻塞式提问工具询问用户（Claude Code 中为 `AskUserQuestion`，Codex 中为 `request_user_input`，Gemini 中为 `ask_user`，Pi 中为 `ask_user`（需要 `pi-ask-user` 扩展））。在 Claude Code 中，工具应已从交互模式预加载步骤加载——如果没有，请立即调用 `ToolSearch` 并查询 `select:AskUserQuestion`。以下文本回退仅在工具包确实缺失阻塞工具时适用——`ToolSearch` 无匹配、工具调用显式失败，或运行时模式未公开它（例如 Codex 编辑模式缺少 `request_user_input`）。待定模式加载不是回退触发器。永不静默跳过提问。

提示：`代理即将提交上述票据。继续？`

选项（恰好两个）：

- `Proceed` — 提交预览中的每张票据
- `Cancel` — 什么也不做，返回路由问题

仅当 `ToolSearch` 明确返回无匹配或工具调用错误——或在没有阻塞提问工具的平台上——才回退到呈现编号选项并等待用户下一次回复。

## 取消语义

`Cancel` 将用户返回到路由问题（`SKILL.md` 第 2 步交互模式中的四选项菜单）。不提交任何票据；不记录任何状态。会话的缓存跟踪器检测元组保持不变。

## 继续语义

当用户选择 `Proceed` 时，预览中的每个发现都会通过 `references/tracker-defer.md` 进行票据创建。不应用任何修复。所有票据提交（或失败）后，输出统一的完成报告（参见 `references/walkthrough.md`）。

`Proceed` 期间出现失败（例如，在批量延迟期间某个发现的票据创建失败）时，遵循 `tracker-defer.md` 中定义的失败路径——在行内显示失败并提供 Retry / Fallback / Skip，继续执行计划其余部分，并在完成报告的失败部分捕获该失败。

## 边缘情况

- **N=1 预览（仅一个发现在作用域内）：** 预览仍以单行桶呈现。`Proceed` / `Cancel` 仍适用。
- **无可用跟踪器：** 上游不提供选项 C（参见 `tracker-defer.md` 无 sink 处理）。因此，当 `any_sink_available` 为 false 时，批量预览从未被调用。
