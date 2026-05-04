# `ce-optimize`

运行迭代优化循环，适用于可以尝试多种变体并使用相同测量设置进行评分的问题。

## 何时使用

使用 `/ce-optimize` 的情况：

- 正确的更改一开始并不明显
- 你可以生成多个可行的变体
- 你拥有可重复的测量工具
- “更好”可以用硬指标或 LLM-as-judge 评估来表达

适用场景：

- 调优内存、超时、并发或批量大小设置，能够测量崩溃、延迟、吞吐量或错误率
- 改进聚类、排名、搜索或推荐质量，硬指标单独无法被操纵
- 优化提示，既关注输出质量又关注 token 成本

通常不适用：

- 一次性 bug 修复且根本原因明显
- 没有可重复测量工具的更改
- “更好”无法被一致测量或评判的问题

## 快速开始

- 以 [`references/example-hard-spec.yaml`](./references/example-hard-spec.yaml) 开始，设定目标指标
- 以 [`references/example-judge-spec.yaml`](./references/example-judge-spec.yaml) 开始，语义重要且需要 LLM-as-judge 时使用
- 先以串行、规模小、成本低的方式运行第一次，直到测量工具可靠
- 在基线和评估循环稳定之前，避免引入新依赖

## 文档

- [`SKILL.md`](./SKILL.md)：完整的编排工作流和运行时规则
- [`references/usage-guide.md`](./references/usage-guide.md)：示例提示和实用的“何时/如何使用此技能”指导
- [`references/optimize-spec-schema.yaml`](./references/optimize-spec-schema.yaml)：优化规范模式
- [`references/experiment-log-schema.yaml`](./references/experiment-log-schema.yaml)：实验日志模式
