---
name: ce-optimize
description: "运行基于指标的迭代优化循环。定义可测量的目标，构建测量框架，然后运行并行实验尝试多种方法，分别对每个实验进行硬门限和/或 LLM-as-judge 质量评分测量，保留改进并收敛到最佳解决方案。适用于优化聚类质量、搜索相关性、构建性能、提示质量或任何受益于系统化实验的可测量结果。受 Karpathy 的 autoresearch 启发，推广到多文件代码更改和非 ML 领域。"
argument-hint: "[优化规范 YAML 文件路径，或描述优化目标]"
---

# 迭代优化循环

运行基于指标的迭代优化。定义目标，构建测量框架，然后运行并行实验，收敛到最佳解决方案。

## 交互方式

使用平台的阻塞式提问工具：Claude Code 中的 `AskUserQuestion`（如果其模式未加载，先调用 `ToolSearch` 并选择 `select:AskUserQuestion`），Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展）。仅在工具包中不存在阻塞工具或调用错误（例如 Codex 编辑模式）时才回退到聊天中的编号选项——不是因为需要加载模式。永远不要静默跳过问题。

## 输入

<optimization_input> #$ARGUMENTS </optimization_input>

如果上述输入为空，请询问：“您想优化什么？请描述目标，或提供优化规范 YAML 文件路径。”

## 优化规范模式

参考规范模式进行验证：

`references/optimize-spec-schema.yaml`

## 实验日志模式

参考实验日志模式进行状态管理：

`references/experiment-log-schema.yaml`

## 快速开始

首次运行时，优化信号和安全性，而非最大吞吐量：

- 当指标是客观且易测量时，从 `references/example-hard-spec.yaml` 开始
- 仅在实际质量需要语义判断时使用 `references/example-judge-spec.yaml`
- 优先使用 `execution.mode: serial` 和 `execution.max_concurrent: 1`
- 用 `stopping.max_iterations: 4` 和 `stopping.max_hours: 1` 限制首次运行
- 在基线和测量工具可信之前避免添加新依赖
- 对于评判模式，使用 `sample_size: 10`、`batch_size: 5` 和 `max_total_cost_usd: 5` 开始

有关此技能的友好概览、何时使用硬指标 vs LLM-as-judge，以及示例启动提示，请参阅：

`references/usage-guide.md`

---

## 持久性纪律

**关键：磁盘上的实验日志是唯一的真相来源。对话上下文不是持久存储。仅存在于对话中的结果将会丢失。**

`.context/compound-engineering/ce-optimize/<spec-name>/` 下的文件是本地临时状态。它们被 git 忽略，因此在同一台机器上本地恢复时会保留，但除非用户单独导出，否则不会通过提交、分支或推送保留。

此技能运行数小时。上下文窗口压缩、会话崩溃、代理重启。所有重要状态必须保存在磁盘上，而不是代理内存中。

**如果在对话中生成结果表而未先将结果写入磁盘，则存在错误。** 对话是为用户服务的。实验日志文件是持久化的。

### 核心规则

1. **在测量后立即将每个实验结果写入磁盘** — 不是在批次后、评估后，而是立即。将实验条目追加到实验日志文件中，指标已知时立即写入，在评估下一个实验之前。此为第 1 号崩溃安全规则。

2. **验证每一次关键写入** — 写入实验日志后，读取文件并确认条目存在。捕获静默写入失败。直到验证通过才继续下一个实验。

3. **在每个阶段边界和每个决策前从磁盘重新读取** — 永远不要信任跨阶段、批次边界或任何可能耗时操作后的内存状态。重新读取实验日志和策略摘要。

4. **实验日志在第 3 阶段为追加写入** — 永远不要重写整个文件。追加新实验条目。仅在发现新最佳时就地更新 `best` 部分。防止写入中断导致数据丢失。

5. **每个实验的崩溃恢复标记** — 每个实验在测量后立即在其工作树中写入 `result.yaml` 标记。恢复时扫描这些标记以恢复已测量但尚未记录的实验。

6. **策略摘要在每个批次后写入，在生成新假设前** — 代理在决定下一步时读取摘要（而不是其内存）。

7. **永远不要在未先写入磁盘的情况下向用户展示结果** — 模式为：测量 → 写入磁盘 → 验证 → 然后展示给用户。不是反过来。

### 强制磁盘检查点

这些是不可谈判的写入-验证步骤。在每个检查点，代理必须写入指定文件，然后读取以确认写入成功。

| 检查点 | 写入文件 | 阶段 |
|---|---|---|
| CP-0: 规范已保存 | `spec.yaml` | 第 0 阶段，用户批准后 |
| CP-1: 基线已记录 | `experiment-log.yaml`（初始包含基线） | 第 1 阶段，基线测量后 |
| CP-2: 假设待办已保存 | `experiment-log.yaml`（hypothesis_backlog 部分） | 第 2 阶段，假设生成后 |
| CP-3: 每个实验结果 | `experiment-log.yaml`（追加实验条目） | 第 3.3 阶段，测量后立即 |
| CP-4: 批次摘要 | `experiment-log.yaml`（结果 + 最佳）+ `strategy-digest.md` | 第 3.5 阶段，批次评估后 |
| CP-5: 最终摘要 | `experiment-log.yaml`（最终状态） | 第 4 阶段，结束时 |

**验证步骤格式：**
1. 使用本机文件写入工具写入文件
2. 使用本机文件读取工具读取文件
3. 确认预期内容存在
4. 如果验证失败，重试写入。若两次失败，提醒用户。

### 文件位置（均在 `.context/compound-engineering/ce-optimize/<spec-name>/` 下）

| 文件 | 目的 | 写入时机 |
|------|---------|-------------|
| `spec.yaml` | 优化规范（运行期间不可变） | 第 0 阶段（CP-0） |
| `experiment-log.yaml` | 所有实验的完整历史 | CP-1 初始化，CP-3 追加，CP-4 更新 |
| `strategy-digest.md` | 用于生成假设的压缩学习 | CP-4 每批次后写入 |
| `<worktree>/result.yaml` | 每个实验的崩溃恢复标记 | 测量后立即，CP-3 前 |

### 恢复时

当第 0.4 阶段检测到现有运行时：
1. 从磁盘读取实验日志 — 这是事实依据
2. 扫描工作树目录，查找尚未在日志中的 `result.yaml` 标记
3. 恢复任何已测量但未记录的实验
4. 从日志停止的地方继续

---

## 第 0 阶段：设置

### 0.1 确定输入类型

检查输入是否为：
- **规范文件路径**（以 `.yaml` 或 `.yml` 结尾）：读取并验证
- **优化目标描述**：帮助用户交互式创建规范

### 0.2 加载或创建规范

**如果提供了规范文件：**
1. 读取 YAML 规范文件。编排代理原生解析 YAML —— 不做 shell 脚本解析。
2. 根据 `references/optimize-spec-schema.yaml` 验证：
   - 所有必需字段均存在
   - `name` 为小写 kebab-case，且安全用于 git refs / 工作树路径
   - `metric.primary.type` 为 `hard` 或 `judge`
   - 若类型为 `judge`，`metric.judge` 部分存在且包含 `rubric` 与 `scoring`
   - 至少定义一个退化门
   - `measurement.command` 非空
   - `scope.mutable` 与 `scope.immutable` 各至少有一项
   - 门检查运算符有效（`>=`、`<=`、`>`、`<`、`==`、`!=`）
   - `execution.max_concurrent` 至少为 1
   - 当后端为 `worktree` 时，`execution.max_concurrent` 不超过 6
3. 若验证失败，报告错误并请用户修正

**如果提供了描述：**
1. 分析项目以了解可测量的内容
2. **检测优化目标是定性还是定量** — 这决定 `type: hard` 与 `type: judge`，也是最重要的规范决策：

   **使用 `type: hard`** 时：
   - 指标为标量数值，且有明确的“更好”方向
   - 指标可客观测量（构建时间、测试通过率、延迟、内存使用）
   - 无需人工判断来评估“此结果是否真正好”
   - 示例：减少构建时间、提高测试覆盖率、降低 API 延迟、减小包大小

   **使用 `type: judge`** 时：
   - 输出质量需要语义理解来评估
   - 人类评审者需要查看结果才能说“这更好”
   - 代理指标存在但可能误导（例如，“更多聚类”不等于“更好聚类”）
   - 优化可能产生看似好但实际上退化的解
   - 示例：聚类质量、搜索相关性、摘要质量、代码可读性、UX 文案、推荐相关性

   **重要**：若目标为定性，**强烈建议使用 `type: judge`**。解释仅使用硬指标会优化代理数值而不检查实际质量。向用户展示三层方法：
   - **退化门**（硬、廉价、快速）：捕获明显错误的解 — 例如，“所有项目在 1 个聚类中”或 “0% 覆盖率”。先运行。若门失败，跳过昂贵的评判步骤。
   - **LLM-as-judge**（实际优化目标）。采样输出，按 rubic 打分，聚合。循环优化此项。
   - **诊断**（已记录但未门控）。分布统计、计数、时序 — 有助于理解为何评判分数变化。

   若用户坚持对定性目标使用 `type: hard`，则继续，但警告结果可能优化误导代理。

3. **设计采样策略**（针对 `type: judge`）：

   引导用户定义分层采样。关键问题是：“需要检查质量的输出空间哪些部分？”

   逐步回答这些问题：
   - **一个“项”是什么样的？**（聚类、搜索结果页、摘要等）
   - **自然的大小/质量层级是什么？**（例如，大聚类 vs 小聚类 vs 单例）
   - **质量失败最可能出现在何处？**（例如，极大聚类可能是退化合并；单例可能是漏分组）
   - **总样本量如何在成本与信号之间平衡？**（默认：30 项，按输出量调整）

   示例分层采样（聚类）：
   ```yaml
   stratification:
     - bucket: "top_by_size"     # largest clusters — check for degenerate mega-clusters
       count: 10
     - bucket: "mid_range"       # middle of non-solo cluster size range — representative quality
       count: 10
     - bucket: "small_clusters"  # clusters with 2-3 items — check if connections are real
       count: 10
   singleton_sample: 15          # singletons — check for false negatives (items that should cluster)
   ```

   采样策略是领域特定的。对于搜索相关性，层级可能是“前 3 结果”、“第 4-10 结果”、“尾部结果”。对于摘要，层级可能是“短文档”、“长文档”、“多主题文档”。

   **单例评估在涉及覆盖率的目标时至关重要** — 用单例 rubic 采样单例检查系统是否遗漏明显分组。

4. **设计 rubic**（针对 `type: judge`）：

   帮助用户定义评分 rubic。优秀的 rubic：
   - 采用 1-5 级（或类似）且每级有具体描述
   - 包含辅助字段以帮助诊断问题（例如 `distinct_topics`、`outlier_count`）
   - 足够具体，使两位评审者给出相似分数
   - **不假设更大/更多即更好** — “每聚类平均 3 项”本身并非好或坏

---
Example for clustering:
   ```yaml
   rubric: |
     请将此聚类评分 1-5：
     - 5：所有项目明显涉及相同的问题/功能
     - 4：主题强烈，少量离群点
     - 3：相关，但涵盖 2-3 个子主题，可能合理拆分
     - 2：连接弱 — 项目仅表面相似
     - 1：无关项目被聚在一起
     另外报告：distinct_topics（整数），outlier_count（整数）
   ```

5. 引导用户完成剩余的规范字段：
   - 应拒绝哪些退化情况？（门控 — 例如，“solo_pct <= 0.95” 捕获所有单例，“max_cluster_size <= 500” 捕获大型聚类）
   - 哪个命令执行测量？
   - 哪些文件可以修改？哪些是不可变的？
   - 是否有任何约束或依赖？
   - 如果这是第一次运行：建议 `execution.mode: serial`、`execution.max_concurrent: 1`、`stopping.max_iterations: 4` 和 `stopping.max_hours: 1`
   - 如果 `type: judge`：建议 `sample_size: 10`、`batch_size: 5` 和 `max_total_cost_usd: 5`，直到评分标准和工具得到信任
6. 将规范写入 `.context/compound-engineering/ce-optimize/<spec-name>/spec.yaml`
7. 在继续之前将规范展示给用户以获得批准

### 0.3 搜索先前学习

派遣 `ce-learnings-researcher` 搜索类似主题的先前优化工作。如果存在相关学习，请将其纳入方法中。

### 0.4 运行身份检测

检查 `optimize/<spec-name>` 分支是否已存在：

```bash
git rev-parse --verify "optimize/<spec-name>" 2>/dev/null
```

**如果分支已存在**，检查是否已有实验日志位于 `.context/compound-engineering/ce-optimize/<spec-name>/experiment-log.yaml`。

通过平台问题工具向用户展示选择：
- **恢复**：从磁盘上的实验日志读取所有状态（不要依赖先前会话的任何内存上下文）。通过扫描工作树目录中的 `result.yaml` 标记恢复任何已测量但未记录的实验。继续从日志中的最后一次迭代号开始。
- **全新开始**：将旧分支归档到 `optimize-archive/<spec-name>/archived-<timestamp>`，清除实验日志，从头开始

### 0.5 创建优化分支和临时空间

```bash
git checkout -b "optimize/<spec-name>"  # or switch to existing if resuming
```

创建临时目录：

```bash
mkdir -p .context/compound-engineering/ce-optimize/<spec-name>/
```

---

## 第一阶段：测量脚手架

**此阶段是一个硬门槛。用户必须在进入第二阶段之前批准基线和并行准备。**

### 1.1 清理树门控

验证 `scope.mutable` 或 `scope.immutable` 内的文件没有未提交的更改：

```bash
git status --porcelain
```

根据范围路径过滤输出。如果任何范围内的文件有未提交的更改：
- 报告哪些文件是脏的
- 要求用户在继续之前提交或暂存
- 在范围内文件的工作树干净之前不要继续

### 1.2 构建或验证测量工具

**如果用户提供了测量工具**（`measurement.command` 已存在）：
1. 通过测量脚本运行一次：

   ```bash
   bash scripts/measure.sh "<measurement.command>" <timeout_seconds> "<measurement.working_directory or .>"
   ```

2. 验证 JSON 输出：
   - 包含所有退化门控指标名称的键
   - 包含所有诊断指标名称的键
   - 值为预期的数值或布尔值
3. 如果验证失败，报告缺失的内容并要求用户修复工具

**如果代理必须构建工具**：
1. 分析代码库以了解当前方法以及应测量的内容
2. 构建评估脚本（例如 `evaluate.py`、`evaluate.sh` 或等效脚本）
3. 将评估脚本路径添加到 `scope.immutable` —— 实验代理不得修改它
4. 运行一次并验证输出
5. 将工具及其输出展示给用户审阅

### 1.3 建立基线

在当前代码上运行测量工具。

**如果稳定模式为 `repeat`**：
1. 运行 `repeat_count` 次
2. 使用配置的聚合方法（中位数、均值、最小值、最大值）聚合结果
3. 计算多次运行的方差
4. 如果方差超过 `noise_threshold`，警告用户并建议增加 `repeat_count`

将基线记录到实验日志中：

```yaml
baseline:
  timestamp: "<current ISO 8601 timestamp>"
  gates:
    <gate_name>: <value>
    ...
  diagnostics:
    <diagnostic_name>: <value>
    ...
```

如果主类型为 `judge`，还要在基线输出上运行评判评估以建立起始评判分数。

### 1.4 并行性准备探测

运行并行探测脚本：

```bash
bash scripts/parallel-probe.sh "<project_directory>" "<measurement.command>" "<measurement.working_directory>" <shared_files...>
```

读取 JSON 输出。向用户展示任何阻碍并提供建议的缓解措施。将探测视为有意狭窄：它应检查测量命令、测量工作目录以及显式声明的共享文件，而不是整个仓库。

### 1.5 工作树预算检查

计数现有工作树：

```bash
bash scripts/experiment-worktree.sh count
```

如果计数 + `execution.max_concurrent` 超过 12：
- 警告用户
- 建议清理现有工作树或减少 `max_concurrent`
- 不要阻止——用户可自行承担风险继续

### 1.6 将基线写入磁盘（CP-1）

**强制检查点。** 在向用户展示结果之前，将包含基线指标的初始实验日志写入磁盘：

1. 在 `.context/compound-engineering/ce-optimize/<spec-name>/experiment-log.yaml` 创建实验日志文件
2. 包含 `references/experiment-log-schema.yaml` 中所有必需的顶层部分：`spec`、`run_id`、`started_at`、`baseline`、`experiments` 和 `best`
3. 将 `experiments` 初始化为空数组，并将 `best` 初始化为基线快照（使用 `iteration: 0`、基线指标以及如果存在则基线评判分数），以便后续阶段有一个有效的当前最佳状态可供比较
4. 可选地在此处初始化 `hypothesis_backlog: []`，以便在第二阶段填充之前日志结构保持稳定
5. **验证**：重新读取文件并确认所需部分存在且基线值匹配
6. 仅在此之后向用户展示结果

### 1.7 用户批准门控

通过平台问题工具向用户展示：

- **基线指标**：所有门控值、诊断值以及评判分数（如适用）
- **实验日志位置**：显示文件路径，让用户知道结果保存位置
- **并行准备**：探测结果、任何阻碍以及已应用的缓解措施
- **清理树状态**：已确认干净
- **工作树预算**：当前计数和预计使用量
- **评判预算**：估计每次实验的评判成本以及配置的 `max_total_cost_usd` 上限（或明确说明支出未上限）

**选项：**

1. **继续** -- 批准基线和并行配置，进入第二阶段
2. **调整规范** -- 在继续之前修改规范设置
3. **修复问题** -- 用户需要先解决阻碍

在用户明确批准之前不要进入第二阶段。

如果主类型为 `judge` 且 `max_total_cost_usd` 为 null，请指出支出未上限，并在继续之前要求明确批准。

**状态重新读取：** 在门控批准后，从磁盘重新读取规范和基线。不要携带过时的内存值。

---

## 第二阶段：假设生成

### 2.1 分析当前方法

阅读 `scope.mutable` 内的代码以了解：

- 当前实现方法
- 明显的改进机会
- 组件之间的约束和依赖

如果范围较大或不熟悉，可选择派遣 `ce-repo-research-analyst` 进行更深入的代码库分析。

### 2.2 生成假设列表

生成初始假设集。每个假设应包含：

- **描述**：要尝试的内容
- **类别**：标准类别之一（signal-extraction、graph-signals、embedding、algorithm、preprocessing、parameter-tuning、architecture、data-handling）或领域特定类别
- **优先级**：高、中、低，基于预期影响和可行性
- **所需依赖**：任何新软件包或工具

如果用户提供了任何假设，请包含它们。

初始待办列表目标为 10-30 个假设。可根据学习在循环中生成更多。

### 2.3 依赖预批准

收集所有假设中的唯一新依赖。

如果任何假设需要新依赖：

1. 通过平台问题工具向用户展示完整的依赖列表
2. 请求批量批准
3. 将每个假设的 `dep_status` 标记为 `approved` 或 `needs_approval`

未批准依赖的假设保留在待办列表中，但在批量选择时被跳过。它们将在总结时重新展示以供潜在批准。

### 2.4 记录假设待办列表（CP-2）

**强制检查点。** 将初始待办列表写入实验日志文件并验证：

```yaml
hypothesis_backlog:
  - description: "在嵌入前移除模板样板"
    category: "signal-extraction"
    priority: high
    dep_status: approved
    required_deps: []
  - description: "尝试 HDBSCAN 聚类算法"
    category: "algorithm"
    priority: medium
    dep_status: needs_approval
    required_deps: ["scikit-learn"]
```
## 第3阶段：优化循环

本阶段以批次方式重复，直到满足停止条件。

### 3.1 批次选择

- 通过排除 `dep_status: needs_approval` 的假设来构建可运行的待办列表
- 如果 `execution.mode` 为 `serial`，则强制 `batch_size = 1`
- 否则，`batch_size = min(runnable_backlog_size, execution.max_concurrent)`
- 优先多样性：尽可能从不同类别中选择
- 在同一类别内按优先级（高优先级优先）选择

如果待办列表为空且无法生成新的假设，则进入第4阶段（收尾）。  
如果待办列表非空但没有可运行的假设（因为所有假设都需要批准或被阻塞），则进入第4阶段，让用户批准依赖项，而不是无限循环。

### 3.2 调度实验

对于批次中的每个假设，根据 `execution.mode` 进行调度。在 `serial` 模式下，先完整执行一个实验，然后再选择下一个假设；在 `parallel` 模式下，批量并发调度整个批次。

**Worktree 后端：**

1. 创建实验工作树：
   ```bash
   WORKTREE_PATH=$(bash scripts/experiment-worktree.sh create "<spec_name>" <exp_index> "optimize/<spec_name>" <shared_files...>)  # 创建 optimize-exp/<spec_name>/exp-<NNN>
   ```
2. 如已配置，应用端口参数化（为测量脚本设置环境变量）
3. 用以下内容填充实验提示模板（`references/experiment-prompt-template.md`）：
   - 迭代编号，规范名称
   - 假设描述和类别
   - 当前最佳和基线指标
   - 可变和不可变范围
   - 约束和已批准的依赖
   - 最近10个实验的滚动窗口（简明摘要）
4. 使用填充好的提示调度子代理，在实验工作树中执行

**Codex 后端：**

1. 检查环境保护——如果已在 Codex 沙箱内，则不要委托：
   ```bash
   # 如果这些存在，说明我们已在 Codex 中——回退到子代理
   test -n "${CODEX_SANDBOX:-}" || test -n "${CODEX_SESSION_ID:-}" || test ! -w .git
   ```
2. 填充实验提示模板
3. 将填充好的提示写入临时文件
4. 通过 Codex 调度：
   ```bash
   cat /tmp/optimize-exp-XXXXX.txt | codex exec --skip-git-repo-check - 2>&1
   ```
5. 安全姿态：使用用户的选择（如果规范中未设置，则每个会话询问一次）

### 3.3 收集并持久化结果

在实验完成时立即处理——不要等整个批次完成后再写入结果。

对于每个完成的实验，**立即**：

1. **运行测量**，在实验工作树中：
   ```bash
   bash scripts/measure.sh "<measurement.command>" <timeout_seconds> "<worktree_path>/<measurement.working_directory or .>" <env_vars...>
   ```
   如果稳定模式为 `repeat`，则在该工作目录中运行测量工具 `repeat_count` 次，并按第1阶段的方式聚合结果，然后再评估门限或排名实验。  
   使用聚合后的指标作为实验得分；如果方差超过 `noise_threshold`，则记录在学习中，让操作员知道结果噪声较大。

2. **写入崩溃恢复标记**——测量后立即在实验工作树中写入包含原始指标的 `result.yaml`。这确保即使代理在更新主日志前崩溃，测量结果也可恢复。

3. **读取原始 JSON 输出**，来自测量脚本

4. **评估退化门限**：
   - 对于 `metric.degenerate_gates` 中的每个门限，解析运算符和阈值
   - 将指标值与阈值比较
   - 如果任何门限失败：将结果标记为 `degenerate`，跳过评判评估，节省成本

5. **如果门限通过且主类型为 `judge`**：
   - 读取实验输出（聚类分配、搜索结果等）
   - 按 `metric.judge.stratification` 配置（使用 `sample_seed`）进行分层抽样
   - 将样本分组为 `metric.judge.batch_size` 的批次
   - 为每个批次填充评判提示模板（`references/judge-prompt-template.md`）
   - 调度 `ceil(sample_size / batch_size)` 并行评判子代理
   - 每个子代理返回结构化 JSON 分数
   - 聚合分数：计算 `metric.judge.scoring.primary`（应与 `metric.primary.name` 匹配）以及任何 `scoring.secondary` 值
   - 如果 `singleton_sample > 0`：还调度单例评估子代理

6. **如果门限通过且主类型为 `hard`**：
   - 直接使用测量输出中的指标值

7. **立即将实验日志追加到磁盘（CP-3）**——不要推迟到批次评估。立即将实验条目（迭代、假设、结果、指标、学习）写入 `.context/compound-engineering/ce-optimize/<spec-name>/experiment-log.yaml`。在实验获得有效指标但尚未与当前最佳比较时，使用过渡结果 `measured`。在评估步骤中将结果更新为 `kept`、`reverted` 或其他终端状态，但原始指标已保存在磁盘，避免上下文压缩。

8. **验证写入（CP-3 验证）**——从磁盘读取实验日志，确认刚写入的条目已存在。若验证失败，重试写入。除非此条目已在磁盘确认，否则不要继续下一个实验。

**为什么立即 + 验证？**  
代理的上下文窗口不是持久存储。长时间运行期间会出现上下文压缩、会话崩溃和重启。若结果仅存在于代理内存中，则会丢失。Karpathy 的 autoresearch 在每次实验后写入 `results.tsv`——此技能也必须对实验日志执行相同操作。验证步骤可捕获静默写入失败，否则会导致数据丢失。

### 3.4 评估批次

在批次中的所有实验测量完成后：

1. **按主指标改进对实验进行排名**：
   - 对于硬指标：使用 `metric.primary.direction`（`maximize` 表示更高更好，`minimize` 表示更低更好）与当前最佳比较，并要求绝对改进超过 `measurement.stability.noise_threshold`，才视为真正的胜利
   - 对于评判指标：将配置的主评判分数（`metric.judge.scoring.primary` / `metric.primary.name`）与当前最佳比较，并要求其超过 `minimum_improvement`

2. **识别最佳实验**——满足所有门限且改进主指标的实验

3. **如果最佳实验改进了当前最佳：保留**：
   - 首先提交实验分支，使获胜差异作为真实提交存在，然后再进行合并或挑拣
   - 仅在该提交中包含可变范围的更改；如果没有符合条件的差异，视实验为无改进并回滚
   - 将已提交的实验分支合并到优化分支
   - 使用消息 `optimize(<spec-name>): <hypothesis description>` 进行实验提交
   - 合并成功后，清理获胜实验的工作树和分支；优化分支上的集成提交即为持久化产物
   - 这现在成为后续批次的新基线

4. **检查文件不重叠的次佳实验**（最多 `max_runner_up_merges_per_batch` 次）：
   - 对于每个同样改进的次佳实验，检查其与保留实验的文件级不重叠性
   - **文件级不重叠**：若两个实验修改了完全不同的文件，则视为不重叠。相同文件即为重叠，即使行不同。
   - 若不重叠：将次佳实验挑拣到新基线，重新完整测量
   - 若组合测量严格更好：保留挑拣（结果：`runner_up_kept`），然后清理该次佳实验的工作树和分支
   - 否则：回滚挑拣，记录为“单独有前景但组合中中性/有害”（结果：`runner_up_reverted`），然后清理次佳实验的工作树和分支
   - 首次组合失败后停止

5. **处理推迟的依赖**：需要未批准依赖的实验结果为 `deferred_needs_approval`

6. **回滚所有其他实验**：清理工作树，记录为 `reverted`

### 3.5 更新状态（CP-4）

**强制检查点。** 到此为止，单个实验结果已写入磁盘（在步骤3.3中完成）。此步骤更新聚合状态并进行验证。

1. **从磁盘重新读取实验日志**——不要信任内存状态。日志即为真相来源。
2. **最终确定结果**——更新步骤3.4评估中的实验条目（标记 `kept`、`reverted`、`runner_up_kept` 等）。立即将这些结果更新写入磁盘。
3. **更新实验日志中的 `best` 部分**，如果发现新最佳，则写入磁盘。
4. **写入策略摘要**到 `.context/compound-engineering/ce-optimize/<spec-name>/strategy-digest.md`：
   - 迄今为止尝试的类别（成功/失败计数）
   - 本批次及整体的关键学习
   - 探索前沿：哪些类别和方法尚未尝试
   - 当前最佳指标及相对于基线的改进
5. **根据学习生成新假设**：
   - 从磁盘重新读取策略摘要（非内存）
   - 读取滚动窗口（磁盘日志中的最近10个实验）
   - 不要读取完整实验日志——使用摘要获取广泛上下文
   - 将新假设添加到待办列表，并将更新后的待办列表写入磁盘
6. **将更新后的假设待办列表写入磁盘**——实验日志的待办列表部分必须反映新增的假设和已测试的已移除假设。

**CP-4 验证：** 从磁盘读取实验日志。确认：（a）本批次的所有实验结果已最终确定；（b）`best` 部分反映当前最佳；（c）假设待办列表已更新。再次读取 `strategy-digest.md` 并确认其存在。只有在此之后才继续下一批或检查停止条件。

**检查点：** 此时，批次的所有状态已保存在磁盘。若代理崩溃并重启，可从实验日志恢复，无数据丢失。
### 3.6 检查停止条件

如果满足以下任一条件，停止循环：

- **目标达成**：`stopping.target_reached` 为 true，`metric.primary.target` 已设置，并且主指标根据 `metric.primary.direction`（`maximize` 为 `>=`，`minimize` 为 `<=`）达到该目标
- **最大迭代次数**：总实验次数 >= `stopping.max_iterations`
- **最大小时数**：自第 3 阶段开始以来的墙钟时间 >= `stopping.max_hours`
- **评审预算耗尽**：累计评审支出 >= `metric.judge.max_total_cost_usd`（如已设置）
- **平台期**：连续 `stopping.plateau_iterations` 次实验无改进
- **手动停止**：用户中断（保存状态并进入第 4 阶段）
- **空待办列表**：没有剩余假设且无法生成新假设

如果没有满足任何停止条件，请继续下一批（步骤 3.1）。

### 3.7 横向关注点

**Codex 失败级联**：跟踪连续 Codex 委派失败。连续 3 次失败后，自动禁用 Codex 进行剩余实验，并回退到子代理调度。记录切换。

**错误处理**：如果实验的测量命令崩溃、超时或产生格式错误的输出：

- 记录为结果 `error` 或 `timeout`，并附上错误信息
- 回滚实验（清理工作树）
- 循环继续执行批次中剩余的实验

**进度报告**：每批完成后报告：

- 批次 N / 估计 M（基于待办列表大小）
- 本批次运行的实验数及总数
- 当前最佳指标及相对于基线的改进
- 累计评审成本（如适用）

**崩溃恢复**：参见持久性纪律章节。每个实验的 `result.yaml` 标记在步骤 3.3 写入。单个实验结果在步骤 3.3 立即追加到日志。批次级状态（结果、最佳、摘要）在步骤 3.5 写入。恢复时（第 0.4 阶段），磁盘上的日志即为事实依据——扫描任何尚未在日志中反映的 `result.yaml` 标记。

## 第 4 阶段：收尾

### 4.1 呈现推迟的假设

如果有任何假设因未批准的依赖而被推迟：

- 按其依赖要求列出它们
- 询问用户是否批准、跳过或保存以供未来运行
- 如果批准：将其添加到待办列表，并提供重新进入第 3 阶段进行一次额外循环的选项

### 4.2 总结结果

呈现综合摘要：

```markdown
优化: <spec-name>
持续时间: <wall-clock time>
总实验次数: <count>
  保留: <count> (包括 <runner_up_kept_count> 次优合并)
  回滚: <count>
  退化: <count>
  错误: <count>
  推迟: <count>

基线 -> 最终:
  <primary_metric>: <baseline_value> -> <final_value> (<delta>)
  <gate_metrics>: ...
  <diagnostics>: ...

评审成本: $<total_judge_cost_usd>（如适用）

关键改进:
  1. <kept experiment 1 hypothesis> (+<delta>)
  2. <kept experiment 2 hypothesis> (+<delta>)
  ...
```

### 4.3 保留并提供后续步骤

优化分支（`optimize/<spec-name>`）保留所有保留实验的提交。  
实验日志和策略摘要保留在本地 `.context/...` 临时空间，仅用于此机器的恢复和审计；它们不会随分支一起移动，因为 `.context/` 被 git 忽略。

通过平台提问工具呈现完成后选项：

1. **运行 `/ce-code-review`** 在累计差异（基线到最终）上。 在优化分支上加载 `ce-code-review` 技能，模式为 `mode:autofix`。
2. **运行 `/ce-compound`** 将获胜策略记录为机构学习。
3. **创建 PR** 从优化分支到默认分支。
4. **继续** 进行更多实验：使用当前状态重新进入第 3 阶段。先重新读取状态。
5. **完成** -- 将优化分支留待人工审查。

### 4.4 清理

清理临时空间：

```bash
# Keep the experiment log for local resume/audit on this machine
# Remove temporary batch artifacts
rm -f .context/compound-engineering/ce-optimize/<spec-name>/strategy-digest.md
```

不要删除实验日志，如果用户可能在本地恢复或想要本地审计轨迹。若需要持久共享的工件，请在清理前总结或导出结果到受跟踪路径。不要删除仍被引用的实验工作树。
