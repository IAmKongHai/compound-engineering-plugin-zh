# 级别：静态截图

捕获单独的 PNG 截图。不包含动画，也不进行拼接。

**最佳用途：** Fallback when other tools are unavailable, library demos, or features where animation doesn't add value.  
**输出：** PNG 文件  
**标签：** "Screenshots"  
**所需工具：** 视情况而定（web 用 agent-browser，CLI 用 silicon，或本地截图）

**秘密规则同样适用。** 对于浏览器捕获，请勿打开 DevTools，勿截图携带令牌的 URL，避免截图显示未掩码凭证的页面。对于 CLI 捕获，请仅渲染已无凭证的输出——不包含环境变量转储、`--api-key` 标志值、错误跟踪中的身份验证头。上传前扫描每张 PNG；若出现任何类似凭证的内容，请丢弃并重新捕获。

## 按项目类型捕获

### Web 应用或桌面应用（可用 agent-browser）

如果未安装 `agent-browser`，请告知用户：  
`'agent-browser' 未安装。运行 `/ce-setup` 安装所需依赖。`  
然后跳过到下面的 CLI 或回退部分。

```bash
agent-browser open [URL]
```

```bash
agent-browser wait 2000
```

```bash
agent-browser screenshot [RUN_DIR]/screenshot-01.png
```

捕获 1-3 张截图：状态前、功能执行中、结果状态。

### CLI 工具（可用 silicon）

运行命令，将其输出捕获到文本文件，然后使用 silicon 渲染：

```bash
silicon [RUN_DIR]/output.txt -o [RUN_DIR]/screenshot-01.png --theme Dracula -l bash --pad-horiz 20 --pad-vert 20
```

### CLI 工具（无 silicon）

运行命令并捕获原始终端输出。将输出作为代码块包含在 PR 描述中，而不是图片。标记为 `Terminal output`，绝不使用 `Screenshot`。

### 库

运行演示代码以使用新 API。按上述方式捕获输出（如有 silicon 则使用，若无则使用代码块）。

## 上传

每张 PNG 单独上传。请参阅 `references/upload-and-approval.md` 处理每个文件，或一次性上传全部并一起提交审批。

对于多张截图，Markdown 嵌入使用多行图片：

```markdown
## Screenshots

![Before](url-1)
![After](url-2)
```
