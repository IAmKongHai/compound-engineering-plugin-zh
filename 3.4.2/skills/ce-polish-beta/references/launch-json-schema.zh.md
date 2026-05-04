# `.claude/launch.json` 模式

Polish 在仓库根目录读取 `.claude/launch.json` 以解析 dev-server 启动命令。该模式是 VS Code `launch.json` 格式的子集——之所以选择它是因为 Claude Code、Cursor 和 VS Code 都能理解它，并且用户通常已经为编辑器集成准备了一个。

## 顶层结构

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "<human label>",
      "runtimeExecutable": "<binary>",
      "runtimeArgs": ["<arg>", "<arg>"],
      "port": <number>,
      "cwd": "<optional, repo-relative>",
      "env": { "<key>": "<value>" }
    }
  ]
}
```

## Polish 使用的字段

| Field | Required | Purpose |
|-------|----------|---------|
| `name` | 是（当有多个配置时） | 用于在数组有多于一个条目时进行区分。Polish 会让用户按 `name` 选择。 |
| `runtimeExecutable` | 是 | Polish 启动的二进制文件（例如 `bin/dev`、`npm`、`overmind`、`bun`）。 |
| `runtimeArgs` | 否 | 传递给 `runtimeExecutable` 的参数数组。默认：空数组。 |
| `port` | 是 | dev 服务器监听的端口。Polish 会探测 `http://localhost:<port>` 的可达性，并将其用于 IDE 浏览器交接。 |
| `cwd` | 否 | dev 服务器的仓库相对工作目录。默认：仓库根目录。对 monorepo 有用（`apps/web`、`packages/frontend`）。 |
| `env` | 否 | dev-server 进程的额外环境变量。默认：继承 polish 的环境。 |

## 模板（首次运行时用户接受时生成）

当 polish 自动检测到项目类型并且用户确认“将此保存为 `.claude/launch.json`？”时，polish 会写入一个最小化的模板，基于检测到的类型。这些模板故意硬编码常见默认值——用户可以稍后编辑。

### Rails 模板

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

### Next.js 模板

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Next dev",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "dev"],
      "port": 3000
    }
  ]
}
```

### Vite 模板

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Vite dev",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "dev"],
      "port": 5173
    }
  ]
}
```

### Procfile / Overmind 模板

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

### Nuxt 模板

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Nuxt dev",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "dev"],
      "port": 3000
    }
  ]
}
```

### Astro 模板

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Astro dev",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "dev"],
      "port": 4321
    }
  ]
}
```

### Remix 模板

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Remix dev",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "dev"],
      "port": 3000
    }
  ]
}
```

### SvelteKit 模板

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "SvelteKit dev",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "dev"],
      "port": 5173
    }
  ]
}
```

## 为什么使用 VS Code 模式的子集

Polish 不使用 `type`、`request`、`console`、`stopOnEntry` 或其他 VS Code 字段。包含它们不会有害——polish 会忽略它们——但模板生成器从不添加它们。Polish 关注的字段是描述 *如何在已知端口上启动长时间运行的 dev 服务器* 的字段，这比 VS Code 用于调试步进的字段更小的表面。

## 跨 IDE 注释

`.claude/launch.json` 尚未成为 Claude Code、Cursor、VS Code 和 Codex 之间完全统一的标准。Polish 以 `.claude/launch.json` 为主，因为：
- Claude Code、Cursor 和 VS Code 都可以将其读取为启动配置
- 它位于干净的仓库根信任边界（由用户编写，而非自动检测）
- 选择使用 `.vscode/launch.json` 的用户可以手动创建符号链接或镜像这两个文件

如果出现跨 IDE 标准（例如 `.workspace/launch.json`），模板生成器和读取器可以在不触及其余技能的情况下切换路径。
