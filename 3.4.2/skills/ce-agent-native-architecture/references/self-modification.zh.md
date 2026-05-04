<overview>
Self-modification is the advanced tier of agent native engineering: agents that can evolve their own code, prompts, and behavior. Not required for every app, but a big part of the future.

This is the logical extension of "whatever the developer can do, the agent can do."
</overview>

<why_self_modification>
## 为什么要自我修改？

传统软件是静态的——它只执行你写的代码，别无他法。自我修改的代理可以：

- **修复自己的错误** - 发现错误，修补代码，重启
- **添加新功能** - 用户提出新需求，代理实现
- **演化行为** - 从反馈中学习并调整提示
- **自行部署** - 推送代码，触发构建，重启

代理成为一个随时间改进的活系统，而不是僵化的代码。
</why_self_modification>

<capabilities>
## 自我修改能实现什么

**代码修改：**
- 读取并理解源文件
- 编写修复和新功能
- 提交并推送到版本控制
- 触发构建并验证通过

**提示演化：**
- 根据反馈编辑系统提示
- 将新功能添加为提示章节
- 优化不奏效的判断标准

**基础设施控制：**
- 拉取上游最新代码
- 合并其他分支/实例
- 更改后重启
- 如有问题则回滚

**站点/输出生成：**
- 生成并维护网站
- 创建文档
- 从数据构建仪表盘
</capabilities>

<guardrails>
## 必要的安全防护

自我修改功能强大，需要安全机制。

**代码更改的批准门槛：**
```typescript
tool("write_file", async ({ path, content }) => {
  if (isCodeFile(path)) {
    // Store for approval, don't apply immediately
    pendingChanges.set(path, content);
    const diff = generateDiff(path, content);
    return { text: `需要批准：\n\n${diff}\n\n回复 "yes" 以应用。` };
  }
  // Non-code files apply immediately
  writeFileSync(path, content);
  return { text: `已写入 ${path}` };
});
```

**更改前的自动提交：**
```typescript
tool("self_deploy", async () => {
  // Save current state first
  runGit("stash");  // or commit uncommitted changes

  // Then pull/merge
  runGit("fetch origin");
  runGit("merge origin/main --no-edit");

  // Build and verify
  runCommand("npm run build");

  // Only then restart
  scheduleRestart();
});
```

**构建验证：**
```typescript
// Don't restart unless build passes
try {
  runCommand("npm run build", { timeout: 120000 });
} catch (error) {
  // Rollback the merge
  runGit("merge --abort");
  return { text: "构建失败，正在中止部署", isError: true };
}
```

**重启后的健康检查：**
```typescript
tool("health_check", async () => {
  const uptime = process.uptime();
  const buildValid = existsSync("dist/index.js");
  const gitClean = !runGit("status --porcelain");

  return {
    text: JSON.stringify({
      status: "健康",
      uptime: `${Math.floor(uptime / 60)}m`,
      build: buildValid ? "有效" : "缺失",
      git: gitClean ? "干净" : "未提交更改",
    }, null, 2),
  };
});
```
</guardrails>

<git_architecture>
## 基于 Git 的自我修改

使用 Git 作为自我修改的基础。它提供：
- 版本历史（回滚能力）
- 分支（安全实验）
- 合并（与其他实例同步）
- 推送/拉取（部署与协作）

**必要的 Git 工具：**
```typescript
tool("status", "显示 git 状态", {}, ...);
tool("diff", "显示文件更改", { path: z.string().optional() }, ...);
tool("log", "显示提交历史", { count: z.number() }, ...);
tool("commit_code", "提交代码更改", { message: z.string() }, ...);
tool("git_push", "推送到 GitHub", { branch: z.string().optional() }, ...);
tool("pull", "从 GitHub 拉取", { source: z.enum(["main", "instance"]) }, ...);
tool("rollback", "回滚最近的提交", { commits: z.number() }, ...);
```

**多实例架构：**
```
main                      # 共享代码
├── instance/bot-a       # 实例 A 的分支
├── instance/bot-b       # 实例 B 的分支
└── instance/bot-c       # 实例 C 的分支
```

每个实例可以：
- 从主分支拉取更新
- 将改进推回主分支（通过 PR）
- 同步其他实例的功能
- 维护实例特定配置
</git_architecture>

<prompt_evolution>
## 自我修改的提示

系统提示是代理可以读取和写入的文件。

```typescript
// Agent can read its own prompt
tool("read_file", ...);  // Can read src/prompts/system.md

// Agent can propose changes
tool("write_file", ...);  // Can write to src/prompts/system.md (with approval)
```

**系统提示作为活文档：**
```markdown
## 反馈处理

当有人分享反馈时：
1. 热情地确认
2. 评估重要性 1-5
3. 使用反馈工具存储

<!-- 自我提醒：视频演练应始终为 4-5，学习自 2024-12-07 Dan 的反馈 -->
```

代理可以：
- 给自己添加笔记
- 优化判断标准
- 添加新功能章节
- 记录学到的边缘案例
</prompt_evolution>

<when_to_use>
## 何时实现自我修改

**适合的候选者：**
- 长时间运行的自治代理
- 需要根据反馈进行适应的代理
- 行为演化有价值的系统
- 内部工具需要快速迭代的场景

**不必要的情况：**
- 简单的单任务代理
- 高度受监管的环境
- 行为必须可审计的系统
- 一次性或短期代理

从非自我修改的提示原生代理开始。需要时再添加自我修改。
</when_to_use>

<example_tools>
## 完整的自我修改工具集

```typescript
const selfMcpServer = createSdkMcpServer({
  name: "self",
  version: "1.0.0",
  tools: [
    // FILE OPERATIONS
    tool("read_file", "读取任何项目文件", { path: z.string() }, ...),
    tool("write_file", "写文件（代码需要批准）", { path, content }, ...),
    tool("list_files", "列出目录内容", { path: z.string() }, ...),
    tool("search_code", "搜索模式", { pattern: z.string() }, ...),

    // APPROVAL WORKFLOW
    tool("apply_pending", "应用已批准的更改", {}, ...),
    tool("get_pending", "显示待处理更改", {}, ...),
    tool("clear_pending", "丢弃待处理更改", {}, ...),

    // RESTART
    tool("restart", "重建并重启", {}, ...),
    tool("health_check", "检查机器人是否健康", {}, ...),
  ],
});

const gitMcpServer = createSdkMcpServer({
  name: "git",
  version: "1.0.0",
  tools: [
    // STATUS
    tool("status", "显示 git 状态", {}, ...),
    tool("diff", "显示更改", { path: z.string().optional() }, ...),
    tool("log", "显示历史", { count: z.number() }, ...),

    // COMMIT & PUSH
    tool("commit_code", "提交代码更改", { message: z.string() }, ...),
    tool("git_push", "推送到 GitHub", { branch: z.string().optional() }, ...),

    // SYNC
    tool("pull", "从上游拉取", { source: z.enum(["main", "instance"]) }, ...),
    tool("self_deploy", "拉取、构建、重启", { source: z.enum(["main", "instance"]) }, ...),

    // SAFETY
    tool("rollback", "回滚提交", { commits: z.number() }, ...),
    tool("health_check", "详细健康报告", {}, ...),
  ],
});
```
</example_tools>

<checklist>
## 自我修改检查清单

启用自我修改前：
- [ ] 已设置基于 Git 的版本控制
- [ ] 已设置代码更改的批准门槛
- [ ] 已在重启前进行构建验证
- [ ] 已有回滚机制
- [ ] 已有健康检查端点
- [ ] 已配置实例身份

实施时：
- [ ] 代理可以读取所有项目文件
- [ ] 代理可以写文件（并获得适当批准）
- [ ] 代理可以提交并推送
- [ ] 代理可以拉取更新
- [ ] 代理可以自行重启
- [ ] 代理可以在需要时回滚
</checklist>
