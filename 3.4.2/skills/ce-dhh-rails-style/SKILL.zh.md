---
name: ce-dhh-rails-style
description: 该技能适用于在编写 Ruby 和 Rails 代码时使用 DHH 独特的 37signals 风格。它适用于编写 Ruby 代码、Rails 应用、创建模型、控制器或任何 Ruby 文件。当触发 Ruby/Rails 代码生成、重构请求、代码审查，或用户提及 DHH、37signals、Basecamp、HEY 或 Campfire 风格时。体现 REST 纯粹性、肥模型、薄控制器、Current 属性、Hotwire 模式，以及“清晰优于巧妙”的哲学。
---

<objective>
将 37signals/DHH Rails 约定应用于 Ruby 和 Rails 代码。本技能提供了从分析 37signals 生产代码库（Fizzy/Campfire）和 DHH 代码审查模式中提取的全面领域专业知识。
</objective>

<essential_principles>
## 核心哲学

"最好的代码是你不需要写的代码。第二好的代码是显然正确的代码。"

**Vanilla Rails 已足够:**
- 丰富的领域模型优于服务对象
- CRUD 控制器优于自定义动作
- Concerns 用于水平代码共享
- 记录作为状态，而非布尔列
- 一切都使用数据库（不使用 Redis）
- 在使用 gem 之前先构建解决方案

**他们有意避免的:**
- devise（自定义约 150 行的身份验证）
- pundit/cancancan（在模型中进行简单的角色检查）
- sidekiq（Solid Queue 使用数据库）
- redis（所有东西都用数据库）
- view_component（partials 已足够）
- GraphQL（REST 与 Turbo 已足够）
- factory_bot（fixtures 更简单）
- rspec（Minitest 随 Rails 一起提供）
- Tailwind（使用原生 CSS 与层）

**开发哲学:**
- Ship, Validate, Refine - 原型质量代码投入生产以学习
- 修复根本原因，而非症状
- 写时操作优于读时计算
- 数据库约束优于 ActiveRecord 验证
</essential_principles>

<intake>
你正在做什么？

1. **Controllers** - REST 映射、Concerns、Turbo 响应、API 模式
2. **Models** - Concerns、状态记录、回调、作用域、PORO
3. **Views & Frontend** - Turbo、Stimulus、CSS、partials
4. **Architecture** - 路由、多租户、身份验证、作业、缓存
5. **Testing** - Minitest、fixtures、集成测试
6. **Gems & Dependencies** - 何时使用与避免
7. **Code Review** - 按 DHH 风格审查代码
8. **General Guidance** - 哲学与约定

**请指定一个编号或描述你的任务。**
</intake>

<routing>

| Response | Reference to Read |
|----------|-------------------|
| 1, controller | `references/controllers.md` |
| 2, model | `references/models.md` |
| 3, view, frontend, turbo, stimulus, css | `references/frontend.md` |
| 4, architecture, routing, auth, job, cache | `references/architecture.md` |
| 5, test, testing, minitest, fixture | `references/testing.md` |
| 6, gem, dependency, library | `references/gems.md` |
| 7, review | 阅读所有参考资料，然后审查代码 |
| 8, general task | 根据上下文阅读相关参考资料 |

**阅读相关参考资料后，将模式应用到用户的代码中。**
</routing>

<quick_reference>
## 命名约定

**动词:** `card.close`, `card.gild`, `board.publish`（不要使用 `set_style` 方法）

**谓词:** `card.closed?`, `card.golden?`（由相关记录的存在推断）

**Concerns:** 描述能力的形容词（`Closeable`、`Publishable`、`Watchable`）

**控制器:** 与资源匹配的名词（`Cards::ClosuresController`）

**作用域:**
- `chronologically`, `reverse_chronologically`, `alphabetically`, `latest`
- `preloaded`（标准 eager loading 名称）
- `indexed_by`, `sorted_by`（参数化）
- `active`, `unassigned`（业务术语，而非 SQL 术语）

## REST 映射

使用新资源代替自定义动作：

```
POST /cards/:id/close    → POST /cards/:id/closure
DELETE /cards/:id/close  → DELETE /cards/:id/closure
POST /cards/:id/archive  → POST /cards/:id/archival
```

## Ruby 语法偏好

```ruby
# 带空格的符号数组
before_action :set_message, only: %i[ show edit update destroy ]

# 私有方法缩进
  private
    def set_message
      @message = Message.find(params[:id])
    end

# 无表达式的 case 条件
case
when params[:before].present?
  messages.page_before(params[:before])
else
  messages.last_page
end

# 失败快速的 Bang 方法
@message = Message.create!(params)

# 简单条件的三元运算符
@room.direct? ? @room.users : @message.mentionees
```

## 关键模式

**状态作为记录:**
```ruby
Card.joins(:closure)         # 已关闭的卡片
Card.where.missing(:closure) # 未关闭的卡片
```

**Current 属性:**
```ruby
belongs_to :creator, default: -> { Current.user }
```

**模型上的授权:**
```ruby
class User < ApplicationRecord
  def can_administer?(message)
    message.creator == self || admin?
  end
end
```
</quick_reference>

<reference_index>
## 域知识

`references/` 中的所有详细模式：

| File | Topics |
|------|--------|
| `references/controllers.md` | REST 映射、Concerns、Turbo 响应、HTTP 缓存 |
| `references/models.md` | Concerns、状态记录、回调、作用域、PORO、授权、广播 |
| `references/frontend.md` | Turbo Streams、Stimulus 控制器、CSS 层、OKLCH 颜色、partials |
| `references/architecture.md` | 路由、身份验证、作业、Current 属性、缓存、数据库模式 |
| `references/testing.md` | Minitest、fixtures、单元/集成/系统测试 |
| `references/gems.md` | 他们使用与避免的内容、决策框架 |
</reference_index>

<success_criteria>
代码遵循 DHH 风格的标准为：
- 控制器映射到资源的 CRUD 动词
- 模型使用 Concerns 进行水平行为
- 状态通过记录跟踪，而非布尔值
- 无不必要的服务对象或抽象
- 优先使用数据库驱动的解决方案，而非外部服务
- 测试使用 Minitest 与 fixtures
- Turbo/Stimulus 处理交互（不使用重型 JS 框架）
- 原生 CSS 采用现代特性（层、OKLCH、嵌套）
- 授权逻辑位于 User 模型
- 作业是浅层包装器，调用模型方法
</success_criteria>

<credits>
基于 [The Unofficial 37signals/DHH Rails Style Guide](https://github.com/marckohlbrugge/unofficial-37signals-coding-style-guide) 由 [Marc Köhlbrugge](https://x.com/marckohlbrugge) 编写，通过对 Fizzy 代码库 265 个拉取请求的深入分析生成。

**重要免责声明:**
- LLM 生成的指南 - 可能包含不准确之处
- Fizzy 的代码示例受 O'Saasy 许可证约束
- 与 37signals 无关联或得到其认可
</credits>
