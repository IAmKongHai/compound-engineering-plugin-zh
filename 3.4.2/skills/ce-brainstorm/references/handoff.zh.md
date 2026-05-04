# 交接

此内容在第4阶段开始时加载——在需求文档编写完成后。

---

#### 4.1 呈现下一步选项

第4阶段菜单的可见选项数量随状态而变化：没有需求文档时隐藏审查和 Proof 选项，未解决的 `Resolve Before Planning` 隐藏 `Plan implementation` 和 `Build it now`，直接进入工作门槛失败时隐藏 `Build it now`。请为当前状态计数可见选项，并相应选择渲染模式：

- **4个或更少可见：**使用平台的阻塞问题工具（Claude Code 中的 `AskUserQuestion` — 如果其模式未加载，先调用 `ToolSearch` 并设置 `select:AskUserQuestion`；Codex 中的 `request_user_input`；Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展））。这是默认选项。
- **5个或更多可见：**在聊天中渲染为编号列表。这是窄选项溢出回退；裁剪会隐藏合法选择（计划、审查、Proof、构建、细化、暂停都是不同的目的地）。包含提示，接受自由文本输入（“请选择一个数字或描述你想要的操作。”），以便编号列表保留阻塞工具的开放性。

永不静默跳过问题。

如果 `Resolve Before Planning` 包含任何项目：

- 默认情况下，立即逐个询问阻塞问题
- 如果用户明确想继续，首先将每个剩余项目转换为明确的决策、假设或 `Deferred to Planning` 问题
- 如果用户选择暂停，则将交接呈现为暂停或阻塞，而非完成
- 在 `Resolve Before Planning` 仍非空时，不提供 `Plan implementation` 或 `Build it now` 选项

在下面的两段前言中，提示“请选择一个数字或描述你想要的操作。”仅在编号列表模式下适用。使用阻塞工具时，省略该行并将其余句子作为问题传递。

**路径格式：**使用绝对路径引用聊天输出文件——相对路径在大多数终端中不会自动链接为可点击。

**当没有阻塞问题时的前言：**

```
头脑风暴完成。

Requirements doc: <absolute path to requirements doc>  # 若未创建文档，请省略此行

你想接下来做什么？（请选择一个数字或描述你想要的操作。）
```

**当阻塞问题仍存在且用户想暂停时的前言：**

```
头脑风暴暂停。计划被阻塞，直到剩余问题得到解决。

Requirements doc: <absolute path to requirements doc>  # 若未创建文档，请省略此行

你想接下来做什么？（请选择一个数字或描述你想要的操作。）
```

仅呈现适用的选项。重新编号，使可见选项连续从1开始。

1. **使用 `ce-plan` 进行实施规划（推荐）** - 转到 `ce-plan` 进行结构化实施规划。仅在 `Resolve Before Planning` 为空时显示。
2. **使用 `ce-doc-review` 对需求文档进行代理审查** - 派遣审查代理检查文档的一致性、可行性、范围以及其他特定角色问题；自动应用安全修复；交互式路由剩余发现。仅在存在需求文档时显示。
3. **在 Proof 中打开 — 与代理一起审查并评论以迭代** - 在 Every 的 Proof 编辑器中打开文档，通过评论与代理迭代，或复制链接与他人共享。仅在存在需求文档时显示。
4. **使用 `ce-work` 立即构建（跳过规划）** - 跳过规划，直接进入 `ce-work`；适用于轻量、明确定义的更改。仅在 `Resolve Before Planning` 为空 **且** 范围轻量、成功标准清晰、范围边界明确且没有重要技术或研究问题（“直接进入工作门槛”）时显示。
5. **更多澄清问题以完善文档** - 通过进一步对话持续细化范围、边缘案例、约束和偏好。始终显示。
6. **暂时完成** - 暂停；需求文档已保存，可稍后恢复。始终显示。

**审查后提示（仅后续回合）：** 如果用户已在本次会话中运行过 `ce-doc-review`，且仍有未解决的 P0/P1 发现，请在菜单旁添加一句提示（例如，“文档审查标记了 2 个 P1 发现，你可能想要处理——请选择“使用 `ce-doc-review` 对需求文档进行代理审查”以再次运行。”）。按标签引用选项，而非编号：当 `Resolve Before Planning` 隐藏 `Plan implementation` 和 `Build it now` 时，菜单会重新编号，硬编码的编号可能导致指向错误的操作。不要添加单独的菜单选项；重用现有的代理审查选项。

#### 4.2 处理所选选项

选择可以是文字选项标签（当用户键入标签或近似短语）或选项编号。将编号与当前渲染的（裁剪后）列表匹配。未匹配任何选项或描述替代操作的自由文本输入应视为澄清——请进行后续询问，而非猜测。

**如果用户选择“使用 `ce-plan` 进行实施规划（推荐）”：**

立即在当前会话中加载 `ce-plan` 技能。若存在需求文档路径，则传递该路径；否则传递已完成头脑风暴决策的简明摘要。不要先打印结束摘要。

**如果用户选择“使用 `ce-doc-review` 对需求文档进行代理审查”：**

加载 `ce-doc-review` 技能，并将需求文档路径作为参数传递。当 ce-doc-review 返回“Review complete”时，返回第4阶段选项并重新渲染菜单（文档可能已更改，因此重新评估 `Resolve Before Planning`、直接进入工作门槛和剩余发现）。如果仍有未解决的 P0/P1 发现，请在菜单上方包含审查后提示。不要立即显示结束摘要。

**如果用户选择“使用 `ce-work` 立即构建（跳过规划）”：**

立即在当前会话中加载 `ce-work` 技能，使用已完成的头脑风暴输出作为上下文。如果存在紧凑的需求文档，请传递其路径。不要先打印结束摘要。

**如果用户选择“更多澄清问题以完善文档”：** 返回第1.3阶段（协作对话），并继续一次一个地向用户提问澄清问题，以进一步细化范围、边缘案例、约束和偏好。持续进行，直至用户满意，然后返回第4阶段。不要立即显示结束摘要。

**如果用户选择“在 Proof 中打开 — 与代理一起审查并评论以迭代”：**

以 HITL-review 模式加载 `ce-proof` 技能，使用：

- **源文件：** `docs/brainstorms/YYYY-MM-DD-<topic>-requirements.md`
- **文档标题：** `Requirements: <topic title>`
- **身份：** `ai:compound-engineering` / `Compound Engineering`
- **推荐下一步：** `ce-plan`（在 ce-proof 技能的最终终端输出中显示）

遵循 ce-proof 技能中的 `references/hitl-review.md`。它上传文档，在 Proof 的 Web UI 中提示用户进行审查，读取每个线程并在线程中回复，按跟踪建议应用已达成的编辑，并在继续时将最终 Markdown 原子性地同步回源文件。

当 ce-proof 技能返回控制时：

- `status: proceeded` 并且 `localSynced: true` → 磁盘上的需求文档现在反映了审查结果。返回第4阶段选项并重新渲染菜单（文档在审查期间可能已大幅更改，因此选项资格可能会变化——重新评估 `Resolve Before Planning`、直接进入工作门槛和残留的 ce-doc-review 发现）。
- `status: proceeded` 并且 `localSynced: false` → 审查版本保存在 Proof 的 `docUrl`，但本地副本已过时。使用 ce-proof 技能的 Pull 工作流提供将 Proof 文档拉取到 `localPath` 的选项。拉取完成（或被拒绝）后重新渲染第4阶段菜单。如果拉取被拒绝，在菜单上方包含一句说明 `<localPath>` 与 Proof 不同步——否则 `Plan implementation` / `Build it now` / `Agent review of requirements doc` 将静默读取预审查副本（ce-doc-review 将分析过时内容，规划或工作将跳过用户在 Proof 中的编辑）。
- `status: done_for_now` → 如果用户在离开前在 Proof 中编辑，磁盘上的文档可能已过时。提供将 Proof 文档拉取到 `localPath` 的选项，以保持本地需求文件同步，然后返回第4阶段选项。如果拉取被拒绝，在菜单上方包含过时本地说明。`done_for_now` 表示用户在未同步的情况下停止了 HITL 循环——并不意味着他们结束了整个头脑风暴；他们可能仍想规划实施、运行代理审查或继续完善文档。
- `status: aborted` → 回退到第4阶段选项，且不做更改。

如果初始上传失败（网络错误、Proof API 下线），短暂等待后重试一次。如果仍失败，告知用户上传未成功并简要说明原因，然后返回第4阶段选项——不要让他们困惑为什么该选项无效。

**如果用户选择“暂时完成”：** 显示结束摘要（见 4.3）并结束本轮。
#### 4.3 Closing Summary

仅在工作流的本次运行结束或交接时使用结束总结，而不是在返回到第4阶段选项时使用。

完成并准备好规划时，显示：

```text
Brainstorm complete!

Requirements doc: docs/brainstorms/YYYY-MM-DD-<topic>-requirements.md  # if one was created

Key decisions:
- [Decision 1]
- [Decision 2]

Recommended next step: `ce-plan`
```

如果用户暂停且 `Resolve Before Planning` 仍然填充，显示：

```text
Brainstorm paused.

Requirements doc: docs/brainstorms/YYYY-MM-DD-<topic>-requirements.md  # if one was created

Planning is blocked by:
- [Blocking question 1]
- [Blocking question 2]

Resume with `ce-brainstorm` when ready to resolve these before planning.
```
