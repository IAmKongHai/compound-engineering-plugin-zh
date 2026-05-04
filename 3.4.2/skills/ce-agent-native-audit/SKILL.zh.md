---
name: ce-agent-native-audit
description: 运行全面的代理原生架构审计，并给出评分原则
argument-hint: "[可选: 要审计的具体原则]"
disable-model-invocation: true
---

# 代理原生架构审计

对代码库进行全面审查，依据代理原生架构原则，针对每个原则启动并行子代理，并生成评分报告。

## 需要审计的核心原则

1. **行动对等** - “无论用户能做什么，代理也能做到”
2. **工具即原语** - “工具提供能力，而非行为”
3. **上下文注入** - “系统提示包含关于应用状态的动态上下文”
4. **共享工作空间** - “代理和用户在同一数据空间工作”
5. **CRUD 完整性** - “每个实体都有完整的 CRUD（创建、读取、更新、删除）”
6. **UI 集成** - “代理动作立即反映在 UI 中”
7. **能力发现** - “用户可以发现代理能做什么”
8. **提示原生特性** - “特性是定义结果的提示，而非代码”

## 工作流程

### 步骤 1：加载代理原生技能

首先，调用 agent-native-architecture 技能以了解所有原则：

```
/ce-agent-native-architecture
```

选择选项 7（行动对等）以加载完整的参考资料。

### 步骤 2：启动并行子代理

使用平台的子代理原语（Claude Code 中的 `Agent` 与 `subagent_type: Explore`，Codex 中的 `spawn_agent` 与 `agent_type: "explorer"`，Pi 通过 `pi-subagents` 扩展的 `subagent` 与 `agent: "scout"`）启动 8 个并行子代理，每个对应一个原则。每个代理应：

1. 枚举代码库中的所有实例（用户操作、工具、上下文、数据存储等）
2. 检查与该原则的合规性
3. 提供具体评分，例如 “X out of Y (percentage%)”
4. 列出具体缺口和建议

<sub-agents>

**Agent 1: Action Parity**
```
Audit for ACTION PARITY - "无论用户能做什么，代理也能做到。"

Tasks:
1. Enumerate ALL user actions in frontend (API calls, button clicks, form submissions)
   - Search for API service files, fetch calls, form handlers
   - Check routes and components for user interactions
2. Check which have corresponding agent tools
   - Search for agent tool definitions
   - Map user actions to agent capabilities
3. Score: "Agent can do X out of Y user actions"

Format:
## Action Parity Audit
### User Actions Found
| Action | Location | Agent Tool | Status |
### Score: X/Y (percentage%)
### Missing Agent Tools
### Recommendations
```

**Agent 2: Tools as Primitives**
```
Audit for TOOLS AS PRIMITIVES - "工具提供能力，而非行为。"

Tasks:
1. Find and read ALL agent tool files
2. Classify each as:
   - PRIMITIVE (good): read, write, store, list - enables capability without business logic
   - WORKFLOW (bad): encodes business logic, makes decisions, orchestrates steps
3. Score: "X out of Y tools are proper primitives"

Format:
## Tools as Primitives Audit
### Tool Analysis
| Tool | File | Type | Reasoning |
### Score: X/Y (percentage%)
### Problematic Tools (workflows that should be primitives)
### Recommendations
```

**Agent 3: Context Injection**
```
Audit for CONTEXT INJECTION - "系统提示包含关于应用状态的动态上下文。"

Tasks:
1. Find context injection code (search for "context", "system prompt", "inject")
2. Read agent prompts and system messages
3. Enumerate what IS injected vs what SHOULD be:
   - Available resources (files, drafts, documents)
   - User preferences/settings
   - Recent activity
   - Available capabilities listed
   - Session history
   - Workspace state

Format:
## Context Injection Audit
### Context Types Analysis
| Context Type | Injected? | Location | Notes |
### Score: X/Y (percentage%)
### Missing Context
### Recommendations
```

**Agent 4: Shared Workspace**
```
Audit for SHARED WORKSPACE - "代理和用户在同一数据空间工作。"

Tasks:
1. Identify all data stores/tables/models
2. Check if agents read/write to SAME tables or separate ones
3. Look for sandbox isolation anti-pattern (agent has separate data space)

Format:
## Shared Workspace Audit
### Data Store Analysis
| Data Store | User Access | Agent Access | Shared? |
### Score: X/Y (percentage%)
### Isolated Data (anti-pattern)
### Recommendations
```

**Agent 5: CRUD Completeness**
```
Audit for CRUD COMPLETENESS - "每个实体都有完整的 CRUD。"

Tasks:
1. Identify all entities/models in the codebase
2. For each entity, check if agent tools exist for:
   - Create
   - Read
   - Update
   - Delete
3. Score per entity and overall

Format:
## CRUD Completeness Audit
### Entity CRUD Analysis
| Entity | Create | Read | Update | Delete | Score |
### Overall Score: X/Y entities with full CRUD (percentage%)
### Incomplete Entities (list missing operations)
### Recommendations
```

**Agent 6: UI Integration**
```
Audit for UI INTEGRATION - "代理动作立即反映在 UI 中。"

Tasks:
1. Check how agent writes/changes propagate to frontend
2. Look for:
   - Streaming updates (SSE, WebSocket)
   - Polling mechanisms
   - Shared state/services
   - Event buses
   - File watching
3. Identify "silent actions" anti-pattern (agent changes state but UI doesn't update)

Format:
## UI Integration Audit
### Agent Action → UI Update Analysis
| Agent Action | UI Mechanism | Immediate? | Notes |
### Score: X/Y (percentage%)
### Silent Actions (anti-pattern)
### Recommendations
```

**Agent 7: Capability Discovery**
```
Audit for CAPABILITY DISCOVERY - "用户可以发现代理能做什么。"

Tasks:
1. Check for these 7 discovery mechanisms:
   - Onboarding flow showing agent capabilities
   - Help documentation
   - Capability hints in UI
   - Agent self-describes in responses
   - Suggested prompts/actions
   - Empty state guidance
   - Slash commands (/help, /tools)
2. Score against 7 mechanisms

Format:
## Capability Discovery Audit
### Discovery Mechanism Analysis
| Mechanism | Exists? | Location | Quality |
### Score: X/7 (percentage%)
### Missing Discovery
### Recommendations
```

**Agent 8: Prompt-Native Features**
```
Audit for PROMPT-NATIVE FEATURES - "特性是定义结果的提示，而非代码。"

Tasks:
1. Read all agent prompts
2. Classify each feature/behavior as defined in:
   - PROMPT (good): outcomes defined in natural language
   - CODE (bad): business logic hardcoded
3. Check if behavior changes require prompt edit vs code change

Format:
## Prompt-Native Features Audit
### Feature Definition Analysis
| Feature | Defined In | Type | Notes |
### Score: X/Y (percentage%)
### Code-Defined Features (anti-pattern)
### Recommendations
```

</sub-agents>

### 步骤 3：编译摘要报告

在所有代理完成后，编译摘要报告：

```markdown
## 代理原生架构审计： [项目名称]

### 总体评分摘要

| 核心原则 | 评分 | 百分比 | 状态 |
|----------------|-------|------------|--------|
| Action Parity | X/Y | Z% | ✅/⚠️/❌ |
| Tools as Primitives | X/Y | Z% | ✅/⚠️/❌ |
| Context Injection | X/Y | Z% | ✅/⚠️/❌ |
| Shared Workspace | X/Y | Z% | ✅/⚠️/❌ |
| CRUD Completeness | X/Y | Z% | ✅/⚠️/❌ |
| UI Integration | X/Y | Z% | ✅/⚠️/❌ |
| Capability Discovery | X/Y | Z% | ✅/⚠️/❌ |
| Prompt-Native Features | X/Y | Z% | ✅/⚠️/❌ |

**总体代理原生评分：X%**

### 状态图例
- ✅ 优秀（80%+）
- ⚠️ 部分（50-79%）
- ❌ 需要改进（<50%）

### 影响力最高的前 10 条建议

| 优先级 | 行动 | 原则 | 努力 |
|----------|--------|-----------|--------|

### 正在卓越运作

[列出前 5 项优势]
```

## 成功标准

- [ ] 所有 8 个子代理完成审计
- [ ] 每个原则都有具体的数值评分（X/Y 格式）
- [ ] 摘要表显示所有评分和状态指示
- [ ] 前 10 条建议按影响力优先排序
- [ ] 报告识别出优势和缺口

## 可选：单一原则审计

如果 $ARGUMENTS 指定单一原则（例如 "action parity"），仅运行该子代理并仅提供该原则的详细发现。

有效参数：

- `action parity` 或 `1`
- `tools` 或 `primitives` 或 `2`
- `context` 或 `injection` 或 `3`
- `shared` 或 `workspace` 或 `4`
- `crud` 或 `5`
- `ui` 或 `integration` 或 `6`
- `discovery` 或 `7`
- `prompt` 或 `features` 或 `8`
