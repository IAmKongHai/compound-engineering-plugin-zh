# Frontend - DHH Rails Style

<turbo_patterns>
## Turbo 模式

**Turbo Streams** 用于部分更新:
```erb
<%# app/views/cards/closures/create.turbo_stream.erb %>
<%= turbo_stream.replace @card %>
```

**Morphing** 用于复杂更新:
```ruby
render turbo_stream: turbo_stream.morph(@card)
```

**全局 Morphing** - 在布局中启用:
```ruby
turbo_refreshes_with method: :morph, scroll: :preserve
```

**片段缓存** 使用 `cached: true`:
```erb
<%= render partial: "card", collection: @cards, cached: true %>
```

**不使用 ViewComponents** - 标准部分模板即可工作。
</turbo_patterns>

<turbo_morphing>
## Turbo Morphing 最佳实践

**监听 morph 事件** 以恢复客户端状态:
```javascript
document.addEventListener("turbo:morph-element", (event) => {
  // 在 morph 后恢复任何客户端状态
})
```

**永久元素** - 使用 data 属性跳过 morphing:
```erb
<div data-turbo-permanent id="notification-count">
  <%= @count %>
</div>
```

**框架 Morphing** - 添加 refresh 属性:
```erb
<%= turbo_frame_tag :assignment, src: path, refresh: :morph %>
```

**常见问题与解决方案：**
| 问题 | 解决方案 |
|---------|----------|
| 计时器未更新 | 在 morph 事件监听器中清除/重启 |
| 表单重置 | 将表单部分包装在 turbo 框架中 |
| 分页失效 | 使用带 `refresh: :morph` 的 turbo 框架 |
| 替换时闪烁 | 改用 morph 而非 replace |
| localStorage 丢失 | 监听 `turbo:morph-element`，恢复状态 |
</turbo_morphing>

<turbo_frames>
## Turbo 框架

**懒加载** 带加载动画:
```erb
<%= turbo_frame_tag "menu",
      src: menu_path,
      loading: :lazy do %>
  <div class="spinner">加载中...</div>
<% end %>
```

**内联编辑** 带编辑/查看切换:
```erb
<%= turbo_frame_tag dom_id(card, :edit) do %>
  <%= link_to "编辑", edit_card_path(card),
        data: { turbo_frame: dom_id(card, :edit) } %>
<% end %>
```

**目标父框架** 无需硬编码:
```erb
<%= form_with model: @card, data: { turbo_frame: "_parent" } do |f| %>
```

**实时订阅：**
```erb
<%= turbo_stream_from @card %>
<%= turbo_stream_from @card, :activity %>
```
</turbo_frames>

<stimulus_controllers>
## Stimulus 控制器

Fizzy 中有 52 个控制器，62% 可重用，38% 领域特定。

**特性：**
- 每个控制器单一职责
- 通过 values/classes 配置
- 用事件进行通信
- 私有方法以 # 开头
- 大多数控制器不超过 50 行

**示例：**

```javascript
// 复制到剪贴板（25 行）
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static values = { content: String }

  copy() {
    navigator.clipboard.writeText(this.contentValue)
    this.#showFeedback()
  }

  #showFeedback() {
    this.element.classList.add("copied")
    setTimeout(() => this.element.classList.remove("copied"), 1500)
  }
}
```

```javascript
// 自动点击（7 行）
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  connect() {
    this.element.click()
  }
}
```

```javascript
// 切换类（31 行）
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static classes = ["toggle"]
  static values = { open: { type: Boolean, default: false } }

  toggle() {
    this.openValue = !this.openValue
  }

  openValueChanged() {
    this.element.classList.toggle(this.toggleClass, this.openValue)
  }
}
```

```javascript
// 自动提交（28 行）- 防抖表单提交
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static values = { delay: { type: Number, default: 300 } }

  connect() {
    this.timeout = null
  }

  submit() {
    clearTimeout(this.timeout)
    this.timeout = setTimeout(() => {
      this.element.requestSubmit()
    }, this.delayValue)
  }

  disconnect() {
    clearTimeout(this.timeout)
  }
}
```

```javascript
// 对话框（45 行）- 原生 HTML 对话框管理
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  open() {
    this.element.showModal()
  }

  close() {
    this.element.close()
    this.dispatch("closed")
  }

  clickOutside(event) {
    if (event.target === this.element) this.close()
  }
}
```

```javascript
// 本地时间（40 行）- 相对时间显示
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static values = { datetime: String }

  connect() {
    this.#updateTime()
  }

  #updateTime() {
    const date = new Date(this.datetimeValue)
    const now = new Date()
    const diffMinutes = Math.floor((now - date) / 60000)

    if (diffMinutes < 60) {
      this.element.textContent = `${diffMinutes}m ago`
    } else if (diffMinutes < 1440) {
      this.element.textContent = `${Math.floor(diffMinutes / 60)}h ago`
    } else {
      this.element.textContent = `${Math.floor(diffMinutes / 1440)}d ago`
    }
  }
}
```
</stimulus_controllers>

<stimulus_best_practices>
## Stimulus 最佳实践

**Values API** 取代 getAttribute:
```javascript
// 好
static values = { delay: { type: Number, default: 300 } }

// 避免
this.element.getAttribute("data-delay")
```

**断开时清理：**
```javascript
disconnect() {
  clearTimeout(this.timeout)
  this.observer?.disconnect()
  document.removeEventListener("keydown", this.boundHandler)
}
```

**动作过滤器** - `:self` 防止冒泡:
```erb
<div data-action="click->menu#toggle:self">
```

**辅助提取** - 在单独模块中共享工具:
```javascript
// app/javascript/helpers/timing.js
export function debounce(fn, delay) {
  let timeout
  return (...args) => {
    clearTimeout(timeout)
    timeout = setTimeout(() => fn(...args), delay)
  }
}
```

**事件派发** 用于松耦合:
```javascript
this.dispatch("selected", { detail: { id: this.idValue } })
```
</stimulus_best_practices>

<view_helpers>
## 视图助手（Stimulus 集成）

**对话框助手：**
```ruby
def dialog_tag(id, &block)
  tag.dialog(
    id: id,
    data: {
      controller: "dialog",
      action: "click->dialog#clickOutside keydown.esc->dialog#close"
    },
    &block
  )
end
```

**自动提交表单助手：**
```ruby
def auto_submit_form_with(model:, delay: 300, **options, &block)
  form_with(
    model: model,
    data: {
      controller: "auto-submit",
      auto_submit_delay_value: delay,
      action: "input->auto-submit#submit"
    },
    **options,
    &block
  )
end
```

**复制按钮助手：**
```ruby
def copy_button(content:, label: "Copy")
  tag.button(
    label,
    data: {
      controller: "copy",
      copy_content_value: content,
      action: "click->copy#copy"
    }
  )
end
```
</view_helpers>

<css_architecture>
## CSS 架构

纯 CSS，使用现代特性，无预处理器。

**CSS @layer** 用于层级控制:
```css
@layer reset, base, components, modules, utilities;

@layer reset {
  *, *::before, *::after { box-sizing: border-box; }
}

@layer base {
  body { font-family: var(--font-sans); }
}

@layer components {
  .btn { /* button styles */ }
}

@layer modules {
  .card { /* card module styles */ }
}

@layer utilities {
  .hidden { display: none; }
}
```

**OKLCH 颜色系统** 用于感知统一性:
```css
:root {
  --color-primary: oklch(60% 0.15 250);
  --color-success: oklch(65% 0.2 145);
  --color-warning: oklch(75% 0.15 85);
  --color-danger: oklch(55% 0.2 25);
}
```

**暗黑模式** 通过 CSS 变量:
```css
:root {
  --bg: oklch(98% 0 0);
  --text: oklch(20% 0 0);
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: oklch(15% 0 0);
    --text: oklch(90% 0 0);
  }
}
```

**原生 CSS 嵌套：**
```css
.card {
  padding: var(--space-4);

  & .title {
    font-weight: bold;
  }

  &:hover {
    background: var(--bg-hover);
  }
}
```

**约 60 个最小化工具** 对比 Tailwind 的数百个。

**使用的现代特性：**
- `@starting-style` 用于进入动画
- `color-mix()` 用于颜色混合
- `:has()` 用于父级选择
- 逻辑属性（`margin-inline`、`padding-block`）
- 容器查询
</css_architecture>

<view_patterns>
## 视图模式

**标准部分模板** - 不使用 ViewComponents:
```erb
<%# app/views/cards/_card.html.erb %>
<article id="<%= dom_id(card) %>" class="card">
  <%= render "cards/header", card: card %>
  <%= render "cards/body", card: card %>
  <%= render "cards/footer", card: card %>
</article>
```

**片段缓存：**
```erb
<% cache card do %>
  <%= render "cards/card", card: card %>
<% end %>
```

**集合缓存：**
```erb
<%= render partial: "card", collection: @cards, cached: true %>
```

**简单组件命名** - 不严格 BEM：
```css
.card { }
.card .title { }
.card .actions { }
.card.golden { }
.card.closed { }
```
</view_patterns>

<caching_with_personalization>
## 缓存中的用户特定内容

将个性化移至客户端 JavaScript 以保持缓存：

```erb
<%# 可缓存片段 %>
<% cache card do %>
  <article class="card"
           data-creator-id="<%= card.creator_id %>"
           data-controller="ownership"
           data-ownership-current-user-value="<%= Current.user.id %>">
    <button data-ownership-target="ownerOnly" class="hidden">Delete</button>
  </article>
<% end %>
```

```javascript
// 在缓存命中后显示用户特定元素
export default class extends Controller {
  static values = { currentUser: Number }
  static targets = ["ownerOnly"]

  connect() {
    const creatorId = parseInt(this.element.dataset.creatorId)
    if (creatorId === this.currentUserValue) {
      this.ownerOnlyTargets.forEach(el => el.classList.remove("hidden"))
    }
  }
}
```

**提取动态内容** 到单独的框架：
```erb
<% cache [card, board] do %>
  <article class="card">
    <%= turbo_frame_tag card, :assignment,
          src: card_assignment_path(card),
          refresh: :morph %>
  </article>
<% end %>
```

分配下拉框独立更新，不会使父缓存失效。
</caching_with_personalization>

<broadcasting>
## 使用 Turbo Streams 进行广播

**模型回调** 用于实时更新:
```ruby
class Card < ApplicationRecord
  include Broadcastable

  after_create_commit :broadcast_created
  after_update_commit :broadcast_updated
  after_destroy_commit :broadcast_removed

  private
    def broadcast_created
      broadcast_append_to [Current.account, board], :cards
    end

    def broadcast_updated
      broadcast_replace_to [Current.account, board], :cards
    end

    def broadcast_removed
      broadcast_remove_to [Current.account, board], :cards
    end
end
```

**按租户范围** 使用 `[Current.account, resource]` 模式.
</broadcasting>
