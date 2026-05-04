# Remix dev-server 配方（自动检测回退）

当 `detect-project-type.sh` 返回 `remix` 并且没有 `.claude/launch.json` 可供参考时加载。

## Signature

- `remix.config.js` 或 `remix.config.ts` 存在（经典 Remix）
- Remix 2.x+ 在 Vite 上没有 `remix.config.*` —— 它使用带 Remix 插件的 `vite.config.ts`，因此解析为 `vite` 类型，而不是 `remix`

## Start command

标准：

```bash
npm run dev
```

`package.json` 中的 `dev` 脚本通常包装 `remix dev`。也可以使用以下命令（请阅读 `package.json` 脚本以确认项目使用的是哪一个）：

```bash
pnpm dev
yarn dev
bun run dev
```

优先使用锁文件所指示的包管理器：

- `pnpm-lock.yaml` -> `pnpm dev`
- `yarn.lock` -> `yarn dev`
- `bun.lock` / `bun.lockb` -> `bun run dev`
- `package-lock.json` 或无 -> `npm run dev`

## Port

默认端口：`3000`。Remix 会尊重 `--port <port>` 标志。经典 Remix 开发服务器也会读取 `PORT` 环境变量。覆盖规则遵循 `references/dev-server-detection.md` 中的级联。

## Stub generation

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

将解析出的包管理器（`npm` / `pnpm` / `yarn` / `bun`）和端口替换进去。

## Common gotchas

- **经典 vs Vite：** 经典 Remix 使用 `remix.config.js`；新 Remix（v2+）使用 Vite —— 被检测为 `vite` 类型，而不是 `remix`。`remix` 类型专门用于仍然拥有 `remix.config.*` 文件的经典 Remix 项目。
- **Remix v1 与 v2 开发服务器：** v2 中的 `remix dev` 启动基于 Express 的开发服务器并绑定端口；v1 中的 `remix dev` 仅为监视器（无服务器）。Polish 需要 v2+ 才能让开发服务器绑定端口并响应可达性探测。
- **在 Vite 上运行的 Remix 继承 Vite 的端口：** 当 Remix 在 Vite 上运行（无 `remix.config.*`）时，默认端口为 5173（Vite 的默认值），而不是 3000。此情况由 `vite` 配方处理，而非此配方。
