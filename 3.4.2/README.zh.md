# 复合工程插件

AI驱动的开发工具，使用越多越聪明。让每一次工程工作都比上一次更轻松。

## 入门

安装后，在任何项目中运行 `/ce-setup`。它会诊断你的环境，安装缺失的工具，并在一次交互流程中启动项目配置。

## 组件

| 组件 | 数量 |
|------|------|
| 代理 | 50+ |
| 技能 | 38+ |

## 技能

### 核心工作流

工程工作的主要入口点，以斜杠命令调用。`ce-strategy` 技能在上游锚定循环；`ce-product-pulse` 技能在下游完成，读取用户结果。

| 技能 | 描述 |
|------|------|
| `/ce-strategy` | 创建或维护 `STRATEGY.md` — 产品的目标问题、方法、人物角色、关键指标和轨迹。可重复运行以更新。作为 `/ce-ideate`、`/ce-brainstorm` 和 `/ce-plan` 的基础（如果存在） |
| `/ce-ideate` | 可选的大局构想：生成并批判性评估扎实的想法，然后将最强的想法引导到头脑风暴中 |
| `/ce-brainstorm` | 交互式问答，思考功能或问题，并在规划前撰写适当规模的需求文档 |
| `/ce-plan` | 为任何多步骤任务创建结构化计划——软件功能、研究工作流、事件、学习计划——并自动进行置信度检查 |
| `/ce-code-review` | 结构化代码评审，使用分层角色代理、置信度门控和去重管道 |
| `/ce-work` | 系统地执行工作项 |
| `/ce-debug` | 系统地寻找根本原因并修复错误——追踪因果链，形成可测试的假设，并实现测试优先修复 |
| `/ce-compound` | 记录已解决的问题，以累积团队知识 |
| `/ce-compound-refresh` | 刷新过时或漂移的学习，并决定是否保留、更新、替换或归档 |
| `/ce-optimize` | 运行迭代优化循环，使用并行实验、测量门控和 LLM 作为评判者进行质量评分 |
| `/ce-product-pulse` | 生成单页、时间窗口化的使用、性能、错误和后续报告。将报告保存到 `docs/pulse-reports/`，形成可浏览的用户体验时间线 |

有关 `/ce-optimize`，请参阅 [`skills/ce-optimize/README.md`](./skills/ce-optimize/README.md) 以获取使用指南、示例规范以及指向模式和工作流文档的链接。

### 研究与背景

| 技能 | 描述 |
|------|------|
| `/ce-sessions` | 询问跨 Claude Code、Codex 和 Cursor 的会话历史 |
| `/ce-slack-research` | 在 Slack 中搜索已解释的组织背景——决策、约束和讨论脉络 |

### Git 工作流

| 技能 | 描述 |
|------|------|
| `ce-clean-gone-branches` | 清理本地分支，其远程跟踪分支已不存在 |
| `ce-commit` | 创建带有价值传达信息的 git 提交 |
| `ce-commit-push-pr` | 提交、推送并打开 PR，附带自适应描述；也可更新现有 PR 描述，或在不提交的情况下自行生成描述 |
| `ce-worktree` | 管理 Git 工作树以实现并行开发 |

### 工作流工具

| 技能 | 描述 |
|------|------|
| `/ce-demo-reel` | 捕获可视化演示片段（GIF 演示、终端录制、截图），用于带有项目类型感知层级选择的 PR |
| `/ce-report-bug` | 报告复合工程插件中的错误 |
| `/ce-resolve-pr-feedback` | 并行解决 PR 审核反馈 |
| `/ce-test-browser` | 在受 PR 影响的页面上运行浏览器测试 |
| `/ce-test-xcode` | 使用 XcodeBuildMCP 在模拟器上构建并测试 iOS 应用 |
| `/ce-setup` | 诊断环境，安装缺失工具，并启动项目配置 |
| `/ce-update` | 检查复合工程插件版本并修复过期缓存（仅适用于 Claude Code） |
| `/ce-release-notes` | 总结最近的复合工程插件发布，或回答关于过去发布的版本引用问题 |

### 开发框架

| 技能 | 描述 |
|------|------|
| `ce-agent-native-architecture` | 使用提示原生架构构建 AI 代理 |
| `ce-dhh-rails-style` | 以 DHH 的 37signals 风格编写 Ruby/Rails 代码 |
| `ce-frontend-design` | 创建生产级前端界面 |

### 审核与质量

| 技能 | 描述 |
|------|------|
| `ce-doc-review` | 使用并行角色代理进行文档审核，提供角色特定反馈 |
| `/ce-simplify-code` | 简化最近的代码更改以实现重用、质量和效率——并行评审者发现问题，应用修复，行为通过测试验证 |

### 内容与协作

| 技能 | 描述 |
|------|------|
| `ce-proof` | 通过 Proof 协作编辑器创建、编辑和共享文档 |

### 自动化与工具

| 技能 | 描述 |
|------|------|
| `ce-gemini-imagegen` | 使用 Google 的 Gemini API 生成和编辑图像 |

### Beta / 实验

| 技能 | 描述 |
|------|------|
| `ce-polish-beta` | 在 /ce-code-review 之后的人机协作润色阶段——验证审核 + CI，使用 `.claude/launch.json` 启动开发服务器，生成可测试清单，并派遣润色子代理进行修复。为过大工作发出堆叠 PR 种子 |
| `/lfg` | 完整的自主工程工作流 |

## 代理

代理是由技能调用的专门子代理——通常不直接调用。

### 审核

| 代理 | 描述 |
|------|------|
| `ce-agent-native-reviewer` | 验证功能是否为代理原生（动作 + 上下文对齐） |
| `ce-api-contract-reviewer` | 检测破坏性 API 合同更改 |
| `ce-architecture-strategist` | 分析架构决策和合规性 |
| `ce-code-simplicity-reviewer` | 最终简洁性和极简主义检查 |
| `ce-correctness-reviewer` | 逻辑错误、边缘情况、状态错误 |
| `ce-data-integrity-guardian` | 数据库迁移和数据完整性 |
| `ce-data-migration-expert` | 验证 ID 映射与生产环境一致，检查值是否交换 |
| `ce-data-migrations-reviewer` | 迁移安全性与置信度校准 |
| `ce-deployment-verification-agent` | 为风险数据更改创建 Go/No-Go 部署检查清单 |
| `ce-dhh-rails-reviewer` | 从 DHH 视角进行 Rails 审核 |
| `ce-julik-frontend-races-reviewer` | 审查 JavaScript/Stimulus 代码中的竞争条件 |
| `ce-kieran-rails-reviewer` | 使用严格约定的 Rails 代码审核 |
| `ce-kieran-python-reviewer` | 使用严格约定的 Python 代码审核 |
| `ce-kieran-typescript-reviewer` | 使用严格约定的 TypeScript 代码审核 |
| `ce-maintainability-reviewer` | 耦合、复杂度、命名、死代码 |
| `ce-pattern-recognition-specialist` | 分析代码中的模式和反模式 |
| `ce-performance-oracle` | 性能分析与优化 |
| `ce-performance-reviewer` | 运行时性能与置信度校准 |
| `ce-reliability-reviewer` | 生产可靠性和故障模式 |
| `ce-schema-drift-detector` | 检测 PR 中无关的 schema.rb 更改 |
| `ce-security-reviewer` | 可利用漏洞与置信度校准 |
| `ce-security-sentinel` | 安全审计和漏洞评估 |
| `ce-swift-ios-reviewer` | Swift 与 iOS 代码审核——SwiftUI 状态、保留循环、并发、Core Data 线程、可访问性 |
| `ce-testing-reviewer` | 测试覆盖缺口、弱断言 |
| `ce-project-standards-reviewer` | CLAUDE.md 和 AGENTS.md 合规性 |
| `ce-adversarial-reviewer` | 构造失败场景以打破跨组件边界的实现 |

### 文档审核

| 代理 | 描述 |
|------|------|
| `ce-coherence-reviewer` | 审查文档的一致性、矛盾和术语漂移 |
| `ce-design-lens-reviewer` | 审查计划中缺失的设计决策、交互状态和 AI 溢出风险 |
| `ce-feasibility-reviewer` | 评估所提技术方案是否能经受现实考验 |
| `ce-product-lens-reviewer` | 挑战问题框架，评估范围决策，揭示目标不一致 |
| `ce-scope-guardian-reviewer` | 挑战不合理复杂性、范围蔓延和过早抽象 |
| `ce-security-lens-reviewer` | 评估计划层面的安全缺口（身份验证、数据、API） |
| `ce-adversarial-document-reviewer` | 挑战前提，揭示未声明的假设，并对决策进行压力测试 |

### 研究

| 代理 | 描述 |
|------|------|
| `ce-best-practices-researcher` | 收集外部最佳实践和示例 |
| `ce-framework-docs-researcher` | 研究框架文档和最佳实践 |
| `ce-git-history-analyzer` | 分析 git 历史和代码演进 |
| `ce-issue-intelligence-analyst` | 分析 GitHub 问题，发现重复主题和痛点模式 |
| `ce-learnings-researcher` | 搜索机构学习记录，寻找相关过去解决方案 |
| `ce-repo-research-analyst` | 研究仓库结构和约定 |
| `ce-session-historian` | 搜索先前的 Claude Code、Codex 和 Cursor 会话，获取相关调查背景 |
| `ce-slack-researcher` | 搜索 Slack，获取与当前任务相关的组织背景 |
| `ce-web-researcher` | 执行迭代式网络研究，并返回结构化的外部支撑（前沿技术、相邻解决方案、市场信号、跨领域类比） |
### Design

| 代理 | 描述 |
|-------|-------------|
| `ce-design-implementation-reviewer` | 验证 UI 实现与 Figma 设计匹配 |
| `ce-design-iterator` | 通过系统化的设计迭代逐步改进 UI |
| `ce-figma-design-sync` | 将 Web 实现与 Figma 设计同步 |

### Workflow

| 代理 | 描述 |
|-------|-------------|
| `ce-pr-comment-resolver` | 处理 PR 评论并实现修复 |
| `ce-spec-flow-analyzer` | 分析用户流程并识别规范中的缺口 |

### Docs

| 代理 | 描述 |
|-------|-------------|
| `ce-ankane-readme-writer` | 根据 Ankane 风格模板为 Ruby gems 创建 README |

## Installation

请参阅仓库根目录的 [Install section](../../README.md#install)，了解跨 Claude Code、Codex、Cursor、Copilot、Droid、Qwen 和基于转换器的目标的当前安装说明。

然后运行 `/ce-setup` 检查您的环境并安装推荐工具。

## Version History

请参阅仓库根目录的 [CHANGELOG.md](../../CHANGELOG.md)，了解官方发布历史。

## License

MIT
