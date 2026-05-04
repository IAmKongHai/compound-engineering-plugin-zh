# `/ce-optimize` 使用指南

## 该技能的用途

`/ce-optimize` 适用于以下硬件工程问题：

1. 你可以尝试多种代码或配置变体。  
2. 你可以对每个变体运行相同的评估。  
3. 你希望该技能保留好的变体并拒绝坏的变体。

它最适合“搜索空间并评分结果”的工作，而非一次性实现工作。

## 何时使用

当问题类似于以下情况时使用 `/ce-optimize`：

- “找到最小的内存限制，既能阻止 OOM 崩溃，又不浪费 RAM。”  
- “调优聚类参数，避免将所有内容压缩成一个垃圾聚类。”  
- “找到成本更低但仍能生成足够用于下游聚类的摘要的提示。”  
- “比较多种排名、检索、批处理或阈值策略在相同 harness 下的表现。”

当成功是客观且易于测量时，选择 `type: hard`：

- 内存使用  
- 延迟  
- 吞吐量  
- 测试通过率  
- 构建时间  

当数值指标可能被操纵或人类可用性重要时，选择 `type: judge`：

- 聚类连贯性  
- 搜索相关性  
- 摘要质量  
- 提示质量  
- 具有语义边缘案例的分类质量  

## 何时不使用

`/ce-optimize` 通常在以下情况下不是正确的工具：

- 修复明显且不需要实验  
- 没有可重复测量 harness  
- 搜索空间是虚假的，只有一个可行答案  
- 评估变体的成本过高，无法证明多次运行的合理性  

## 如何思考

模式是：

1. 定义目标。  
2. 先构建或验证测量 harness。  
3. 生成多种可行变体。  
4. 对每个变体运行相同的评估循环。  
5. 保留在不违反安全阈值的前提下提升目标的变体。

核心规则很简单：

- 如果硬指标捕捉到“更好”，则优化硬指标。  
- 如果硬指标可以被操纵，则添加 LLM-as-judge。

例如，降低聚类阈值可能会增加聚类覆盖率。听起来不错，直到所有内容都聚集到一个巨大的聚类中。硬指标可能会说“已改进”；LLM 判断者采样真实聚类后可能会说“这太糟糕了”。

## 首次运行建议

对于首次运行：

- 优先使用 `execution.mode: serial`  
- 设置 `execution.max_concurrent: 1`  
- 保持 `stopping.max_iterations` 较小  
- 保持 `stopping.max_hours` 较小  
- 在基线可信之前避免新依赖  
- 在 judge 模式下，使用小样本和低成本上限  

首次运行的目标是验证 harness，而不是立即赢得优化。

## 示例提示

### 1. 内存调优

```text
Use /ce-optimize to find the smallest memory setting that keeps this service stable under our load test.

The current container limit is 512 MB and the app sometimes OOM-crashes. Do not just jump to 8 GB. Try a small set of realistic memory limits, run the same load test for each one, and score the results using:
- did the process OOM
- did tail latency spike badly
- did GC pauses become excessive

Prefer the smallest memory limit that passes the guard rails.
```

### 2. 聚类质量

```text
Use /ce-optimize to improve issue and PR clustering quality.

We have about 18k open issues and PRs. We want to test changes that improve clustering quality, reduce singleton clusters, and improve match quality within each cluster.

Do not mutate the shared default database. Copy it for the run, then use per-experiment copies when needed.

Do not optimize only for coverage. Use LLM-as-judge to sample clusters and confirm they still preserve real semantic similarity instead of collapsing into giant low-quality clusters.
```

### 3. 提示优化

```text
Use /ce-optimize to create a summarization prompt for issues and PRs that minimizes token spend while still producing summaries that are good enough for downstream clustering.

I want the loop to compare prompt variants, measure token cost, and judge whether the summaries preserve the distinctions needed to cluster related issues together without merging unrelated ones.
```

## 在硬指标与 Judge 模式之间选择

仅使用硬指标时：

- “更好”从数字上显而易见。

添加 judge 模式时：

- 数字可以提升，而实际输出变差。

常见模式：

- 硬门拒绝错误输出。  
- Judge 模式为存活候选者评分以评估实际可用性。

这种混合设置通常是排名、聚类和提示工作的最佳默认方案。
