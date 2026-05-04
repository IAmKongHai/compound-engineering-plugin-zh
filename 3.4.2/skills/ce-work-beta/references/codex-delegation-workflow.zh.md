# Codex 委托工作流

当 `delegation_active` 为 true 时，代码实现将委托给 Codex CLI (`codex exec`) 而不是直接实现。协调的 Claude Code 代理保留规划、审查、git 操作和编排的控制权。

## 委托决策

如果 `work_delegate_decision` 为 `ask`，则展示建议并等待用户选择后再继续。

**当建议 Codex 委托时：**

> "Codex 委托已激活。[N] 个实现单元 -- 在一个批次中委托。"
> 1. 委托 Codex *(推荐)*
> 2. 改为使用 Claude Code

**当建议 Codex 委托，且需要多批次时：**

> "Codex 委托已激活。[N] 个实现单元 -- 在 [X] 批次中委托。"
> 1. 委托 Codex *(推荐)*
> 2. 改为使用 Claude Code

**当建议 Claude Code（所有单元都很小）时：**

> "Codex 委托已激活，但这些是小更改，委托的成本超过让 Claude Code 执行它们。"
> 1. 使用 Claude Code 执行 *(推荐)*
> 2. 仍然委托给 Codex

如果用户选择委托选项，则继续执行下面的预委托检查。如果用户选择 Claude Code 选项，则将 `delegation_active` 设置为 false 并返回到父技能中的标准执行。

如果 `work_delegate_decision` 为 `auto`（默认），则在一行中说明执行计划并继续而不等待：“Codex 委托已激活。正在委托 [N] 个单元，分为 [X] 批次。”如果所有单元都很小，则将 `delegation_active` 设置为 false 并继续：“Codex 委托已激活。所有单元都很小——使用 Claude Code 执行。”

## 预委托检查

在第一次批次之前**仅运行一次**这些检查。如果任何检查失败，则在计划执行的其余部分回退到标准模式。不要在后续批次中重新运行。

**0. 平台门禁**

Codex 委托仅在协调代理运行在 Claude Code 时受支持。如果当前会话是 Codex、Gemini CLI、OpenCode 或任何其他平台，则将 `delegation_active` 设置为 false 并以标准模式继续。

**1. 环境保护**

检查当前代理是否已在 Codex 沙箱内运行：

```bash
if [ -n "$CODEX_SANDBOX" ] || [ -n "$CODEX_SESSION_ID" ]; then
  echo "inside_sandbox=true"
else
  echo "inside_sandbox=false"
fi
```

如果 `inside_sandbox` 为 true，委托将递归或失败。

- 如果 `delegation_source` 为 `argument`：发出“已在 Codex 沙箱内 -- 使用标准模式。”并将 `delegation_active` 设置为 false。
- 如果 `delegation_source` 为 `config` 或 `default`：静默地将 `delegation_active` 设置为 false。

**2. 可用性检查**

**Codex CLI 路径（预解析）：**

```bash
!command -v codex 2>/dev/null || true
```

如果上述行显示绝对路径（以 `/` 开头，例如 `/opt/homebrew/bin/codex`），则 Codex CLI 可用——继续进行下一步检查。否则——空、未解析的命令字符串如 `command -v codex 2>/dev/null` 由非 Claude 运行时未处理 `!` 预解析，或任何其他非路径值——通过 shell/Bash 工具运行 `command -v codex` 以在运行时验证。如果它打印绝对路径，则 Codex CLI 可用；继续。若失败或打印为空，发出“Codex CLI 未找到（通过 `npm install -g @openai/codex` 或 `brew install codex` 安装）——使用标准模式。”并将 `delegation_active` 设置为 false。

**3. 同意流程**

如果 `consent_granted` 不是 true（来自配置 `work_delegate_consent`）：

使用平台的阻塞式提问工具（Claude Code 中的 `AskUserQuestion`、Codex 中的 `request_user_input`、Gemini 中的 `ask_user`、Pi（需要 `pi-ask-user` 扩展））展示一次性同意警告。警告说明：

- 委托将实现单元发送到 `codex exec`，作为结构化提示
- **yolo 模式** (`--yolo`)：完全系统访问，包括网络。需要用于运行测试或安装依赖的验证步骤。**推荐**。
- **full-auto 模式** (`--full-auto`)：工作区写入沙箱，无网络访问。

展示沙箱模式选择：（1）yolo（推荐），（2）full-auto。

接受后：

- 解析仓库根目录：`git rev-parse --show-toplevel`。将 `work_delegate_consent: true` 和 `work_delegate_sandbox: <chosen-mode>` 写入 `<repo-root>/.compound-engineering/config.local.yaml`
- 写入方式：（1）如果文件或目录不存在，创建 `<repo-root>/.compound-engineering/` 并写入 YAML 文件；（2）如果文件存在，合并新键，保留现有键
- 在解析状态中更新 `consent_granted` 和 `sandbox_mode`

拒绝后：

- 询问是否完全禁用此项目的委托
- 如果是：将 `work_delegate: false` 写入 `<repo-root>/.compound-engineering/config.local.yaml`（使用上述解析的相同仓库根目录）。写入方式：（1）如果文件或目录不存在，创建 `<repo-root>/.compound-engineering/` 并写入 YAML 文件；（2）如果文件存在，合并新键，保留现有键。将 `delegation_active` 设置为 false，继续以标准模式
- 如果否：仅在本次调用中将 `delegation_active` 设置为 false，继续以标准模式

**无头同意**：如果在无头或非交互式环境中运行，委托仅在配置文件中已记录 `work_delegate_consent` 为 `true` 时进行。如果未记录同意，则静默地将 `delegation_active` 设置为 false。

## 批处理

将所有单元委托到一个批次。如果计划超过 5 个单元，则在计划自身的阶段边界处或大约每 5 个单元分组拆分批次——永不拆分共享文件的单元。若每个单元都很小，则完全跳过委托。

## 提示模板

在委托执行开始时，通过 `mktemp -d` 创建一个每次运行的 OS 临时草稿目录，并捕获其 **绝对路径** 供所有后续使用。此调用的所有草稿文件都位于该目录下。不要使用 `.context/`——这些草稿文件是每次运行的临时文件，在委托执行结束时（见清理）会被清理，符合仓库 Scratch Space 的一次性工件约定。不要将未解析的 shell 变量字符串传递给非 shell 工具（Write、Read）；使用 `mktemp -d` 返回的绝对路径。

```bash
SCRATCH_DIR="$(mktemp -d -t ce-work-codex-XXXXXX)"
echo "$SCRATCH_DIR"
```

在此工作流的其余部分中，将回显的绝对路径引用为 `<scratch-dir>`。

在每个批次之前，将提示文件写入 `<scratch-dir>/prompt-batch-<batch-num>.md`。

使用以下 XML 标记的部分构建批次的提示：

```xml
<task>
[对于单个单元批次：来自实现单元的目标。对于多单元批次：列出每个单元及其目标，说明具体工作、仓库上下文以及每个单元的预期最终状态。]
</task>

<files>
[批次中所有单元的合并文件列表 -- 要创建、修改或读取的文件。]
</files>

<patterns>
[来自所有单元“遵循模式”字段的文件路径。如果没有模式： "未引用显式模式 -- 遵循已修改文件中的现有约定。"]
</patterns>

<approach>
[对于单个单元批次：来自单元的方法。对于多单元批次：列出每个单元的方法，指出依赖关系和建议的顺序。]
</approach>

<constraints>
- 不要运行 git commit、git push 或创建 PRs —— 协调代理处理所有 git 操作
- 将所有修改限制在仓库根目录内的文件
- 保持更改严格限定在声明的任务范围内 —— 避免无关的重构、重命名或清理
- 在停止之前完全解决任务 —— 不要在第一个可行答案处停止
- 如果在执行过程中发现需要修改仓库根目录外的文件，请在仓库内完成可行的部分，并通过结果模式的 issues 字段报告无法完成的部分
</constraints>

<testing>
在编写测试之前，检查计划的测试场景是否涵盖适用于每个单元的所有类别。在编写测试之前补充缺口：
- 正常路径：来自每个单元目标的核心输入/输出对
- 边界情况：边界值、空/无输入、类型不匹配
- 错误/失败路径：无效输入、权限拒绝、下游失败
- 集成：仅凭模拟无法证明的跨层场景

编写命名特定输入和预期结果的测试。如果您的更改涉及带有回调、中间件或事件处理程序的代码，请验证交互链是否端到端工作。
</testing>

<verify>
实现后，使用单个命令一次性运行所有测试文件（而非逐文件）。跨文件污染（例如，模拟的全局变量在测试文件之间泄漏）仅在测试在同一进程中运行时出现。如果测试失败，请修复问题并重新运行，直到通过。除非验证通过，否则不要报告状态为“completed”。这由您负责——协调器不会独立重新运行验证。

[项目的测试和 lint 命令。使用所有单元的验证命令的并集作为单个组合调用。]
</verify>

<output_contract>
通过 --output-schema 机制报告您的结果。填写所有字段：
- status: 仅当所有更改已完成且验证通过时为 "completed"，不完整时为 "partial"，无实质进展时为 "failed"
- files_modified: 您更改的文件路径数组
- issues: 描述任何问题、缺口或发现的超出范围工作的字符串数组
- summary: 对所做工作的单段描述
- verification_summary: 您运行以验证的内容（命令和结果）。示例： "Ran `bun test` -- 14 tests passed, 0 failed." 如果无法进行验证，请说明原因。
</output_contract>
```
## 结果模式

在委托执行开始时，将结果模式写入 `<scratch-dir>/result-schema.json`（使用在开始时捕获的绝对路径）：

```json
{
  "type": "object",
  "properties": {
    "status": { "enum": ["completed", "partial", "failed"] },
    "files_modified": { "type": "array", "items": { "type": "string" } },
    "issues": { "type": "array", "items": { "type": "string" } },
    "summary": { "type": "string" },
    "verification_summary": { "type": "string" }
  },
  "required": ["status", "files_modified", "issues", "summary", "verification_summary"],
  "additionalProperties": false
}
```

每个批次的结果通过 `-o` 标志写入 `<scratch-dir>/result-batch-<batch-num>.json`。如果计划失败，文件将保留以供调试。

如果在成功退出代码后结果 JSON 缺失或格式错误，则归类为任务失败。

## 执行循环

在第一个批次之前，将 `consecutive_failures` 计数器初始化为 0。

**Clean-baseline 预检：** 在第一个批次之前，验证跟踪文件没有未提交的更改：

```bash
git diff --quiet HEAD
```

此命令故意忽略未跟踪的文件。只有已暂存或未暂存的跟踪文件修改会导致回滚不安全。然而，如果在批次计划的文件列表路径中存在未跟踪文件，回滚（`git clean -fd -- <paths>`）将删除它们。如果检测到此类重叠，请警告用户并建议在继续之前提交或暂存这些文件。

如果跟踪文件已脏，停止并提供选项：（1）提交当前更改，（2）显式暂存（`git stash push -m "pre-delegation"`），（3）以标准模式继续（将 `delegation_active` 设置为 false）。不要自动暂存用户更改。

**委托调用：** 对于每个批次，将这些操作作为 **单独的 Bash 工具调用**（不合并为一个）执行：

### 步骤 A — 启动（后台，单独 Bash 调用）：

写入提示文件，然后使用 `run_in_background: true` 参数进行单个 Bash 工具调用。此调用立即返回且没有超时上限。

将设置时捕获的绝对路径替换为每个 `<scratch-dir>`。每个 Bash 工具调用都会启动一个新的 shell，因此来自设置片段的 `$SCRATCH_DIR` 变量不会被保留——未解析的 `$SCRATCH_DIR` 将展开为空并导致结果检测失败。

```bash
# 替换已解析的 sandbox_mode 值（yolo 或 full-auto）来自技能状态
SANDBOX_MODE="<sandbox_mode>"

# 解析 sandbox 标志
if [ "$SANDBOX_MODE" = "full-auto" ]; then
  SANDBOX_FLAG="--full-auto"
else
  SANDBOX_FLAG="--dangerously-bypass-approvals-and-sandbox"
fi

codex exec \
  $SANDBOX_FLAG \
  --output-schema "<scratch-dir>/result-schema.json" \
  -o "<scratch-dir>/result-batch-<batch-num>.json" \
  - < "<scratch-dir>/prompt-batch-<batch-num>.md"
```

**条件标志** — 仅在相应的技能状态值已设置时包含每一行：

- 如果已设置 `delegate_model`，在 `$SANDBOX_FLAG` 之前插入 `  -m "<delegate_model>" \` 作为一行。
- 如果已设置 `delegate_effort`，在 `$SANDBOX_FLAG` 之前插入 `  -c 'model_reasoning_effort="<delegate_effort>"' \` 作为一行。

如果任一值未设置，则完全省略其行——Codex 从用户的 `~/.codex/config.toml`（最终从 CLI 自带默认值）解析默认值。不要为未设置的值替换占位符字符串。

关键：`run_in_background: true` 必须作为 **Bash 工具参数** 设置，而不是作为 shell `&` 后缀。工具参数是移除超时上限的关键。前景 Bash 调用中的 shell `&` 仍会触发默认的 2 分钟超时。

当存在 `-c` 标志时，引用至关重要：使用单引号包围整个 key=value，并在内部使用双引号包围 TOML 字符串值。例如：`-c 'model_reasoning_effort="high"'`。

不要即兴添加 CLI 标志或修改此调用模板，除非是文档中记录的条件插入。

### 步骤 B — 轮询（前景，单独 Bash 调用）：

在启动调用返回后，进行 **新的、单独的** 前景 Bash 工具调用，轮询结果文件。这样可以保持代理的轮次活动，防止用户干扰工作树。

将设置时捕获的绝对路径替换为 `<scratch-dir>`。步骤 A 的 shell 变量不会在单独的 Bash 工具调用之间保留。

```bash
RESULT_FILE="<scratch-dir>/result-batch-<batch-num>.json"
for i in $(seq 1 6); do
  test -s "$RESULT_FILE" && echo "DONE" && exit 0
  sleep 10
end
echo "Waiting for Codex..."
```

如果输出为 "Waiting for Codex..."，再次以单独 Bash 调用执行相同的轮询命令。重复直到输出为 "DONE"，然后读取结果文件并继续分类。

**轮询终止条件：** 当满足以下任一条件时停止轮询：

- **结果文件出现**（输出为 "DONE"）——正常进行结果分类。
- **后台进程以非零代码退出**——归类为 CLI 失败（第 1 行）。回滚并回退到标准模式。
- **后台进程以零代码退出但结果文件缺失**——归类为任务失败（第 2 行：退出 0，结果 JSON 缺失）。回滚并递增 `consecutive_failures`。
- **5 轮轮询**（约 5 分钟）未出现结果文件且未收到后台进程通知——视为挂起进程。归类为 CLI 失败（第 1 行）。回滚并回退到标准模式。

**结果分类：** Codex 负责内部运行验证并在报告前修复失败——编排器不会独立重新运行验证。

| # | 信号 | 分类 | 操作 |
|---|------|------|------|
| 1 | 退出码 != 0 | CLI 失败 | 回滚到 HEAD。回退到标准模式，处理所有剩余工作。 |
| 2 | 退出码 0，结果 JSON 缺失或格式错误 | 任务失败 | 回滚到 HEAD。递增 `consecutive_failures`。 |
| 3 | 退出码 0，`status: "failed"` | 任务失败 | 回滚到 HEAD。递增 `consecutive_failures`。 |
| 4 | 退出码 0，`status: "partial"` | 部分成功 | 保留差异。完成剩余工作，验证并提交。递增 `consecutive_failures`。 |
| 5 | 退出码 0，`status: "completed"` | 成功 | 提交更改。将 `consecutive_failures` 重置为 0。 |

**结果交接 — 展示给用户：** 在读取结果 JSON 并在提交或回滚之前，显示摘要，让用户了解发生了什么。格式：

> **Codex 批次 <batch-num> — <classification>**
> <summary from result JSON>
>
> **文件:** <comma-separated list from files_modified>
> **验证:** <verification_summary from result JSON>
> **问题:** <issues list, or "无">

在失败或部分结果时，包含分类原因（例如 "status: failed"，"result JSON missing"），以便用户了解编排器为何回滚或本地完成。

保持简洁——目标是透明，而不是冗长的文本。每批次一个简短块。

**回滚程序：**

```bash
git checkout -- .
git clean -fd -- <paths from the batch's combined Files list>
```

不要使用不带路径参数的 `git clean -fd`。

**成功提交：**

```bash
git add $(git diff --name-only HEAD; git ls-files --others --exclude-standard)
git commit -m "feat(<scope>): <batch summary>"
```

**批次之间**（计划拆分为多个批次）：报告已完成的内容、测试结果以及接下来的步骤。除非用户干预，否则立即继续——检查点存在，用户可以引导，而不是必须。

**电路断路器：** 在连续 3 次失败后，将 `delegation_active` 设置为 false 并发出：  
"Codex 委托已在连续 3 次失败后禁用——以标准模式完成剩余单元。"

**临时文件清理：** 无需显式清理——操作系统临时目录会最终处理清理（macOS `$TMPDIR` 定期清理；Linux/WSL `/tmp` 重启或定期清理）。运行后保留 `<scratch-dir>` 也可保留中间工件以供调试。

## 混合模型归因

当某些单元由 Codex 执行，其他单元本地执行时：

- 如果所有单元都使用委托：归因于 Codex 模型
- 如果所有单元都使用标准模式：归因于当前代理的模型
- 如果混合：在 PR 描述中注明
