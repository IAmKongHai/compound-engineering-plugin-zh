# 上传与批准

上传一个临时预览供用户查看，然后根据用户选择将其提升为永久托管或本地保存。

## 第一步：预览上传（临时）

将证据文件（GIF 或 PNG）上传到 litterbox 以获得临时 1 小时预览：

```bash
python3 scripts/capture-demo.py preview [ARTIFACT_PATH]
```

输出的最后一行是预览 URL（例如 `https://litter.catbox.moe/abc123.gif`）。该 URL 在 1 小时后失效——无需清理。

对于多个文件（静态截图层），请分别上传每个文件。

**如果上传失败**（重试后仍失败），请退回到使用平台文件打开器（macOS 上的 `open`，Linux 上的 `xdg-open`）打开本地文件，以便用户仍能查看。将本地路径包含在目的地选择问题中，而不是 URL。

## 第二步：目的地选择

向用户展示预览 URL 并询问如何处理证据。使用平台的阻塞式提问工具：Claude Code 中的 `AskUserQuestion`（如果其模式未加载，先调用 `ToolSearch` 并 `select:AskUserQuestion`），Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展）。仅在工具不存在或调用错误（例如 Codex 编辑模式）时才回退到在聊天中呈现选项——不是因为模式加载所需。永不静默跳过问题。

**问题：**  
"证据预览（1 小时链接）：[PREVIEW_URL]。证据应放在哪里？"

**选项：**

1. **上传到 catbox（公开 URL）** —— 为 PR 嵌入提升为永久托管  
2. **本地保存** —— 保存到稳定的 OS 临时路径（/tmp/compound-engineering/ce-demo-reel/）  
3. **重新捕获** —— 提供更改说明  
4. **不带证据继续** —— 将证据设为 null 并继续  

如果提问工具不可用（无头/后台模式），请呈现编号选项并等待用户回复后再继续。

### 对于“上传到 catbox（公开 URL）”

继续到第 3 步：提升为永久托管。

### 对于“本地保存”

继续到第 3b 步：本地保存。

### 对于“重新捕获”

返回到层执行步骤。用户的指令将指导下一次捕获时需要更改的内容。重新捕获后，上传新的预览并重复目的地选择。

### 对于“不带证据继续”

将证据设为 null 并继续。预览链接会自行失效。

## 第三步：提升为永久托管

在用户选择“上传到 catbox”后，上传到永久 catbox 托管。命令接受预览 URL（首选）或本地文件路径（备用）：

```bash
python3 scripts/capture-demo.py upload [PREVIEW_URL or ARTIFACT_PATH]
```

如果第 1 步生成了预览 URL，请在此传递它——catbox 直接从 litterbox 复制，无需重新上传。如果第 1 步回退到本地查看（无预览 URL），请传递本地工件路径。

输出的最后一行是永久 URL（例如 `https://files.catbox.moe/abc123.gif`）。请在输出中使用此 URL，而不是预览 URL。

对于多个文件，请分别提升。

## 第三步b：本地保存

在用户选择“本地保存”后，使用管道脚本将工件保存到默认 OS 临时路径：

```bash
python3 scripts/capture-demo.py save-local --file [ARTIFACT_PATH] --branch [BRANCH_NAME]
```

从 `git branch --show-current` 或在 SKILL.md 第 0 步中发现的 PR 上下文中确定 `[BRANCH_NAME]`。

输出的最后一行是已保存文件的绝对路径。请在输出中使用此路径。

对于多个文件（静态截图层），请分别保存每个文件。

**如果保存失败**（权限被拒绝、磁盘已满），请报告错误并提供重试或回退到 catbox 上传（第 3 步）的选项。

## 第四步：返回输出

返回 SKILL.md 输出部分定义的结构化输出：`Tier`、`Description`，以及 `URL`（永久 catbox URL）或 `Path`（本地文件路径）。调用方将证据格式化到 PR 描述中。ce-demo-reel 不会生成 markdown。

## 第五步：清理

删除 `[RUN_DIR]` 临时目录及所有临时文件。不保留任何内容——证据保存在永久 URL 或已复制到本地保存路径。
