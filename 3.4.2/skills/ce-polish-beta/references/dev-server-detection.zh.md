# 开发服务器端口检测

端口解析通过 `scripts/resolve-port.sh` 运行。本文件解释探测顺序、框架默认值以及与 `test-browser` 技能内联级联的有意差异。

此级联仅在 `.claude/launch.json` 缺失或未为已解析配置指定 `port` 字段时运行。当 `launch.json` 指定端口时，直接使用该端口并完全跳过此级联。

## 优先级顺序

1. **显式 `--port` 标志** -- 如果调用者传递了 `--port <n>`，直接使用它。
2. **框架配置文件** -- 使用保守的正则表达式扫描 `next.config.*`、`vite.config.*`、`nuxt.config.*`、`astro.config.*`，仅匹配数值字面量端口值。变量引用（`process.env.PORT`、`getPort()`）故意不匹配。
3. **Rails `config/puma.rb`** -- grep `port <n>`。
4. **`Procfile.dev`** -- web 行扫描 `-p <n>` / `--port <n>` / `-p=<n>` / `--port=<n>`。
5. **`docker-compose.yml`** -- 行锚点 grep `"<n>:<n>"` 端口映射模式。不做完整 YAML 解析。
6. **`package.json`** -- `dev`/`start` 脚本扫描 `--port <n>` / `-p <n>` / `--port=<n>` / `-p=<n>`。
7. **`.env` 文件** -- 按覆盖顺序检查：`.env.local` -> `.env.development` -> `.env`（首次匹配即为结果）。解析 `PORT=<n>` 时去除引号并截断注释。
8. **框架默认查找表** -- 见下表。

## 框架默认值

| 框架 | 默认端口 |
|------|----------|
| Rails | 3000 |
| Next.js | 3000 |
| Nuxt | 3000 |
| Remix (classic) | 3000 |
| Vite | 5173 |
| SvelteKit | 5173 |
| Astro | 4321 |
| Procfile | 3000 |
| Unknown | 3000 |

## Sync-note 块

`resolve-port.sh` 与 `test-browser` 技能的内联级联在目的上重叠，但在三个具体方面存在差异。这些差异是有意的——在不了解原因的情况下不要将其中一个“修复”为与另一个匹配。

**(a) 对 `.env` 值进行引号剥离。** `resolve-port.sh` 从 `PORT=` 值中剥离周围的 `"` 和 `'`（因此 `PORT="3001"` 解析为 `3001`）。`test-browser` 内联级联不剥离引号。脚本版本在实际 `.env` 文件中更健壮，因为引用很常见。

**(b) 对 `.env` 值进行注释剥离。** `resolve-port.sh` 在去除空白后在 `#` 处截断（因此 `PORT=3001 # dev only` 解析为 `3001`）。`test-browser` 内联级联不剥离注释。原因相同：真实 `.env` 文件经常包含内联注释。

**(c) 移除对 `AGENTS.md`/`CLAUDE.md` 的 grep。** `resolve-port.sh` 不扫描说明文件中的端口引用。`test-browser` 内联级联会扫描。说明文件包含自然语言，可能在与开发服务器无关的上下文中提及端口（文档、示例、故障排除），导致难以调试的误报。框架配置文件和 `.env` 更可靠。
