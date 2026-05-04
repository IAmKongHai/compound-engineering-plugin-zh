# Next.js 开发服务器配方（自动检测回退）

当 `detect-project-type.sh` 返回 `next` 并且没有 `.claude/launch.json` 可供参考时加载。

## 签名

- `next.config.js`、`next.config.mjs`、`next.config.ts` 或 `next.config.cjs` 存在
- `package.json` 包含 `next` 依赖

## 启动命令

标准：

```bash
npm run dev
```

同样有效（阅读 `package.json` 脚本以确认项目使用的是哪一个）：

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

默认：`3000`。Next.js 支持 `-p <port>` / `--port <port>` 以及 `PORT` 环境变量。覆盖规则遵循 `references/dev-server-detection.md` 中的级联。

## Turbopack

Next.js 14+ 支持 `--turbo`（15+ 版本默认开启）。如果 `package.json` 中的 `dev` 脚本包含 `--turbo`，请保留它。Turbopack 更改了重新加载行为，但不影响端口或 URL 约定。

## 模拟生成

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

将解析得到的包管理器（`npm` / `pnpm` / `yarn` / `bun`）和端口替换进去。

## 常见陷阱

- **App Router 与 Pages Router：** 开发服务器行为相同；Polish 不关心。检查表生成（单元 5）会关心——`app/` 与 `pages/` 中的页面是不同的表面。
- **Monorepo 根目录：** 在 pnpm/Turborepo 单体仓库中，根目录执行 `npm run dev` 通常会向多个包扩展。用户应在 `.claude/launch.json` 中设置 `cwd` 为具体的 Next 应用（`cwd: "apps/web"`）。
- **环境变量加载：** `.env.local` 会被 Next 自动加载；Polish 不需要导出它。
