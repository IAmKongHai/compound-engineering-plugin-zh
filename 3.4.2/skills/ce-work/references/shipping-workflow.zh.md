# 交付工作流

本文件包含交付工作流（第3-4阶段）。当所有第2阶段任务完成并且执行过渡到质量检查时加载。

## 第3阶段：质量检查

1. **运行核心质量检查**

   始终在提交前运行：

   ```bash
   # 运行完整测试套件（使用项目的测试命令）
   # 示例：bin/rails test, npm test, pytest, go test 等

   # 运行 lint（参照 AGENTS.md）
   # 在推送到远程之前使用 linting-agent
   ```

2. **简化**（仅 Claude Code；当更改行数 >=30 时必需）

   在代码审查之前，使用 `/simplify` 技能对更改进行简化，以合并重复模式、删除死代码并改进重用。若差异仅为机械性（格式化、依赖升级、lint 修复、生成的工件），则跳过——此类情况简化无实质收益。

   在其他 harness 上，直接进入代码审查。

3. **代码审查**（必需）

   每一次更改在交付前都必须经过审查。默认使用 Tier 1，只有在出现具体信号时才升级到 Tier 2。Tier 2 在时间和令牌上成本更高——仅在信号证明其必要时才承担该成本，而非默认。

   **Tier 1 – harness 原生代码审查（默认）。** 运行内置的代码审查命令或技能（例如 Claude Code 中的 `/review`）。在最终验证之前，逐行处理阻塞和建议的发现。跳过残余工作门。若当前 harness 没有内置代码审查命令或技能，则升级到 Tier 2——Tier 1 无法运行，且“每一次更改都必须审查”仍然适用。

   **Tier 2 – `ce-code-review`（升级）。** 调用 `ce-code-review` 技能，使用 `mode:autofix`，并在已知时传入 `plan:<path>`。随后进入残余工作门。

   当以下任一条件满足时升级到 Tier 2：

   - **触及敏感表面。** 差异修改了以下任意内容：身份验证或授权、支付或计费、数据迁移或回填、密码学或秘密处理、安全相关配置、公共 API 或库合同，或依赖清单。
   - **大型且分散的更改。** 差异超过 >=400 行 **且** 涉及超过 3 个目录或 2 个不同子系统。单独满足任一条件为软信号；两者同时满足为升级触发。
   - **非常大的更改。** 差异超过 >=1,000 行，无论是否分散。
   - **计划或任务明确要求。** 计划、起始任务或其他范围内的指令要求进行完整/深入/彻底的代码审查。

   若更改小、集中且不涉及敏感表面列表，Tier 1 足够——不要出于“安全”考虑而升级。

4. **残余工作门**（当 Tier 2 运行时必需）

   在 Tier 2 代码审查完成后，检查其返回的残余可操作工作摘要（或直接读取运行工件，如果摘要未发出）。若存在一个或多个残余 `downstream-resolver` 发现，除非用户决定如何处理，否则不要继续进行最终验证。

   使用平台的阻塞问题工具向用户提问（Claude Code 中的 `AskUserQuestion`，预加载 `ToolSearch select:AskUserQuestion` 如有需要；Codex 中的 `request_user_input`；Gemini 中的 `ask_user`；Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展））。仅在 harness 真正缺少阻塞工具时才回退到聊天中的编号选项。永远不要悄悄跳过此门。

   提问根句：`Code review found N residual finding(s) the skill did not auto-fix. How should the agent proceed?`

   选项（四个或更少，自包含标签）：

   - `Apply/fix now` — 重新进入审查，针对每个发现进行集中修复；代理在安全的情况下应用更改并重新运行审查。
   - `File tickets via project tracker` — 在交互模式下加载 `references/tracker-defer.md`；代理在项目检测到的跟踪器（或 `gh` 回退，或在报告中保留）中创建工单，并继续进行最终验证。
   - `Accept and proceed` — 在交付前将残余发现逐字记录到持久的“已知残余”存储中。如果第4阶段将创建或更新 PR，则将其包含在 PR 描述的“Known Residuals”部分（代理在调用 `ce-commit-push-pr` 时负责此操作）。如果用户随后选择无 PR 的 `ce-commit` 路径，创建 `docs/residual-review-findings/<branch-or-head-sha>.md`，包含已接受的发现和源审查运行上下文，将其与实现提交一起暂存，并在最终摘要中提及文件路径。用户已确认风险，但发现不能仅存在于瞬态会话中。
   - `Stop — do not ship` — 中止交付工作流。用户将在重新调用前手动处理发现。

   当审查报告 `Residual actionable work: none.` 或仅使用 Tier 1 时，完全跳过此门。除非代理已记录持久存储是 `PR Known Residuals` 还是 `docs/residual-review-findings/<branch-or-head-sha>.md`，否则不要在 `Accept and proceed` 决定后继续通过此门。

5. **最终验证**

   - 所有任务已标记完成
   - 测试已处理——测试通过且新/更改行为具有相应的测试覆盖（或对为何不需要测试给出明确理由）
   - linting 通过
   - 代码遵循现有模式
   - Figma 设计匹配（如适用）
   - 无控制台错误或警告
   - 若计划包含 `Requirements` 部分（或旧版 `Requirements Trace`），验证每个需求已由完成的工作满足
   - 若记录了任何 `Deferred to Implementation` 问题，确认它们在执行期间已解决

6. **准备运营验证计划**（必需）

   - 在 PR 描述中为每个更改添加 `## Post-Deploy Monitoring & Validation` 部分。
   - 包含具体内容：
     - 日志查询/搜索词
     - 需要监控的指标或仪表盘
     - 预期的健康信号
     - 失败信号及回滚/缓解触发
     - 验证窗口和负责人
   - 若确实没有生产/运行时影响，仍包含该部分，写 `No additional operational monitoring required` 并给出一句原因。

## 第4阶段：交付

1. **准备证据上下文**

   在此步骤中不要直接调用 `ce-demo-reel`。证据捕获属于 PR 创建或 PR 描述更新流程，在该流程中可获得最终 PR 差异和描述上下文。

   记录完成的工作是否具有可观察行为（UI 渲染、CLI 输出、带可运行示例的 API/库行为、生成的工件或工作流输出）。`ce-commit-push-pr` 技能将在仅在可能捕获证据时询问是否捕获。

2. **更新计划状态**

   若输入文档具有带 `status` 字段的 YAML 前置内容，将其更新为 `completed`：

   ```yaml
   status: active  ->  status: completed
   ```

3. **提交并创建拉取请求**

   加载 `ce-commit-push-pr` 技能以处理提交、推送和 PR 创建。该技能处理约定检测、分支安全、逻辑提交拆分、自适应 PR 描述和归属徽章。

   在为 PR 描述提供上下文时，包含：
   - 计划的摘要和关键决策
   - 测试说明（新增/修改的测试、手动测试已执行）
   - 步骤1中的证据上下文，以便 `ce-commit-push-pr` 决定是否询问捕获证据
   - Figma 设计链接（如适用）
   - 第3阶段第6步中的 Post-Deploy Monitoring & Validation 部分
   - 第3阶段残余工作门中已接受的任何“已知残余”，以专门部分呈现在 PR 正文中，按发现的严重性、文件:行号和标题呈现

   若用户更愿意在不创建 PR 的情况下提交，加载 `ce-commit` 技能。

4. **通知用户**

   - 总结已完成的工作
   - 链接到 PR（如已创建）
   - 说明任何后续工作需求
   - 如适用，建议下一步

## 质量检查清单

在创建 PR 前，验证：

- [ ] 所有澄清性问题已提问并回答
- [ ] 所有任务已标记完成
- [ ] 测试已处理——测试通过且新/更改行为具有相应的测试覆盖（或对为何不需要测试给出明确理由）
- [ ] linting 通过（使用 linting-agent）
- [ ] 代码遵循现有模式
- [ ] Figma 设计匹配实现（如适用）
- [ ] 证据决策由 `ce-commit-push-pr` 处理，当更改具有可观察行为时
- [ ] 提交信息遵循惯例格式
- [ ] PR 描述包含 Post-Deploy Monitoring & Validation 部分（或明确无影响理由）
- [ ] 代码审查已完成（Tier 1 harness-native 或 Tier 2 `ce-code-review`）
- [ ] PR 描述包含摘要、测试说明以及已捕获的证据
- [ ] PR 描述包含 Compound Engineered 徽章，准确标注模型和 harness

## 代码审查层级

每一次更改都必须审查。默认使用 Tier 1；仅在出现具体信号时才升级到 Tier 2。Tier 2 在时间和令牌上成本更高。

**Tier 1 – harness 原生代码审查（默认）。** 运行内置的代码审查命令或技能（例如 Claude Code 中的 `/review`）。在最终验证之前，逐行处理阻塞和建议的发现。若当前 harness 没有内置代码审查命令或技能，则升级到 Tier 2——Tier 1 无法运行。

**Tier 2 – `ce-code-review`（升级）。** 调用 `ce-code-review mode:autofix` 并在可用时传入 `plan:<path>`。安全修复会自动应用；残余工作通过残余工作门处理。

当以下任一条件满足时升级到 Tier 2：

- **触及敏感表面**（auth/authz、payments/billing、data migrations/backfills、cryptography/secret handling、security-relevant configuration、public API 或 library contracts、dependency manifests）
- **大型且分散的更改**（>=400 行且 >3 目录或 2 个子系统）
- **非常大的更改**（>=1,000 行）
- **计划或任务明确要求**（计划、起始任务或其他范围内的指令要求完整/深入/彻底的代码审查）
