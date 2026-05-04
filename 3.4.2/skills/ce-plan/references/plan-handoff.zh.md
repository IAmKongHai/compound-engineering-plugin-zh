# 计划交接

此文件包含计划编写后指令：文档审查、生成后选项和问题创建。在计划文件已编写并完成置信度检查（5.3.1-5.3.7）后加载此文件。

## 5.3.8 文档审查

在置信度检查（以及任何深化）之后，在计划文件上运行 `ce-doc-review` 技能。将计划路径作为参数传递。当达到此步骤时，它是强制性的——不要因为置信度检查已运行而跳过。两个工具捕获不同类别的问题。

置信度检查和 ce-doc-review 是互补的：

- 置信度检查加强了理由、顺序、风险处理和基础
- 文档审查检查连贯性、可行性、范围对齐，并揭示角色特定问题

如果 ce-doc-review 返回了已自动应用的发现，在呈现交接选项时简要说明它们。如果出现了残留的 P0/P1 发现，请提及它们，以便用户决定在继续之前是否处理。

当 ce-doc-review 返回“Review complete”时，继续进行最终检查。

**管道模式：**如果从自动化工作流（如 LFG）或任何 `disable-model-invocation` 上下文调用，使用 `mode:headless` 和计划路径运行 `ce-doc-review`。无头模式会静默应用自动修复，并返回结构化发现而不提示交互。处理任何 P0/P1 发现后再将控制权返回给调用者。

## 5.3.9 最终检查与清理

在继续生成后选项之前：

- 确认计划在特定方面更强，而不仅仅更长
- 确认规划边界保持完整
- 确认在存在原始文档时，原始决策已被保留

如果使用了基于工件的模式：

- 在计划安全更新后清理临时草稿目录
- 如果在当前平台上无法进行清理，请注明工件留下的位置

## 5.4 生成后选项

**管道模式：**如果从自动化工作流（如 LFG）或任何 `disable-model-invocation` 上下文调用，跳过下面的交互式菜单并立即将控制权返回给调用者。计划文件已写入，置信度检查已运行，ce-doc-review 也已运行——调用者（例如 lfg）决定下一步。

在文档审查完成后，使用平台的阻塞式问题工具呈现选项：Claude Code 中的 `AskUserQuestion`（如果其模式未加载，先调用 `ToolSearch` 并 `select:AskUserQuestion`），Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展）。仅在工具包中不存在阻塞工具或调用错误（例如 Codex 编辑模式）时才回退到聊天中的编号选项——不是因为需要加载模式。永不静默跳过问题。

**路径格式：**使用绝对路径引用聊天输出文件——相对路径在大多数终端中不会自动链接为可点击。

**问题：**“计划已准备好，位于 `<绝对路径到计划>`。您接下来想做什么？”

**选项：**

1. **开始 `/ce-work`**（推荐）- 在当前会话中开始实施此计划
2. **创建问题** - 在您配置的 issue 跟踪器（GitHub 或 Linear）中从此计划创建一个跟踪问题
3. **在 Proof（网络应用）中打开 — 与代理一起审阅并评论以迭代** - 在 Every 的 Proof 编辑器中打开文档，通过评论与代理迭代，或复制链接与他人共享
4. **暂时完成** - 暂停；计划文件已保存，可稍后恢复

**在上下文中表面额外的文档审查，而不是作为菜单固定项：**当先前的文档审查通过发现用户未处理的残留 P0/P1 发现时，在菜单旁边提及它们，并以散文形式提供另一轮审查（例如，“文档审查标记了 2 个 P1 发现，您可能想要处理——在选择之前我是否要再运行一次审查？”）。不要将其添加到选项列表中。

根据选择（每个选项的基本路由也在 SKILL.md 中内联说明，因此即使此参考未加载也不会被遗漏；下面的详细子流程是此参考仍然存在的原因）：

- **开始 `/ce-work`** -> 通过平台的技能调用原语（Claude Code 中的 `Skill`，Codex 中的 `Skill`，Gemini/Pi 上的等价物）调用 `ce-work` 技能，传递计划路径作为技能参数。不要仅仅告诉用户输入 `/ce-work`——立即触发调用，使计划在此会话中执行。
- **创建问题** -> 按照下面的“问题创建”部分进行
- **在 Proof（网络应用）中打开 — 与代理一起审阅并评论以迭代** -> 在 HITL-review 模式下加载 `ce-proof` 技能，使用：
  - source file: `docs/plans/<plan_filename>.md`
  - doc title: `Plan: <plan title from frontmatter>`
  - identity: `ai:compound-engineering` / `Compound Engineering`
  - recommended next step: `/ce-work`（在 ce-proof 技能的最终终端输出中显示）
  
遵循 ce-proof 技能中的 `references/hitl-review.md`。它上传计划，在 Proof 的 Web UI 中提示用户审阅，读取每个线程并在线程中回复，按约定的编辑作为跟踪建议应用，并在继续时将最终 Markdown 原子性地同步回计划文件。

当 ce-proof 技能返回时：

- `status: proceeded` 并且 `localSynced: true` -> 磁盘上的计划现在反映了审查结果。在重新渲染菜单之前，在更新后的计划上重新运行 `ce-doc-review`——HITL 可能会实质性地重写计划正文，因此先前的 ce-doc-review 通过不再涵盖当前文件，5.3.8 需要在提供任何交接选项之前进行审查。然后返回生成后选项，附带刷新后的残留发现。
- `status: proceeded` 并且 `localSynced: false` -> 审查版本存在于 Proof 的 `docUrl`，但本地副本已过时。使用 ce-proof 技能的 Pull 工作流提供将 Proof 文档拉取到 `localPath` 的选项。如果拉取成功，在重新渲染选项之前在拉取的文件上重新运行 `ce-doc-review`（同 5.3.8 理由——本地计划已被拉取实质性更新）。如果拉取被拒绝，在菜单上方包含一行说明 `<localPath>` 与 Proof 不同步——否则 `Start /ce-work` 或 `Create Issue` 将静默使用预审查副本。
- `status: done_for_now` -> 如果用户在离开前在 Proof 中编辑，磁盘上的计划可能已过时。提供将 Proof 文档拉取到 `localPath` 的选项，以保持本地计划文件同步。如果拉取成功，在重新渲染选项之前在拉取的文件上重新运行 `ce-doc-review`（同 5.38 理由）。如果拉取被拒绝，在菜单上方包含过时本地说明。`done_for_now` 表示用户停止了 HITL 循环——并不意味着他们结束了整个计划会话；他们仍可能想开始工作或创建问题。
- `status: aborted` -> 回退到不做更改的选项。

如果初始上传失败（网络错误、Proof API 下线），短暂等待后重试一次。如果仍失败，告诉用户上传未成功并简要说明原因，然后返回选项——不要让他们困惑为什么选项无效。

**暂时完成** -> 显示简短确认计划文件已保存并结束回合。除非得到明确的进一步用户提示，否则不要开始后续工作。

**如果用户请求另一轮文档审查**（无论是来自 P0/P1 发现仍然存在的上下文提示，还是自由形式请求）-> 使用计划路径加载 `ce-doc-review` 技能进行另一轮，然后返回选项

**其他** -> 接受自由文本修订并返回选项

## 问题创建

当用户选择“创建问题”时，检测他们的项目跟踪器：

1. 在仓库根目录读取 `AGENTS.md`（或 `CLAUDE.md` 以兼容）并查找 `project_tracker: github` 或 `project_tracker: linear`。
2. 如果 `project_tracker: github`：

   ```bash
   gh issue create --title "<type>: <title>" --body-file <plan_path>
   ```

3. 如果 `project_tracker: linear`：

   ```bash
   linear issue create --title "<title>" --description "$(cat <plan_path>)"
   ```

4. 如果未配置跟踪器，请使用平台的阻塞式问题工具询问用户他们使用的跟踪器：Claude Code 中的 `AskUserQuestion`（如果其模式未加载，先调用 `ToolSearch` 并 `select:AskUserQuestion`），Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展）。仅在工具包中不存在阻塞工具或调用错误（例如 Codex 编辑模式）时才回退到聊天询问——不是因为需要加载模式。永不静默跳过。选项：`GitHub`、`Linear`、`Skip`。然后：

   - 按上述所选跟踪器的命令进行
   - 提供通过在 `AGENTS.md` 中添加 `project_tracker: <value>` 来持久化选择，其中 `<value>` 是小写跟踪器键（`github` 或 `linear`）——不是显示标签——以便未来运行匹配步骤 1 中的检测器并跳过此提示
   - 如果 `Skip`，返回选项而不创建问题

5. 如果检测到的跟踪器 CLI 未安装或未认证，显示清晰错误（例如，“`gh` CLI 未找到 — 安装它或手动创建问题”）并返回选项。

问题创建后：

- 显示问题 URL
- 使用平台的阻塞式问题工具询问是否继续到 `/ce-work`
