---
name: lfg
description: 完整的自主工程工作流程
argument-hint: "[功能描述]"
disable-model-invocation: true
---

CRITICAL: 您必须按顺序执行下面的每一步。不要跳过任何必需的步骤。不要提前进行编码或实现。计划阶段（步骤1）必须在任何工作开始之前完成并验证。违反此顺序会导致错误输出。

在调用下面引用的任何技能时，请根据主机平台提供的 available-skills 列表解析其名称，并使用确切的条目。有些平台在插件命名空间下列出技能（例如 `compound-engineering:ce-plan`）；其他平台列出裸名称。调用不在列表中的短形式猜测会失败——在调用技能/任务工具之前，请始终逐字匹配列表中的条目。

1. 调用 `ce-plan` 技能，参数为 `$ARGUMENTS`。

   GATE: 停止。若 ce-plan 报告任务为非软件且无法在流水线模式下处理，则停止流水线并告知用户 LFG 需要软件任务。否则，验证 `ce-plan` 工作流是否在 `docs/plans/` 生成了计划文件。若未创建计划文件，请再次使用 `$ARGUMENTS` 调用 `ce-plan`。在存在书面计划之前，请勿继续到步骤2。**记录计划文件路径**——它将在步骤3传递给 ce-code-review。

2. 调用 `ce-work` 技能。

   GATE: 停止。验证已执行实现工作——文件已创建或修改，超出计划范围。若未进行任何代码更改，请勿继续到步骤3。

3. 调用 `ce-code-review` 技能，参数为 `mode:autofix plan:<step-1 的计划文件路径>`。

   传递步骤1的计划文件路径，以便 ce-code-review 能验证需求完整性。阅读技能发出的残余可执行工作摘要。

4. **持久化审查自动修复**（步骤3后、残余交接前必需）

   检查 `git status --short`。若 `ce-code-review mode:autofix` 更改了文件，只暂存这些审查修复文件，使用 `fix(review): apply autofix feedback` 提交，然后在继续之前推送当前分支。若存在上游，执行 `git push`。若无上游，动态解析可写远程：优先使用 `origin`（若存在），否则使用 `git remote` 并选择第一个已配置的远程。然后执行 `git push --set-upstream <remote> HEAD`。在审查自动修复编辑仅保留在工作树时，请勿继续到步骤5、运行浏览器测试或输出 DONE。若无文件更改，请明确说明没有审查自动修复需要持久化。

5. **自主残余交接**（仅当步骤3报告一个或多个残余 `downstream-resolver` 发现时；若报告 `Residual actionable work: none.` 则跳过）

   不要提示用户。此步骤遵循自动驾驶协议：残余必须在 DONE 之前变为持久化，但代理永不停止询问。

   1. 在 **非交互模式** 下加载 `references/tracker-defer.md`。将步骤3摘要中的残余可执行发现（或摘要被截断时的运行工件）传递进去。
   2. 收集结构化返回：`{ filed: [...], failed: [...], no_sink: [...] }`。
   3. 根据结构化返回生成 `## Residual Review Findings` Markdown 段落：
      - 对于 `filed` 中的每个项目：列出严重性、文件:行、标题，以及指向跟踪器工单 URL 的链接。
      - 对于 `failed` 中的每个项目：列出严重性、文件:行、标题，以及失败原因（例如 `Defer failed: gh returned 401 — tracker unavailable`）。
      - 对于 `no_sink` 中的每个项目：列出严重性、文件:行，并将标题原样内联，以便 PR 正文或回退文件成为持久记录。
   4. 在不提示的情况下检测当前分支的开放 PR：

      ```bash
      gh pr view --json number,url,body,state
      ```

   5. 若存在开放 PR，直接使用 `gh` 更新；不要加载任何基于确认的 PR 更新技能。将 `## Residual Review Findings` 段落追加或替换到当前 PR 正文中，写入新正文至 OS 临时文件，然后运行：

      ```bash
      gh pr edit PR_NUMBER --body-file BODY_FILE
      ```

   6. 若不存在开放 PR，在 `docs/residual-review-findings/<branch-or-head-sha>.md` 创建一个跟踪回退文件，内容为生成的段落和源 PR 审查运行上下文。仅暂存该文件，使用 `docs(review): record residual review findings` 提交，然后推送当前分支。若存在上游，执行 `git push`。若无上游，动态解析可写远程：优先使用 `origin`（若存在），否则使用 `git remote` 并选择第一个已配置的远程。然后执行 `git push --set-upstream <remote> HEAD`。这就是持久化无 PR 的存储。除非已更新现有 PR 正文或已推送回退文件提交，否则不要输出 DONE。若两条路径均失败，停止并报告失败的命令；不要悄悄继续。

   一旦残余已持久化记录，永不因跟踪器提交失败而阻塞 DONE。`no_sink` 结果仅在发现已存在于 PR 正文或已推送的回退文件中时才算成功。

6. 调用 `ce-test-browser` 技能，参数为 `mode:pipeline`。

7. 调用 `ce-commit-push-pr` 技能。

   该技能提交任何剩余更改，推送分支，并打开拉取请求。如果步骤5已打开 PR（使用 `gh pr view --json number,url,state 2>/dev/null` 检查），则跳过 PR 创建，但仍提交并推送任何未提交的更改。

8. 完成后输出 `<promise>DONE</promise>`。

现在从步骤1开始。请记住：先规划，然后执行。永不跳过规划。
