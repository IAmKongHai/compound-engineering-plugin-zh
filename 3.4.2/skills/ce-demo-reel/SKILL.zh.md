---
name: ce-demo-reel
description: "捕获可视化演示片段（GIF、终端录制、截图）用于 PR 描述。当发布 UI 更改、CLI 功能或任何具有可观察行为且受益于可视化证明的工作时使用。也在被要求添加演示、录制 GIF、截图功能、展示视觉变化、创建演示片段、捕获证据、向 PR 添加证明或创建前后对比时使用。"
argument-hint: "[要捕获的内容，例如 '新设置页面' 或 'migrate 命令的 CLI 输出']"
---

# 演示片段

检测项目类型，推荐捕获层级，记录可视化证据，上传到公共 URL，并返回用于 PR 包含的 Markdown。

**证据意味着使用产品，而不是运行测试。** “我运行了 npm test” 是测试证据。证据捕获是运行实际的 CLI 命令、打开 Web 应用、发起 API 调用或触发功能。区别是绝对的——测试输出永远不会被标记为“演示”或“截图”。

如果实际产品使用不切实际（需要 API 密钥、云部署、付费服务、机器人令牌），请明确说明：'真实证据需要 [X]。建议使用 [fallback approach]。' 不要悄悄跳到“无需证据”或替换为测试输出。

永不生成虚假或占位符图像/GIF URL。如果上传失败，请报告失败。

## 永不记录秘密

录制内容绝不能包含凭据——不在命令、输出、URL 栏或屏幕 UI 中。如果演示需要凭据，请在录制开始前、录制区域之外设置。

**核心原则**：秘密应影响环境，而非可见的脚本。隐藏的 *真实* 设置胜过可见的 *伪造* 设置——伪造设置会破坏演示并泄露秘密的形状。

- **将其排除在画面之外**。将所有可能出现秘密的表面（环境导出、CLI 标志值、命令输出、授权头、URL 参数、DevTools、配置页面）排除在录制区域之外。使用 VHS `Hide`/`Show`；通过环境变量调用 CLI，而非秘密标志值；停留在面向用户的页面。展示已认证的结果，而非认证步骤。
- **不要在录制中替换占位符**。键入伪造的 `sk-xxxxx` 会产生误导性工件；改为在画面之外设置真实凭据后重新录制。两种具体失败：
  - 以可见方式重新导出伪造值（`export API_KEY=REDACTED`）会覆盖真实环境变量，导致演示失败（401、`Unauthorized`、`0 credits remaining`、空输出）。你泄露了变量名 *并* 交付了损坏的产品。
  - 计划稍后模糊或裁剪。假设任何显示的内容都已泄露；重新录制是唯一的补救措施。
- **上传前扫描**。查找 `sk-`、`ghp_`、`ghs_`、`xoxb-`、`Bearer `、`Authorization:`、`?token=`、`api_key=`、类似凭据标签附近的长十六进制/ base64，或可见的 `.env` 内容。如果出现任何此类内容，请丢弃并重新录制。永不模糊或裁剪。

## 参数

解析 `$ARGUMENTS`：

- **要捕获的内容**：要演示的功能或行为的描述。如果提供，使用它来指导要访问的页面、要运行的命令或要捕获的状态。
- 如果为空，从可恢复的分支或 PR 上下文推断要捕获的内容。如果此后目标仍不明确，请在继续之前询问用户他们想演示什么。

## 步骤 0：发现捕获目标

将目标发现视为无状态且分支感知。代理可能在工作已完成后在新会话中被调用，因此不要依赖对话历史或假设调用者知道正确的工件。  
如果由其他技能调用，请将调用者提供的目标视为提示，而非证明。在捕获任何内容之前重新运行目标发现和验证。  
使用最轻量的可用上下文来识别最佳证据目标：

- 当前分支名称
- 已打开的 PR 标题和描述（如果存在）
- 更改的文件和与基准分支的差异
- 最近的提交
- 仅在计划文件明显被分支、PR、参数或调用者上下文引用时使用

形成捕获假设：'最佳证据似乎是 [行为]。'  
仅在存在唯一高置信度可观察行为且有可行方式从工作区执行时才不询问。若存在多种可行行为、差异未揭示如何执行该行为，或请求的目标无法映射到产品表面，请询问用户要演示什么。  
当差异仅为文档、Markdown、配置、CI、测试，或纯内部重构且无可观察输出变化时，跳过证据并给出明确理由。

## 步骤 1：执行功能

在捕获任何内容之前，通过实际使用来验证功能是否正常：

- **CLI 工具**：运行新/更改的命令并确认输出正确
- **Web 应用**：导航到新/更改的页面并确认其正确渲染
- **库**：运行使用新/更改 API 的示例代码
- **Bug 修复**：重现原始错误场景并确认已修复

使用功能构建所在的工作区。不要从头重新安装。如果设置需要凭据或服务，请使用平台的阻塞式问题工具：Claude Code 中的 `AskUserQuestion`（如果其模式未加载，先调用 `ToolSearch` 并 `select:AskUserQuestion`），Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展）。仅在工具包中不存在阻塞工具或调用错误（例如 Codex 编辑模式）时才回退到聊天询问——不是因为模式加载所致。永不悄悄跳过问题。

## 步骤 2：检测项目类型

使用步骤 0 的捕获目标来决定要分类的目录。如果差异触及具有自身 package manifest 的特定子目录（例如 `packages/cli/`、`apps/web/`），将其作为根目录。否则使用仓库根目录。

```bash
python3 scripts/capture-demo.py detect --repo-root [TARGET_DIR]
```

此命令输出包含 `type` 和 `reason` 的 JSON。结果是一个信号，而非门槛。如果代理在步骤 0 的理解与脚本分类相矛盾（例如差异明显更改 CLI 行为，但仓库根目录因同级 Next.js 应用被分类为 `web-app`），则代理的判断为准。

## 步骤 3：评估更改类型

步骤 0 已处理“无可观察行为”的早期退出。本步骤将具有可观察行为的更改分类为 `motion` 或 `states`，以指导层级选择。  
如果参数描述了要捕获的内容，则根据描述进行分类。否则使用步骤 0 的差异上下文。

**更改分类**：

1. **涉及运动或交互？**（动画、输入流、拖放、实时更新、连续 CLI 输出）-> 分类为 `motion`。
2. **涉及离散状态？**（前后 UI、新页面、带输出的命令、API 响应）-> 分类为 `states`。

| 更改特征 | 分类 |
|---|---|
| 动画、输入、拖放、流式输出 | `motion` |
| 新 UI、前后、命令输出、API 响应 | `states` |

**功能 vs Bug 修复——要演示什么**：

- **新功能（`feat`）**：演示功能正常工作。展示关键时刻——功能发挥作用。
- **Bug 修复（`fix`）**：展示前后。若可能，重现原始错误状态，然后展示修复。若无法重现错误状态（已在工作区修复），则捕获已修复状态并描述错误所在。

从提交信息、分支名称或计划文件前置字段（`type: feat` 或 `type: fix`）推断 feat 与 fix。如不清楚，请询问。

## 步骤 4：工具预检

运行预检：

```bash
python3 scripts/capture-demo.py preflight
```

此命令输出包含每个工具的布尔可用性 JSON：`agent_browser`、`vhs`、`silicon`、`ffmpeg`、`ffprobe`。根据结果为用户打印可读摘要，并注明缺失工具的安装命令（例如 `brew install charmbracelet/tap/vhs`、`brew install silicon`、`brew install ffmpeg`）。

## 步骤 5：创建运行目录

在 OS 临时位置创建每次运行的临时目录：

```bash
mktemp -d -t demo-reel-XXXXXX
```

使用输出作为 `RUN_DIR`。将此具体运行目录传递给每个层级引用。证据工件是短暂的——它们会上传到公共 URL，然后被丢弃。OS 临时目录是正确的位置。

## 步骤 6：推荐层级并询问用户

使用步骤 2 的项目类型、步骤 3 的更改分类以及步骤 4 的预检 JSON 运行推荐脚本：

```bash
python3 scripts/capture-demo.py recommend --project-type [TYPE] --change-type [motion|states] --tools '[PREFLIGHT_JSON]'
```

此命令输出包含 `recommended`（最佳层级）、`available`（工具已安装的层级列表）和 `reasoning` 的 JSON。

通过平台的阻塞式问题工具向用户展示可用层级：`AskUserQuestion` 在 Claude Code（如果其模式未加载，先调用 `ToolSearch` 并 `select:AskUserQuestion`），`request_user_input` 在 Codex，`ask_user` 在 Gemini，`ask_user` 在 Pi（需要 `pi-ask-user` 扩展）。仅在工具包中不存在阻塞工具或调用错误（例如 Codex 编辑模式）时才回退到聊天询问——不是因为模式加载所致。永不悄悄跳过问题。标记推荐层级。始终包含“无证据需要”作为最终选项。

**问题**：'如何捕获此更改的证据？'

**选项**（仅显示 `available` 列表中的层级，按推荐顺序排列）：

1. **浏览器录制** -- Agent-browser 截图拼接成动画 GIF。最适合 Web 应用。
2. **终端录制** -- VHS 终端录制为 GIF。最适合具有交互/运动的 CLI 工具。
3. **截图录制** -- 样式化终端帧拼接成动画 GIF。最适合离散的 CLI 步骤。
4. **静态截图** -- 单独 PNG。当其他工具不可用时的后备方案。
5. **无证据需要** -- 差异本身已说明。最适合纯文本或配置更改。

如果问题工具不可用（后台代理、批处理模式），请展示编号选项并等待用户回复后再继续。
## 第7步：执行所选层

将第0步的捕获假设和第1步的功能练习结果带入层执行——这些决定了要访问哪些具体页面、运行哪些命令或截取哪些状态。将 `[RUN_DIR]` 替换为第5步得到的具体路径。

加载所选层的相应参考文件：

- **浏览器录像** -> 读取 `references/tier-browser-reel.md`
- **终端录制** -> 读取 `references/tier-terminal-recording.md`
- **截图录像** -> 读取 `references/tier-screenshot-reel.md`
- **静态截图** -> 读取 `references/tier-static-screenshots.md`
- **不需要证据** -> 跳过到输出。将 `evidence_url` 设置为 null，`evidence_label` 设置为 null。

**运行时失败回退：**如果所选层在执行期间失败（工具崩溃、服务器不可访问、录制产生空输出），则回退到下一个可用层，而不是完全失败。回退顺序为：浏览器录像 -> 静态截图，终端录制 -> 截图录像 -> 静态截图，截图录像 -> 静态截图。静态截图是终端回退——如果连它也失败，报告失败并让用户决定。

## 第8步：上传与批准

在所选层生成工件后，读取 `references/upload-and-approval.md` 以上传到公共托管、用户批准门以及生成 Markdown 嵌入。

## 输出

将这些值返回给调用者（例如 ce-commit-push-pr）：

```
=== Evidence Capture Complete ===
Tier: [browser-reel / terminal-recording / screenshot-reel / static / skipped]
Description: [1 sentence describing what the evidence shows]
URL: [public URL or "none" (multiple URLs comma-separated for static screenshots)]
Path: [local file path or "none" (multiple paths comma-separated for static screenshots)]
=== End Evidence ===
```

`Description` 是从第0步的捕获假设中派生的1行摘要（例如，“CLI detect 命令分类3种项目类型并推荐捕获层”）。调用者决定如何将 URL(s) 格式化到 PR 描述中。

- `Tier: skipped` 表示未捕获任何证据；`URL` 和 `Path` 均为 `"none"`。
- 上传到 catbox 时：`URL` 为公开 URL，`Path` 为 `"none"`。
- 本地保存时：`Path` 为本地文件路径，`URL` 为 `"none"`。
- 对于所有非跳过的层，`URL` 或 `Path` 中恰好有一个包含真实值；另一个为 `"none"`。

**标签约定：**
- 浏览器录像、终端录制、截图录像：标记为 "Demo"
- 静态截图：标记为 "Screenshots"
- 调用者在格式化时应用标签。ce-demo-reel 不生成 markdown。
- 测试输出从不标记为 "Demo" 或 "Screenshots"
