# 级别：终端录制

使用 VHS（charmbracelet/vhs）记录终端会话以生成 GIF 演示。

**最佳用途：** CLI 工具、脚本、具有交互或动画（键入、流式输出、渐进渲染）的命令行功能。  
**输出：** GIF（直接来自 VHS）  
**标签：** "Demo"  
**所需工具：** vhs  

## 第 1 步：规划录制

在生成 `.tape` 文件之前，先确定：

- **要运行的命令** -- 实际的产品命令，而非测试命令。`"I ran npm test"` 是测试证据，而非演示。  
- **预期输出** -- 命令成功时终端应显示的内容。  
- **终端尺寸** -- 宽度足以容纳最长输出行，高度足以避免滚动。  
- **时序** -- 总时长目标为 5-10 秒。每个命令后留足够的休眠时间以便输出渲染。  
- **秘密泄露点** -- 任何可能暴露凭证的步骤：环境导出、`source .env`、`printenv`/`env`/`set`、带有 `--api-key`/`--token` 标志的 CLI、verbose/debug 标志、在输出或错误跟踪中回显令牌的命令、带有环境插值 `$VAR` 段的 shell 提示。将真实凭证放在 `.tape` 顶部的 `Hide` 块中，在块末尾运行 `clear` 以刷新缓冲区，然后 `Show`。在 `Hide` 中使用干净的 `HOME`（`export HOME=$(mktemp -d)`），以防止个人 dotfiles、缓存的 CLI 令牌和环境插值提示泄漏。  

## 第 2 步：生成 .tape 文件

将 VHS 录制文件写入 `[RUN_DIR]/demo.tape`：

```tape
Output [RUN_DIR]/demo.gif

Set FontSize 16
Set Width 800
Set Height 500
Set Theme "Catppuccin Mocha"
Set TypingSpeed 40ms

# Hidden prelude: clean HOME, set real secrets, any setup that would leak.
# These commands execute for real but never appear in the GIF.
# `clear` at the end flushes the buffer so Show starts on a clean screen.
Hide
Type "export HOME=$(mktemp -d)"
Enter
Type "export API_KEY='real-secret-value'"
Enter
Type "cd /path/to/project"
Enter
Type "clear"
Enter
Show

# Visible demo: commands consume the env set above, but never re-export,
# echo, or print it. Show the feature working -- not the auth mechanism.
Type "your-cli-command --flag value"
Enter
Sleep 3s

# Let viewer read the output
Sleep 2s
```

**原因**：可见命令的成功本身即证明凭证已设置——无需展示身份验证步骤。不要添加可见的 `export SECRET=...` 并使用假值：这会泄露变量名并破坏演示。

**关键 .tape 指令：**

- `Output [path]` -- GIF 写入位置（必须是第一行）  
- `Set FontSize [14-18]` -- 文字更大，便于阅读  
- `Set Width/Height [pixels]` -- 与内容需求匹配  
- `Set Theme [name]` -- 例如 "Catppuccin Mocha" 或 "Dracula" 是可读的默认主题  
- `Set TypingSpeed [ms]` -- 30-50ms 速度自然  
- `Hide`/`Show` -- 跳过无聊的设置（cd、source、npm install）  
- `Type [text]` -- 输入字符（不执行）  
- `Enter` -- 按回车（执行已输入命令）  
- `Sleep [duration]` -- 等待输出渲染  

**避免**：

- 非确定性输出（随机 ID、在不同运行间变化的时间戳）  
- 需要交互输入的命令（提示、密码输入）  
- 输出过长导致滚动离屏  

## 第 3 步：运行 VHS

使用捕获管道脚本执行录制文件并验证输出：

```bash
python3 scripts/capture-demo.py terminal-recording --output [RUN_DIR]/demo.gif --tape [RUN_DIR]/demo.tape
```

脚本运行 VHS，验证输出存在并报告文件大小。如果 GIF 超过 10 MB，请通过调整 `.tape` 减小尺寸：更小的终端尺寸（`Set Width/Height`）、更短的录制（更少的休眠）或更小的字体。重新运行。

## 第 4 步：质量检查

查看生成的 GIF 以验证：

1. 命令可见且可读  
2. 输出完整渲染（不被截断）  
3. 正在演示的功能清晰展示  

**秘密扫描（硬门槛）：** 检查 GIF 是否包含凭证材料。若出现，丢弃并重新录制，将泄露步骤包裹在 `Hide`/`Show` 或替换。不要上传，也不要模糊。  

**漂移检查：** 可见命令失效（如 `401 Unauthorized`、`Invalid API key`、`0 credits remaining`、预期数据为空）通常意味着在 `Show` 后可见的 `export SECRET=...` 覆盖了真实环境。请修复 `.tape`，仅在 `Hide` 中设置凭证，永不重新导出，然后重新录制。  

若质量不佳，请修改 `.tape` 文件并重新录制。  

**如果 VHS 失败**（崩溃、生成空 GIF 或演示命令失败）：退回到截图循环层。将相同的命令和预期输出写成文本帧，并通过 silicon + ffmpeg 拼接。如果 silicon 也不可用，则退回到静态截图。  

继续到 `references/upload-and-approval.md`。
