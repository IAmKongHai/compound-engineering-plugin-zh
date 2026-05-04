# Astro dev-server 配方（自动检测回退）

在 `detect-project-type.sh` 返回 `astro` 并且没有 `.claude/launch.json` 可供查询时加载。

## 签名

- `astro.config.js`、`astro.config.mjs` 或 `astro.config.ts` 存在
- `package.json` 包含 `astro` 依赖

## 启动命令

标准：

```bash
npm run dev
```

`package.json` 中的 `dev` 脚本通常包装 `astro dev`。也可以使用以下命令（请阅读 `package.json` 脚本以确认项目使用哪一个）：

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

## 端口

默认：`4321`。Astro 会尊重 `--port <port>` 以及 `astro.config.*` 中的 `server.port` 字段。覆盖规则遵循 `references/dev-server-detection.md` 中的级联。

## 模拟生成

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

将解析得到的包管理器（`npm` / `pnpm` / `yarn` / `bun`）和端口替换进去。

## 常见陷阱

- **SSR 与 SSG：** `astro dev` 在两种输出模式下运行方式相同；差异仅在构建时才重要。Polish 无需区分。
- **Astro 配置优先于 Vite 配置：** Astro 在底层使用 Vite，但自带配置文件。当同时存在 `astro.config.*` 和 `vite.config.*` 时，`astro` 类型优先于 `vite`。这很少见——Astro 项目通常没有单独的 Vite 配置文件。
- **开发工具栏（Astro 4+）：** Astro 4+ 包含一个开发工具栏，在浏览器中添加覆盖 UI。它不影响端口绑定或 URL 路由——Polish 可以忽略。
