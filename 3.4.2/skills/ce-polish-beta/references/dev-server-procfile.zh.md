# Procfile / Overmind dev-server 配方（自动检测回退）

当 `detect-project-type.sh` 返回 `procfile` 并且没有 `.claude/launch.json` 可供查询时加载。带有 `bin/dev` 的 Rails 应用优先于裸 Procfile 路径（参见 `dev-server-rails.md`）。

## 签名

- `Procfile` 或 `Procfile.dev` 存在于仓库根目录
- `bin/dev` **不存在**（如果存在，则使用 Rails 配方）

## 启动命令

优先使用 `overmind`（如果可用）——它处理 socket 文件，支持按进程热重启，并且是多进程开发的社区默认：

```bash
overmind start -f Procfile.dev
```

如果未安装 `overmind`，则回退到 `foreman`：

```bash
foreman start -f Procfile.dev
```

如果两者都缺失，提示用户输入启动命令，而不是猜测。

## 端口

默认：`3000`。基于 Procfile 的项目在 `Procfile.dev` 中列出其进程，因此权威端口来自 `web:` 行：

```
web: bundle exec puma -p 3000 -C config/puma.rb
worker: bundle exec sidekiq
```

解析 `web:` 行中的 `-p <n>` 或 `--port <n>`。如果两者都不存在，则按 `references/dev-server-detection.md` 中的级联规则继续。

## Stub 生成

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Overmind dev",
      "runtimeExecutable": "overmind",
      "runtimeArgs": ["start", "-f", "Procfile.dev"],
      "port": 3000
    }
  ]
}
```

如果用户机器上不可用 `overmind`，请替换为 `foreman`——Stub 代表用户将要运行的命令，而不是规范配方。

## 常见陷阱

- **Socket 文件**：`overmind` 默认会写一个 socket 到 `.overmind.sock`。Polish 的 kill-by-port 逻辑会回收端口，但不会清理 socket。如果 `overmind` 已经在运行且 Polish 重新启动它，新的进程可能会因“连接被拒绝”而失败，直到删除旧的 socket。`OVERMIND_SOCKET` 环境变量可以在需要时将 socket 重定向到每次运行的路径。
- **Procfile 与 Procfile.dev**：生产和开发 Procfile 通常不同。始终优先使用 `Procfile.dev` 进行 Polish。
- **多 Web 进程**：某些 Procfile 将 Web 流量拆分到多个进程（API + 前端）。Polish 只能打开一个 URL——使用多 Web 设置的用户应显式编写 `.claude/launch.json`，以选择哪个进程是“开发服务器”供 Polish 使用。
