# 级别：截图循环

将文本渲染为样式化的终端帧并拼接成动画 GIF。每帧展示 CLI 演示的一个步骤（命令 + 输出）。

**最佳用途**：以离散步骤展示 CLI 工具（命令 -> 输出 -> 下一命令 -> 输出）。当 VHS 在引用或特殊字符上失效时也很有用。

**输出**：GIF（通过 ffmpeg 拼接的 silicon PNG）

**标签**："Demo"

**所需工具**：silicon, ffmpeg

## 步骤 1：编写演示内容

创建一个文本文件，在帧之间使用 `---` 分隔符。每帧展示一个步骤的终端状态：

```text
$ your-cli-command --flag value
Output line 1
Output line 2
Success: feature works correctly
---
$ your-cli-command --another-flag
Different output showing another aspect
Result: 42 items processed
---
$ your-cli-command --verify
All checks passed
```

**提示**：

- 包含 `$` 提示符，以显示用户输入的内容  
- 每帧保持在约 80 个字符宽度以内，便于阅读  
- 3-5 帧为理想数量——足以讲述故事，GIF 也不会太大  
- 去除 silicon 默认字体无法渲染的 Unicode 字符（勾号、花式箭头）

**切勿在演示文本中写入机密信息**：

- 不要在任何帧中粘贴真实凭据、API 密钥、令牌或会话 ID，即使是从真实运行复制的  
- 也不要使用类似 `sk-xxxxxxxxx` 的伪造凭据——这会产生误导性结果。相反，改写命令使用未赋值的环境变量名（例如 `your-cli --api-key "$API_KEY"`），或演示不需要秘密的其他命令  
- 如果示例输出行包含令牌、带身份验证头的错误跟踪或其他凭据，请删除该行或选择不同场景——不要渲染它

## 步骤 2：拆分为帧文件

将演示内容按 `---` 行拆分为单独的文本文件，每帧一个文件：

- `[RUN_DIR]/frame-001.txt`  
- `[RUN_DIR]/frame-002.txt`  
- `[RUN_DIR]/frame-003.txt`  
- 等等

## 步骤 3：渲染并拼接

使用捕获管道脚本一次性渲染每个文本帧并拼接成动画 GIF：

```bash
python3 scripts/capture-demo.py screenshot-reel --output [RUN_DIR]/demo.gif --duration 2.5 --text [RUN_DIR]/frame-001.txt [RUN_DIR]/frame-002.txt [RUN_DIR]/frame-003.txt
```

脚本会处理 silicon 渲染、尺寸归一化、双通道调色板生成，并在 GIF 超过限制时自动减少帧数。默认每帧 2.5 秒（比浏览器循环快，因为终端帧更易阅读）。

**如果脚本失败**（silicon 渲染错误、拼接错误、输出为空）：退回到静态截图层。将原始终端输出作为代码块包含在 PR 描述中，标签为 "Terminal output"，而不是 "Screenshots"。

## 步骤 4：清理

删除单独的 PNG 和文本文件，仅保留最终 GIF 进行上传。

继续到 `references/upload-and-approval.md`.
