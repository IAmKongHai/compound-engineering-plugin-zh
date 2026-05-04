~~~markdown
# {{product_name}} 脉冲 - {{window}} - {{YYYY-MM-DD HH:MM}} {{TZ}}

## 标题

- {{one-line headline capturing the most notable thing in the window}}
- {{optional second headline}}
- {{optional third headline}}

## 使用情况

- **主要参与度：** {{N events}} ({{delta vs prior window}})
- **价值实现：** {{N events}} ({{delta}}) - {{ratio vs engagement}}
- **完成/转化：**
  - {{conversion event 1}}: {{N}} ({{delta}})
  - {{conversion event 2}}: {{N}} ({{delta}})
- **策略指标（如已转移）：**
  - {{metric name}}: {{value}} ({{delta}})
- **质量样本（如已配置）：** {{distribution e.g. "8x 5, 1x 4, 1x 2"}}

## 系统性能

- **延迟：** p50 {{ms}}, p95 {{ms}}, p99 {{ms}} ({{delta vs prior window}})
- **最常见错误**（按出现次数降序前5名）：
  1. **{{error signature}}** - {{N occurrences}} - {{one-line context, no PII}}
  2. **{{error signature}}** - {{N occurrences}} - {{one-line context}}
  3. **{{error signature}}** - {{N occurrences}} - {{one-line context}}
  4. **{{error signature}}** - {{N occurrences}} - {{one-line context}}
  5. **{{error signature}}** - {{N occurrences}} - {{one-line context}}

## 后续

- {{One thing worth investigating next - specific enough to act on}}
- {{Another thing worth investigating}}
- {{3-5 items max; trim if thin}}

---
## 来源窗口：分析 [{{start}} -> {{end}}], 跟踪 [{{start}} -> {{end}}], 支付 [{{start}} -> {{end}}]. 尾随缓冲区：15m. 保存至 `docs/pulse-reports/{{YYYY-MM-DD}}_{{HH-MM}}.md` .
~~~

## 填写规则

- 使用真实数字，而非范围或含糊。若数字不确定，请在行内注明来源。
- 百分比增量比较当前窗口与前一个相等长度窗口（例如，`24h`，比较前一个`24h`）。若无法比较，则省略增量而非虚构。
- 无硬编码阈值。除非读者在设置时要求基于阈值的注释，否则不要标记“高”或“低”或将任何内容标红。
- 无个人身份信息。无电子邮件、无账户ID、无消息内容。
- 标题位于页面顶部。如果读者只阅读前三行，他们应了解最重要的事件。
- 如果存在`STRATEGY.md`，在组装报告前重新读取其`## Key metrics`部分。对于每个策略指标，决定如何呈现：
  - 若指标名称出现在`pulse_excluded_metrics`中，则从报告中省略。
  - 若指标名称出现在`pulse_pending_metrics`中，则在使用部分标记为`no data (instrumentation pending)`。
  - 否则，解析该指标的来源：在`pulse_metric_sources`（`metric=source`对的CSV）中查找；若存在，则使用该来源。若不存在，则回退到`pulse_analytics_source`并在指标行后追加`(default source)`以显示隐式路由。然后查询并呈现指标的当前值和增量。若查询返回无值，则仍包含并标记为`no data`。

## 变体

- 未配置系统性能工具：
  - 省略整个`## 系统性能`部分。
- 未选择质量评分：
  - 省略质量样本行。
- 单源设置（仅分析）：
  - 从页脚省略跟踪和支付来源窗口。
- 错误计数在设置时自定义
  - 遵循配置的计数。
  - 不要超出查询返回的范围进行填充或裁剪。

## 写后检查清单

- 总长度为30-40行（可±5）。
- 标题存在并以最重要的项目开头。
- 无硬编码阈值（“高错误率”，“低转化率”）。
- 无个人身份信息。扫描错误签名和后续是否包含用户电子邮件、ID或消息片段。
- 前5个错误（或配置的计数），不是前10个。若查询返回更多则裁剪。
- 从配置中转移的策略指标在使用中呈现，或标记为`no data`。
- 后续具体——每一项都应可作为句子执行。
- 文件名和文件内时间戳使用相同的墙钟时间。

## 在聊天中展示的内容

- 标题部分逐字
- 如果行动紧急，则首条后续
- 已保存的文件路径，以便用户打开完整报告
- 不要将完整报告粘贴到聊天中——文件即为产物。
