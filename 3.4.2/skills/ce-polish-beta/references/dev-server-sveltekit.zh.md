# SvelteKit 开发服务器配方（自动检测回退）

当 `detect-project-type.sh` 返回 `sveltekit` 并且没有 `.claude/launch.json` 可供参考时加载。

## 签名

- 存在 `svelte.config.js`、`svelte.config.mjs` 或 `svelte.config.ts`
- `package.json` 中包含 `@sveltejs/kit` 依赖

## 启动命令

标准：

```bash
npm run dev
```

`package.json` 中的 `dev` 脚本通常会通过 SvelteKit 包装 `vite dev`。也可以使用以下命令（请阅读 `package.json` 脚本以确认项目使用的是哪一种）：

```bash
pnpm dev
yarn dev
bun run dev
```

优先使用锁文件所指示的包管理器：
- `pnpm-lock.yaml` → `pnpm dev`
- `yarn.lock` → `yarn dev`
- `bun.lock` / `bun.lockb` → `bun run dev`
- `package-lock.json` 或无锁文件 → `npm run dev`

## 端口

默认：`5173`（继承自 Vite）。SvelteKit 会尊重 `--port <port>` 标志以及 `vite.config.ts` 中的 `server.port` 配置。覆盖规则遵循 `references/dev-server-detection.md` 中的级联顺序。

## Stub 生成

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

将解析得到的包管理器（`npm` / `pnpm` / `yarn` / `bun`）和端口替换进去。

## 常见陷阱

- **Vite 在底层：** SvelteKit 内部使用 Vite —— 端口默认值相同（5173），HMR 行为相同。`sveltekit` 类型存在是因为 `svelte.config.js` 是比通用 `vite.config.ts` 更精确的信号，允许插件生成专门的 SvelteKit stub 名称和标签。
- **开发时适配器无关：** `adapter-auto`、`adapter-node`、`adapter-static` 以及其他适配器在开发服务器上产生相同效果。适配器仅影响生产构建输出。
- **`svelte.config.js` 是主要签名：** `svelte.config.js` 在 SvelteKit 项目中始终存在，即使 `vite.config.ts` 也存在。该文件是区分 SvelteKit 项目与普通 Vite 项目的关键文件。
