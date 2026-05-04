<overview>
构建代理原生系统的架构模式。 这些模式源自五个核心原则：Parity（对等）、Granularity（粒度）、Composability（可组合性）、Emergent Capability（涌现能力）和 Improvement Over Time（随时间改进）。

功能是代理在循环中操作所实现的结果，而不是你编写的函数。工具是原子级的基本操作。代理应用判断；提示定义结果。

另见：
- [files-universal-interface.md](./files-universal-interface.md) 用于文件组织和 context.md 模式
- [agent-execution-patterns.md](./agent-execution-patterns.md) 用于完成信号和部分完成
- [product-implications.md](./product-implications.md) 用于渐进式披露和批准模式
</overview>

<pattern name="event-driven-agent">
## 事件驱动代理架构

代理作为一个长期运行的进程，响应事件。事件会转化为提示。

```
┌─────────────────────────────────────────────────────────────┐
│                    Agent Loop                                │
├─────────────────────────────────────────────────────────────┤
│  Event Source → Agent (Claude) → Tool Calls → Response      │
└─────────────────────────────────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
    ┌─────────┐    ┌──────────┐    ┌───────────┐
    │ Content │    │   Self   │    │   Data    │
    │  Tools  │    │  Tools   │    │   Tools   │
    └─────────┘    └──────────┘    └───────────┘
    (write_file)   (read_source)   (store_item)
                   (restart)       (list_items)
```

**关键特征：**
- 事件（消息、Webhook、计时器）触发代理轮次
- 代理根据系统提示决定如何响应
- 工具是 IO 的原子操作，而非业务逻辑
- 状态通过数据工具在事件之间持久化

**示例：Discord 反馈机器人**
```typescript
// Event source
client.on("messageCreate", (message) => {
  if (!message.author.bot) {
    runAgent({
      userMessage: `New message from ${message.author}: "${message.content}"`,
      channelId: message.channelId,
    });
  }
});

// System prompt defines behavior
const systemPrompt = `
When someone shares feedback:
1. Acknowledge their feedback warmly
2. Ask clarifying questions if needed
3. Store it using the feedback tools
4. Update the feedback site

Use your judgment about importance and categorization.
`;
```
</pattern>

<pattern name="two-layer-git">
## 双层 Git 架构

对于自我修改的代理，将代码（共享）与数据（实例特定）分离。

```
┌─────────────────────────────────────────────────────────────┐
│                     GitHub (shared repo)                     │
│  - src/           (agent code)                              │
│  - site/          (web interface)                           │
│  - package.json   (dependencies)                            │
│  - .gitignore     (excludes data/, logs/)                   │
└─────────────────────────────────────────────────────────────┘
                          │
                     git clone
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                  Instance (Server)                           │
│                                                              │
│  FROM GITHUB (tracked):                                      │
│  - src/           → pushed back on code changes             │
│  - site/          → pushed, triggers deployment             │
│                                                              │
│  LOCAL ONLY (untracked):                                     │
│  - data/          → instance-specific storage               │
│  - logs/          → runtime logs                            │
│  - .env           → secrets                                 │
└─────────────────────────────────────────────────────────────┘
```

**其工作原理：**
- 代码和站点在 GitHub 上进行版本控制
- 原始数据保持本地（实例特定）
- 站点从数据生成，因此可复现
- 通过 Git 历史实现自动回滚
</pattern>

<pattern name="multi-instance">
## 多实例分支

每个代理实例都有自己的分支，同时共享核心代码。

```
main                        # Shared features, bug fixes
├── instance/feedback-bot   # Every Reader feedback bot
├── instance/support-bot    # Customer support bot
└── instance/research-bot   # Research assistant
```

**变更流程：**
| Change Type | Work On | Then |
|-------------|---------|------|
| Core features | main | Merge to instance branches |
| Bug fixes | main | Merge to instance branches |
| Instance config | instance branch | Done |
| Instance data | instance branch | Done |

**同步工具：**
```typescript
tool("self_deploy", "Pull latest from main, rebuild, restart", ...)
tool("sync_from_instance", "Merge from another instance", ...)
tool("propose_to_main", "Create PR to share improvements", ...)
```
</pattern>

<pattern name="site-as-output">
## 站点作为代理输出

代理将网站作为自然输出生成和维护，而不是通过专门的站点工具。

```
Discord Message
      ↓
Agent processes it, extracts insights
      ↓
Agent decides what site updates are needed
      ↓
Agent writes files using write_file primitive
      ↓
Git commit + push triggers deployment
      ↓
Site updates automatically
```

**关键洞察：**  
不要构建站点生成工具。给代理文件工具，并在提示中教它如何创建优秀的网站。

```markdown
## Site Management

You maintain a public feedback site. When feedback comes in:
1. Use write_file to update site/public/content/feedback.json
2. If the site's React components need improvement, modify them
3. Commit changes and push to trigger Vercel deploy

The site should be:
- Clean, modern dashboard aesthetic
- Clear visual hierarchy
- Status organization (Inbox, Active, Done)

You decide the structure. Make it good.
```
</pattern>

<pattern name="approval-gates">
## 批准门控模式

将“提议”与“应用”分离，以处理危险操作。

```typescript
// Pending changes stored separately
const pendingChanges = new Map<string, string>();

tool("write_file", async ({ path, content }) => {
  if (requiresApproval(path)) {
    // Store for approval
    pendingChanges.set(path, content);
    const diff = generateDiff(path, content);
    return {
      text: `Change requires approval.\n\n${diff}\n\nReply "yes" to apply.`
    };
  } else {
    // Apply immediately
    writeFileSync(path, content);
    return { text: `Wrote ${path}` };
  }
});

tool("apply_pending", async () => {
  for (const [path, content] of pendingChanges) {
    writeFileSync(path, content);
  }
  pendingChanges.clear();
  return { text: "Applied all pending changes" };
});
```

**需要批准的操作：**
- src/*.ts（代理代码）
- package.json（依赖项）
- system prompt changes

**不需要批准的操作：**
- data/*（实例数据）
- site/*（生成内容）
- docs/*（文档）
</pattern>

<pattern name="unified-agent-architecture">
## 统一代理架构

一个执行引擎，多个代理类型。所有代理使用相同的编排器，但配置不同。

```
┌─────────────────────────────────────────────────────────────┐
│                    AgentOrchestrator                         │
├─────────────────────────────────────────────────────────────┤
│  - Lifecycle management (start, pause, resume, stop)        │
│  - Checkpoint/restore (for background execution)            │
│  - Tool execution                                            │
│  - Chat integration                                          │
└─────────────────────────────────────────────────────────────┘
          │                    │                    │
    ┌─────┴─────┐        ┌─────┴─────┐        ┌─────┴─────┐
    │ Research  │        │   Chat    │        │  Profile  │
    │   Agent   │        │   Agent   │        │   Agent   │
    └───────────┘        └───────────┘        └───────────┘
    - web_search         - read_library       - read_photos
    - write_file         - publish_to_feed    - write_file
    - read_file          - web_search         - analyze_image
```

**实现：**

```swift
// All agents use the same orchestrator
let session = try await AgentOrchestrator.shared.startAgent(
    config: ResearchAgent.create(book: book),  // Config varies
    tools: ResearchAgent.tools,                 // Tools vary
    context: ResearchAgent.context(for: book)   // Context varies
)

// Agent types define their own configuration
struct ResearchAgent {
    static var tools: [AgentTool] {
        [
            FileTools.readFile(),
            FileTools.writeFile(),
            WebTools.webSearch(),
            WebTools.webFetch(),
        ]
    }

    static func context(for book: Book) -> String {
        """
        You are researching "\(book.title)" by \(book.author).
        Save findings to Documents/Research/\(book.id)/
        """
    }
}

struct ChatAgent {
    static var tools: [AgentTool] {
        [
            FileTools.readFile(),
            FileTools.writeFile(),
            BookTools.readLibrary(),
            BookTools.publishToFeed(),  // Chat can publish directly
            WebTools.webSearch(),
        ]
    }

    static func context(library: [Book]) -> String {
        """
        You help the user with their reading.
        Available books: \(library.map { $0.title }.joined(separator: ", "))
        """
    }
}
```

**优点：**
- 跨所有代理类型的一致生命周期管理
- 自动检查点/恢复（对移动端至关重要）
- 共享工具协议
- 轻松添加新代理类型
- 集中式错误处理和日志记录
</pattern>

<pattern name="agent-to-ui-communication">
## 代理到 UI 的通信

当代理执行操作时，UI 应立即反映这些操作。用户应该看到代理所做的事情。

**模式 1：共享数据存储（推荐）**

代理通过 UI 观察到的相同服务写入：

```swift
// 共享服务
class BookLibraryService: ObservableObject {
    static let shared = BookLibraryService()
    @Published var books: [Book] = []
    @Published var feedItems: [FeedItem] = []

    func addFeedItem(_ item: FeedItem) {
        feedItems.append(item)
        persist()
    }
}

// 代理工具通过共享服务写入
tool("publish_to_feed", async ({ bookId, content, headline }) => {
    let item = FeedItem(bookId: bookId, content: content, headline: headline)
    BookLibraryService.shared.addFeedItem(item)  // UI 使用相同的服务
    return { text: "Published to feed" }
})

// UI 观察相同的服务
struct FeedView: View {
    @StateObject var library = BookLibraryService.shared

    var body: some View {
        List(library.feedItems) { item in
            FeedItemRow(item: item)
            // 当代理添加项目时自动更新
        }
    }
}
```

**模式 2：文件系统观察**

针对基于文件的数据，监视文件系统：

```swift
class ResearchWatcher: ObservableObject {
    @Published var files: [URL] = []
    private var watcher: DirectoryWatcher?

    func watch(bookId: String) {
        let path = documentsURL.appendingPathComponent("Research/\(bookId)")

        watcher = DirectoryWatcher(path: path) { [weak self] in
            self?.reload(from: path)
        }

        reload(from: path)
    }
}

// 代理写文件
tool("write_file", { path, content }) -> {
    writeFile(documentsURL.appendingPathComponent(path), content)
    // DirectoryWatcher 自动触发 UI 更新
}
```

**模式 3：事件总线（跨组件）**

针对具有多个独立组件的复杂应用：

```typescript
// 共享事件总线
const agentEvents = new EventEmitter();

// 代理工具发出事件
tool("publish_to_feed", async ({ content }) => {
    const item = await feedService.add(content);
    agentEvents.emit('feed:new-item', item);
    return { text: "Published" };
});

// UI 组件订阅
function FeedView() {
    const [items, setItems] = useState([]);

    useEffect(() => {
        const handler = (item) => setItems(prev => [...prev, item]);
        agentEvents.on('feed:new-item', handler);
        return () => agentEvents.off('feed:new-item', handler);
    }, []);

    return <FeedList items={items} />;
}
```

**应避免的做法：**

```swift
// 错误：UI 未观察到代理更改
// 代理直接写入数据库
tool("publish_to_feed", { content }) {
    database.insert("feed", content)  // UI 看不到此操作
}

// UI 在启动时仅加载一次，永不刷新
struct FeedView: View {
    let items = database.query("feed")  // 已过时！
}
```
</pattern>

<pattern name="model-tier-selection">
## 模型层级选择

不同的代理需要不同的智能水平。使用最便宜的模型来实现目标。

| 代理类型 | 推荐层级 | 理由 |
|------------|-----------------|-----------|
| 聊天/对话 | 平衡 | 快速响应，良好推理 |
| 研究 | 平衡 | 工具循环，不是超复杂合成 |
| 内容生成 | 平衡 | 富有创意但不需要大量合成 |
| 复杂分析 | 强大 | 多文档合成，细致判断 |
| 个人资料/入职 | 强大 | 照片分析，复杂模式识别 |
| 简单查询 | 快速/Haiku | 快速查询，简单转换 |

**实现：**

```swift
enum ModelTier {
    case fast      // claude-3-haiku：快速、便宜、简单任务
    case balanced  // claude-3-sonnet：大多数任务的良好平衡
    case powerful  // claude-3-opus：复杂推理，合成
}

struct AgentConfig {
    let modelTier: ModelTier
    let tools: [AgentTool]
    let systemPrompt: String
}

// 研究代理：平衡层级
let researchConfig = AgentConfig(
    modelTier: .balanced,
    tools: researchTools,
    systemPrompt: researchPrompt
)

// 个人资料分析：强大层级（复杂照片解释）
let profileConfig = AgentConfig(
    modelTier: .powerful,
    tools: profileTools,
    systemPrompt: profilePrompt
)

// 快速查询：快速层级
let lookupConfig = AgentConfig(
    modelTier: .fast,
    tools: [readLibrary],
    systemPrompt: "Answer quick questions about the user's library."
)
```

**成本优化策略：**
- 从平衡层级开始，只有在质量不足时才升级
- 在每轮都简单的工具密集循环中使用快速层级
- 为合成任务（比较多个来源）保留强大层级
- 考虑每轮的令牌限制以控制成本
</pattern>

<design_questions>
## 设计时需要提出的问题

1. **哪些事件触发代理轮次？**（消息、Webhook、计时器、用户请求）
2. **代理需要哪些原语？**（读取、写入、调用 API、重启）
3. **代理应该做哪些决策？**（格式、结构、优先级、行动）
4. **哪些决策应该硬编码？**（安全边界、审批要求）
5. **代理如何验证其工作？**（健康检查、构建验证）
6. **代理如何从错误中恢复？**（git 回滚、审批门控）
7. **UI 如何知道代理何时更改状态？**（共享存储、文件监视、事件）
8. **每种代理类型需要什么模型层级？**（快速、平衡、强大）
9. **代理如何共享基础设施？**（统一编排器、共享工具）
</design_questions>
