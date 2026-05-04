<overview>
如何重构现有代理代码以遵循提示原生原则。目标：将行为从代码迁移到提示中，并将工具简化为原语。
</overview>

<diagnosis>
## 诊断非提示原生代码

以下是代理非提示原生的迹象：

**将工作流编码到工具中的情况：**
```typescript
// 红旗：工具包含业务逻辑
tool("process_feedback", async ({ message }) => {
  const category = categorize(message);        // 代码中的逻辑
  const priority = calculatePriority(message); // 代码中的逻辑
  await store(message, category, priority);    // 代码中的编排
  if (priority > 3) await notify();            // 代码中的决策
});
```

**代理调用函数而不是自行推断：**
```typescript
// 红旗：代理只是一个函数调用者
"使用 process_feedback 处理传入的消息"
// 与之对比
"当收到反馈时，决定重要性，存储它，如果高则通知"
```

**对代理能力的人工限制：**
```typescript
// 红旗：工具阻止代理执行用户可以做的操作
tool("read_file", async ({ path }) => {
  if (!ALLOWED_PATHS.includes(path)) {
    throw new Error("不允许读取此文件");
  }
  return readFile(path);
});
```

**提示指定如何而非什么：**
```markdown
// 红旗：微观管理代理
创建摘要时：
1. 使用恰好 3 个要点
2. 每个要点必须少于 20 个单词
3. 使用破折号格式化子要点
4. 将每个要点的第一个单词加粗
```
</diagnosis>

<refactoring_workflow>
## 步骤式重构

**步骤 1：识别工作流工具**

列出所有工具。标记任何满足以下条件的工具：

- 包含业务逻辑（分类、计算、决定）
- 编排多个操作
- 代表代理做出决策
- 包含基于内容的条件逻辑（if/else）

**步骤 2：提取原语**

对于每个工作流工具，识别其底层原语：

| 工作流工具 | 隐藏原语 |
|---------------|-------------------|
| `process_feedback` | `store_item`, `send_message` |
| `generate_report` | `read_file`, `write_file` |
| `deploy_and_notify` | `git_push`, `send_message` |

**步骤 3：将行为迁移到提示**

将工作流工具中的逻辑提取并用自然语言表达：

```typescript
// 之前（在代码中）:
async function processFeedback(message) {
  const priority = message.includes("crash") ? 5 :
                   message.includes("bug") ? 4 : 3;
  await store(message, priority);
  if (priority >= 4) await notify();
}
```

```markdown
// 之后（在提示中）:
## 反馈处理

当有人分享反馈时：
1. 评估重要性 1-5：
   - 5：崩溃、数据丢失、安全问题
   - 4：带有清晰重现步骤的错误报告
   - 3：一般建议、轻微问题
2. 使用 store_item 存储
3. 如果重要性 >= 4，则通知团队

请自行判断。上下文比关键词更重要。
```

**步骤 4：将工具简化为原语**

```typescript
// 之前：1 个工作流工具
tool("process_feedback", { message, category, priority }, ...复杂逻辑...)

// 之后：2 个原语工具
tool("store_item", { key: z.string(), value: z.any() }, ...简单存储...)
tool("send_message", { channel: z.string(), content: z.string() }, ...简单发送...)
```

**步骤 5：移除人工限制**

```typescript
// 之前：受限能力
tool("read_file", async ({ path }) => {
  if (!isAllowed(path)) throw new Error("禁止访问");
  return readFile(path);
});

// 之后：完整能力
tool("read_file", async ({ path }) => {
  return readFile(path);  // 代理可以读取任何文件
});
// 对写操作使用审批门控，而非对读操作设置人工限制
```

**步骤 6：以结果而非过程进行测试**

不要测试“它是否调用了正确的函数？”，而是测试“它是否达成了预期结果？”

```typescript
// 之前：测试过程
expect(mockProcessFeedback).toHaveBeenCalledWith(...)

// 之后：测试结果
// 发送反馈 → 检查其已被合理重要性存储
// 发送高优先级反馈 → 检查是否已发送通知
```
</refactoring_workflow>

<before_after>
## 之前/之后示例

**示例 1：反馈处理**

之前：
```typescript
tool("handle_feedback", async ({ message, author }) => {
  const category = detectCategory(message);
  const priority = calculatePriority(message, category);
  const feedbackId = await db.feedback.insert({
    id: generateId(),
    author,
    message,
    category,
    priority,
    timestamp: new Date().toISOString(),
  });

  if (priority >= 4) {
    await discord.send(ALERT_CHANNEL, `来自 ${author} 的高优先级反馈`);
  }

  return { feedbackId, category, priority };
});
```

之后：
```typescript
// 简单存储原语
tool("store_feedback", async ({ item }) => {
  await db.feedback.insert(item);
  return { text: `已存储反馈 ${item.id}` };
});

// 简单消息原语
tool("send_message", async ({ channel, content }) => {
  await discord.send(channel, content);
  return { text: "已发送" };
});
```

系统提示：
```markdown
## 反馈处理

当有人分享反馈时：
1. 生成唯一 ID
2. 根据影响和紧急程度评估重要性 1-5
3. 使用 store_feedback 存储完整项目
4. 如果重要性 >= 4，则向团队频道发送通知

重要性指南：
- 5：关键（崩溃、数据丢失、安全）
- 4：高（详细错误报告，阻塞问题）
- 3：中（建议，轻微错误）
- 2：低（外观，边缘情况）
- 1：最低（无关，重复）
```

**示例 2：报告生成**

之前：
```typescript
tool("generate_weekly_report", async ({ startDate, endDate, format }) => {
  const data = await fetchMetrics(startDate, endDate);
  const summary = summarizeMetrics(data);
  const charts = generateCharts(data);

  if (format === "html") {
    return renderHtmlReport(summary, charts);
  } else if (format === "markdown") {
    return renderMarkdownReport(summary, charts);
  } else {
    return renderPdfReport(summary, charts);
  }
});
```

之后：
```typescript
tool("query_metrics", async ({ start, end }) => {
  const data = await db.metrics.query({ start, end });
  return { text: JSON.stringify(data, null, 2) };
});

tool("write_file", async ({ path, content }) => {
  writeFileSync(path, content);
  return { text: `已写入 ${path}` };
});
```

系统提示：
```markdown
## 报告生成

当被要求生成报告时：
1. 使用 query_metrics 查询相关指标
2. 分析数据并识别关键趋势
3. 创建清晰、格式良好的报告
4. 使用 write_file 按适当格式写入

请自行判断格式和结构。使其有用。
```
</before_after>

<common_challenges>
## 常见重构挑战

**“代理可能会犯错！”**

是的，你可以迭代。修改提示以添加指导：

```markdown
// 之前 评估重要性 1-5。
# 之后（如果代理持续评估过高）评估重要性 1-5。保持保守——大多数反馈为 2-3。仅在真正阻塞或关键问题时使用 4-5。
```

**“工作流很复杂！”**

复杂工作流仍可用提示表达。代理很聪明。

```markdown
处理视频反馈时：
1. 检查是否为 Loom、YouTube 或直接链接
2. 对于 YouTube，直接将 URL 传递给视频分析
3. 其他情况，先下载，然后分析
4. 提取带时间戳的问题
5. 根据问题密度和严重性进行评估
```

**“我们需要确定性行为！”**

某些操作应保留在代码中。没问题。提示原生并非全有全无。

保留在代码中：
- 安全验证
- 限速
- 审计日志
- 精确格式要求

迁移到提示中：
- 分类决策
- 优先级判断
- 内容生成
- 工作流编排

**“测试怎么办？”**

测试结果，而非过程：

- “给定此输入，代理是否实现了正确结果？”
- “存储的反馈是否具有合理的重要性评分？”
- “是否为真正高优先级项目发送了通知？”
</common_challenges>

<checklist>
## 重构检查清单

诊断：
- [ ] 列出了所有包含业务逻辑的工具
- [ ] 识别了对代理能力的人工限制
- [ ] 找到了微观管理 HOW 的提示

重构：
- [ ] 从工作流工具中提取了原语
- [ ] 将业务逻辑移至系统提示
- [ ] 移除了人工限制
- [ ] 将工具输入简化为数据，而非决策

验证：
- [ ] 代理使用原语实现相同结果
- [ ] 通过编辑提示即可改变行为
- [ ] 可以在不新增工具的情况下添加新功能
</checklist>
