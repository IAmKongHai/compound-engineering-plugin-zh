# Rails dev-server 配方（自动检测回退）

当 `detect-project-type.sh` 返回 `rails` 并且没有 `.claude/launch.json` 可供查询时加载。

## 签名

- `bin/dev` 存在且可执行
- `Gemfile` 存在

## 启动命令

```bash
bin/dev
```

`bin/dev` 是 Rails 7+ 的约定，用于“一键启动所有服务”（web + 资产监视器 + 可选工作进程）。它是一行脚本，内部调用 `foreman start -f Procfile.dev`，因此如果 `bin/dev` 缺失或不可执行，`Procfile.dev` 是读取*实际*命令的标准位置。

## 端口

默认：`3000`。覆盖规则按 `references/dev-server-detection.md` 中的级联顺序执行：

1. `Procfile.dev` 的 `web:` 行可能包含 `-p <n>`
2. `config/puma.rb` 可能绑定到非默认端口
3. `.env` / `.env.development` 中的 `PORT=<n>`
4. `AGENTS.md` / `CLAUDE.md` 项目说明

## `.claude/launch.json` 的占位符生成

当用户接受“将此保存为 `.claude/launch.json`？”时，从 `launch-json-schema.md` 生成 Rails 占位符：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Rails dev",
      "runtimeExecutable": "bin/dev",
      "runtimeArgs": [],
      "port": 3000
    }
  ]
}
```

如果级联解析得到非 3000 的端口，请在写入前将其替换到占位符的 `port` 字段中。

## 常见陷阱

- **Bundler 路径：** 某些机器需要 `bundle exec bin/dev`。如果 `bin/dev` 由于加载路径错误而失败，回退到 `bundle exec bin/dev`。
- **Foreman 与 overmind：** `Procfile` 与 `Procfile.dev` 通常都存在。Rails 的 `bin/dev` 解析为 `Procfile.dev`；如果项目显式使用 `overmind`，请优先使用 `overmind start -f Procfile.dev`（参见 `dev-server-procfile.md`）。
- **SSL 开发服务器：** `rails s` 加 `--ssl` 会更改 URL 协议。Polish 的可达性探测使用 `http://`；使用 SSL 开发服务器的用户应在 `.claude/launch.json` 中显式设置 `port` 并在清单中注明协议。
