<overview>
代理和用户应在同一数据空间工作，而不是分离的沙盒。当代理写入文件时，用户可以看到。当用户编辑某些内容时，代理可以读取更改。这实现了透明度，促进协作，并消除了同步层的需求。

**核心原则：** 代理在与用户相同的文件系统中运行，而不是封闭的环境。
</overview>

<why_shared_workspace>
## 为什么共享工作区？

### 沙盒反模式

许多代理实现将代理隔离：

```
┌─────────────────┐     ┌─────────────────┐
│   User Space    │     │   Agent Space   │
├─────────────────┤     ├─────────────────┤
│ Documents/      │     │ agent_output/   │
│ user_files/     │  ←→ │ temp_files/     │
│ settings.json   │sync │ cache/          │
└─────────────────┘     └─────────────────┘
```

问题：
- 需要同步层在空间之间移动数据
- 用户无法轻松检查代理工作
- 代理无法基于用户贡献进行构建
- 状态重复
- 保持空间一致性的复杂性

### 共享工作区模式

```
┌─────────────────────────────────────────┐
│           Shared Workspace              │
├─────────────────────────────────────────┤
│ Documents/                              │
│ ├── Research/                           │
│ │   └── {bookId}/        ← 代理写入 │
│ │       ├── full_text.txt               │
│ │       ├── introduction.md  ← 用户可以编辑 │
│ │       └── sources/                    │
│ ├── Chats/               ← 双方读写 │
│ └── profile.md           ← 代理生成，用户完善 │
└─────────────────────────────────────────┘
         ↑                    ↑
       用户                 代理
       (UI)               (Tools)
```

优点：
- 用户可以检查、编辑并扩展代理工作
- 代理可以基于用户贡献进行构建
- 不需要同步层
- 完全透明
- 单一真实来源
</why_shared_workspace>

<directory_structure>
## 设计您的共享工作区

### 按领域结构

按数据所代表的内容组织，而不是谁创建的：

```
Documents/
├── Research/
│   └── {bookId}/
│       ├── full_text.txt        # 代理下载
│       ├── introduction.md      # 代理生成，用户可以编辑
│       ├── notes.md             # 用户添加，代理可读取
│       └── sources/
│           └── {source}.md      # 代理收集
├── Chats/
│   └── {conversationId}.json    # 双方读写
├── Exports/
│   └── {date}/                  # 代理为用户生成
└── profile.md                   # 代理从照片生成
```

### 不按参与者结构

```
# 错误 - 按创建者分隔
Documents/
├── user_created/
│   └── notes.md
├── agent_created/
│   └── research.md
└── system/
    └── config.json
```

这会产生人为的边界，使协作变得更困难。

### 使用约定进行元数据

如果您需要跟踪谁创建/修改了某些内容：

```markdown
<!-- introduction.md -->
---
created_by: agent
created_at: 2024-01-15
last_modified_by: user
last_modified_at: 2024-01-16
---

# 《白鲸》简介

这份个性化的介绍由您的阅读助手生成，并于1月16日由您进行完善。
```
</directory_structure>

<file_tools>
## 共享工作区的文件工具

给代理提供与应用程序相同的文件原语：

```swift
// iOS/Swift implementation
struct FileTools {
    static func readFile() -> AgentTool {
        tool(
            name: "read_file",
            description: "从用户的文档中读取文件",
            parameters: ["path": .string("相对于 Documents/ 的文件路径")],
            execute: { params in
                let path = params["path"] as! String
                let documentsURL = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)[0]
                let fileURL = documentsURL.appendingPathComponent(path)
                let content = try String(contentsOf: fileURL)
                return ToolResult(text: content)
            }
        )
    }

    static func writeFile() -> AgentTool {
        tool(
            name: "write_file",
            description: "将文件写入用户的文档",
            parameters: [
                "path": .string("相对于 Documents/ 的文件路径"),
                "content": .string("文件内容")
            ],
            execute: { params in
                let path = params["path"] as! String
                let content = params["content"] as! String
                let documentsURL = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)[0]
                let fileURL = documentsURL.appendingPathComponent(path)

                // Create parent directories if needed
                try FileManager.default.createDirectory(
                    at: fileURL.deletingLastPathComponent(),
                    withIntermediateDirectories: true
                )

                try content.write(to: fileURL, atomically: true, encoding: .utf8)
                return ToolResult(text: "Wrote \(path)")
            }
        )
    }

    static func listFiles() -> AgentTool {
        tool(
            name: "list_files",
            description: "列出目录中的文件",
            parameters: ["path": .string("相对于 Documents/ 的目录路径")],
            execute: { params in
                let path = params["path"] as! String
                let documentsURL = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)[0]
                let dirURL = documentsURL.appendingPathComponent(path)
                let contents = try FileManager.default.contentsOfDirectory(atPath: dirURL.path)
                return ToolResult(text: contents.joined(separator: "\n"))
            }
        )
    }

    static func searchText() -> AgentTool {
        tool(
            name: "search_text",
            description: "跨文件搜索文本",
            parameters: [
                "query": .string("要搜索的文本"),
                "path": .string("搜索的目录").optional()
            ],
            execute: { params in
                // Implement text search across documents
                // Return matching files and snippets
            }
        )
    }
}
```

### TypeScript/Node.js Implementation

```typescript
const fileTools = [
  tool(
    "read_file",
    "从工作区读取文件",
    { path: z.string().describe("文件路径") },
    async ({ path }) => {
      const content = await fs.readFile(path, 'utf-8');
      return { text: content };
    }
  ),

  tool(
    "write_file",
    "将文件写入工作区",
    {
      path: z.string().describe("文件路径"),
      content: z.string().describe("文件内容")
    },
    async ({ path, content }) => {
      await fs.mkdir(dirname(path), { recursive: true });
      await fs.writeFile(path, content, 'utf-8');
      return { text: `Wrote ${path}` };
    }
  ),

  tool(
    "list_files",
    "列出目录中的文件",
    { path: z.string().describe("目录路径") },
    async ({ path }) => {
      const files = await fs.readdir(path);
      return { text: files.join('\n') };
    }
  ),

  tool(
    "append_file",
    "追加内容到文件",
    {
      path: z.string().describe("文件路径"),
      content: z.string().describe("要追加的内容")
    },
    async ({ path, content }) => {
      await fs.appendFile(path, content, 'utf-8');
      return { text: `Appended to ${path}` };
    }
  ),
];
```
</file_tools>

<ui_integration>
## 与共享工作区的 UI 集成

UI 应该观察代理写入的相同文件：

### 模式 1：基于文件的反应式（iOS）

```swift
class ResearchViewModel: ObservableObject {
    @Published var researchFiles: [ResearchFile] = []

    private var watcher: DirectoryWatcher?

    func startWatching(bookId: String) {
        let researchPath = documentsURL
            .appendingPathComponent("Research")
            .appendingPathComponent(bookId)

        watcher = DirectoryWatcher(url: researchPath) { [weak self] in
            // 当代理写入新文件时重新加载
            self?.loadResearchFiles(from: researchPath)
        }

        loadResearchFiles(from: researchPath)
    }
}

// SwiftUI 自动更新文件更改时
struct ResearchView: View {
    @StateObject var viewModel = ResearchViewModel()

    var body: some View {
        List(viewModel.researchFiles) { file in
            ResearchFileRow(file: file)
        }
    }
}
```

### 模式 2：共享数据存储

当文件监视不可行时，使用共享数据存储：

```swift
// 共享服务，UI 和代理工具都使用
class BookLibraryService: ObservableObject {
    static let shared = BookLibraryService()

    @Published var books: [Book] = []
    @Published var analysisRecords: [AnalysisRecord] = []

    func addAnalysisRecord(_ record: AnalysisRecord) {
        analysisRecords.append(record)
        // 持久化到共享存储
        saveToStorage()
    }
}

// 代理工具通过相同的服务写入
tool("publish_to_feed", async ({ bookId, content, headline }) => {
    let record = AnalysisRecord(bookId: bookId, content: content, headline: headline)
    BookLibraryService.shared.addAnalysisRecord(record)
    return { text: "Published to feed" }
})

// UI 观察相同的服务
struct FeedView: View {
    @StateObject var library = BookLibraryService.shared

    var body: some View {
        List(library.analysisRecords) { record in
            FeedItemRow(record: record)
        }
    }
}
```
</ui_integration>
### 模式 3：混合（文件 + 索引）

使用文件存储内容，使用数据库进行索引：

```
Documents/
├── Research/
│   └── book_123/
│       └── introduction.md   # Actual content (file)

Database:
├── research_index
│   └── { bookId: "book_123", path: "Research/book_123/introduction.md", ... }
```

```swift
// Agent writes file
await writeFile("Research/\(bookId)/introduction.md", content)

// And updates index
await database.insert("research_index", {
    bookId: bookId,
    path: "Research/\(bookId)/introduction.md",
    title: extractTitle(content),
    createdAt: Date()
})

// UI queries index, then reads files
let items = database.query("research_index", where: bookId == "book_123")
for item in items {
    let content = readFile(item.path)
    // Display...
}
```
</ui_integration>

<collaboration_patterns>
## 代理-用户协作模式

### 模式：代理草稿，用户完善

```
1. Agent generates introduction.md
2. User opens in Files app or in-app editor
3. User makes refinements
4. Agent can see changes via read_file
5. Future agent work builds on user refinements
```

代理的系统提示应承认这一点：

```markdown
## Working with User Content

When you create content (introductions, research notes, etc.), the user may
edit it afterward. Always read existing files before modifying them—the user
may have made improvements you should preserve.

If a file exists and has been modified by the user (check the metadata or
compare to your last known version), ask before overwriting.
```

### 模式：用户种子，代理扩展

```
1. User creates notes.md with initial thoughts
2. User asks: "Research more about this"
3. Agent reads notes.md to understand context
4. Agent adds to notes.md or creates related files
5. User continues building on agent additions
```

### 模式：仅追加协作

用于聊天日志或活动流：

```markdown
<!-- activity.md - Both append, neither overwrites -->

## 2024-01-15

**User:** Started reading "Moby Dick"

**Agent:** Downloaded full text and created research folder

**User:** Added highlight about whale symbolism

**Agent:** Found 3 academic sources on whale symbolism in Melville's work
```
</collaboration_patterns>

<security_considerations>
## 共享工作区中的安全

### 限定工作区

不要让代理访问整个文件系统：

```swift
// GOOD: Scoped to app's documents
let documentsURL = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)[0]

tool("read_file", { path }) {
    // Path is relative to documents, can't escape
    let fileURL = documentsURL.appendingPathComponent(path)
    guard fileURL.path.hasPrefix(documentsURL.path) else {
        throw ToolError("Invalid path")
    }
    return try String(contentsOf: fileURL)
}

// BAD: Absolute paths allow escape
tool("read_file", { path }) {
    return try String(contentsOf: URL(fileURLWithPath: path))  // Can read /etc/passwd!
}
```

### 保护敏感文件

```swift
let protectedPaths = [".env", "credentials.json", "secrets/"]

tool("read_file", { path }) {
    if protectedPaths.any({ path.contains($0) }) {
        throw ToolError("Cannot access protected file")
    }
    // ...
}
```

### 审计代理操作

记录代理读取/写入的内容：

```swift
func logFileAccess(action: String, path: String, agentId: String) {
    logger.info("[\(agentId)] \(action): \(path)")
}

tool("write_file", { path, content }) {
    logFileAccess(action: "WRITE", path: path, agentId: context.agentId)
    // ...
}
```
</security_considerations>

<examples>
## 实际案例：Every Reader

Every Reader 应用使用共享工作区进行研究：

```
Documents/
├── Research/
│   └── book_moby_dick/
│       ├── full_text.txt           # Agent downloads from Gutenberg
│       ├── introduction.md         # Agent generates, personalized
│       ├── sources/
│       │   ├── whale_symbolism.md  # Agent researches
│       │   └── melville_bio.md     # Agent researches
│       └── user_notes.md           # User can add their own notes
├── Chats/
│   └── 2024-01-15.json             # Chat history
└── profile.md                       # Agent generated from photos
```

**工作原理：**

1. 用户将《白鲸》添加到图书馆
2. 用户启动研究代理
3. 代理将全文下载到 `Research/book_moby_dick/full_text.txt`
4. 代理研究并写入 `sources/`
5. 代理根据用户的阅读档案生成 `introduction.md`
6. 用户可以在应用或 Files.app 中查看所有文件
7. 用户可以编辑 `introduction.md` 以进行细化
8. 聊天代理在回答问题时可以读取所有这些上下文
</examples>

<icloud_sync>
## iCloud 文件存储用于多设备同步（iOS）

对于基于代理的 iOS 应用，使用 iCloud Drive 的 Documents 文件夹作为共享工作区。这样可以**免费、自动实现多设备同步**，无需构建同步层或运行服务器。

### 为什么选择 iCloud 文档？

| 方案 | 成本 | 复杂度 | 离线 | 多设备 |
|------|------|--------|------|--------|
| 自定义后端 + 同步 | $$$ | 高 | 手动 | 是 |
| CloudKit 数据库 | 免费层限制 | 中等 | 手动 | 是 |
| **iCloud 文档** | 免费（用户存储） | 低 | 自动 | 自动 |

iCloud 文档：
- 使用用户现有的 iCloud 存储（免费 5GB，绝大多数用户拥有更多）
- 自动同步到所有用户设备
- 离线工作，在线时同步
- 文件在 Files.app 中可见，透明
- 无服务器成本，无需维护同步代码

### 实现模式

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
            self.rootURL = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first!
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
└── YourApp/                          # 您的应用容器
    └── Documents/                    # 在 Files.app 中可见
        ├── Journal/
        │   ├── user/
        │   │   └── 2025-01-15.md     # 在设备间同步
        │   └── agent/
        │       └── 2025-01-15.md     # 代理观察也同步
        ├── Experiments/
        │   └── magnesium-sleep/
        │       ├── config.json
        │       └── log.json
        └── Research/
            └── {topic}/
                └── sources.md
```

### 处理同步冲突

iCloud 自动处理冲突，但你应该为此设计：

```swift
// Check for conflicts when reading
func readJournalEntry(at url: URL) throws -> JournalEntry {
    // iCloud may create .icloud placeholder files for not-yet-downloaded content
    if url.pathExtension == "icloud" {
        // Trigger download
        try FileManager.default.startDownloadingUbiquitousItem(at: url)
        throw FileNotYetAvailableError()
    }

    let data = try Data(contentsOf: url)
    return try JSONDecoder().decode(JournalEntry.self, from: data)
}

// For writes, use coordinated file access
func writeJournalEntry(_ entry: JournalEntry, to url: URL) throws {
    let coordinator = NSFileCoordinator()
    var error: NSError?

    coordinator.coordinate(writingItemAt: url, options: .forReplacing, error: &error) { newURL in
        let data = try? JSONEncoder().encode(entry)
        try? data?.write(to: newURL)
    }

    if let error = error {
        throw error
    }
}
```

### 这使得

1. 用户在 iPhone 上启动实验 → 代理创建 `Experiments/sleep-tracking/config.json`
2. 用户在 iPad 上打开应用 → 同一实验可见，无需同步代码
3. 代理在 iPhone 上记录观察 → 自动同步到 iPad
4. 用户在 iPad 上编辑日志 → iPhone 看到编辑

### 所需权限

Add to your app's entitlements:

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

### 何时不使用 iCloud 文档

- **敏感数据** - 使用钥匙串或加密本地存储
- **高频写入** - iCloud 同步存在延迟；使用本地 + 定期同步
- **大型媒体文件** - 考虑使用 CloudKit 资产或按需资源
- **用户共享** - iCloud 文档是单用户；使用 CloudKit 进行共享
</icloud_sync>

<checklist>
## 共享工作区检查表

Architecture:
- [ ] 单一共享目录用于代理和用户数据
- [ ] 按域组织，而非按角色
- [ ] 文件工具限定在工作区内（不允许逃逸）
- [ ] 敏感文件的受保护路径

Tools:
- [ ] `read_file` - 读取工作区中的任何文件
- [ ] `write_file` - 写入工作区中的任何文件
- [ ] `list_files` - 浏览目录结构
- [ ] `search_text` - 在文件中搜索内容（可选）

UI Integration:
- [ ] UI 观察代理写入的相同文件
- [ ] 更改立即反映（文件监视或共享存储）
- [ ] 用户可以编辑代理创建的文件
- [ ] 代理在覆盖之前读取用户修改

Collaboration:
- [ ] 系统提示承认用户可能编辑文件
- [ ] 代理在覆盖之前检查用户修改
- [ ] 元数据跟踪谁创建/修改（可选）

Multi-Device (iOS):
- [ ] 使用 iCloud 文档进行共享工作区（免费同步）
- [ ] 如果 iCloud 不可用，回退到本地 Documents
- [ ] 处理 `.icloud` 占位文件（触发下载）
- [ ] 使用 NSFileCoordinator 进行冲突安全写入
</checklist>
