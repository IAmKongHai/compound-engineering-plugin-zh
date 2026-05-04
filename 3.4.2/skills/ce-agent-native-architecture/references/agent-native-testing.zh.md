<overview>
测试 agent-native 应用程序需要不同于传统单元测试的方法。你正在测试代理是否实现了预期结果，而不是它是否调用了特定函数。本指南提供了验证你的应用程序真正 agent-native 的具体测试模式。
</overview>

<testing_philosophy>
## 测试哲学

### 测试结果，而非过程

**传统（过程导向）：**
```typescript
// 测试是否调用了特定函数并传递了特定参数
expect(mockProcessFeedback).toHaveBeenCalledWith({
  message: "Great app!",
  category: "praise",
  priority: 2
});
```

**Agent-native（结果导向）：**
```typescript
// 测试是否达成了预期结果
const result = await agent.process("Great app!");
const storedFeedback = await db.feedback.getLatest();

expect(storedFeedback.content).toContain("Great app");
expect(storedFeedback.importance).toBeGreaterThanOrEqual(1);
expect(storedFeedback.importance).toBeLessThanOrEqual(5);
// 我们不关心它如何分类——只要合理即可
```

### 接受可变性

代理可能每次以不同方式解决问题。你的测试应：
- 验证最终状态，而非路径
- 接受合理范围，而非精确值
- 检查所需元素的存在，而非精确格式
</testing_philosophy>

<can_agent_do_it_test>
## “代理能做到吗？”测试

对于每个 UI 功能，编写测试提示并验证代理是否能完成。

### 模板

```typescript
describe('Agent Capability Tests', () => {
  test('Agent can add a book to library', async () => {
    const result = await agent.chat("Add 'Moby Dick' by Herman Melville to my library");

    // 验证结果
    const library = await libraryService.getBooks();
    const mobyDick = library.find(b => b.title.includes("Moby Dick"));

    expect(mobyDick).toBeDefined();
    expect(mobyDick.author).toContain("Melville");
  });

  test('Agent can publish to feed', async () => {
    // 设置：确保有一本书
    await libraryService.addBook({ id: "book_123", title: "1984" });

    const result = await agent.chat("Write something about surveillance themes in my feed");

    // 验证结果
    const feed = await feedService.getItems();
    const newItem = feed.find(item => item.bookId === "book_123");

    expect(newItem).toBeDefined();
    expect(newItem.content.toLowerCase()).toMatch(/surveillance|watching|control/);
  });

  test('Agent can search and save research', async () => {
    await libraryService.addBook({ id: "book_456", title: "Moby Dick" });

    const result = await agent.chat("Research whale symbolism in Moby Dick");

    // 验证文件已创建
    const files = await fileService.listFiles("Research/book_456/");
    expect(files.length).toBeGreaterThan(0);

    // 验证内容相关
    const content = await fileService.readFile(files[0]);
    expect(content.toLowerCase()).toMatch(/whale|symbolism|melville/);
  });
});
```

### “写入位置”测试

一个关键试金石：代理能否在特定应用位置创建内容？

```typescript
describe('Location Awareness Tests', () => {
  const locations = [
    { userPhrase: "my reading feed", expectedTool: "publish_to_feed" },
    { userPhrase: "my library", expectedTool: "add_book" },
    { userPhrase: "my research folder", expectedTool: "write_file" },
    { userPhrase: "my profile", expectedTool: "write_file" },
  ];

  for (const { userPhrase, expectedTool } of locations) {
    test(`Agent knows how to write to "${userPhrase}"`, async () => {
      const prompt = `Write a test note to ${userPhrase}`;
      const result = await agent.chat(prompt);

      // 检查代理是否使用了正确的工具（或实现了预期结果）
      expect(result.toolCalls).toContainEqual(
        expect.objectContaining({ name: expectedTool })
      );

      // 或直接验证结果
      // expect(await locationHasNewContent(userPhrase)).toBe(true);
    });
  }
});
```
</can_agent_do_it_test>

<surprise_test>
## “惊喜测试”

一个设计良好的 agent-native 应用程序允许代理自行寻找创造性方法。通过给出开放式请求来测试这一点。

### 测试

```typescript
describe('Agent Creativity Tests', () => {
  test('Agent can handle open-ended requests', async () => {
    // 设置：用户有一些书
    await libraryService.addBook({ id: "1", title: "1984", author: "Orwell" });
    await libraryService.addBook({ id: "2", title: "Brave New World", author: "Huxley" });
    await libraryService.addBook({ id: "3", title: "Fahrenheit 451", author: "Bradbury" });

    // 开放式请求
    const result = await agent.chat("Help me organize my reading for next month");

    // 代理应该做一些有用的事
    // 我们不指定具体做什么——这就是重点
    expect(result.toolCalls.length).toBeGreaterThan(0);

    // 它应该与图书馆交互
    const libraryTools = ["read_library", "write_file", "publish_to_feed"];
    const usedLibraryTool = result.toolCalls.some(
      call => libraryTools.includes(call.name)
    );
    expect(usedLibraryTool).toBe(true);
  });

  test('Agent finds creative solutions', async () => {
    // 不要指定如何完成任务
    const result = await agent.chat(
      "I want to understand the dystopian themes across my sci-fi books"
    );

    // 代理可能会：
    // - 读取所有书并创建对比文档
    // - 研究反乌托邦文学并与用户的书籍关联
    // - 在 markdown 文件中创建思维导图
    // - 将一系列洞察发布到信息流

    // 我们只需验证它做了实质性工作
    expect(result.response.length).toBeGreaterThan(100);
    expect(result.toolCalls.length).toBeGreaterThan(0);
  });
});
```

### 失败情况

```typescript
// 失败：代理只能说它做不到
const result = await agent.chat("Help me prepare for a book club discussion");

// 差劲的结果：
expect(result.response).not.toContain("I can't");
expect(result.response).not.toContain("I don't have a tool");
expect(result.response).not.toContain("Could you clarify");

// 如果代理就某些它应该理解的内容请求澄清，
// 说明存在上下文注入或能力缺口
```
</surprise_test>

<parity_testing>
## 自动化等价性测试

确保每个 UI 操作都有对应的代理实现。

### 能力映射测试

```typescript
// capability-map.ts
export const capabilityMap = {
  // UI Action: Agent Tool
  "View library": "read_library",
  "Add book": "add_book",
  "Delete book": "delete_book",
  "Publish insight": "publish_to_feed",
  "Start research": "start_research",
  "View highlights": "read_library",  // same tool, different query
  "Edit profile": "write_file",
  "Search web": "web_search",
  "Export data": "N/A",  // UI-only action
};

// parity.test.ts
import { capabilityMap } from './capability-map';
import { getAgentTools } from './agent-config';
import { getSystemPrompt } from './system-prompt';

describe('Action Parity', () => {
  const agentTools = getAgentTools();
  const systemPrompt = getSystemPrompt();

  for (const [uiAction, toolName] of Object.entries(capabilityMap)) {
    if (toolName === 'N/A') continue;

    test(`"${uiAction}" has agent tool: ${toolName}`, () => {
      const toolNames = agentTools.map(t => t.name);
      expect(toolNames).toContain(toolName);
    });

    test(`${toolName} is documented in system prompt`, () => {
      expect(systemPrompt).toContain(toolName);
    });
  }
});
```

### 上下文等价性测试

```typescript
describe('Context Parity', () => {
  test('Agent sees all data that UI shows', async () => {
    // 设置：创建一些数据
    await libraryService.addBook({ id: "1", title: "Test Book" });
    await feedService.addItem({ id: "f1", content: "Test insight" });

    // 获取系统提示（包含上下文）
    const systemPrompt = await buildSystemPrompt();

    // 验证数据已包含
    expect(systemPrompt).toContain("Test Book");
    expect(systemPrompt).toContain("Test insight");
  });

  test('Recent activity is visible to agent', async () => {
    // 执行一些操作
    await activityService.log({ action: "highlighted", bookId: "1" });
    await activityService.log({ action: "researched", bookId: "2" });

    const systemPrompt = await buildSystemPrompt();

    // 验证活动已包含
    expect(systemPrompt).toMatch(/highlighted|researched/);
  });
});
```
</parity_testing>

<integration_testing>
## 集成测试

测试从用户请求到结果的完整流程。

### 端到端流程测试

```typescript
describe('End-to-End Flows', () => {
  test('Research flow: request → web search → file creation', async () => {
    // 设置
    const bookId = "book_123";
    await libraryService.addBook({ id: bookId, title: "Moby Dick" });

    // 用户请求
    await agent.chat("Research the historical context of whaling in Moby Dick");

    // 验证已执行网络搜索
    const searchCalls = mockWebSearch.mock.calls;
    expect(searchCalls.length).toBeGreaterThan(0);
    expect(searchCalls.some(call =>
      call[0].query.toLowerCase().includes("whaling")
    )).toBe(true);

    // 验证已创建文件
    const researchFiles = await fileService.listFiles(`Research/${bookId}/`);
    expect(researchFiles.length).toBeGreaterThan(0);

    // 验证内容相关
    const content = await fileService.readFile(researchFiles[0]);
    expect(content.toLowerCase()).toMatch(/whale|whaling|nantucket|melville/);
  });

  test('Publish flow: request → tool call → feed update → UI reflects', async () => {
    // 设置
    await libraryService.addBook({ id: "book_1", title: "1984" });

    // 初始状态
    const feedBefore = await feedService.getItems();

    // 用户请求
    await agent.chat("Write something about Big Brother for my reading feed");

    // 验证信息流已更新
    const feedAfter = await feedService.getItems();
    expect(feedAfter.length).toBe(feedBefore.length + 1);

    // 验证内容
    const newItem = feedAfter.find(item =>
      !feedBefore.some(old => old.id === item.id)
    );
    expect(newItem).toBeDefined();
    expect(newItem.content.toLowerCase()).toMatch(/big brother|surveillance|watching/);
  });
});
```
</integration_testing>
### 故障恢复测试

```typescript
describe('Failure Recovery', () => {
  test('Agent handles missing book gracefully', async () => {
    const result = await agent.chat("Tell me about 'Nonexistent Book'");

    // 代理不应崩溃
    expect(result.error).toBeUndefined();

    // 代理应确认问题
    expect(result.response.toLowerCase()).toMatch(
      /not found|don't see|can't find|library/
    );
  });

  test('Agent recovers from API failure', async () => {
    // 模拟 API 失败
    mockWebSearch.mockRejectedValueOnce(new Error("Network error"));

    const result = await agent.chat("Research this topic");

    // 代理应优雅处理
    expect(result.error).toBeUndefined();
    expect(result.response).not.toContain("unhandled exception");

    // 代理应沟通问题
    expect(result.response.toLowerCase()).toMatch(
      /couldn't search|unable to|try again/
    );
  });
});
```
</integration_testing>

<snapshot_testing>
## 系统提示的快照测试

跟踪系统提示和上下文注入随时间的变化。

```typescript
describe('System Prompt Stability', () => {
  test('System prompt structure matches snapshot', async () => {
    const systemPrompt = await buildSystemPrompt();

    // 提取结构（移除动态数据）
    const structure = systemPrompt
      .replace(/id: \w+/g, 'id: [ID]')
      .replace(/"[^"]+"/g, '"[TITLE]"')
      .replace(/\d{4}-\d{2}-\d{2}/g, '[DATE]');

    expect(structure).toMatchSnapshot();
  });

  test('All capability sections are present', async () => {
    const systemPrompt = await buildSystemPrompt();

    const requiredSections = [
      "Your Capabilities",
      "Available Books",
      "Recent Activity",
    ];

    for (const section of requiredSections) {
      expect(systemPrompt).toContain(section);
    }
  });
});
```
</snapshot_testing>

<manual_testing>
## 手动测试清单

有些事情在开发期间最好手动测试：

### 自然语言变体测试

尝试多种相同请求的表述：

```
"Add this to my feed"
"Write something in my reading feed"
"Publish an insight about this"
"Put this in the feed"
"I want this in my feed"
```

如果上下文注入正确，所有都应该工作。

### 边缘案例提示

```
"What can you do?"
→ Agent should describe capabilities

"Help me with my books"
→ Agent should engage with library, not ask what "books" means

"Write something"
→ Agent should ask WHERE (feed, file, etc.) if not clear

"Delete everything"
→ Agent should confirm before destructive actions
```

### 混淆测试

Ask about things that should exist but might not be properly connected:

```
"What's in my research folder?"
→ Should list files, not ask "what research folder?"

"Show me my recent reading"
→ Should show activity, not ask "what do you mean?"

"Continue where I left off"
→ Should reference recent activity if available
```
</manual_testing>

<ci_integration>
## CI/CD 集成

将代理原生测试添加到您的 CI 管道中：

```yaml
# .github/workflows/test.yml
name: Agent-Native Tests

on: [push, pull_request]

jobs:
  agent-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup
        run: npm install

      - name: Run Parity Tests
        run: npm run test:parity

      - name: Run Capability Tests
        run: npm run test:capabilities
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}

      - name: Check System Prompt Completeness
        run: npm run test:system-prompt

      - name: Verify Capability Map
        run: |
          # 确保功能映射是最新的
          npm run generate:capability-map
          git diff --exit-code capability-map.ts
```

### 成本意识测试

代理测试会消耗 API 令牌。管理策略：

```typescript
// 为基本测试使用更小的模型
const testConfig = {
  model: process.env.CI ? "claude-3-haiku" : "claude-3-opus",
  maxTokens: 500,  // 限制输出长度
};

// 缓存响应以实现确定性测试
const cachedAgent = new CachedAgent({
  cacheDir: ".test-cache",
  ttl: 24 * 60 * 60 * 1000,  // 24 hours
});

// 仅在主分支上运行昂贵的测试
if (process.env.GITHUB_REF === 'refs/heads/main') {
  describe('Full Integration Tests', () => { ... });
}
```
</ci_integration>

<test_utilities>
## 测试工具

### 代理测试工具

```typescript
class AgentTestHarness {
  private agent: Agent;
  private mockServices: MockServices;

  async setup() {
    this.mockServices = createMockServices();
    this.agent = await createAgent({
      services: this.mockServices,
      model: "claude-3-haiku",  // 更便宜的测试模型
    });
  }

  async chat(message: string): Promise<AgentResponse> {
    return this.agent.chat(message);
  }

  async expectToolCall(toolName: string) {
    const lastResponse = this.agent.getLastResponse();
    expect(lastResponse.toolCalls.map(t => t.name)).toContain(toolName);
  }

  async expectOutcome(check: () => Promise<boolean>) {
    const result = await check();
    expect(result).toBe(true);
  }

  getState() {
    return {
      library: this.mockServices.library.getBooks(),
      feed: this.mockServices.feed.getItems(),
      files: this.mockServices.files.listAll(),
    };
  }
}

// 用法
test('full flow', async () => {
  const harness = new AgentTestHarness();
  await harness.setup();

  await harness.chat("Add 'Moby Dick' to my library");
  await harness.expectToolCall("add_book");
  await harness.expectOutcome(async () => {
    const state = harness.getState();
    return state.library.some(b => b.title.includes("Moby"));
  });
});
```
</test_utilities>

<checklist>
## 测试清单

自动化测试：
- [ ] “Can Agent Do It?” 测试每个 UI 操作
- [ ] 位置感知测试（“write to my feed”）
- [ ] 对齐测试（工具存在，已在提示中记录）
- [ ] 上下文对齐测试（代理看到 UI 所显示的内容）
- [ ] 端到端流程测试
- [ ] 故障恢复测试

手动测试：
- [ ] 自然语言变体（多种表述都能工作）
- [ ] 边缘案例提示（开放式请求）
- [ ] 混淆测试（代理了解应用词汇）
- [ ] 惊喜测试（代理可以富有创意）

CI 集成：
- [ ] 对齐测试在每个 PR 上运行
- [ ] 功能测试使用 API 密钥运行
- [ ] 系统提示完整性检查
- [ ] 功能映射漂移检测
</checklist>
