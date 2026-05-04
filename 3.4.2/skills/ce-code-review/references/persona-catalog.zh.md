# Persona Catalog

18 个评审角色分为始终开启、跨切条件以及基于堆栈的条件层，另外还有 CE 专用代理。编排器使用此目录来为每次评审选择要生成的评审者。

## 始终开启（4 个角色 + 2 个 CE 代理）

无论 diff 内容如何，都会在每次评审时生成。

**角色代理（结构化 JSON 输出）：**

| 角色 | 代理 | 关注点 |
|------|------|--------|
| `correctness` | `ce-correctness-reviewer` | 逻辑错误、边界情况、状态错误、错误传播、意图合规 |
| `testing` | `ce-testing-reviewer` | 覆盖缺口、弱断言、脆弱测试、缺失边界测试 |
| `maintainability` | `ce-maintainability-reviewer` | 耦合、复杂度、命名、死代码、过早抽象 |
| `project-standards` | `ce-project-standards-reviewer` | CLAUDE.md 与 AGENTS.md 合规——前置元数据、引用、命名、跨平台可移植性、工具选择 |

**CE 代理（非结构化输出，单独合成）：**

| 代理 | 关注点 |
|------|--------|
| `ce-agent-native-reviewer` | 验证新功能是否可被代理访问 |
| `ce-learnings-researcher` | 搜索文档/解决方案，查找与此 PR 模块和模式相关的历史问题 |

## 条件（7 个角色）

当编排器识别到 diff 中存在相关模式时生成。编排器读取完整 diff 并推理选择——这属于代理判断，而非关键词匹配。

| 角色 | 代理 | 当 diff 涉及...时选择 |
|------|------|------------------------|
| `security` | `ce-security-reviewer` | 身份验证中间件、公共端点、用户输入处理、权限检查、秘密管理 |
| `performance` | `ce-performance-reviewer` | 数据库查询、ORM 调用、循环密集型数据转换、缓存层、异步/并发代码 |
| `api-contract` | `ce-api-contract-reviewer` | 路由定义、序列化/接口变更、事件模式、导出类型签名、API 版本化 |
| `data-migrations` | `ce-data-migrations-reviewer` | 迁移文件、模式变更、回填脚本、数据转换 |
| `reliability` | `ce-reliability-reviewer` | 错误处理、重试逻辑、熔断器、超时、后台作业、异步处理器、健康检查 |
| `adversarial` | `ce-adversarial-reviewer` | diff 变更非测试、非生成、非锁文件行数 ≥ 50，或触及身份验证、支付、数据变更、外部 API 集成或其他高风险领域 |
| `previous-comments` | `ce-previous-comments-reviewer` | **仅 PR 并且评论受限。** 审核已存在评审评论或评审线程的 PR。若 Stage 1 未收集 PR 元数据，或 Stage 1 的 `hasPriorComments` 标志为 false（PR 上无 `reviews` 且无 `comments`），则完全跳过。 |

## 基于堆栈的条件（6 个角色）

这些评审保持其原有的主观视角。它们与上述跨切角色叠加，而非替代。

| 角色 | 代理 | 当 diff 涉及...时选择 |
|------|------|------------------------|
| `dhh-rails` | `ce-dhh-rails-reviewer` | Rails 架构、服务对象、身份验证/会话选择、Hotwire 与 SPA 边界，或可能与 Rails 约定冲突的抽象 |
| `kieran-rails` | `ce-kieran-rails-reviewer` | Rails 控制器、模型、视图、作业、组件、路由，或其他关注清晰度与约定的应用层 Ruby 代码 |
| `kieran-python` | `ce-kieran-python-reviewer` | Python 模块、端点、服务、脚本或带类型的领域代码 |
| `kieran-typescript` | `ce-kieran-typescript-reviewer` | TypeScript 组件、服务、钩子、工具或共享类型 |
| `julik-frontend-races` | `ce-julik-frontend-races-reviewer` | Stimulus/Turbo 控制器、DOM 事件 wiring、计时器、异步 UI 流、动画，或具有竞争潜力的前端状态转换 |
| `swift-ios` | `ce-swift-ios-reviewer` | Swift 文件、SwiftUI 视图、UIKit 控制器、`.entitlements`、`PrivacyInfo.xcprivacy`、`.xcdatamodeld`、`Package.swift`、`Package.resolved`、storyboards、XIBs，或 `.pbxproj` 中的语义构建设置 / 目标成员 / 代码签名更改 |

## CE 条件代理（迁移特定）

这些 CE 本地代理提供超出角色代理范围的专业分析。diff 包含数据库迁移、schema.rb 或数据回填时生成。

| 代理 | 关注点 |
|------|--------|
| `ce-schema-drift-detector` | 将 schema.rb 变更与包含的迁移交叉引用，以捕获无关漂移 |
| `ce-deployment-verification-agent` | 生成 Go/No-Go 部署清单，包含 SQL 验证查询和回滚程序 |

## 选择规则

1. **始终生成所有 4 个始终开启角色** 以及 2 个 CE 始终开启代理。  
2. **对于每个跨切条件角色**，编排器读取 diff 并判断该角色的领域是否相关——这是一种判断，而非关键词匹配。  
3. **对于每个基于堆栈的条件角色**，以文件类型和变更模式为起点，然后决定 diff 是否真正为该评审者引入有意义的工作。不要仅因为某个配置或生成文件匹配扩展名就生成语言特定评审者。  
4. **对于 CE 条件代理**，当 diff 包含迁移文件（`db/migrate/*.rb`、`db/schema.rb`）或数据回填脚本时生成。  
5. **在生成之前宣布团队**，并为每个已选择的条件评审者提供一句说明。
