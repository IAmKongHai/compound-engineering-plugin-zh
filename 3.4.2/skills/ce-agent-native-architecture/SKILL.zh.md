
<architecture_checklist>
## 架构审查清单

在设计代理原生系统时，请在实现之前验证以下内容：

### 核心原则
- [ ] **对等性：** 每个 UI 操作都有对应的代理能力
- [ ] **粒度：** 工具是原语；功能是提示定义的结果
- [ ] **可组合性：** 可以仅通过提示添加新功能
- [ ] **涌现能力：** 代理可以处理你领域中的开放式请求

### 工具设计
- [ ] **动态 vs 静态：** 对于代理应拥有完整访问权限的外部 API，使用动态能力发现
- [ ] **CRUD 完整性：** 每个实体都有创建、读取、更新和删除
- [ ] **原语而非工作流：** 工具启用能力，不编码业务逻辑
- [ ] **API 作为验证器：** 当 API 进行验证时，使用 `z.string()` 输入，而不是 `z.enum()`

### 文件与工作区
- [ ] **共享工作区：** 代理和用户在同一数据空间工作
- [ ] **context.md 模式：** 代理读取/更新上下文文件以积累知识
- [ ] **文件组织：** 以实体为范围的目录，命名一致

### 代理执行
- [ ] **完成信号：** 代理具有显式的 `complete_task` 工具（而非启发式检测）
- [ ] **部分完成：** 多步骤任务跟踪进度以便恢复
- [ ] **上下文限制：** 从一开始就设计为受限上下文

### 上下文注入
- [ ] **可用资源：** 系统提示包含现有资源（文件、数据、类型）
- [ ] **可用能力：** 系统提示使用用户词汇记录工具
- [ ] **动态上下文：** 长会话时刷新上下文（或提供 `refresh_context` 工具）

### UI 集成
- [ ] **代理 → UI：** 代理更改在 UI 中反映（共享服务、文件监视或事件总线）
- [ ] **无静默操作：** 代理写入立即触发 UI 更新
- [ ] **能力发现：** 用户可以了解代理能做什么

### 移动端（如适用）
- [ ] **检查点/恢复：** 处理 iOS 应用挂起
- [ ] **iCloud 存储：** iCloud 优先，局部回退以实现多设备同步
- [ ] **成本意识：** 模型层级选择（Haiku/Sonnet/Opus）

**在设计架构时，请在计划中明确解决每个复选框。**
</architecture_checklist>

<quick_start>
## 快速开始：构建代理原生功能

**步骤 1：定义原子工具**
```typescript
const tools = [
  tool("read_file", "Read any file", { path: z.string() }, ...),
  tool("write_file", "Write any file", { path: z.string(), content: z.string() }, ...),
  tool("list_files", "List directory", { path: z.string() }, ...),
  tool("complete_task", "Signal task completion", { summary: z.string() }, ...),
];
```

**步骤 2：在系统提示中编写行为**
```markdown
## 你的职责
当被要求组织内容时，你应该：
1. 阅读现有文件以了解结构
2. 分析什么组织方式合适
3. 使用你的工具创建/移动文件
4. 对布局和格式做出判断
5. 完成后调用 complete_task

你决定结构。做好它。
```

**步骤 3：让代理在循环中工作**
```typescript
const result = await agent.run({
  prompt: userMessage,
  tools: tools,
  systemPrompt: systemPrompt,
  // Agent loops until it calls complete_task
});
```
</quick_start>

<reference_index>
## 参考文件

All references in `references/`:

**核心模式：**
- `references/architecture-patterns.md` - 事件驱动、统一调度器、代理到 UI
- `references/files-universal-interface.md` - 为什么使用文件、组织模式、context.md
- `references/mcp-tool-design.md` - 工具设计、动态能力发现、CRUD
- `references/from-primitives-to-domain-tools.md` - 何时添加领域工具，升级为代码
- `references/agent-execution-patterns.md` - 完成信号、部分完成、上下文限制
- `references/system-prompt-design.md` - 功能作为提示、判断标准

**代理原生学科：**
- `references/dynamic-context-injection.md` - 运行时上下文，注入内容
- `references/action-parity-discipline.md` - 能力映射，对等工作流
- `references/shared-workspace-architecture.md` - 共享数据空间，UI 集成
- `references/product-implications.md` - 渐进式披露，潜在需求，审批
- `references/agent-native-testing.md` - 测试结果，对等测试

**平台特定：**
- `references/mobile-patterns.md` - iOS 存储、检查点/恢复、成本意识
- `references/self-modification.md` - 基于 Git 的演进，安全防护
- `references/refactoring-to-prompt-native.md` - 迁移现有代码
</reference_index>

<anti_patterns>
## 反模式

### 常见方法但并非完全代理原生

这些并不一定错误——它们可能适用于你的用例。但值得将其视为与本文档描述的架构不同。

**代理作为路由器** — 代理判断用户想要什么，然后调用相应的函数。代理的智能用于路由，而非执行。这样可以工作，但你只使用了代理能力的一小部分。

**先构建应用，然后添加代理** — 你以传统方式（代码）构建功能，然后将其暴露给代理。代理只能执行你已有的功能，无法获得涌现能力。

**请求/响应思维** — 代理获取输入，执行一次操作，返回输出。这样忽略了循环：代理获取要实现的结果，持续操作直到完成，并在过程中处理意外情况。

**防御性工具设计** — 你过度限制工具输入，因为习惯了防御式编程。严格枚举、每层验证。虽然安全，但阻止代理执行你未预料的操作。

**代码中的乐观路径，代理仅执行** — 传统软件在代码中处理边缘情况——你编写 X 出错时的逻辑。代理原生让代理用判断处理边缘情况。如果你的代码已处理所有边缘情况，代理仅是调用者。

---

### 具体反模式

**主要罪行：代理执行你的代码，而不是自行推断**
```typescript
// 错误 - 你写了工作流，代理只是执行它
tool("process_feedback", async ({ message }) => {
  const category = categorize(message);      // 你的代码决定
  const priority = calculatePriority(message); // 你的代码决定
  await store(message, category, priority);   // 你的代码协调
  if (priority > 3) await notify();           // 你的代码决定
});

// 正确 - 代理自行决定如何处理反馈
tools: store_item, send_message  // 原语
prompt: "根据可操作性评估重要性 1-5，存储反馈，若 >= 4 则通知"
```

**工作流形工具** — `analyze_and_organize` 将判断打包进工具。将其拆分为原语，让代理自行组合。

**上下文匮乏** — 代理不知道应用中存在哪些资源。

```
User: "写点关于大帝 Catherine the Great 的内容到我的 feed"
Agent: "什么 feed？我不明白你指的是哪个系统。"
```

修复：将可用资源、能力和词汇注入系统提示。

**孤立 UI 操作** — 用户可以通过 UI 做某事，而代理无法实现。修复：保持对等。

**静默操作** — 代理更改状态但 UI 未更新。修复：使用带有响应式绑定的共享数据存储，或文件系统监视。

**启发式完成检测** — 通过启发式（连续迭代无工具调用、检查预期输出文件）检测代理完成。这很脆弱。修复：要求代理通过 `complete_task` 工具显式发出完成信号。

**动态 API 的静态工具映射** — 为 50 个 API 端点构建 50 个工具，而使用 `discover` + `access` 模式会更灵活。
```typescript
// 错误 - 每个 API 类型都需要硬编码工具
tool("read_steps", ...)
tool("read_heart_rate", ...)
tool("read_sleep", ...)
// 当添加血糖跟踪时... 需要更改代码

// 正确 - 动态能力发现
tool("list_available_types", ...)  // 发现可用内容
tool("read_health_data", { dataType: z.string() }, ...)  // 访问任意类型
```

**CRUD 不完整** — 代理可以创建，但无法更新或删除。
```typescript
// 用户: "删除那条日志条目"
// 代理: "我没有对应的工具"
tool("create_journal_entry", ...)  // 缺失：更新、删除
```
修复：每个实体都需要完整的 CRUD。

**沙箱隔离** — 代理在与用户不同的数据空间中工作。
```
Documents/
├── user_files/        ← 用户空间
└── agent_output/      ← 代理空间（隔离）
```
修复：使用共享工作区，让双方在同一文件上操作。

**无理由的门控** — 领域工具是唯一执行某事的方法，而你并未打算限制访问。默认是开放的。除非有特定理由，否则保持原语可用。

**人为能力限制** — 出于模糊的安全顾虑而非具体风险，限制代理能做的事。慎重限制能力。代理通常应能做用户能做的事。
</anti_patterns>

<success_criteria>
</success_criteria>
## 成功标准

You've built an agent-native application when:

### 架构
- [ ] 代理可以实现用户通过 UI 能实现的任何功能（对等）
- [ ] 工具是原子化的原语；领域工具是快捷方式，而非门槛（粒度）
- [ ] 通过编写新提示可以添加新功能（可组合性）
- [ ] 代理可以完成你未明确设计的任务（涌现能力）
- [ ] 更改行为意味着编辑提示，而不是重构代码

### 实现
- [ ] 系统提示包含关于应用状态的动态上下文
- [ ] 每个 UI 操作都有对应的代理工具（动作对等）
- [ ] 代理工具在系统提示中使用用户词汇进行文档化
- [ ] 代理和用户在同一数据空间工作（共享工作区）
- [ ] 代理动作立即反映在 UI 中
- [ ] 每个实体都有完整的 CRUD（创建、读取、更新、删除）
- [ ] 代理明确发出完成信号（不使用启发式检测）
- [ ] context.md 或等效文件用于累积知识

### 产品
- [ ] 简单请求立即生效，无学习曲线
- [ ] 高级用户可以将系统推向意想不到的方向
- [ ] 通过观察用户让代理执行的请求，你可以了解他们想要什么
- [ ] 审批要求与风险和可逆性相匹配

### 移动端（如适用）
- [ ] 检查点/恢复处理应用中断
- [ ] 以 iCloud 为首选存储，支持本地回退
- [ ] 后台执行合理利用可用时间
- [ ] 模型层级匹配任务复杂度

---

### 终极测试

**描述一个在你应用程序域内的结果，但你没有为其构建特定功能。**

它能否找出如何完成它，在循环中操作直到成功？

如果是，你已经构建了一个真正的 agent-native。

如果它说“我没有这个功能”——你的架构仍然过于受限。

</success_criteria>
