---
name: ce-polish-beta
description: "[BETA] 启动开发服务器，在浏览器中打开功能，并一起迭代改进。"
disable-model-invocation: true
argument-hint: "[PR 号、分支名，或留空使用当前分支]"
---

# 完善

启动开发服务器，在浏览器中打开功能，并进行迭代。你使用功能，指出不妥之处，修复即会发生。

## 阶段 0：切换到正确的分支

1. 如果提供了 PR 号或分支名，先检查是否已有工作树，然后检出。  
2. 若为空，则使用当前分支。  
3. 确认当前分支不是 `main`/`master`。

## 阶段 1：启动开发服务器

### 1.1 检查 `.claude/launch.json`

运行 `bash scripts/read-launch-json.sh`。如果找到配置，直接使用——用户已经告诉我们如何启动项目。

### 1.2 自动检测（当没有 launch.json 时）

运行 `bash scripts/detect-project-type.sh` 以识别框架。

按类型路由到对应的配方参考，以获取启动命令和端口默认值：

| 类型 | 配方 |
|------|------|
| `rails` | `references/dev-server-rails.md` |
| `next` | `references/dev-server-next.md` |
| `vite` | `references/dev-server-vite.md` |
| `nuxt` | `references/dev-server-nuxt.md` |
| `astro` | `references/dev-server-astro.md` |
| `remix` | `references/dev-server-remix.md` |
| `sveltekit` | `references/dev-server-sveltekit.md` |
| `procfile` | `references/dev-server-procfile.md` |
| `unknown` | 询问用户如何启动项目 |

对于需要包管理器的框架，运行 `bash scripts/resolve-package-manager.sh` 并将结果替换到启动命令中。

使用 `bash scripts/resolve-port.sh --type <type>` 解析端口。

### 1.3 启动服务器

在后台启动开发服务器，并将输出记录到临时文件。最多等待 30 秒探测 `http://localhost:<port>`。如果未启动，显示日志的最后 20 行并询问用户该怎么办。

### 1.4 在浏览器中打开

加载 `references/ide-detection.md` 以获取环境变量探测表。使用 IDE 的机制打开浏览器（Claude Code → `open`，Cursor → Cursor 浏览器，VS Code → Simple Browser）。

告诉用户：
```
开发服务器正在运行于 http://localhost:<port>
浏览功能并告诉我哪些可以改进。
```

## 阶段 2：迭代

这是核心循环。用户浏览功能并告诉你需要改进的地方，你进行修复。重复此过程直到他们满意。

- 当用户描述需要修复的内容 → 进行更改，开发服务器热重载  
- 当用户要求检查某些内容 → 使用 `agent-browser` 截图或检查页面  
- 当用户表示完成 → 提交修复并停止  

无检查表。无封装。仅对话。

## 参考资料

引用文件（按需加载）：

- `references/launch-json-schema.md` — launch.json schema + 每个框架的 stub  
- `references/ide-detection.md` — 主机 IDE 检测和浏览器交接  
- `references/dev-server-detection.md` — 端口解析文档  
- `references/dev-server-rails.md` — Rails 开发服务器默认值  
- `references/dev-server-next.md` — Next.js 开发服务器默认值  
- `references/dev-server-vite.md` — Vite 开发服务器默认值  
- `references/dev-server-nuxt.md` — Nuxt 开发服务器默认值  
- `references/dev-server-astro.md` — Astro 开发服务器默认值  
- `references/dev-server-remix.md` — Remix 开发服务器默认值  
- `references/dev-server-sveltekit.md` — SvelteKit 开发服务器默认值  
- `references/dev-server-procfile.md` — 基于 Procfile 的开发服务器默认值  

脚本（通过 `bash scripts/<name>` 调用）：

- `scripts/read-launch-json.sh` — launch.json 读取器  
- `scripts/detect-project-type.sh` — 项目类型分类器  
- `scripts/resolve-package-manager.sh` — 基于 lockfile 的包管理器解析器  
- `scripts/resolve-port.sh` — 端口解析级联
