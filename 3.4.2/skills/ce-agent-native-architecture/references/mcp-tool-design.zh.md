<overview>
如何按照提示原生原则设计 MCP 工具。工具应该是启用能力的原语，而不是编码决策的工作流。

**核心原则：** 用户能做的任何事，代理都应该能做。不要人为限制代理——给它与高级用户相同的原语。
</overview>

<principle name="primitives-not-workflows">
## 工具是原语，而不是工作流

**错误做法：** 编码业务逻辑的工具
```typescript
tool("process_feedback", {
  feedback: z.string(),
  category: z.enum(["bug", "feature", "question"]),
  priority: z.enum(["low", "medium", "high"]),
}, async ({ feedback, category, priority }) => {
  // Tool decides how to process
  const processed = categorize(feedback);
  const stored = await saveToDatabase(processed);
  const notification = await notify(priority);
  return { processed, stored, notification };
});
```

**正确做法：** 允许任何工作流的原语
```typescript
tool("store_item", {
  key: z.string(),
  value: z.any(),
}, async ({ key, value }) => {
  await db.set(key, value);
  return { text: `Stored ${key}` };
});

tool("send_message", {
  channel: z.string(),
  content: z.string(),
}, async ({ channel, content }) => {
  await messenger.send(channel, content);
  return { text: "Sent" };
});
```

代理根据系统提示决定分类、优先级以及何时通知。
</principle>

<principle name="descriptive-names">
## 工具应具有描述性、原始的名称

名称应描述能力，而非使用场景：

| 错误 | 正确 |
|-------|-------|
| `process_user_feedback` | `store_item` |
| `create_feedback_summary` | `write_file` |
| `send_notification` | `send_message` |
| `deploy_to_production` | `git_push` |

提示告诉代理 *何时* 使用原语。工具仅提供 *能力*。
</principle>

<principle name="simple-inputs">
## 输入应简洁

工具接受数据，而不是决策。

**错误：** 工具接受决策
```typescript
tool("format_content", {
  content: z.string(),
  format: z.enum(["markdown", "html", "json"]),
  style: z.enum(["formal", "casual", "technical"]),
}, ...)
```

**正确：** 工具接受数据，代理决定格式
```typescript
tool("write_file", {
  path: z.string(),
  content: z.string(),
}, ...)
// Agent decides to write index.html with HTML content, or data.json with JSON
```
</principle>

<principle name="rich-outputs">
## 输出应丰富

返回足够信息供代理验证和迭代。

**错误：** 最小输出
```typescript
async ({ key }) => {
  await db.delete(key);
  return { text: "Deleted" };
}
```

**正确：** 丰富输出
```typescript
async ({ key }) => {
  const existed = await db.has(key);
  if (!existed) {
    return { text: `Key ${key} did not exist` };
  }
  await db.delete(key);
  return { text: `Deleted ${key}. ${await db.count()} items remaining.` };
}
```
</principle>

<design_template>
## 工具设计模板

```typescript
import { createSdkMcpServer, tool } from "@anthropic-ai/claude-agent-sdk";
import { z } from "zod";

export const serverName = createSdkMcpServer({
  name: "server-name",
  version: "1.0.0",
  tools: [
    // READ operations
    tool(
      "read_item",
      "Read an item by key",
      { key: z.string().describe("Item key") },
      async ({ key }) => {
        const item = await storage.get(key);
        return {
          content: [{
            type: "text",
            text: item ? JSON.stringify(item, null, 2) : `Not found: ${key}`,
          }],
          isError: !item,
        };
      }
    ),

    tool(
      "list_items",
      "List all items, optionally filtered",
      {
        prefix: z.string().optional().describe("Filter by key prefix"),
        limit: z.number().default(100).describe("Max items"),
      },
      async ({ prefix, limit }) => {
        const items = await storage.list({ prefix, limit });
        return {
          content: [{
            type: "text",
            text: `Found ${items.length} items:\n${items.map(i => i.key).join("\n")}`,
          }],
        };
      }
    ),

    // WRITE operations
    tool(
      "store_item",
      "Store an item",
      {
        key: z.string().describe("Item key"),
        value: z.any().describe("Item data"),
      },
      async ({ key, value }) => {
        await storage.set(key, value);
        return {
          content: [{ type: "text", text: `Stored ${key}` }],
        };
      }
    ),

    tool(
      "delete_item",
      "Delete an item",
      { key: z.string().describe("Item key") },
      async ({ key }) => {
        const existed = await storage.delete(key);
        return {
          content: [{
            type: "text",
            text: existed ? `Deleted ${key}` : `${key} did not exist`,
          }],
        };
      }
    ),

    // EXTERNAL operations
    tool(
      "call_api",
      "Make an HTTP request",
      {
        url: z.string().url(),
        method: z.enum(["GET", "POST", "PUT", "DELETE"]).default("GET"),
        body: z.any().optional(),
      },
      async ({ url, method, body }) => {
        const response = await fetch(url, { method, body: JSON.stringify(body) });
        const text = await response.text();
        return {
          content: [{
            type: "text",
            text: `${response.status} ${response.statusText}\n\n${text}`,
          }],
          isError: !response.ok,
        };
      }
    ),
  ],
});
```
</design_template>

<example name="feedback-server">
## 示例：反馈存储服务器

此服务器提供存储反馈的原语。它不决定如何分类或组织反馈——这由代理通过提示完成。

```typescript
export const feedbackMcpServer = createSdkMcpServer({
  name: "feedback",
  version: "1.0.0",
  tools: [
    tool(
      "store_feedback",
      "Store a feedback item",
      {
        item: z.object({
          id: z.string(),
          author: z.string(),
          content: z.string(),
          importance: z.number().min(1).max(5),
          timestamp: z.string(),
          status: z.string().optional(),
          urls: z.array(z.string()).optional(),
          metadata: z.any().optional(),
        }).describe("Feedback item"),
      },
      async ({ item }) => {
        await db.feedback.insert(item);
        return {
          content: [{
            type: "text",
            text: `Stored feedback ${item.id} from ${item.author}`,
          }],
        };
      }
    ),

    tool(
      "list_feedback",
      "List feedback items",
      {
        limit: z.number().default(50),
        status: z.string().optional(),
      },
      async ({ limit, status }) => {
        const items = await db.feedback.list({ limit, status });
        return {
          content: [{
            type: "text",
            text: JSON.stringify(items, null, 2),
          }],
        };
      }
    ),

    tool(
      "update_feedback",
      "Update a feedback item",
      {
        id: z.string(),
        updates: z.object({
          status: z.string().optional(),
          importance: z.number().optional(),
          metadata: z.any().optional(),
        }),
      },
      async ({ id, updates }) => {
        await db.feedback.update(id, updates);
        return {
          content: [{ type: "text", text: `Updated ${id}` }],
        };
      }
    ),
  ],
});
```

系统提示随后告诉代理 *如何* 使用这些原语：

```markdown
## 反馈处理

当有人分享反馈时：
1. 提取作者、内容以及任何 URL
2. 根据可操作性将重要性评为 1-5
3. 使用 feedback.store_feedback 存储
4. 如果重要性高（4-5），通知渠道

自行判断重要性评分。
```
</example>

<principle name="dynamic-capability-discovery">
## 动态能力发现 vs 静态工具映射

**此模式专门用于代理原生应用**，当你想让代理拥有对外部 API 的完整访问权限——与用户相同的访问权限。它遵循核心代理原生原则：“用户能做的任何事，代理都能做。”

如果你正在构建受限代理，功能有限，静态工具映射可能是有意为之。但对于与 HealthKit、HomeKit、GraphQL 或类似 API 集成的代理原生应用：

**静态工具映射（代理原生的反模式）：**
为每个 API 能力构建单独工具。始终过时，限制代理仅能使用你预期的功能。

```typescript
// ❌ Static: Every API type needs a hardcoded tool
tool("read_steps", async ({ startDate, endDate }) => {
  return healthKit.query(HKQuantityType.stepCount, startDate, endDate);
});

tool("read_heart_rate", async ({ startDate, endDate }) => {
  return healthKit.query(HKQuantityType.heartRate, startDate, endDate);
});

tool("read_sleep", async ({ startDate, endDate }) => {
  return healthKit.query(HKCategoryType.sleepAnalysis, startDate, endDate);
});

// When HealthKit adds glucose tracking... you need a code change
```

**动态能力发现（首选）：**
构建一个元工具来发现可用的内容，以及一个通用工具可以访问任何东西。

```typescript
// ✅ Dynamic: Agent discovers and uses any capability

// Discovery tool - returns what's available at runtime
tool("list_available_capabilities", async () => {
  const quantityTypes = await healthKit.availableQuantityTypes();
  const categoryTypes = await healthKit.availableCategoryTypes();

  return {
    text: `Available health metrics:\n` +
          `Quantity types: ${quantityTypes.join(", ")}\n` +
          `Category types: ${categoryTypes.join(", ")}\n` +
          `\nUse read_health_data with any of these types.`
  };
});

// Generic access tool - type is a string, API validates
tool("read_health_data", {
  dataType: z.string(),  // NOT z.enum - let HealthKit validate
  startDate: z.string(),
  endDate: z.string(),
  aggregation: z.enum(["sum", "average", "samples"]).optional()
}, async ({ dataType, startDate, endDate, aggregation }) => {
  // HealthKit validates the type, returns helpful error if invalid
  const result = await healthKit.query(dataType, startDate, endDate, aggregation);
  return { text: JSON.stringify(result, null, 2) };
});
```

**何时使用每种方法：**

| 动态（代理原生） | 静态（受限代理） |
|------------------------|---------------------------|
| 代理应能访问用户能做的一切 | 代理有意限制范围 |
| 外部 API 具有众多端点（HealthKit、HomeKit、GraphQL） | 内部领域具有固定操作 |
| API 独立演进，不受你代码影响 | 与领域逻辑紧密耦合 |
| 你想要完整的操作等价 | 你想要严格的防护栏 |

**代理原生默认是动态。** 仅在你有意限制代理功能时才使用静态。

**完整动态模式：**

```swift
// 1. Discovery tool: What can I access?
tool("list_health_types", "Get available health data types") { _ in
    let store = HKHealthStore()

    let quantityTypes = HKQuantityTypeIdentifier.allCases.map { $0.rawValue }
    let categoryTypes = HKCategoryTypeIdentifier.allCases.map { $0.rawValue }
    let characteristicTypes = HKCharacteristicTypeIdentifier.allCases.map { $0.rawValue }

    return ToolResult(text: """
        Available HealthKit types:

        ## Quantity Types (numeric values)
        \(quantityTypes.joined(separator: ", "))

        ## Category Types (categorical data)
        \(categoryTypes.joined(separator: ", "))

        ## Characteristic Types (user info)
        \(characteristicTypes.joined(separator: ", "))

        Use read_health_data or write_health_data with any of these.
        """)
}

// 2. Generic read: Access any type by name
tool("read_health_data", "Read any health metric", {
    dataType: z.string().describe("Type name from list_health_types"),
    startDate: z.string(),
    endDate: z.string()
}) { request in
    // Let HealthKit validate the type name
    guard let type = HKQuantityTypeIdentifier(rawValue: request.dataType)
                     ?? HKCategoryTypeIdentifier(rawValue: request.dataType) else {
        return ToolResult(
            text: "Unknown type: \(\request.dataType). Use list_health_types to see available types.",
            isError: true
        )
    }

    let samples = try await healthStore.querySamples(type: type, start: startDate, end: endDate)
    return ToolResult(text: samples.formatted())
}

// 3. Context injection: Tell agent what's available in system prompt
func buildSystemPrompt() -> String {
    let availableTypes = healthService.getAuthorizedTypes()

    return """
    ## Available Health Data

    You have access to these health metrics:
    \(availableTypes.map { "- \($0)" }.joined(separator: "\n"))

    Use read_health_data with any type above. For new types not listed,
    use list_health_types to discover what's available.
    """
}
```
</principle>
**优势：**
- 代理可以使用任何 API 功能，包括在代码发布后添加的功能
- API 是验证器，而不是你的枚举定义
- 更小的工具表面（2-3 个工具 vs N 个工具）
- 代理自然通过提问发现功能
- 适用于任何具有自省功能的 API（HealthKit、GraphQL、OpenAPI）
</principle>

<principle name="crud-completeness">
## CRUD 完整性

对于应用中的每个实体类型，验证：
- [ ] 创建：代理可以创建新实例
- [ ] 读取：代理可以查询/搜索/列出实例
- [ ] 更新：代理可以修改现有实例
- [ ] 删除：代理可以删除实例

如果缺少任何操作，用户最终会要求它，代理将失败。

**反模式：仅创建工具**
```typescript
// ❌ 只能创建，不能修改或删除
tool("create_experiment", { hypothesis, variable, metric })
tool("write_journal_entry", { content, author, tags })
// User: "Delete that experiment" → Agent: "I can't do that"
```

**正确：每个实体的完整 CRUD**
```typescript
// ✅ 完整 CRUD
tool("create_experiment", { hypothesis, variable, metric })
tool("read_experiment", { id })
tool("update_experiment", { id, updates: { hypothesis?, status?, endDate? } })
tool("delete_experiment", { id })

tool("create_journal_entry", { content, author, tags })
tool("read_journal", { query?, dateRange?, author? })
tool("update_journal_entry", { id, content, tags? })
tool("delete_journal_entry", { id })
```

**CRUD 审计：**
- [ ] 创建：代理可以创建新实例
- [ ] 读取：代理可以查询/搜索/列出实例
- [ ] 更新：代理可以修改现有实例
- [ ] 删除：代理可以删除实例

如果缺少任何操作，用户最终会要求它，代理将失败。
</principle>

<checklist>
## MCP 工具设计检查表

**基础：**
- [ ] 工具名称描述功能，而非使用案例
- [ ] 输入是数据，而非决策
- [ ] 输出丰富（足以让代理验证）
- [ ] CRUD 操作是独立工具（而非一个巨型工具）
- [ ] 工具实现中不包含业务逻辑
- [ ] 错误状态通过 `isError` 明确传达
- [ ] 描述解释工具的功能，而非何时使用

**动态功能发现（针对代理原生应用）：**
- [ ] 对于代理应拥有完整访问权限的外部 API，使用动态发现
- [ ] 为每个 API 表面包含 `list_*` 或 `discover_*` 工具
- [ ] 当 API 进行验证时，使用字符串输入（而非枚举）
- [ ] 在运行时将可用功能注入系统提示
- [ ] 仅在有意限制代理范围时使用静态工具映射

**CRUD 完整性：**
- [ ] 每个实体都有创建、读取、更新、删除操作
- [ ] 每个 UI 操作都有对应的代理工具
- [ ] 测试：代理能否撤销刚才的操作？
</checklist>
