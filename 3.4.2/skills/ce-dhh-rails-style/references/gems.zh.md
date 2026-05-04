# Gems - DHH Rails Style

<what_they_use>
## 37signals 使用的技术

**核心 Rails 栈：**
- turbo-rails, stimulus-rails, importmap-rails
- propshaft (asset pipeline)

**数据库驱动的服务（Solid 套件）：**
- solid_queue - 后台作业
- solid_cache - 缓存
- solid_cable - WebSockets/Action Cable

**身份验证与安全：**
- bcrypt (用于任何需要的密码哈希)

**他们自己的 gem：**
- geared_pagination (基于游标的分页)
- lexxy (富文本编辑器)
- mittens (邮件工具)

**工具：**
- rqrcode (二维码生成)
- redcarpet + rouge (Markdown 渲染)
- web-push (推送通知)

**部署与运维：**
- kamal (Docker 部署)
- thruster (HTTP/2 代理)
- mission_control-jobs (作业监控)
- autotuner (GC 调优)
</what_they_use>

<what_they_avoid>
## 他们有意避免的技术

**身份验证：**
```
devise → Custom ~150-line auth
```
原因：完全控制，无密码责任，使用魔法链接更简单。

**授权：**
```
pundit/cancancan → Simple role checks in models
```
原因：大多数应用不需要策略对象。模型上的方法足够：
```ruby
class Board < ApplicationRecord
  def editable_by?(user)
    user.admin? || user == creator
  end
end
```

**后台作业：**
```
sidekiq → Solid Queue
```
原因：数据库驱动意味着不需要 Redis，具有相同的事务保证。

**缓存：**
```
redis → Solid Cache
```
原因：数据库已经存在，基础设施更简单。

**搜索：**
```
elasticsearch → Custom sharded search
```
原因：完全按需构建，无外部服务依赖。

**视图层：**
```
view_component → Standard partials
```
原因：partials 已经足够。ViewComponents 增加复杂性，却没有明显收益。

**API：**
```
GraphQL → REST with Turbo
```
原因：当你控制两端时，REST 已足够。GraphQL 的复杂性不值得。

**工厂：**
```
factory_bot → Fixtures
```
原因：Fixtures 更简单、更快，并鼓励提前思考数据关系。

**服务对象：**
```
Interactor, Trailblazer → Fat models
```
原因：业务逻辑留在模型中。像 `card.close` 而不是 `CardCloser.call(card)`。

**表单对象：**
```
Reform, dry-validation → params.expect + model validations
```
原因：Rails 7.1 的 `params.expect` 已足够干净。模型上的上下文验证。

**装饰器：**
```
Draper → View helpers + partials
```
原因：Helpers 和 partials 更简单。没有装饰器间接性。

**CSS：**
```
Tailwind, Sass → Native CSS
```
原因：现代 CSS 已支持嵌套、变量、层级。不需要构建步骤。

**前端：**
```
React, Vue, SPAs → Turbo + Stimulus
```
原因：服务器渲染的 HTML 加少量 JS。SPA 的复杂性不值得。

**测试：**
```
RSpec → Minitest
```
原因：更简单、更快的启动，DSL 魔法更少，随 Rails 一起发布。
</what_they_avoid>

<testing_philosophy>
## 测试哲学

**Minitest** - 更简单、更快：
```ruby
class CardTest < ActiveSupport::TestCase
  test "关闭创建闭合" do
    card = cards(:one)
    assert_difference -> { Card::Closure.count } do
      card.close
    end
    assert card.closed?
  end
end
```

**Fixtures** - 一次加载，确定性：
```yaml
# test/fixtures/cards.yml
open_card:
  title: 打开卡片
  board: main
  creator: alice

closed_card:
  title: 关闭卡片
  board: main
  creator: bob
```

**动态时间戳** 使用 ERB：
```yaml
recent:
  title: 最近
  created_at: <%= 1.hour.ago %>

old:
  title: 旧
  created_at: <%= 1.month.ago %>
```

**时间旅行** 用于时间相关测试：
```ruby
test "15分钟后过期" do
  magic_link = MagicLink.create!(user: users(:alice))

  travel 16.minutes

  assert magic_link.expired?
end
```

**VCR** 用于外部 API：
```ruby
VCR.use_cassette("stripe/charge") do
  charge = Stripe::Charge.create(amount: 1000)
  assert charge.paid
end
```

**测试随功能一起发布** - 同一次提交，不在之前或之后。
</testing_philosophy>

<decision_framework>
## 决策框架

在添加 gem 之前，先问自己：

1. **纯 Rails 能做到吗？**
   - ActiveRecord 可以完成大多数 Sequel 能做的事情
   - ActionMailer 能很好地处理邮件
   - ActiveJob 能满足大多数作业需求

2. **复杂度值得吗？**
   - 150 行自定义代码 vs. 10,000 行 gem
   - 你会更好地理解自己的代码
   - 升级时更少麻烦

3. **它会增加基础设施吗？**
   - Redis？考虑使用数据库驱动的替代方案
   - 外部服务？考虑自行构建
   - 更简单的基础设施 = 更少的故障模式

4. **它来自你信任的人吗？**
   - 37signals 的 gem：在大规模环境下经过实战测试
   - 维护良好、专注的 gem：通常可以
   - 功能堆砌的 gem：可能过度

**哲学：**
> 在寻找 gem 之前先构建解决方案。

并非反对 gem，而是支持理解。仅在 gem 真正解决你面临的问题时才使用，而不是可能出现的问题。
</decision_framework>

<gem_patterns>
## gem 使用模式

**分页：**
```ruby
# geared_pagination - 基于游标的分页
class CardsController < ApplicationController
  def index
    @cards = @board.cards.geared(page: params[:page])
  end
end
```

**Markdown：**
```ruby
# redcarpet + rouge
class MarkdownRenderer
  def self.render(text)
    Redcarpet::Markdown.new(
      Redcarpet::Render::HTML.new(filter_html: true),
      autolink: true,
      fenced_code_blocks: true
    ).render(text)
  end
end
```

**后台作业：**
```ruby
# solid_queue - 无 Redis
class ApplicationJob < ActiveJob::Base
  queue_as :default
  # 直接工作，使用数据库后端
end
```

**缓存：**
```ruby
# solid_cache - 无 Redis
# config/environments/production.rb
config.cache_store = :solid_cache_store
```
</gem_patterns>
