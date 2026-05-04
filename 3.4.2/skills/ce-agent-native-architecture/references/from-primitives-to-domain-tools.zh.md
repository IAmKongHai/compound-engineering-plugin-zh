<overview>
从纯粹的原语开始：bash、文件操作、基本存储。这证明了架构可行，并揭示了代理真正需要的东西。随着模式出现，故意添加领域特定工具。本文档涵盖了从原语到领域工具的演进时机和方式，以及何时升级为优化代码。
</overview>

<start_with_primitives>
## Start with Pure Primitives

Begin every agent-native system with the most atomic tools possible:

- `read_file` / `write_file` / `list_files`
- `bash` (for everything else)
- Basic storage (`store_item` / `get_item`)
- HTTP requests (`fetch_url`)

**Why start here:**

1. **Proves the architecture** - If it works with primitives, your prompts are doing their job
2. **Reveals actual needs** - You'll discover what domain concepts matter
3. **Maximum flexibility** - Agent can do anything, not just what you anticipated
4. **Forces good prompts** - You can't lean on tool logic as a crutch

### Example: Starting Primitive

```typescript
// 仅使用这些
const tools = [
  tool("read_file", { path: z.string() }, ...),
  tool("write_file", { path: z.string(), content: z.string() }, ...),
  tool("list_files", { path: z.string() }, ...),
  tool("bash", { command: z.string() }, ...),
];

// 提示处理领域逻辑
const prompt = `
When processing feedback:
1. Read existing feedback from data/feedback.json
2. Add the new feedback with your assessment of importance (1-5)
3. Write the updated file
4. If importance >= 4, create a notification file in data/alerts/
`;
```
</start_with_primitives>

<when_to_add_domain_tools>
## When to Add Domain Tools

As patterns emerge, you'll want to add domain-specific tools. This is good—but do it deliberately.

### Vocabulary Anchoring

**Add a domain tool when:** The agent needs to understand domain concepts.

A `create_note` tool teaches the agent what "note" means in your system better than "write a file to the notes directory with this format."

```typescript
// 没有领域工具 - 代理必须推断结构
await agent.chat("Create a note about the meeting");
// 代理：写入... notes/? documents/? 什么格式？

// 有领域工具 - 词汇已锚定
tool("create_note", {
  title: z.string(),
  content: z.string(),
  tags: z.array(z.string()).optional(),
}, async ({ title, content, tags }) => {
  // 工具强制结构，代理理解“note”
});
```

### Guardrails

**Add a domain tool when:** Some operations need validation or constraints that shouldn't be left to agent judgment.

```typescript
// publish_to_feed 可能强制执行格式要求或内容政策
tool("publish_to_feed", {
  bookId: z.string(),
  content: z.string(),
  headline: z.string().max(100),  // 强制标题长度
}, async ({ bookId, content, headline }) => {
  // 验证内容是否符合准则
  if (containsProhibitedContent(content)) {
    return { text: "内容不符合准则", isError: true };
  }
  // 强制正确结构
  await feedService.publish({ bookId, content, headline, publishedAt: new Date() });
});
```

### Efficiency

**Add a domain tool when:** Common operations would take many primitive calls.

```typescript
// 原始方法：多次调用
await agent.chat("Get book details");
// 代理：读取 library.json，解析，查找书籍，读取 full_text.txt，读取 introduction.md...

// 领域工具：一次调用完成常见操作
tool("get_book_with_content", { bookId: z.string() }, async ({ bookId }) => {
  const book = await library.getBook(bookId);
  const fullText = await readFile(`Research/${bookId}/full_text.txt`);
  const intro = await readFile(`Research/${bookId}/introduction.md`);
  return { text: JSON.stringify({ book, fullText, intro }) };
});
```
</when_to_add_domain_tools>

<the_rule>
## The Rule for Domain Tools

**Domain tools should represent one conceptual action from the user's perspective.**

They can include mechanical validation, but **judgment about what to do or whether to do it belongs in the prompt**.

### Wrong: Bundles Judgment

```typescript
// 错误 - analyze_and_publish 将判断捆绑到工具中
tool("analyze_and_publish", async ({ input }) => {
  const analysis = analyzeContent(input);      // 工具决定如何分析
  const shouldPublish = analysis.score > 0.7;  // 工具决定是否发布
  if (shouldPublish) {
    await publish(analysis.summary);            // 工具决定发布什么
  }
});
```

### Right: One Action, Agent Decides

```typescript
// 正确 - 分离工具，代理决定
tool("analyze_content", { content: z.string() }, ...);  // 返回分析
tool("publish", { content: z.string() }, ...);          // 发布代理提供的内容

// 提示：'分析内容。如果质量高，则发布摘要。'
// 代理决定“高质量”是什么意思以及要写什么摘要。
```

### The Test

Ask: "Who is making the decision here?"

- If the answer is "the tool code" → you've encoded judgment, refactor
- If the answer is "the agent based on the prompt" → good

</the_rule>

<keep_primitives_available>
## Keep Primitives Available

**Domain tools are shortcuts, not gates.**

Unless there is a specific reason to restrict access ( security … ) the agent should still be able to use underlying primitives for edge cases.

```typescript
// 领域工具用于常见情况
tool("create_note", { title, content }, ...);

// 但原语仍可用于边缘情况
tool("read_file", { path }, ...);
tool("write_file", { path, content }, ...);

// 代理可以正常使用 create_note … 但对于奇怪的边缘情况：
// 在非标准位置创建带自定义元数据的笔记
// → 代理直接使用 write_file
```

### When to Gate

限制（使领域工具成为唯一方式）适用于：

- **安全性：** 用户身份验证、支付处理
- **数据完整性：** 必须维护不变式的操作
- **审计要求：** 必须以特定方式记录的操作

**默认是开放的。** 当你对某事进行限制时，要有明确的理由并做出有意识的决定。

</keep_primitives_available>

<graduating_to_code>
## Graduating to Code

Some operations will need to move from agent‑orchestrated to optimized code for performance or reliability.

### The Progression

```
阶段 1：代理在循环中使用原语
         → 灵活，验证概念
         → 缓慢，可能昂贵

阶段 2：为常见操作添加领域工具
         → 更快，仍由代理编排
         → 代理仍决定何时/是否使用

阶段 3：对于热点路径，使用优化代码实现
         → 快速，确定性
         → 代理仍可触发，但执行由代码完成
```

### Example Progression

**Stage 1: Pure primitives**
```markdown
提示：'当用户请求摘要时，读取 /notes 中的所有笔记，分析它们，并将摘要写入 /summaries/{date}.md'

代理：调用 read_file 20 次，推理内容，写入摘要
时间：30 秒，50k 令牌
```

**Stage 2: Domain tool**
```typescript
tool("get_all_notes", {}, async () => {
  const notes = await readAllNotesFromDirectory();
  return { text: JSON.stringify(notes) };
});

// 代理仍决定如何总结，但检索更快
// 时间：10 秒，30k 令牌
```

**Stage 3: Optimized code**
```typescript
tool("generate_weekly_summary", {}, async () => {
  // 整个操作在代码中完成，针对热点路径
  const notes = await getNotes({ since: oneWeekAgo });
  const summary = await generateSummary(notes);  // 可以使用更便宜的模型
  await writeSummary(summary);
  return { text: "Summary generated" };
});

// 代理仅触发它
// 时间：2 秒，5k 令牌
```

### The Caveat

**即使操作升级为代码，代理仍应能够：**

1. 触发优化后的操作本身
2. 对于优化路径未处理的边缘情况，回退到原语

升级是为了效率。**平价仍然保持。** 代理在优化后不会失去功能。

</graduating_to_code>

<decision_framework>
## Decision Framework

### Should I Add a Domain Tool?

| Question | If Yes |
|----------|--------|
| 代理是否对该概念的含义感到困惑？ | 添加以锚定词汇 |
| 此操作是否需要验证，代理不应决定？ | 添加防护措施 |
| 这是否是常见的多步骤操作？ | 添加以提高效率 |
| 更改行为是否需要代码更改？ | 保持为提示 |

### Should I Graduate to Code?

| Question | If Yes |
|----------|--------|
| 此操作是否被频繁调用？ | 考虑升级 |
| 延迟是否显著重要？ | 考虑升级 |
| 令牌成本是否成问题？ | 考虑升级 |
| 你需要确定性行为吗？ | 升级为代码 |
| 此操作是否需要复杂的状态管理？ | 升级为代码 |

### Should I Gate Access?

| Question | If Yes |
|----------|--------|
| 是否存在安全要求？ | 适当限制 |
| 此操作是否必须维护数据完整性？ | 适当限制 |
| 是否存在审计/合规要求？ | 适当限制 |
| 仅仅是“更安全但无特定风险”？ | 保持原语可用 |

</decision_framework>

<examples>
## 示例

### 反馈处理演进

**阶段 1：仅使用原语**
```typescript
tools: [read_file, write_file, bash]
prompt: "Store feedback in data/feedback.json, notify if important"
// 代理自行确定 JSON 结构、重要性标准和通知方式
```

**阶段 2：为词汇提供领域工具**
```typescript
tools: [
  store_feedback,      // 锚定“feedback”概念并使用正确结构
  send_notification,   // 锚定“notify”，使用正确渠道
  read_file,           // 仍可用于边缘情况
  write_file,
]
prompt: "Store feedback using store_feedback. Notify if importance >= 4."
// 代理仍决定重要性，但词汇已锚定
```

**阶段 3：渐进式热路径**
```typescript
tools: [
  process_feedback_batch,  // 针对高容量处理进行优化
  store_feedback,          // 用于单个项目
  send_notification,
  read_file,
  write_file,
]
// 批处理是代码，但代理仍可在特殊情况下使用 store_feedback
```

### 何时不添加领域工具

**不要仅仅为了让事情更“干净”而添加领域工具：**
```typescript
// 不必要 - 代理可以组合原语
tool("organize_files_by_date", ...)  // 只需使用 move_file + 判断

// 不必要 - 将决策放错位置
tool("decide_file_importance", ...)  // 这属于提示领域
```

**如果行为可能改变，请不要添加领域工具：**
```typescript
// 坏的 - 代码锁定
tool("generate_standard_report", ...)  // 如果报告格式演变怎么办？

// 更好 - 保留在提示中
prompt: "Generate a report covering X, Y, Z. Format for readability."
// 可通过编辑提示调整格式
```
</examples>

<checklist>
## 检查清单：原语到领域工具

### 开始阶段
- [ ] 从纯原语开始（读取、写入、列出、bash）
- [ ] 在提示中编写行为，而不是工具逻辑
- [ ] 让模式从实际使用中出现

### 添加领域工具
- [ ] 明确理由：词汇锚定、护栏或效率
- [ ] 工具代表一个概念动作
- [ ] 判断保留在提示中，而非工具代码
- [ ] 原语仍与领域工具一起可用

### 过渡到代码
- [ ] 识别热路径（频繁、延迟敏感或昂贵）
- [ ] 优化版本不剥夺代理能力
- [ ] 边缘情况仍可回退到原语

### 门控决策
- [ ] 每个门控都有具体理由（安全、完整性、审计）
- [ ] 默认开放访问
- [ ] 门控是有意识的决定，而非默认
</checklist>
