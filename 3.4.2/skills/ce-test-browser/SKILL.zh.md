---
name: ce-test-browser
description: 在当前 PR 或分支影响的页面上运行浏览器测试
argument-hint: "[PR 号码, 分支名称, '当前', 或 --port PORT]"
---

# 浏览器测试技能

使用 `agent-browser` CLI 在受 PR 或分支更改影响的页面上运行端到端浏览器测试。

## 仅使用 `agent-browser` 进行浏览器自动化

此工作流仅使用 `agent-browser` CLI。不要使用任何替代的浏览器自动化系统、浏览器 MCP 集成或内置的浏览器控制工具。如果平台提供多种控制浏览器的方法，请始终选择 `agent-browser`。

使用 `agent-browser` 进行：打开页面、点击元素、填写表单、截屏以及抓取渲染内容。

### 平台特定提示：

- 在 Claude Code 中，不要使用 Chrome MCP 工具 (`mcp__claude-in-chrome__*`).
- 在 Codex 中，不要替换不相关的浏览工具。

## 前置条件

- 本地开发服务器正在运行（例如，`bin/dev`、`rails server`、`npm run dev`）
- 已安装 `agent-browser` CLI（参见下面的设置）
- Git 仓库中有待测试的更改

## 设置

检查是否已安装 `agent-browser`：

```bash
command -v agent-browser >/dev/null 2>&1 && echo "已安装" || echo "未安装"
```

如果未安装，请告知用户：`agent-browser` 未安装。运行 `/ce-setup` 安装所需依赖。然后停止——此技能在没有 agent-browser 的情况下无法运行。

## 工作流

### 1. 验证安装

开始前，验证 `agent-browser` 是否可用：

```bash
command -v agent-browser >/dev/null 2>&1 && echo "已就绪" || echo "未安装"
```

如果未安装，请告知用户：`agent-browser` 未安装。运行 `/ce-setup` 安装所需依赖。然后停止。

### 2. 询问浏览器模式

**管道模式 (`mode:pipeline`)：** 完全跳过此步骤。默认无头模式——不提问，不阻塞。直接进入步骤 3。

**手动模式：** 使用平台的阻塞式提问工具询问用户是否以有头或无头模式运行：Claude Code 中的 `AskUserQuestion`（如果其模式未加载，先调用 `ToolSearch` 并 `select:AskUserQuestion`），Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展）。仅在工具不存在或调用错误（例如 Codex 编辑模式）时才回退到聊天中呈现选项——不是因为需要加载模式。永不静默跳过提问：

```
你想观看浏览器测试运行吗？

1. 有头（观看） - 打开可见的浏览器窗口，让你看到测试运行
2. 无头（更快） - 在后台运行，更快但不可见
```

记录选择，并在用户选择选项 1 时使用 `--headed` 标志。

### 3. 确定测试范围

**如果提供 PR 号码：**

```bash
gh pr view [number] --json files -q '.files[].path'
```

**如果 '当前' 或为空：**

```bash
git diff --name-only main...HEAD
```

**如果提供分支名称：**

```bash
git diff --name-only main...[branch]
```

### 4. 将文件映射到路由

将更改的文件映射到可测试的路由：

| 文件模式 | 路由 |
|-------------|----------|
| `app/views/users/*` | `/users`, `/users/:id`, `/users/new` |
| `app/controllers/settings_controller.rb` | `/settings` |
| `app/javascript/controllers/*_controller.js` | 使用该 Stimulus 控制器的页面 |
| `app/components/*_component.rb` | 渲染该组件的页面 |
| `app/views/layouts/*` | 所有页面（至少测试主页） |
| `app/assets/stylesheets/*` | 关键页面的视觉回归 |
| `app/helpers/*_helper.rb` | 使用该助手的页面 |
| `src/app/*` (Next.js) | 对应路由 |
| `src/components/*` | 使用这些组件的页面 |

根据映射构建要测试的 URL 列表。

### 5. 检测并占用空闲端口

**仅管道模式 (`mode:pipeline`)：** 当从 LFG 或其他自动化管道调用时，始终找到实际空闲的端口——永不假设 3000 可用，因为同一台机器上可能有多个代理并行运行。

**手动模式（无 `mode:pipeline`）：** 直接使用首选端口。不要扫描替代端口——用户自行控制服务器。

使用以下优先级确定首选端口：

1. **明确参数** — 如果用户传递了 `--port 5000`，直接使用（跳过空闲端口扫描）
2. **项目说明** — 检查 `AGENTS.md`、`CLAUDE.md` 或其他说明文件中的端口引用
3. **`package.json`** — 检查 dev/start 脚本中的 `--port` 标志
4. **环境文件** — 检查 `.env`、`.env.local`、`.env.development` 中的 `PORT=`
5. **默认** — 回退到 `3000`

**在管道模式**，验证首选端口是否空闲并向上扫描；**在手动模式**，直接使用首选端口。

```bash
# 步骤 1：确定首选端口
PORT="${EXPLICIT_PORT:-}"
if [ -z "$PORT" ]; then
  PORT=$(grep -Eio '(port\s*[:=]\s*|localhost:)([0-9]{4,5})' AGENTS.md 2>/dev/null | grep -Eo '[0-9]{4,5}' | head -1)
fi
if [ -z "$PORT" ]; then
  PORT=$(grep -Eio '(port\s*[:=]\s*|localhost:)([0-9]{4,5})' CLAUDE.md 2>/dev/null | grep -Eo '[0-9]{4,5}' | head -1)
fi
if [ -z "$PORT" ]; then
  PORT=$(grep -Eo '\-\-port[= ]+[0-9]{4,5}' package.json 2>/dev/null | grep -Eo '[0-9]{4,5}' | head -1)
fi
if [ -z "$PORT" ]; then
  PORT=$(grep -h '^PORT=' .env .env.local .env.development 2>/dev/null | tail -1 | cut -d= -f2)
fi
PORT="${PORT:-3000}"

# 步骤 2（仅管道模式）：扫描空闲端口
if [ "${PIPELINE_MODE}" = "1" ]; then
  find_free_port() {
    local p=$1
    while lsof -i ":$p" -sTCP:LISTEN -t >/dev/null 2>&1; do
      p=$((p + 1))
    done
    echo $p
  }
  PORT=$(find_free_port "$PORT")
fi
echo "使用开发服务器端口：$PORT"
```

在 shell 中设置 `PIPELINE_MODE=1`，当存在 `mode:pipeline` 参数时。

### 6. 如果未运行则启动开发服务器，然后验证

**仅管道模式：** 如果没有服务器正在 `$PORT` 上监听，自动在后台启动一个。在手动模式，通知用户并停止。

```bash
# 仅管道模式：如果没有服务器正在 $PORT 上监听，自动在后台启动一个。在手动模式下，通知用户并停止。
if lsof -i ":${PORT}" -sTCP:LISTEN -t >/dev/null 2>&1; then
  echo "服务器已在端口 ${PORT} 上运行"
else
  if [ "${PIPELINE_MODE}" = "1" ]; then
    # 自动在管道中启动 — 为此项目选择正确的命令
    echo "正在启动端口 ${PORT} 的开发服务器..."
    if [ -f "bin/dev" ]; then
      PORT=${PORT} bin/dev > /tmp/dev-server-${PORT}.log 2>&1 &
    elif [ -f "bin/rails" ]; then
      bin/rails server -p ${PORT} > /tmp/dev-server-${PORT}.log 2>&1 &
    elif [ -f "package.json" ]; then
      PORT=${PORT} npm run dev > /tmp/dev-server-${PORT}.log 2>&1 &
    fi
    # 等待最多 30 秒，直到服务器准备就绪
    for i in $(seq 1 30); do
      lsof -i ":${PORT}" -sTCP:LISTEN -t >/dev/null 2>&1 && break
      sleep 1
    done
    if ! lsof -i ":${PORT}" -sTCP:LISTEN -t >/dev/null 2>&1; then
      echo "服务器在 30 秒内未启动。最后输出："
      tail -20 /tmp/dev-server-${PORT}.log 2>/dev/null
      exit 1
    fi
  else
    # 手动模式 — 询问用户启动服务器
    echo "服务器未在端口 ${PORT} 上运行"
    echo ""
    echo "请启动您的开发服务器："
    echo "  Rails: bin/dev 或 rails server -p ${PORT}"
    echo "  Node/Next.js: npm run dev"
    echo "  自定义端口：使用 --port <your-port> 再次运行此技能"
    exit 0
  fi
fi

agent-browser open http://localhost:${PORT}
agent-browser snapshot -i
```

### 7. 测试每个受影响的页面

对于每个受影响的路由：

**导航并捕获快照：**

```bash
# 导航并捕获快照：
agent-browser open "http://localhost:${PORT}/[route]"
agent-browser snapshot -i
```

**在有头模式下：**

```bash
# 在有头模式下：
agent-browser --headed open "http://localhost:${PORT}/[route]"
agent-browser --headed snapshot -i
```

**验证关键元素：**

```bash
# 验证关键元素：
- 使用 `agent-browser snapshot -i` 获取带引用的交互元素
- 页面标题/标题存在
- 主内容已渲染
- 未显示错误信息
- 表单包含预期字段
```

**测试关键交互：**

```bash
# 测试关键交互：
agent-browser click @e1
agent-browser snapshot -i
```

**截屏：**

```bash
# 截屏：
agent-browser screenshot page-name.png
agent-browser screenshot --full page-name-full.png
```

### 8. 人工验证（如需要）

在测试需要外部交互的流程时暂停人工输入：

| 流程类型 | 询问内容 |
|-----------|-------------|
| OAuth | 请使用 [provider] 登录并确认是否正常工作 |
| Email | 检查您的收件箱是否收到测试邮件并确认已收到 |
| Payments | 在沙盒模式下完成一次测试购买 |
| SMS | 验证您是否收到 SMS 代码 |
| External APIs | 确认 [service] 集成是否正常工作 |

使用平台的提问工具询问用户，或呈现编号选项并等待：

```
需要人工验证

此测试涉及 [流程类型]。请：
1. [执行的操作]
2. [需要验证的内容]

是否正常工作？
1. 是 - 继续测试
2. 否 - 描述问题
```

### 9. 处理失败

当测试失败时：

1. **记录失败：**
   - 截屏错误状态：`agent-browser screenshot error.png`
   - 记录确切的重现步骤

2. **询问用户如何继续：**

   ```
   测试失败： [路由]

   问题： [描述]
   控制台错误： [如有]

   如何继续？
   1. 立即修复 - 调试并修复失败的测试
   2. 跳过 - 继续测试其他页面
   ```

3. **如果选择“立即修复”：** 调查、提出修复方案、应用、重新运行失败的测试
4. **如果选择“跳过”：** 记录为跳过，继续
### 10. 测试摘要

所有测试完成后，呈现摘要：

```markdown
## 浏览器测试结果

**测试范围：** PR #[number] / [branch name]
**服务器：** http://localhost:${PORT}

### 已测试页面： [count]

| 路由 | 状态 | 备注 |
|-------|--------|-------|
| `/users` | Pass | |
| `/settings` | Pass | |
| `/dashboard` | Fail | 控制台错误： [msg] |
| `/checkout` | Skip | 需要支付凭证 |

### 控制台错误： [count]
- [List any errors found]

### 人工验证： [count]
- OAuth 流程：已确认
- 邮件投递：已确认

### 失败： [count]
- `/dashboard` - [issue description]

### 结果： [PASS / FAIL / PARTIAL]
```

## 快速使用示例

```bash
# 测试当前分支更改（自动检测端口）
/ce-test-browser

# 测试特定 PR
/ce-test-browser 847

# 测试特定分支
/ce-test-browser feature/new-dashboard

# 在指定端口上测试
/ce-test-browser --port 5000
```

## agent-browser CLI 参考

运行 `agent-browser --help` 查看所有命令。

关键命令：

```bash
# 导航
agent-browser open <url>           # 导航到 URL
agent-browser back                 # 返回
agent-browser close                # 关闭浏览器

# 快照（获取元素引用）
agent-browser snapshot -i          # 交互式元素带引用 (@e1, @e2, 等)
agent-browser snapshot -i --json   # JSON 输出

# 交互（使用快照中的引用）
agent-browser click @e1            # 点击元素
agent-browser fill @e1 "text"      # 填写输入
agent-browser type @e1 "text"      # 输入不清除
agent-browser press Enter          # 按键

# 截图
agent-browser screenshot out.png       # 视口截图
agent-browser screenshot --full out.png # 全页截图

# 有头模式（可见浏览器）
agent-browser --headed open <url>      # 用可见浏览器打开
agent-browser --headed click @e1       # 在可见浏览器中点击

# 等待
agent-browser wait @e1             # 等待元素
agent-browser wait 2000            # 等待毫秒
```
