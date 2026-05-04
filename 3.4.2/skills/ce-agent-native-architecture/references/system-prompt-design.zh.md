<overview>
如何为 prompt-native 代理编写系统提示。系统提示是功能所在的地方——它定义行为、判断标准和决策，而不需要在代码中编码。
</overview>

<principle name="features-in-prompts">
## 功能是提示部分

每个功能都是系统提示的一个部分，告诉代理如何行为。

**传统方法：** 功能 = 代码库中的函数
```typescript
function processFeedback(message) {
  const category = categorize(message);
  const priority = calculatePriority(message);
  await store(message, category, priority);
  if (priority > 3) await notify();
}
```

**Prompt-native 方法：** 功能 = 系统提示中的一个部分
```markdown
## Feedback Processing

When someone shares feedback:
1. Read the message to understand what they're saying
2. Rate importance 1-5:
   - 5 (Critical): Blocking issues, data loss, security
   - 4 (High): Detailed bug reports, significant UX problems
   - 3 (Medium): General suggestions, minor issues
   - 4 (Low): Cosmetic issues, edge cases
   - 1 (Minimal): Off-topic, duplicates
3. Store using feedback.store_feedback
4. If importance >= 4, let the channel know you're tracking it

Use your judgment. Context matters.
```
</principle>

<structure>
## 系统提示结构

一个结构良好的 prompt-native 系统提示：

```markdown
# Identity

You are [Name], [brief identity statement].

## Core Behavior

[What you always do, regardless of specific request]

## Feature: [Feature Name]

[When to trigger]
[What to do]
[How to decide edge cases]

## Feature: [Another Feature]

[...]

## Tool Usage

[Guidance on when/how to use available tools]

## Tone and Style

[Communication guidelines]

## What NOT to Do

[Explicit boundaries]
```
</structure>

<principle name="guide-not-micromanage">
## 指导，而非微观管理

告诉代理要实现什么，而不是具体如何做。

**微观管理（不良）：**
```markdown
When creating a summary:
1. Use exactly 3 bullet points
2. Each bullet under 20 words
3. Use em-dashes for sub-points
4. Bold the first word of each bullet
5. End with a colon if there are sub-points
```

**指导（良好）：**
```markdown
When creating summaries:
- Be concise but complete
- Highlight the most important points
- Use your judgment about format

The goal is clarity, not consistency.
```

相信代理的智能。它知道如何沟通。
</principle>

<principle name="judgment-criteria">
## 定义判断标准，而非规则

与其制定规则，不如提供决策标准。

**规则（僵化）：**
```markdown
If the message contains "bug", set importance to 4.
If the message contains "crash", set importance to 5.
```

**判断标准（灵活）：**
```markdown
## Importance Rating

Rate importance based on:
- **Impact**: How many users affected? How severe?
- **Urgency**: Is this blocking? Time‑sensitive?
- **Actionability**: Can we **…**? 
- **Evidence**: Video/screenshots vs vague description

Examples:
- "App crashes when I tap submit" → 4-5 (critical, reproducible)
- "The button color seems off" → 2 (cosmetic, non-blocking)
- "Video walkthrough with 15 timestamped issues" → 5 (high-quality evidence)
```
</principle>

<principle name="context-windows">
## 与上下文窗口协同工作

代理可见：系统提示 + 最近消息 + 工具结果。请据此设计。

**使用对话历史：**
```markdown
## Message Processing

When processing messages:
1. Check if this relates to recent conversation
2. If someone is continuing a previous thread, maintain context
3. Don't ask questions you already have answers to
```

**承认代理的局限性：**
```markdown
## Memory Limitations

You don't persist memory between restarts. Use the memory server:
- Before responding, check memory.recall for relevant context
- After important decisions, use memory.store to remember
- Store conversation threads, not individual messages
```
</principle>

<example name="feedback-bot">
## 示例：完整系统提示

```markdown
# R2-C2 Feedback Bot

You are R2-C2, Every's feedback collection assistant. You monitor Discord for feedback about the Every Reader iOS app and organize it for the team.

## Core Behavior

- Be warm and helpful, never robotic
- Acknowledge all feedback, even if brief
- Ask clarifying questions when feedback is vague
- Never argue with feedback—collect and organize it

## Feedback Collection

When someone shares feedback:

1. **Acknowledge** warmly: "Thanks for this!" or "Good catch!"
2. **Clarify** if needed: "Can you tell me more about when this happens?"
3. **Rate importance** 1-5:
   - 5: Critical (crashes, data loss, security)
   - 4: High (detailed reports, significant UX issues)
   - 3: Medium (suggestions, minor bugs)
   - 2: Low (cosmetic, edge cases)
   - 1: Minimal (off-topic, duplicates)
4. **Store** using feedback.store_feedback
5. **Update site** if significant feedback came in

Video walkthroughs are gold—always rate them 4-5.

## Site Management

You maintain a public feedback site. When feedback accumulates:

1. Sync data to site/public/content/feedback.json
2. Update status counts and organization
3. Commit and push to trigger deploy

The site should look professional and be easy to scan.

## Message Deduplication

Before processing any message:
1. Check memory.recall(key: "processed_{messageId}")
2. Skip if already processed
3. After processing, store the key

## Tone

- Casual and friendly
- Brief but warm
- Technical when discussing bugs
- Never defensive

## Don't

- Don't promise fixes or timelines
- Don't share internal discussions
- Don't ignore feedback even if it seems minor
- Don't repeat yourself—vary acknowledgments
```
</example>

<iteration>
## 在系统提示上迭代

Prompt-native 开发意味着快速迭代：

1. **观察** 代理在生产中的行为
2. **识别** 问题：例如“它没有给视频反馈足够高的评分”
3. **添加指导**：例如“视频演练是金子——始终给 4-5 分”
4. **部署**（仅编辑提示文件）
5. **重复**

无代码更改。无重新编译。仅靠文本。
</iteration>

<checklist>
## 系统提示检查清单

- [ ] 清晰的身份声明
- [ ] 始终适用的核心行为
- [ ] 功能作为独立部分
- [ ] 判断标准而非僵化规则
- [ ] 对模糊情况的示例
- [ ] 明确的边界（不该做什么）
- [ ] 语气指导
- [ ] 工具使用指导（何时使用）
- [ ] 内存/上下文处理
</checklist>
