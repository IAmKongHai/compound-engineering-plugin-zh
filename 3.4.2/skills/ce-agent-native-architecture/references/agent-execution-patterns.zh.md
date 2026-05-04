<overview>
代理执行模式，用于构建健壮的代理循环。本节涵盖代理如何发出完成信号、跟踪部分进度以便恢复、选择合适的模型层级以及处理上下文限制。
</overview>

<completion_signals>
## 完成信号

代理需要一种明确的方式来表示“我完成了”。

### 反模式：启发式检测

通过启发式检测完成情况是脆弱的：

- 连续迭代没有工具调用
- 检查预期的输出文件
- 跟踪“无进展”状态
- 基于时间的超时

这些在边缘情况中会失效并产生不可预测的行为。

### 模式：显式完成工具

提供一个 `complete_task` 工具：

- 接受已完成工作的摘要
- 返回一个停止循环的信号
- 在所有代理类型中表现一致

```typescript
tool("complete_task", {
  summary: z.string().describe("Summary of what was accomplished"),
  status: z.enum(["success", "partial", "blocked"]).optional(),
}, async ({ summary, status = "success" }) => {
  return {
    text: summary,
    shouldContinue: false,  // Key: signals loop should stop
  };
});
```

### ToolResult 模式

将工具结果结构化，以区分成功与继续：

```swift
struct ToolResult {
    let success: Bool           // Did tool succeed?
    let output: String          // What happened?
    let shouldContinue: Bool    // Should agent loop continue?
}

// Three common cases:
extension ToolResult {
    static func success(_ output: String) -> ToolResult {
        // Tool succeeded, keep going
        ToolResult(success: true, output: output, shouldContinue: true)
    }

    static func error(_ message: String) -> ToolResult {
        // Tool failed but recoverable, agent can try something else
        ToolResult(success: false, output: message, shouldContinue: true)
    }

    static func complete(_ summary: String) -> ToolResult {
        // Task done, stop the loop
        ToolResult(success: true, output: summary, shouldContinue: false)
    }
}
```

### 关键洞察

**这与成功/失败不同：**

- 工具可以 **成功** 并发出 **停止** 信号（任务完成）
- 工具可以 **失败** 并发出 **继续** 信号（可恢复错误，尝试其他操作）

```typescript
// Examples:
read_file("/missing.txt")
// → { success: false, output: "File not found", shouldContinue: true }
// Agent can try a different file or ask for clarification

complete_task("Organized all downloads into folders")
// → { success: true, output: "...", shouldContinue: false }
// Agent is done

write_file("/output.md", content)
// → { success: true, output: "Wrote file", shouldContinue: true }
// Agent keeps working toward the goal
```

### 系统提示指导

告诉代理何时完成：

```markdown
## 完成任务

当你完成了用户的请求：
1. 验证你的工作（重新读取你创建的文件，检查结果）
2. 调用 `complete_task` 并提供你所做工作的摘要
3. 在目标达成后不要继续工作

如果你被阻塞且无法继续：
- 调用 `complete_task` 并设置状态为 "blocked" 并说明原因
- 不要无限循环尝试相同的操作
```
</completion_signals>

<partial_completion>
## 部分完成

对于多步骤任务，在任务级别跟踪进度以实现恢复功能。

### 任务状态跟踪

```swift
enum TaskStatus {
    case pending      // Not yet started
    case inProgress   // Currently working on
    case completed    // Finished successfully
    case failed       // Couldn't complete (with reason)
    case skipped      // Intentionally not done
}

struct AgentTask {
    let id: String
    let description: String
    var status: TaskStatus
    var notes: String?  // Why it failed, what was done
}

struct AgentSession {
    var tasks: [AgentTask]

    var isComplete: Bool {
        tasks.allSatisfy { $0.status == .completed || $0.status == .skipped }
    }

    var progress: (completed: Int, total: Int) {
        let done = tasks.filter { $0.status == .completed }.count
        return (done, tasks.count)
    }
}
```

### UI 进度显示

向用户展示当前进度：

```
Progress: 3/5 tasks complete (60%)
✅ [1] Find source materials
✅ [2] Download full text
✅ [3] Extract key passages
❌ [4] Generate summary - Error: context limit exceeded
⏳ [5] Create outline - Pending
```

### 部分完成场景

**代理在完成前达到最大迭代次数：**

- 一些任务已完成，一些仍待完成
- 检查点已保存当前状态
- 恢复从离开的地方继续，而不是从头开始

**代理在某个任务上失败：**

- 任务标记为 `.failed` 并在备注中记录错误
- 其他任务可能继续（由代理决定）
- 编排器不会自动中止整个会话

**网络错误发生在任务中途：**

- 当前迭代抛出错误
- 会话标记为 `.failed`
- 检查点保留到该点的消息
- 可以从检查点恢复

### 检查点结构

```swift
struct AgentCheckpoint: Codable {
    let sessionId: String
    let agentType: String
    let messages: [Message]          // Full conversation history
    let iterationCount: Int
    let tasks: [AgentTask]           // Task state
    let customState: [String: Any]   // Agent-specific state
    let timestamp: Date

    var isValid: Bool {
        // Checkpoints expire (default 1 hour)
        Date().timeIntervalSince(timestamp) < 3600
    }
}
```

### 恢复流程

1. 在应用启动时，扫描有效的检查点
2. 向用户显示：`"你有一个未完成的会话。是否恢复？"`
3. 恢复时：
   - 将消息恢复到对话中
   - 恢复任务状态
   - 从离开的地方继续代理循环
4. 取消时：
   - 删除检查点
   - 如果用户再次尝试，重新开始
</partial_completion>

<model_tier_selection>
## 模型层级选择

不同的代理需要不同的智能水平。使用最便宜且能实现目标的模型。

### 层级指南

| 代理类型 | 推荐层级 | 理由 |
|------------|-----------------|-----------|
| 聊天/对话 | 平衡（Sonnet） | 快速响应，良好推理 |
| 研究 | 平衡（Sonnet） | 工具循环，不是超复杂合成 |
| 内容生成 | 平衡（Sonnet） | 创意但不需要大量合成 |
| 复杂分析 | 强大（Opus） | 多文档合成，细致判断 |
| 个人资料生成 | 强大（Opus） | 照片分析，复杂模式识别 |
| 快速查询 | 快速（Haiku） | 简单查询，快速转换 |
| 简单分类 | 快速（Haiku） | 高量级，简单决策 |

### 实现

```swift
enum ModelTier {
    case fast      // claude-3-haiku: Quick, cheap, simple tasks
    case balanced  // claude-sonnet: Good balance for most tasks
    case powerful  // claude-opus: Complex reasoning, synthesis

    var modelId: String {
        switch self {
        case .fast: return "claude-3-haiku-20240307"
        case .balanced: return "claude-sonnet-4-20250514"
        case .powerful: return "claude-opus-4-20250514"
        }
    }
}

struct AgentConfig {
    let name: String
    let modelTier: ModelTier
    let tools: [AgentTool]
    let systemPrompt: String
    let maxIterations: Int
}

// Examples
let researchConfig = AgentConfig(
    name: "research",
    modelTier: .balanced,
    tools: researchTools,
    systemPrompt: researchPrompt,
    maxIterations: 20
)

let quickLookupConfig = AgentConfig(
    name: "lookup",
    modelTier: .fast,
    tools: [readLibrary],
    systemPrompt: "Answer quick questions about the user's library.",
    maxIterations: 3
)
```

### 成本优化策略

1. **先使用平衡层级，若质量不足再升级**
2. **对工具密集型循环使用快速层级**，每轮都很简单
3. **将强大层级保留给合成任务**（比较多个来源）
4. **考虑每轮的令牌限制**以控制成本
5. **缓存昂贵的操作**以避免重复调用
</model_tier_selection>

<context_limits>
## 上下文限制

代理会话可以无限延伸，但上下文窗口不是。从一开始就设计为有界上下文。

### 问题

```
Turn 1: User asks question → 500 tokens
Turn 2: Agent reads file → 10,000 tokens
Turn 3: Agent reads another file → 10,000 tokens
Turn 4: Agent researches → 20,000 tokens
...
Turn 10: Context window exceeded
```

### 设计原则

**1. 工具应支持迭代细化**

不要一次性完成，而是设计为摘要 → 细节 → 完整：

```typescript
// Good: Supports iterative refinement
tool("read_file", {
  path: z.string(),
  preview: z.boolean().default(true),  // Return first 1000 chars by default
  full: z.boolean().default(false),    // Opt-in to full content
}, ...);

tool("search_files", {
  query: z.string(),
  summaryOnly: z.boolean().default(true),  // Return matches, not full files
}, ...);
```

**2. 提供整合工具**

为代理提供一种在会话中整合学习的方式：

```typescript
tool("summarize_and_continue", {
  keyPoints: z.array(z.string()),
  nextSteps: z.array(z.string()),
}, async ({ keyPoints, nextSteps }) => {
  // Store summary, potentially truncate earlier messages
  await saveSessionSummary({ keyPoints, nextSteps });
  return { text: "Summary saved. Continuing with focus on: " + nextSteps.join(", ") };
});
```

**3. 设计为截断**

假设编排器可能截断早期消息。重要上下文应包含：

- 在系统提示中（始终存在）
- 在文件中（可重新读取）
- 在 context.md 中摘要
</context_limits>
### Implementation Strategies

```swift
class AgentOrchestrator {
    let maxContextTokens = 100_000
    let targetContextTokens = 80_000  // 留出余量

    func shouldTruncate() -> Bool {
        estimateTokens(messages) > targetContextTokens
    }

    func truncateIfNeeded() {
        if shouldTruncate() {
            // 保留系统提示 + 最近的消息
            // 总结或丢弃旧消息
            messages = [systemMessage] + summarizeOldMessages() + recentMessages
        }
    }
}
```

### System Prompt Guidance

```markdown
## 管理上下文

对于长任务，定期合并你已学到的内容：
1. 如果你收集了大量信息，概括关键点
2. 将重要发现保存到文件（它们会在上下文之外持久化）
3. 如果对话变长，使用 `summarize_and_continue`

不要试图一次性保留所有内容。写下来。
```
</context_limits>

<orchestrator_pattern>
## 统一代理编排器

One execution engine, many agent types. All agents use the same orchestrator with different configurations.

```swift
class AgentOrchestrator {
    static let shared = AgentOrchestrator()

    func run(config: AgentConfig, userMessage: String) async -> AgentResult {
        var messages: [Message] = [
            .system(config.systemPrompt),
            .user(userMessage)
        ]

        var iteration = 0

        while iteration < config.maxIterations {
            // 获取代理响应
            let response = await claude.message(
                model: config.modelTier.modelId,
                messages: messages,
                tools: config.tools
            )

            messages.append(.assistant(response))

            // 处理工具调用
            for toolCall in response.toolCalls {
                let result = await executeToolCall(toolCall, config: config)
                messages.append(.toolResult(result))

                // 检查完成信号
                if !result.shouldContinue {
                    return AgentResult(
                        status: .completed,
                        output: result.output,
                        iterations: iteration + 1
                    )
                }
            }

            // 没有工具调用 = 代理正在响应，可能已完成
            if response.toolCalls.isEmpty {
                // 可能已完成，或等待用户
                break
            }

            iteration += 1
        }

        return AgentResult(
            status: iteration >= config.maxIterations ? .maxIterations : .responded,
            output: messages.last?.content ?? "",
            iterations: iteration
        )
    }
}
```

### Benefits

- 在所有代理类型之间保持一致的生命周期管理
- 自动检查点/恢复（对移动设备至关重要）
- 共享工具协议
- 易于添加新代理类型
- 集中式错误处理和日志记录
</orchestrator_pattern>

<checklist>
## 代理执行检查清单

### Completion Signals
- [ ] 提供了 `complete_task` 工具（显式完成）
- [ ] 未使用启发式完成检测
- [ ] 工具结果包含 `shouldContinue` 标志
- [ ] 系统提示指导何时完成

### Partial Completion
- [ ] 任务按状态跟踪（pending, in_progress, completed, failed）
- [ ] 保存检查点以便恢复
- [ ] 进度对用户可见
- [ ] 恢复从离开的地方继续

### Model Tiers
- [ ] 根据任务复杂度选择层级
- [ ] 考虑成本优化
- [ ] 快速层用于简单操作
- [ ] 强大层保留用于综合

### Context Limits
- [ ] 工具支持迭代细化（preview vs full）
- [ ] 可用合并机制
- [ ] 重要上下文持久化到文件
- [ ] 定义了截断策略
</checklist>
