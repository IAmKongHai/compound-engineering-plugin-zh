<overview>
Agent-native 架构对产品的体验产生影响，而不仅仅是它们的构建方式。本文档涵盖了复杂性的渐进式披露、通过代理使用发现潜在需求，以及设计与风险和可逆性相匹配的批准流程。
</overview>

<progressive_disclosure>
## 复杂性的渐进式披露

最好的 Agent-native 应用程序起步简单，但功能无穷。

### Excel 类比

Excel 是典型例子：你可以用它做购物清单，也可以构建复杂的财务模型。相同的工具，使用深度截然不同。

Claude Code 具备这种特性：修复一个错别字，或重构整个代码库。界面相同——自然语言——但能力随需求扩展。

### 模式

Agent-native 应用程序应追求以下目标：

**简单入口：** 基础请求立即生效，无学习曲线
```
User: "Organize my downloads"
Agent: [Does it immediately, no configuration needed]
```

**可发现的深度：** 用户在探索中发现可以做更多
```
User: "Organize my downloads by project"
Agent: [Adapts to preference]

User: "Every Monday, review last week's downloads"
Agent: [Sets up recurring workflow]
```

**无上限：** 高级用户可以以你未预料的方式推动系统
```
User: "Cross-reference my downloads with my calendar and flag
       anything I downloaded during a meeting that I haven't
       followed up on"
Agent: [Composes capabilities to accomplish this]
```

### 这如何产生

这不是你直接设计的东西。它 **自然从架构中产生：**

1. 当功能是提示，工具可组合时…
2. 用户可以从简单开始（“organize my downloads”）…
3. 并逐步发现复杂性（“every Monday, review last week's…”）…
4. 你无需显式构建每个层级

代理在用户所在的位置相遇。

### 设计启示

- **不要强制提前配置** - 让用户立即开始
- **不要隐藏功能** - 通过使用让它们可发现
- **不要限制复杂度** - 如果代理能做到，让用户去请求
- **提供提示** - 帮助用户发现可能性
</progressive_disclosure>

<latent_demand_discovery>
## 潜在需求发现

传统产品开发：想象用户想要什么，构建它，看看你是否正确。

Agent-native 产品开发：构建一个强大的基础，观察用户让代理做什么，正式化出现的模式。

### 转变

**传统方法：**
```
1. 想象用户可能想要的功能
2. 构建它们
3. 发布
4. 希望你猜对了
5. 如有错误，重建
```

**Agent-native 方法：**
```
1. 构建强大基础（原子工具、对等）
2. 发布
3. 用户让代理做事
4. 观察他们在请求什么
5. 模式出现
6. 将模式正式化为领域工具或提示
7. 重复
```

### 飞轮

```
用原子工具和对等构建
           ↓
用户请求你未预料到的事
           ↓
代理组合工具完成它们
（或失败，揭示能力缺口）
           ↓
你观察请求中的模式
           ↓
添加领域工具或提示以优化常见模式
           ↓
（重复）
```

### 你学到的

**当用户请求且代理成功时：**
- 这是一个真实需求
- 你的架构支持它
- 如果常见，考虑用领域工具优化

**当用户请求且代理失败时：**
- 这是一个真实需求
- 你有能力缺口
- 修复缺口：添加工具、修复对等、改进上下文

**当用户不请求某事时：**
- 也许他们不需要
- 或者他们不知道它可能（能力隐藏）

### 实施

**记录代理请求：**
```typescript
async function handleAgentRequest(request: string) {
  // Log what users are asking for
  await analytics.log({
    type: 'agent_request',
    request: request,
    timestamp: Date.now(),
  });

  // Process request...
}
```

**跟踪成功/失败：**
```typescript
async function completeAgentSession(session: AgentSession) {
  await analytics.log({
    type: 'agent_session',
    request: session.initialRequest,
    succeeded: session.status === 'completed',
    toolsUsed: session.toolCalls.map(t => t.name),
    iterations: session.iterationCount,
  });
}
```

**回顾模式：**
- 用户最常请求什么？
- 失败了什么？为什么？
- 哪些会受益于领域工具？
- 哪些需要更好的上下文注入？

### 示例：发现“每周回顾”

```
第1周：用户开始请求“summarize my activity this week”
        Agent: Composes list_files + read_file, works but slow

第2周：更多用户请求类似内容
        模式出现：每周回顾很常见

第3周：为每周回顾添加提示部分
        更快、更一致，仍保持灵活

第4周：如果仍然常见且性能重要
        添加领域工具：generate_weekly_summary
```

你不必猜测每周回顾会受欢迎。你发现了它。
</latent_demand_discovery>

<approval_and_agency>
## 批准与用户代理

当代理采取未经请求的行动——自己做事而不是响应明确请求时，你需要决定授予多少自主权。

> **注意：** 该框架适用于未经请求的代理行动。如果用户明确要求代理做某事（“发送那封邮件”），那已经是批准——代理只需执行。

### 风险/可逆性矩阵

考虑两个维度：
- **风险（Stakes）：** 如果出错会有多大影响？
- **可逆性（Reversibility）：** 逆转有多容易？

| 风险 | 可逆性 | 模式 | 示例 |
|------|--------|------|------|
| 低 | 容易 | **Auto-apply** | 组织文件 |
| 低 | 难 | **Quick confirm** | 发布到私人动态 |
| 高 | 容易 | **Suggest + apply** | 可撤销的代码更改 |
| 高 | 难 | **Explicit approval** | 发送邮件、付款 |

### 详细模式

**Auto-apply（低风险，易逆转）：**
```
Agent: [Organizes files into folders]
Agent : "I organized your downloads into folders by type.
        You can undo with Cmd + Z or move them back."
```
用户不需要批准——易于撤销且影响不大。

**Quick confirm（低风险，难逆转）：**
```
Agent : "I drafted a post about your reading insights.
        Publish to your feed?"
        [Publish] [Edit first] [Cancel]
```
一键确认，因为风险低，但难以撤销发布。

**Suggest + apply（高风险，易逆转）：**
```
Agent : "I recommend these code changes to fix the bug:
        [Shows diff]
        Apply? Changes can be reverted with git."
        [Apply] [Modify] [Cancel]
```
展示将要发生的事，明确逆转方式。

**Explicit approval（高风险，难逆转）：**
```
Agent : "I've drafted this email to your team about the deadline change:
        [Shows full email]
        This will send immediately and cannot be unsent.
        Type 'send' to confirm."
```
需要明确操作，后果清晰。

### 实现

```swift
enum ApprovalLevel {
    case autoApply       // Just do it
    case quickConfirm    // One-tap approval
    case suggestApply    // Show preview, ask to apply
    case explicitApproval // Require explicit confirmation
}

func approvalLevelFor(action: AgentAction) -> ApprovalLevel {
    let stakes = assessStakes(action)
    let reversibility = assessReversibility(action)

    switch (stakes, reversibility) {
    case (.low, .easy): return .autoApply
    case (.low, .hard): return .quickConfirm
    case (.high, .easy): return .suggestApply
    case (.high, .hard): return .explicitApproval
    }
}

func assessStakes(_ action: AgentAction) -> Stakes {
    switch action {
    case .organizeFiles: return .low
    case .publishToFeed: return .low
    case .modifyCode: return .high
    case .sendEmail: return .high
    case .makePayment: return .high
    }
}

func assessReversibility(_ action: AgentAction) -> Reversibility {
    switch action {
    case .organizeFiles: return .easy  // Can move back
    case .publishToFeed: return .hard  // People might see it
    case .modifyCode: return .easy     // Git revert
    case .sendEmail: return .hard      // Can't unsend
    case .makePayment: return .hard    // Money moved
    }
}
```

### 自我修改考虑

当代理可以修改自己的行为——更改提示、更新偏好、调整工作流——目标是：

1. **可见性：** 用户能看到更改
2. **理解：** 用户理解影响
3. **回滚：** 用户能撤销更改

批准流程是实现这一点的一种方式。带有易于回滚的审计日志可能是另一种方式。**原则是：让它可读。**

```swift
// When agent modifies its own prompt
func agentSelfModify(change: PromptChange) async {
    // Log the change
    await auditLog.record(change)

    // Create checkpoint for rollback
    await createCheckpoint(currentState)

    // Notify user (could be async/batched)
    await notifyUser("I've adjusted my approach: \(change.summary)")

    // Apply change
    await applyChange(change)
}
```
</approval_and_agency>

<capability_visibility>
</capability_visibility>
## 能力可见性

用户需要发现代理可以做什么。隐藏的功能会导致功能被低估。

### 问题

```
User: "Help me with my reading"
Agent: "What would you like help with?"
// Agent doesn't mention it can publish to feed, research books,
// generate introductions, analyze themes...
```

代理可以做这些事情，但用户不知道。

### 解决方案

**入门提示：**
```
Agent: "I can help you with your reading in several ways:
        - Research any book (web search + save findings)
        - Generate personalized introductions
        - Publish insights to your reading feed
        - Analyze themes across your library
        What interests you?"
```

**情境建议：**
```
User: "I just finished reading 1984"
Agent: "Great choice! Would you like me to:
        - Research historical context?
        - Compare it to other books in your library?
        - Publish an insight about it to your feed?"
```

**渐进式揭示：**
```
// After user uses basic features
Agent: "By the way, you can also ask me to set up
        recurring tasks, like 'every Monday, review my
        reading progress.' Just let me know!"
```

### 平衡

- **不要一次性展示所有功能**  
- **自然地通过使用来展示功能**  
- **不要假设用户会自行发现功能**  
- **在相关时让功能可见**  
</capability_visibility>

<designing_for_trust>
## 为信任而设计

代理原生应用需要信任。用户赋予 AI 重要能力。通过以下方式建立信任：

### 透明度

- 显示代理正在做什么（工具调用、进度）  
- 在重要时解释推理  
- 让所有代理工作可检查（文件、日志）  

### 可预测性

- 对相似请求保持一致行为  
- 明确何时需要批准  
- 代理可访问内容无意外  

### 可逆性

- 轻松撤销代理操作  
- 在重大更改前设置检查点  
- 明确的回滚路径  

### 控制

- 用户可随时停止代理  
- 用户可调整代理行为（提示、偏好）  
- 用户可根据需要限制功能  

### 实现

```swift
struct AgentTransparency {
    // Show what's happening
    func onToolCall(_ tool: ToolCall) {
        showInUI("Using \(tool.name)...")
    }

    // Explain reasoning
    func onDecision(_ decision: AgentDecision) {
        if decision.needsExplanation {
            showInUI("I chose this because: \(decision.reasoning)")
        }
    }

    // Make work inspectable
    func onOutput(_ output: AgentOutput) {
        // All output is in files user can see
        // Or in visible UI state
    }
}
```
</designing_for_trust>

<checklist>
## 产品设计检查清单

### 渐进式披露

- [ ] 基本请求立即工作（无配置）  
- [ ] 通过使用可发现深度  
- [ ] 没有人为设定的复杂度上限  
- [ ] 提供功能提示  

### 潜在需求发现

- [ ] 记录代理请求  
- [ ] 跟踪成功/失败  
- [ ] 定期审查模式  
- [ ] 将常见模式正式化为工具/提示  

### 批准与代理

- [ ] 评估每种操作类型的风险  
- [ ] 评估每种操作类型的可逆性  
- [ ] 批准模式匹配风险/可逆性  
- [ ] 自我修改可读（可见、可理解、可逆）  

### 能力可见性

- [ ] 入门时展示关键功能  
- [ ] 提供情境建议  
- [ ] 不期望用户猜测可能性  

### 信任

- [ ] 代理动作透明  
- [ ] 行为可预测  
- [ ] 操作可逆  
- [ ] 用户拥有控制权  
</checklist>
