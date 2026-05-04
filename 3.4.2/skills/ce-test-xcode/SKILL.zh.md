---
name: ce-test-xcode
description: "使用 XcodeBuildMCP 在模拟器上构建、安装并测试 iOS 应用。使用此技能可在进行 iOS 代码更改后、创建 PR 前，或在验证应用行为并检查模拟器崩溃时使用。"
argument-hint: "[方案名称或 'current' 以使用默认]"
disable-model-invocation: true
---

# Xcode 测试技能

使用 XcodeBuildMCP 在模拟器上构建、安装并测试 iOS 应用。捕获截图、日志，并验证应用行为。

## 前置条件

- 已安装 Xcode 并配置命令行工具
- XcodeBuildMCP MCP 服务器已连接
- 有效的 Xcode 项目或工作区
- 至少有一个可用的 iOS 模拟器

## 工作流程

### 0. 验证 XcodeBuildMCP 是否可用

通过调用其 `list_simulators` 工具检查 XcodeBuildMCP MCP 服务器是否已连接。

MCP 工具名称因平台而异：
- Claude Code: `mcp__xcodebuildmcp__list_simulators`
- 其他平台：使用等效的 MCP 工具调用 `XcodeBuildMCP` 服务器的 `list_simulators` 方法

如果未找到工具或出现错误，请告知用户需要添加 XcodeBuildMCP MCP 服务器：

```
XcodeBuildMCP 未安装

通过 Homebrew 安装:
  brew tap getsentry/xcodebuildmcp && brew install xcodebuildmcp

或通过 npx（不需要全局安装）:
  npx -y xcodebuildmcp@latest mcp

然后在代理配置中添加 "XcodeBuildMCP" 作为 MCP 服务器
并重启您的代理。
```

在确认 XcodeBuildMCP 正常工作之前，请勿继续。

### 1. 发现项目和方案

调用 XcodeBuildMCP 的 `discover_projs` 工具以查找可用项目，然后使用项目路径调用 `list_schemes` 获取可用方案。

如果提供了参数，则使用该方案名称；如果为 "current"，则使用默认/上次使用的方案。

### 2. 启动模拟器

调用 `list_simulators` 查找可用模拟器。使用 `boot_simulator` 并提供模拟器 UUID 启动首选模拟器（推荐 iPhone 15 Pro）。

在继续之前等待模拟器准备就绪。

### 3. 构建应用

使用项目路径和方案名称调用 `build_ios_sim_app`。

**失败时：**
- 捕获构建错误
- 向用户报告具体错误细节

**成功时：**
- 记录已构建应用的路径以供安装
- 继续执行第 4 步

### 4. 安装并启动

1. 使用已构建应用路径和模拟器 UUID 调用 `install_app_on_simulator`
2. 使用 bundle ID 和模拟器 UUID 调用 `launch_app_on_simulator`
3. 使用模拟器 UUID 和 bundle ID 调用 `capture_sim_logs` 开始日志捕获

### 5. 测试关键屏幕

针对应用中的每个关键屏幕：

**截屏：**
使用模拟器 UUID 和描述性文件名（例如 `screen-home.png`）调用 `take_screenshot`。

**检查截图：**
- UI 元素渲染正确
- 未显示错误信息
- 显示预期内容
- 布局正确

**检查日志中的错误：**
使用模拟器 UUID 调用 `get_sim_logs`。检查以下内容：
- 崩溃
- 异常
- 错误级别日志信息
- 失败的网络请求

**已知自动化限制 — SwiftUI Text 链接：**
通过 XcodeBuildMCP 或任何模拟器自动化工具进行的模拟点击不会触发带有内联 `AttributedString` 链接的 SwiftUI `Text` 视图的手势识别器。点击报告成功但无任何效果。这是平台限制——内联链接未作为单独元素暴露在无障碍树中。当点击 Text 链接无可见效果时，提示用户在模拟器中手动点击。如果已知目标 URL，可使用 `xcrun simctl openurl <device> <URL>` 直接打开作为后备。

### 6. 人工验证（如有必要）

在测试需要设备交互的触摸流程时暂停等待人工输入。

| 流程类型 | 询问内容 |
|-----------|-------------|
| Apple 登录 | "请在模拟器上完成 Apple 登录" |
| 推送通知 | "发送测试推送并确认其出现" |
| 应用内购买 | "完成沙盒购买" |
| 相机/照片 | "授予权限并验证相机是否正常工作" |
| 位置 | "允许位置访问并验证地图更新" |
| SwiftUI Text 链接 | "请手动点击 [元素描述] — 自动点击无法触发内联文本链接" |

使用平台的阻塞式提问工具询问用户：`AskUserQuestion`（Claude Code，先调用 `ToolSearch` 并 `select:AskUserQuestion` 如其模式未加载）、`request_user_input`（Codex）、`ask_user`（Gemini）、`ask_user`（Pi，需 `pi-ask-user` 扩展）。仅在没有阻塞工具或调用错误时（例如 Codex 编辑模式）才回退到聊天中的编号选项——不是因为需要加载模式。永远不要静默跳过问题：

```
需要人工验证

此测试需要 [流程类型]。请：
1. [在模拟器上执行的操作]
2. [需要验证的内容]

是否正常工作？
1. 是 - 继续测试
2. 否 - 描述问题
```

### 7. 处理失败

当测试失败时：

1. **记录失败：**
   - 截取错误状态的截图
   - 捕获控制台日志
   - 记录重现步骤

2. **询问用户如何继续：**

```
测试失败： [屏幕/功能]

问题： [描述]
日志： [相关错误信息]

如何继续？
1. 立即修复 - 调试、提出修复方案、重新构建并重新测试
2. 跳过 - 继续测试其他屏幕
```

3. **如果选择“立即修复”：** 调查、提出修复方案、重新构建并重新测试
4. **如果选择“跳过”：** 记录为跳过，继续

### 8. 测试总结

所有测试完成后，呈现总结：

```markdown
## Xcode 测试结果

**项目：** [项目名称]
**方案：** [方案名称]
**模拟器：** [模拟器名称]

### 构建：成功 / 失败

### 测试屏幕： [计数]

| 屏幕 | 状态 | 备注 |
|--------|--------|-------|
| 启动 | 通过 | |
| 首页 | 通过 | |
| 设置 | 失败 | 点击时崩溃 |
| 个人资料 | 跳过 | 需要登录 |

### 控制台错误： [计数]
- [列出任何发现的错误]

### 人工验证： [计数]
- Apple 登录：已确认
- 推送通知：已确认

### 失败： [计数]
- 设置屏幕 - 导航时崩溃

### 结果： [PASS / FAIL / PARTIAL]
```

### 9. 清理

测试完成后：

1. 调用 `stop_log_capture` 并传入模拟器 UUID
2. 可选：调用 `shutdown_simulator` 并传入模拟器 UUID

## 快速使用示例

```bash
# 使用默认方案测试
/ce-test-xcode

# 测试特定方案
/ce-test-xcode MyApp-Debug

# 在更改后测试
/ce-test-xcode current
```

## 与 ce-code-review 的集成

在审查涉及 iOS 代码的 PR 时，`ce-code-review` 工作流可以生成一个代理来运行此技能，在模拟器上构建、测试关键屏幕并检查崩溃。
