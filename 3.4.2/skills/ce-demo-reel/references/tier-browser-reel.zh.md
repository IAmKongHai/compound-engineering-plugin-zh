# 级别：浏览器回放

在关键 UI 状态下捕获 3-5 张浏览器截图，并将其拼接成动画 GIF。

**最佳适用场景：** Web 应用、可通过 localhost 或 CDP 访问的桌面应用。  
**输出：** GIF（通过 ffmpeg 双通道调色板拼接 PNG 截图）  
**标签：** "Demo"  
**所需工具：** agent-browser, ffmpeg  

如果未安装 `agent-browser`，请告知用户：  
`agent-browser` 未安装。运行 `/ce-setup` 安装所需依赖。  
然后回退到较低级别（静态截图或跳过）。

## 第 1 步：连接到应用程序

**对于 Web 应用** -- 验证开发服务器是否可访问：

- 读取 `package.json` 中 `scripts`，查看 `dev`、`start`、`serve` 命令  
- 检查是否存在 `Procfile`、`Procfile.dev` 或 `bin/dev`  
- 检查 `Gemfile`，查看 Rails（`bin/rails server`）或 Sinatra  
- 检查常用端口（3000、5000、8080）上是否有正在运行的进程  

如果服务器未运行，请告知用户检测到的启动命令，并请他们手动启动。不要自动启动（可能需要环境变量、数据库设置等）。  

如果在用户确认服务器已运行后仍无法访问，请回退到静态截图级别。  

一旦可访问，请记录基础 URL（例如 `http://localhost:3000`）。

**对于 Electron/桌面应用** -- 通过 Chrome DevTools 协议（CDP）连接：

1. 通过探测常用端口检查应用是否已启用 CDP：  
   ```bash
   curl -s http://localhost:9222/json/version
   ```  
   如果返回 JSON 响应，则应用已准备好——将 agent-browser 连接到它：  
   ```bash
   agent-browser connect 9222
   ```

2. 如果未运行，则需要使用 `--remote-debugging-port` 启动应用。从 `package.json` 检测入口点（查找 `main` 字段或脚本中的 `electron`），然后请用户使用以下命令启动：  
   ```
   your-electron-app --remote-debugging-port=9222
   ```  
   如果 9222 端口已被占用，请尝试 9223-9230。

3. 轮询直到 CDP 准备就绪（超时 30 秒）：  
   ```bash
   curl -s http://localhost:9222/json/version
   ```

4. 连接 agent-browser：  
   ```bash
   agent-browser connect 9222
   ```

**CDP 的优势：** 截图来自渲染器的帧缓冲，而非 macOS 屏幕捕获——不需要访问权限或屏幕录制权限。

**如果 CDP 连接失败：** 回退到静态截图级别。告知用户：  
“Could not connect to the app via CDP. Falling back to static screenshots.”

## 第 2 步：捕获截图

导航到相关页面，并在关键 UI 状态下捕获 3-5 张截图：

1. **初始/空状态** -- 在功能使用前  
2. **导航** -- 用户如何到达该功能（如果不是登录页）  
3. **功能演示** -- 展示功能运行的主图  
4. **结果状态** -- 交互后（数据已呈现、项目已创建、成功信息）  
5. **详情视图**（可选）-- 展开的项目、设置面板、模态框  

对于每张截图，将其写入父技能创建的具体 `RUN_DIR`：  
```bash
agent-browser open [URL]
```
```bash
agent-browser wait --load networkidle
```
```bash
agent-browser wait 1000
```
```bash
agent-browser screenshot [RUN_DIR]/frame-01-initial.png
```

**捕获技巧：**

- 使用 URL 导航（`agent-browser open URL`）而非点击 SPA 元素（点击在 React/Vue/Svelte SPA 中经常失败）  
- 在导航后等待 `--load networkidle`，然后再等待短暂的固定缓冲，以捕获任何后续渲染。在 SPA 中仅使用固定 `wait 2000` 并不足够，因为它们在绘制后会获取数据——截图会捕获空壳。  
- 对于保持网络活动打开的页面（WebSocket、长轮询），使用 `agent-browser wait --text "<已知内容>"` 等待 UI 中出现特定字符串，或使用 `agent-browser wait --fn "<表达式>"` 进行自定义就绪条件。  
- 捕获完整视口（侧边栏、标题可为评审者提供上下文）。

**保持机密信息不出框：**

- 不要打开 DevTools、网络面板或应用/存储——这些会以明文显示身份验证头、Cookie、会话存储和令牌  
- 跳过显示原始凭据的页面（未掩码的 API 密钥设置、OAuth 同意屏幕、`.env` 查看器、账单/支付详情）  
- 在每次截图前检查 URL 栏——如果携带会话令牌或凭据查询参数（`?access_token=`、`?api_key=`、`#id_token=`），请先导航到干净的规范 URL  
- 在截图包含敏感账户标识符时，优先使用演示账户或种子测试数据，而非真实登录账户

## 第 3 步：拼接成 GIF

使用捕获管道脚本对帧尺寸进行归一化，使用双通道调色板拼接，并在超过 10 MB 时自动压缩：  
```bash
python3 scripts/capture-demo.py stitch [RUN_DIR]/demo.gif [RUN_DIR]/frame-*.png
```
脚本会处理尺寸归一化（通过 ffprobe + ffmpeg 填充）、concat 解复用器拼接、调色板生成，并在 GIF 超过 GitHub 10 MB 内联限制时自动减少帧数。默认每帧 3 秒。若需调整：  
```bash
python3 scripts/capture-demo.py stitch --duration 2.0 [RUN_DIR]/demo.gif [RUN_DIR]/frame-*.png
```

**如果拼接失败：** 回退到静态截图级别，使用已捕获的单个 PNG。如果未捕获任何 PNG，请报告失败。

## 第 4 步：机密扫描与清理

上传前，检查最终 GIF 是否有任何可见的凭据材料。如果出现，请丢弃 GIF 并重新捕获，将包含凭据的页面或状态移出框架。不要上传，也不要模糊。

确认 GIF 干净后，删除单个 PNG 帧。仅保留最终 GIF 进行上传。

随后前往 `references/upload-and-approval.md`。
