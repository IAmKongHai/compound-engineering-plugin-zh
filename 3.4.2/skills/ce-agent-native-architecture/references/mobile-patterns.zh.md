<overview>
Mobile 是 agent-native 应用的一流平台。它具有独特的限制和机遇。本指南涵盖了移动设备的重要性、iOS 存储架构、检查点/恢复模式以及成本意识设计。
</overview>

<why_mobile>
## 为什么移动设备重要

移动设备为 agent-native 应用提供了独特的优势：

### 文件系统
代理可以自然地使用文件，使用与其他地方相同的原语。文件系统是通用接口。

### 丰富的上下文
你可以进入一个围墙花园。健康数据、位置、照片、日历——这些在桌面或网页上不存在的上下文。它使代理能够实现深度个性化体验。

### 本地应用
每个人都有自己的应用副本。这为尚未完全实现的机会打开了大门：能够自我修改、分叉、按用户演化的应用。App Store 政策目前限制了其中的一部分，但基础已经存在。

### 跨设备同步
如果你使用 iCloud 与文件系统结合，所有设备共享同一个文件系统。代理在一台设备上的工作会出现在所有设备上——无需你构建服务器。

### 挑战

**代理是长期运行的。移动应用不是。**

代理可能需要 30 秒、5 分钟或一小时来完成任务。但 iOS 在几秒钟不活动后会将你的应用置于后台，并可能完全终止它以回收内存。用户可能会切换应用、接听电话或在任务进行中锁定手机。

这意味着移动代理应用需要：
- **检查点** — 保存状态以防止工作丢失
- **恢复** — 在中断后继续执行
- **后台执行** — 明智地利用 iOS 提供的有限时间
- **本地与云端决策** — 本地运行与需要服务器的区别
</why_mobile>

<ios_storage>
## iOS 存储架构

> **需要验证：** 这是一个效果良好的方法，但可能存在更好的解决方案。

对于 agent-native iOS 应用，使用 iCloud Drive 的 Documents 文件夹作为共享工作区。这样可以获得 **免费、自动的多设备同步**，无需构建同步层或运行服务器。

### 为什么选择 iCloud Documents？

| 方案 | 成本 | 复杂度 | 离线 | 多设备 |
|------|------|--------|------|--------|
| 自定义后端 + 同步 | $$$ | 高 | 手动 | 是 |
| CloudKit 数据库 | 免费层限制 | 中等 | 手动 | 是 |
| **iCloud Documents** | 免费（用户存储） | 低 | 自动 | 自动 |

iCloud Documents：
- 使用用户现有的 iCloud 存储（免费 5GB，绝大多数用户拥有更多）
- 自动同步到所有用户设备
- 离线工作，在线时同步
- 文件在 Files.app 中可见，透明度高
- 无服务器成本，无需维护同步代码

### 实现：iCloud 优先，局部回退

```swift
// Get the iCloud Documents container
func iCloudDocumentsURL() -> URL? {
    FileManager.default.url(forUbiquityContainerIdentifier: nil)?
        .appendingPathComponent("Documents")
}

// Your shared workspace lives in iCloud
class SharedWorkspace {
    let rootURL: URL

    init() {
        // Use iCloud if available, fall back to local
        if let iCloudURL = iCloudDocumentsURL() {
            self.rootURL = iCloudURL
        } else {
            // Fallback to local Documents (user not signed into iCloud)
            self.rootURL = FileManager.default.urls(
                for: .documentDirectory,
                in: .userDomainMask
            ).first!
        }
    }

    // All file operations go through this root
    func researchPath(for bookId: String) -> URL {
        rootURL.appendingPathComponent("Research/\(bookId)")
    }

    func journalPath() -> URL {
        rootURL.appendingPathComponent("Journal")
    }
}
```

### iCloud 中的目录结构

```
iCloud Drive/
└── YourApp/                          # 你的应用容器
    └── Documents/                    # 在 Files.app 中可见
        ├── Journal/
        │   ├── user/
        │   │   └── 2025-01-15.md     # 在设备间同步
        │   └── agent/
        │       └── 2025-01-15.md     # 代理观察也同步
        ├── Research/
        │   └── {bookId}/
        │       ├── full_text.txt
        │       └── sources/
        ├── Chats/
        │   └── {conversationId}.json
        └── context.md                # 代理累积的知识
```

### 处理 iCloud 文件状态

iCloud 文件可能未下载到本地。请处理：

```swift
func readFile(at url: URL) throws -> String {
    // iCloud may create .icloud placeholder files
    if url.pathExtension == "icloud" {
        // Trigger download
        try FileManager.default.startDownloadingUbiquitousItem(at: url)
        throw FileNotYetAvailableError()
    }

    return try String(contentsOf: url, encoding: .utf8)
}

// For writes, use coordinated file access
func writeFile(_ content: String, to url: URL) throws {
    let coordinator = NSFileCoordinator()
    var error: NSError?

    coordinator.coordinate(
        writingItemAt: url,
        options: .forReplacing,
        error: &error
    ) { newURL in
        try? content.write(to: newURL, atomically: true, encoding: .utf8)
    }

    if let error = error { throw error }
}
```

### iCloud 能实现的功能

1. **用户在 iPhone 上启动实验** → 代理创建配置文件
2. **用户在 iPad 上打开应用** → 同一实验可见，无需同步代码
3. **代理在 iPhone 上记录观察** → 自动同步到 iPad
4. **用户在 iPad 上编辑日志** → iPhone 看到编辑

### 所需权限

将以下内容添加到你的应用权限文件：

```xml
<key>com.apple.developer.icloud-container-identifiers</key>
<array>
    <string>iCloud.com.yourcompany.yourapp</string>
</array>
<key>com.apple.developer.icloud-services</key>
<array>
    <string>CloudDocuments</string>
</array>
<key>com.apple.developer.ubiquity-container-identifiers</key>
<array>
    <string>iCloud.com.yourcompany.yourapp</string>
</array>
```

### 何时不使用 iCloud Documents

- **敏感数据** - 使用 Keychain 或加密本地存储
- **高频写入** - iCloud 同步有延迟；使用本地 + 定期同步
- **大型媒体文件** - 考虑 CloudKit 资产或按需资源
- **跨用户共享** - iCloud Documents 为单用户；使用 CloudKit 进行共享
</ios_storage>

<background_execution>
## 后台执行与恢复

> **需要验证：** 这些模式有效，但可能存在更好的解决方案。

移动应用可能随时被挂起或终止。代理必须优雅地处理。

### 挑战

```
用户启动研究代理
     ↓
代理开始网络搜索
     ↓
用户切换到另一个应用
     ↓
iOS 挂起你的应用
     ↓
代理处于执行中... 会发生什么？
```

### 检查点/恢复模式

在后台前保存代理状态，前台恢复：

```swift
class AgentOrchestrator: ObservableObject {
    @Published var activeSessions: [AgentSession] = []

    // Called when app is about to background
    func handleAppWillBackground() {
        for session in activeSessions {
            saveCheckpoint(session)
            session.transition(to: .backgrounded)
        }
    }

    // Called when app returns to foreground
    func handleAppDidForeground() {
        for session in activeSessions where session.state == .backgrounded {
            if let checkpoint = loadCheckpoint(session.id) {
                resumeFromCheckpoint(session, checkpoint)
            }
        }
    }

    private func saveCheckpoint(_ session: AgentSession) {
        let checkpoint = AgentCheckpoint(
            sessionId: session.id,
            conversationHistory: session.messages,
            pendingToolCalls: session.pendingToolCalls,
            partialResults: session.partialResults,
            timestamp: Date()
        )
        storage.save(checkpoint, for: session.id)
    }

    private func resumeFromCheckpoint(_ session: AgentSession, _ checkpoint: AgentCheckpoint) {
        session.messages = checkpoint.conversationHistory
        session.pendingToolCalls = checkpoint.pendingToolCalls

        // Resume execution if there were pending tool calls
        if !checkpoint.pendingToolCalls.isEmpty {
            session.transition(to: .running)
            Task { await executeNextTool(session) }
        }
    }
}
```

### 代理生命周期状态机

```swift
enum AgentState {
    case idle           // Not running
    case running        // Actively executing
    case waitingForUser // Paused, waiting for user input
    case backgrounded   // App backgrounded, state saved
    case completed      // Finished successfully
    case failed(Error)  // Finished with error
}

class AgentSession: ObservableObject {
    @Published var state: AgentState = .idle

    func transition(to newState: AgentState) {
        let validTransitions: [AgentState: Set<AgentState>] = [
            .idle: [.running],
            .running: [.waitingForUser, .backgrounded, .completed, .failed],
            .waitingForUser: [.running, .backgrounded],
            .backgrounded: [.running, .completed],
        ]

        guard validTransitions[state]?.contains(newState) == true else {
            logger.warning("Invalid transition: \(state) → \(newState)")
            return
        }

        state = newState
    }
}
```
</background_execution>
### 背景任务扩展（iOS）

在关键操作期间，当应用进入后台时请求额外时间：

```swift
class AgentOrchestrator {
    private var backgroundTask: UIBackgroundTaskIdentifier = .invalid

    func handleAppWillBackground() {
        // Request extra time for saving state
        backgroundTask = UIApplication.shared.beginBackgroundTask { [weak self] in
            self?.endBackgroundTask()
        }

        // Save all checkpoints
        Task {
            for session in activeSessions {
                await saveCheckpoint(session)
            }
            endBackgroundTask()
        }
    }

    private func endBackgroundTask() {
        if backgroundTask != .invalid {
            UIApplication.shared.endBackgroundTask(backgroundTask)
            backgroundTask = .invalid
        }
    }
}
```

### 用户沟通

让用户了解正在发生的事情：

```swift
struct AgentStatusView: View {
    @ObservedObject var session: AgentSession

    var body: some View {
        switch session.state {
        case .backgrounded:
            Label("暂停（应用在后台）", systemImage: "pause.circle")
                .foregroundColor(.orange)
        case .running:
            Label("工作中…", systemImage: "ellipsis.circle")
                .foregroundColor(.blue)
        case .waitingForUser:
            Label("等待您的输入", systemImage: "person.circle")
                .foregroundColor(.green)
        // ...
        }
    }
}
```
</background_execution>

<permissions>
## 权限处理

移动代理可能需要访问系统资源。请优雅地处理权限请求。

### 常见权限

| 资源 | iOS 权限 | 用例 |
|------|----------|------|
| 照片库 | PHPhotoLibrary | 从照片生成个人资料 |
| 文件 | Document picker | 读取用户文档 |
| 相机 | AVCaptureDevice | 扫描书封面 |
| 位置 | CLLocationManager | 基于位置的推荐 |
| 网络 | (自动) | 网络搜索、API 调用 |

### 权限感知工具

在执行前检查权限：

```swift
struct PhotoTools {
    static func readPhotos() -> AgentTool {
        tool(
            name: "read_photos",
            description: "从用户的照片库读取照片",
            parameters: [
                "limit": .number("要读取的最大照片数"),
                "dateRange": .string("日期范围过滤器").optional()
            ],
            execute: { params, context in
                // Check permission first
                let status = await PHPhotoLibrary.requestAuthorization(for: .readWrite)

                switch status {
                case .authorized, .limited:
                    // Proceed with reading photos
                    let photos = await fetchPhotos(params)
                    return ToolResult(text: "找到 \(photos.count) 张照片", images: photos)

                case .denied, .restricted:
                    return ToolResult(
                        text: "需要照片访问权限。请在设置 → 隐私 → 照片中授予权限。",
                        isError: true
                    )

                case .notDetermined:
                    return ToolResult(
                        text: "需要照片权限。请重试。",
                        isError: true
                    )

                @unknown default:
                    return ToolResult(text: "未知的权限状态", isError: true)
                }
            }
        )
    }
}
```

### 友好降级

当权限未授予时提供替代方案：

```swift
func readPhotos() async -> ToolResult {
    let status = PHPhotoLibrary.authorizationStatus(for: .readWrite)

    switch status {
    case .denied, .restricted:
        // Suggest alternative
        return ToolResult(
            text: """
            我无法访问您的照片。您可以：
            1. 在设置 → 隐私 → 照片中授予访问权限
            2. 在我们的聊天中直接分享特定照片

            您想让我帮忙做其他事情吗？
            """,
            isError: false  // Not a hard error, just a limitation
        )
    // ...
    }
}
```

### 权限请求时机

不要在启动时请求所有权限：

```swift
// BAD: Request all permissions at launch
func applicationDidFinishLaunching() {
    requestPhotoAccess()
    requestCameraAccess()
    requestLocationAccess()
    // User is overwhelmed with permission dialogs
}

// GOOD: Request when the feature is used
tool("analyze_book_cover", async ({ image }) => {
    // Only request camera access when user tries to scan a cover
    let status = await AVCaptureDevice.requestAccess(for: .video)
    if status {
        return await scanCover(image)
    } else {
        return ToolResult(text: "扫描书封面需要相机访问权限")
    }
})
```
</permissions>

<cost_awareness>
## 成本意识设计

移动用户可能使用蜂窝数据或担心 API 成本。请设计高效的代理。

### 模型层级选择

使用最便宜且能满足需求的模型：

```swift
enum ModelTier {
    case fast      // claude-3-haiku: ~$0.25/1M tokens
    case balanced  // claude-3-sonnet: ~$3/1M tokens
    case powerful  // claude-3-opus: ~$15/1M tokens

    var modelId: String {
        switch self {
        case .fast: return "claude-3-haiku-20240307"
        case .balanced: return "claude-3-sonnet-20240229"
        case .powerful: return "claude-3-opus-20240229"
        }
    }
}

// Match model to task complexity
let agentConfigs: [AgentType: ModelTier] = [
    .quickLookup: .fast,        // "What's in my library?"
    .chatAssistant: .balanced,  // General conversation
    .researchAgent: .balanced,  // Web search + synthesis
    .profileGenerator: .powerful, // Complex photo analysis
    .introductionWriter: .balanced,
]
```

### 令牌预算

限制每个代理会话的令牌数：

```swift
struct AgentConfig {
    let modelTier: ModelTier
    let maxInputTokens: Int
    let maxOutputTokens: Int
    let maxTurns: Int

    static let research = AgentConfig(
        modelTier: .balanced,
        maxInputTokens: 50_000,
        maxOutputTokens: 4_000,
        maxTurns: 20
    )

    static let quickChat = AgentConfig(
        modelTier: .fast,
        maxInputTokens: 10_000,
        maxOutputTokens: 1_000,
        maxTurns: 5
    )
}

class AgentSession {
    var totalTokensUsed: Int = 0

    func checkBudget() -> Bool {
        if totalTokensUsed > config.maxInputTokens {
            transition(to: .failed(AgentError.budgetExceeded))
            return false
        }
        return true
    }
}
```

### 网络感知执行

将重操作推迟到 WiFi：

```swift
class NetworkMonitor: ObservableObject {
    @Published var isOnWiFi: Bool = false
    @Published var isExpensive: Bool = false  // Cellular or hotspot

    private let monitor = NWPathMonitor()

    func startMonitoring() {
        monitor.pathUpdateHandler = { [weak self] path in
            DispatchQueue.main.async {
                self?.isOnWiFi = path.usesInterfaceType(.wifi)
                self?.isExpensive = path.isExpensive
            }
        }
        monitor.start(queue: .global())
    }
}

class AgentOrchestrator {
    @ObservedObject var network = NetworkMonitor()

    func startResearchAgent(for book: Book) async {
        if network.isExpensive {
            // Warn user or defer
            let proceed = await showAlert(
                "研究使用数据",
                message: "这将使用大约 1-2 MB 的蜂窝数据。继续？"
            )
            if !proceed { return }
        }

        // Proceed with research
        await runAgent(ResearchAgent.create(book: book))
    }
}
```

### 批量 API 调用

合并多个小请求：

```swift
// BAD: Many small API calls
for book in books {
    await agent.chat("Summarize \(book.title)")
}

// GOOD: Batch into one request
let bookList = books.map { $0.title }.joined(separator: ", ")
await agent.chat("Summarize each of these books briefly: \(bookList)")
```

### 缓存

缓存昂贵的操作：

```swift
class ResearchCache {
    private var cache: [String: CachedResearch] = [:]

    func getCachedResearch(for bookId: String) -> CachedResearch? {
        guard let cached = cache[bookId] else { return nil }

        // Expire after 24 hours
        if Date().timeIntervalSince(cached.timestamp) > 86400 {
            cache.removeValue(forKey: bookId)
            return nil
        }

        return cached
    }

    func cacheResearch(_ research: Research, for bookId: String) {
        cache[bookId] = CachedResearch(
            research: research,
            timestamp: Date()
        )
    }
}

// In research tool
tool("web_search", async ({ query, bookId }) => {
    // Check cache first
    if let cached = cache.getCachedResearch(for: bookId) {
        return ToolResult(text: cached.research.summary, cached: true)
    }

    // Otherwise, perform search
    let results = await webSearch(query)
    cache.cacheResearch(results, for: bookId)
    return ToolResult(text: results.summary)
})
```
</cost_awareness>
### Cost Visibility

向用户展示他们的支出：

```swift
struct AgentCostView: View {
    @ObservedObject var session: AgentSession

    var body: some View {
        VStack(alignment: .leading) {
            Text("Session Stats")
                .font(.headline)

            HStack {
                Label("\(session.turnCount) turns", systemImage: "arrow.2.squarepath")
                Spacer()
                Label(formatTokens(session.totalTokensUsed), systemImage: "text.word.spacing")
            }

            if let estimatedCost = session.estimatedCost {
                Text("Est. cost: \(estimatedCost, format: .currency(code: "USD"))")
                    .font(.caption)
                    .foregroundColor(.secondary)
            }
        }
    }
}
```
</cost_awareness>

<offline_handling>
## Offline Graceful Degradation

优雅地处理离线场景：

```swift
class ConnectivityAwareAgent {
    @ObservedObject var network = NetworkMonitor()

    func executeToolCall(_ toolCall: ToolCall) async -> ToolResult {
        // Check if tool requires network
        let requiresNetwork = ["web_search", "web_fetch", "call_api"]
            .contains(toolCall.name)

        if requiresNetwork && !network.isConnected {
            return ToolResult(
                text: """
                I can't access the internet right now. Here's what I can do offline:
                - Read your library and existing research
                - Answer questions from cached data
                - Write notes and drafts for later

                Would you like me to try something that works offline?
                """,
                isError: false
            )
        }

        return await executeOnline(toolCall)
    }
}
```

### Offline-First Tools

有些工具应该完全离线工作：

```swift
let offlineTools: Set<String> = [
    "read_file",
    "write_file",
    "list_files",
    "read_library",  // Local database
    "search_local",  // Local search
]

let onlineTools: Set<String> = [
    "web_search",
    "web_fetch",
    "publish_to_cloud",
]

let hybridTools: Set<String> = [
    "publish_to_feed",  // Works offline, syncs later
]
```

### Queued Actions

排队需要连接的操作：

```swift
class OfflineQueue: ObservableObject {
    @Published var pendingActions: [QueuedAction] = []

    func queue(_ action: QueuedAction) {
        pendingActions.append(action)
        persist()
    }

    func processWhenOnline() {
        network.$isConnected
            .filter { $0 }
            .sink { [weak self] _ in
                self?.processPendingActions()
            }
    }

    private func processPendingActions() {
        for action in pendingActions {
            Task {
                try await execute(action)
                remove(action)
            }
        }
    }
}
```
</offline_handling>

<battery_awareness>
## Battery-Aware Execution

尊重设备电池状态：

```swift
class BatteryMonitor: ObservableObject {
    @Published var batteryLevel: Float = 1.0
    @Published var isCharging: Bool = false
    @Published var isLowPowerMode: Bool = false

    var shouldDeferHeavyWork: Bool {
        return batteryLevel < 0.2 && !isCharging
    }

    func startMonitoring() {
        UIDevice.current.isBatteryMonitoringEnabled = true

        NotificationCenter.default.addObserver(
            forName: UIDevice.batteryLevelDidChangeNotification,
            object: nil,
            queue: .main
        ) { [weak self] _ in
            self?.batteryLevel = UIDevice.current.batteryLevel
        }

        NotificationCenter.default.addObserver(
            forName: NSNotification.Name.NSProcessInfoPowerStateDidChange,
            object: nil,
            queue: .main
        ) { [weak self] _ in
            self?.isLowPowerMode = ProcessInfo.processInfo.isLowPowerModeEnabled
        }
    }
}

class AgentOrchestrator {
    @ObservedObject var battery = BatteryMonitor()

    func startAgent(_ config: AgentConfig) async {
        if battery.shouldDeferHeavyWork && config.isHeavy {
            let proceed = await showAlert(
                "Low Battery",
                message: "This task uses significant battery. Continue or defer until charging?"
            )
            if !proceed { return }
        }

        // Adjust model tier based on battery
        let adjustedConfig = battery.isLowPowerMode
            ? config.withModelTier(.fast)
            : config

        await runAgent(adjustedConfig)
    }
}
```
</battery_awareness>

<on_device_vs_cloud>
## On-Device vs. Cloud

了解移动代理原生应用中各组件在哪运行：

| 组件 | 设备端 | 云端 |
|-----------|-----------|-------|
| Orchestration | ✅ | |
| Tool execution | ✅ (file ops, photo access, HealthKit) | |
| LLM calls | | ✅ (Anthropic API) |
| Checkpoints | ✅ (local files) | Optional via iCloud |
| Long-running agents | Limited by iOS | Possible with server |

### Implications

**网络是推理所必需的：**
- 应用需要网络连接以进行 LLM 调用
- 设计工具在网络不可用时优雅降级
- 考虑对常见查询进行离线缓存

**数据保持本地：**
- 文件操作在设备上完成
- 敏感数据除非明确同步，否则永不离开设备
- 隐私默认得到保护

**长时间运行的代理：**
对于真正长时间运行的代理（数小时），考虑使用服务器端编排器，可以无限期运行，移动应用仅作为查看器和输入机制。

</on_device_vs_cloud>

<checklist>
## Mobile Agent-Native Checklist

**iOS 存储：**
- [ ] iCloud 文档作为主要存储（或有意识的替代方案）
- [ ] 当 iCloud 不可用时使用本地文档回退
- [ ] 处理 `.icloud` 占位文件（触发下载）
- [ ] 使用 NSFileCoordinator 进行冲突安全写入

**后台执行：**
- [ ] 为所有代理会话实现检查点/恢复
- [ ] 代理生命周期状态机（空闲、运行、后台等）
- [ ] 关键保存的后台任务扩展（30 秒窗口）
- [ ] 对后台代理的用户可见状态

**权限：**
- [ ] 仅在需要时请求权限，而非启动时
- [ ] 权限被拒绝时优雅降级
- [ ] 清晰的错误信息，带有设置深层链接
- [ ] 权限不可用时的替代路径

**成本意识：**
- [ ] 模型层级匹配任务复杂度
- [ ] 每个会话的令牌预算
- [ ] 网络感知（将重工作推迟到 WiFi）
- [ ] 对昂贵操作进行缓存
- [ ] 向用户展示成本

**离线处理：**
- [ ] 已识别可离线使用的工具
- [ ] 在线专用功能的优雅降级
- [ ] 在线时同步的操作队列
- [ ] 清晰的用户沟通关于离线状态

**电池意识：**
- [ ] 对重操作进行电池监测
- [ ] 低功耗模式检测
- [ ] 根据电池状态推迟或降级
</checklist>
