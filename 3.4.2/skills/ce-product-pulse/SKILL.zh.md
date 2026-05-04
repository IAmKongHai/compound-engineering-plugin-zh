---
name: ce-product-pulse
description: "生成基于时间窗口的脉冲报告，展示用户体验以及产品表现——使用量、质量、错误、值得调查的信号。当用户说“运行脉冲”“展示脉冲”“我们表现如何”“每周回顾”“上线检查”，或传入时间窗口如“24h”或“7d”时使用。通过 .compound-engineering/config.local.yaml 配置，并将报告保存至 docs/pulse-reports/。"
argument-hint: "[回溯窗口，例如 '24h'、'7d'、'1h'；默认 24h]"
allowed-tools:
  - Read
  - Write
  - Glob
  - Grep
  - Bash
  - AskUserQuestion
---

# 产品脉冲

`ce-product-pulse` 在给定时间窗口内查询产品的数据源，并生成一份简洁的单页报告，涵盖使用量、性能、错误和后续事项。报告保存在 `docs/pulse-reports/`，关键点会在聊天中呈现。

该技能不会修改产品、数据库或任何外部系统。唯一的写操作是将脉冲设置追加到 `.compound-engineering/config.local.yaml`（统一的 CE 本地配置，已 gitignore，机器本地）以及报告文件 (`docs/pulse-reports/...`)。MCP 和其他数据源工具以只读方式调用；如果工具提供写模式，请勿使用。

## Interaction Method

默认使用平台的阻塞式提问工具：Claude Code 中的 `AskUserQuestion`（如果其模式未加载，先调用 `ToolSearch` 并选择 `AskUserQuestion`），Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展）。仅在工具包中不存在阻塞工具或调用错误（例如 Codex 编辑模式）时才回退到聊天中的编号选项——不是因为需要加载模式。永不静默跳过问题。

一次只提一个问题。仅在首次运行配置时保留多选。

## Lookback Window

<lookback> #$ARGUMENTS </lookback>

将参数解释为时间窗口。常见形式：

- `24h`、`48h`、`72h` - 后置小时
- `7d`、`30d` - 后置天
- `1h` - 短窗口（适用于上线期间）

如果参数为空，默认使用配置中的 `pulse_lookback_default`（在第 0 阶段解析）；如果仍未设置，则使用硬编码默认值 `24h`。如果参数无法解析，请询问用户澄清。

在窗口上限应用 **15 分钟的后置缓冲**。许多分析和追踪工具存在摄取延迟；查询到 `now` 会低估最近事件。对于 `24h` 窗口，查询范围为 `[now - 24h - 15m, now - 15m]`。

## Core Principles

1. **像创始人一样阅读**。不要使用硬编码阈值。默认不要标记为“好”或“坏”——展示数字，让读者自行判断。
2. **单页**。目标为 30-40 行终端输出。如果报告过长，请裁剪。
3. **保存的报告中不包含 PII**。不要在磁盘写入的报告中包含用户邮箱、账户 ID 或消息内容。
4. **安全时并行，关键时序列**。分析和追踪查询并行执行；数据库查询串行执行以避免负载。
5. **通过已保存的报告记忆**。每次运行都会写入 `docs/pulse-reports/`，以便过去的脉冲可按时间线浏览。
6. **仅使用只读数据库访问**。如果数据库用作数据源，连接必须只读。访谈会拒绝读写凭证。数据库访问是可选的——许多产品仅用分析和追踪完成脉冲。
7. **可用时使用策略种子**。如果存在 `STRATEGY.md`，访谈会在提问前读取，并将产品名称和关键指标作为种子携带。数据源设置的目标是连接所需的任何连接，以实际测量这些指标。

## Execution Flow

### 第 0 阶段：按配置状态路由

**配置（预解析）：**
```bash
!`(top=$(git rev-parse --show-toplevel 2>/dev/null); [ -n "$top" ] && cat "$top/.compound-engineering/config.local.yaml" 2>/dev/null) || echo '__NO_CONFIG__'`
```

如果上述块包含 YAML 键值对，请提取下面“配置键”中列出的 `pulse_*` 键的值。  
如果显示 `__NO_CONFIG__`，说明文件不存在——视为首次运行。  
如果显示未解析的命令字符串，请使用原生文件读取工具（例如 Claude Code 中的 Read，Codex 中的 read_file）从仓库根目录读取 `.compound-engineering/config.local.yaml`。如果文件不存在，则视为首次运行。

**配置键：**

- `pulse_product_name` -- 字符串，用于报告标题。路由所必需：如果未设置，技能未配置。  
- `pulse_lookback_default` -- `1h`、`24h`、`7d`、`30d` 之一（默认：`24h`）  
- `pulse_primary_event` -- 字符串，参与事件名称  
- `pulse_value_event` -- 字符串，价值实现事件名称  
- `pulse_completion_events` -- 逗号分隔的 0-3 个事件名称字符串  
- `pulse_quality_scoring` -- `true` 或默认 `false`（仅 AI 产品）  
- `pulse_quality_dimension` -- 当 `pulse_quality_scoring` 为 true 时，评分为 1-5 的字符串；否则忽略  
- `pulse_analytics_source` -- 标识分析提供商的字符串（例如 `posthog`、`mixpanel`、`custom`）  
- `pulse_tracing_source` -- 标识追踪提供商的字符串（例如 `sentry`、`datadog`、`custom`）  
- `pulse_payments_source` -- 标识支付提供商的字符串（例如 `stripe`、`custom`）；如未使用请省略  
- `pulse_db_enabled` -- `true` 或默认 `false`；当为 `true` 时，读写数据库访问是脉冲的一部分  
- `pulse_metric_sources` -- 逗号分隔的 `metric=source` 对，给每个策略指标提供源覆盖（例如 `retention_d7=posthog,nps=delighted`）。未列出的策略指标回退到 `pulse_analytics_source`，并以 `(default source)` 标记呈现，以显示隐式路由。  
- `pulse_pending_metrics` -- 逗号分隔的策略文档指标名称字符串，等待仪表化；在每个脉冲报告中渲染为 `no data`，直到仪表化完成  
- `pulse_excluded_metrics` -- 逗号分隔的策略文档指标名称字符串，故意从脉冲中排除；指标保留在 `STRATEGY.md` 中，但不在脉冲报告中呈现  

**路由：**

- **`pulse_product_name` 未设置（或配置文件缺失）** -> 首次运行。进入第 1 阶段（访谈），然后进入第 2 阶段。  
- **`pulse_product_name` 已设置** -> 跳至 **第 2 阶段**。  

如果参数为 `setup`、`reconfigure` 或 `edit config`，则无论配置状态如何，都进入第 1 阶段。

### 第 1 阶段：首次运行访谈

#### 1.0 从策略中种子（如可用）

在提问之前，使用原生文件读取工具读取 `STRATEGY.md`。如果文件存在，请提取：

- 产品名称来自 YAML 前置内容中的 `name` 键；如果缺失，则回退到 H1 标题（去掉尾部 ` Strategy` 后缀，例如 `# Spiral Strategy` -> `Spiral`）。  
- 关键指标列表来自 `## Key metrics` 部分，每行一个。  

通过展示提取的内容开启访谈：宣布已找到策略文档，显示种子产品名称和将用于事件/数据设置的关键指标列表，并邀请用户在继续之前纠正任何内容。  

如果 `STRATEGY.md` 不存在，请在聊天中明确说明：文件中没有策略文档，正在从零开始运行设置，并提及如果先运行 `ce-strategy`，可以稍后为脉冲提供种子。

#### 1.1 访谈

读取 `references/interview.md`。此加载为必需——其中包含推迟规则、反模式示例以及指标到源的映射逻辑。  

按以下顺序进行访谈：

1. 产品名称（确认或编辑种子值）  
2. 主参与事件  
3. 价值实现事件  
4. 完成或转化（0-3）  
5. 质量评分（可选，仅 AI 产品）  
6. 数据源——为每个已同意的指标和事件建立连接。倾向于 MCP。拒绝读写数据库访问。数据库完全可选。  
7. 系统性能——针对主要错误和延迟的简短推荐设置。用户对此通常没有强烈意见；展示默认值并接受。  
8. 默认回溯窗口  

在每个部分应用 `references/interview.md` 中的推迟规则。将用户提出的每个指标、事件和信号视为 **SMART**（具体、可测量、可执行、相关、及时）标准，详见 `references/interview.md` 的“总体规则”——对任何含糊、炫耀或不可执行的内容进行推迟。  

如果用户提供读写数据库访问，拒绝并提供 `references/interview.md` 第 6 节中记录的替代方案。  

将捕获的配置写入 `<repo-root>/.compound-engineering/config.local.yaml`，使用 `pulse_*` 键的扁平结构，遵循 `references/interview.md` 中“配置文件结构”所述的模式。使用 `git rev-parse --show-toplevel` 解析仓库根目录。写入时：  
(1) 若文件或目录不存在，创建 `.compound-engineering/` 并写入 YAML 文件；  
(2) 若文件存在，将新键合并到现有 YAML，保留任何非脉冲键（如 `work_delegate_*`）不变。  
若 `.compound-engineering/config.local.yaml` 尚未被仓库的 `.gitignore` 覆盖，写入前先询问是否添加条目。将生成的脉冲块展示给用户，并提供一次编辑机会。  

配置写入后，执行 `references/interview.md` 第 9 节中的**调度建议**：建议设置定期运行，让用户按节奏获取脉冲，而不是记得手动运行。接受 yes/no/later。若是 yes，交给当前工具包暴露的调度原语——若已安装插件 `schedule` 技能，则使用它；否则说明调度是平台特定的（cron、GitHub Actions、主机自身自动化），并给出简短提示说明需要运行的内容。不要内联调度。随后进入第 2 阶段。
### 阶段 2：运行 Pulse

如果阶段 1 已运行（首次运行，或使用 `setup`/`reconfigure` 参数），请使用本地文件读取工具重新读取仓库根目录下的 `.compound-engineering/config.local.yaml`，以获取在阶段 1 审核步骤中接受的任何编辑。否则，使用已在阶段 0 提取的 `pulse_*` 值。对任何未设置的设置应用硬默认值（参见阶段 0 “配置键”）。

#### 2.1 Dispatch Queries

以 **并行** 方式运行这些（不同工具，无共享负载）：

- 产品分析查询（主要事件计数、价值实现计数、完成数、转化率）在窗口内
- 应用追踪查询（按类别的错误计数、延迟分布、前五错误签名）在窗口内
- 支付查询（如已配置）（新客户、流失、收入变化）在窗口内

随后以 **串行** 方式运行这些（在并行批次之后）：

- 只读数据库查询。一次一个。仅限紧凑、范围明确的查询。绝不对大型表进行全表扫描。如果数据库查询会很昂贵，请跳过并注明 “DB 查询已跳过（估计成本过高）”。

#### 2.2 Optional: Sample Quality Scoring

如果 `pulse_quality_scoring` 为 `true`（仅适用于 AI 产品），从窗口中抽样最多 10 个会话或对话，并根据记录在 `pulse_quality_dimension` 的维度为每个评分 1-5。

**评分纪律**：当会话看起来正常时，默认评分为 4 或 5。将 1-3 预留给具有明显失败模式的会话（产品给出错误答案、用户卡住、错误出现）。如果所有会话均评分为 3，则标准过于严格；如果所有会话均评分为 5，则标准过于宽松。

**评分摘要中不包含 PII**。捕获计数分布（例如，“8x 5, 1x 4, 1x 2”）并对任何评分低于 4 的会话做简短匿名说明。不要在保存的报告中包含消息内容或用户标识符。

#### 2.3 Assemble the Report

读取 `references/report-template.md`。使用查询结果填充模板。按顺序包含四个部分：

1. **Headlines** - 2-3 行总结窗口
2. **Usage** - 主要参与度、价值实现、完成数、质量样本
3. **System performance** - 延迟（p50/p95/p99）以及按计数排名前 5 的错误，每个错误附一行说明
4. **Followups** - 1-5 个值得调查的事项

保持总行数为 30-40 行。如某部分内容稀少，请保持稀少；不要填充。

#### 2.4 Write the Report

将报告保存到 `docs/pulse-reports/YYYY-MM-DD_HH-MM.md`，使用运行时的本地时间。若 `docs/pulse-reports/` 不存在，请创建。

在聊天中展示 Headlines 和最重要的 Followup。提供完整文件路径，以便用户打开已保存的报告。

### 阶段 3：Routine Hook

第一轮设置已提供调度（参见阶段 1.1 结束）。阶段 3 是对临时运行的轻量级重新呈现：

- 如果参数是已知的调度关键字（`daily`、`hourly`、`weekly`），请注明此运行为临时运行，并建议通过工具可用的原语（插件内的 `schedule` 技能，如存在；否则使用平台原生选项）进行调度，以实现周期性运行。
- 如果文件中没有调度且用户已执行第三次或更晚的 Pulse 运行，请一次性提及调度可用。不要在每次运行时催促。

永不自动调度。任何调度交接均需明确确认。

## 本技能不做的事

- 不报告“已发布内容”。已发布的工作保存在问题跟踪器和提交历史中，而非此处。Pulse 仅关注用户体验和系统性能。
- 不设置阈值或向用户发出警报。由读者自行解释。
- 不在保存的报告中保留 PII。
- 不修改数据库或任何外部系统。所有查询均为只读。
- 不替代追踪仪表盘或分析工具。它整合了单页阅读；深入调查仍使用原生工具。

## 进一步了解

“像创始人一样阅读”的姿态和单页限制是有意为之。拥有 40 个指标的仪表盘会导致注意力分散；一页包含恰当的四个部分能迫使读者关注重要事项。保存报告文件夹旨在成为团队的工作记忆，而非数据仓库——过去的 Pulse 可被 grep、diff 并可丢弃。
