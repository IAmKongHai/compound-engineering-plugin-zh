# Nuxt dev-server 配方（自动检测回退）

当 `detect-project-type.sh` 返回 `nuxt` 并且没有 `.claude/launch.json` 可供查询时加载。

## Signature

- 存在 `nuxt.config.js`、`nuxt.config.mjs` 或 `nuxt.config.ts`
- `package.json` 包含 `nuxt` 依赖

## Start command

标准：

```bash
npm run dev
```

也有效（阅读 `package.json` 脚本以确认项目使用的命令）：

```bash
pnpm dev
yarn dev
bun run dev
```

优先使用锁文件指示的包管理器：

- `pnpm-lock.yaml` -> `pnpm dev`
- `yarn.lock` -> `yarn dev`
- `bun.lock` / `bun.lockb` -> `bun run dev`
- `package-lock.json` 或无 -> `npm run dev`

## Port

默认：`3000`。Nuxt 支持 `--port <port>` 和 `PORT` 环境变量。覆盖规则遵循 `references/dev-server-detection.md` 中的级联。

## Stub generation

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

替换为解析出的包管理器（`npm` / `pnpm` / `yarn` / `bun`）和端口。

## Common gotchas

- **Nitro 服务器引擎**：Nitro（Nuxt 的服务器引擎）在 Nuxt 后面添加了自己的开发服务器；Polish 只关心 Nuxt 端口。不要单独探测 Nitro 内部端口。
- **端口自动递增**：如果 3000 已被占用，Nuxt 会自动递增端口（与 Next.js 不同，Next.js 会报错）。Polish 的 kill-by-port 步骤在启动前回收端口，因此自动递增行为在实践中不会导致问题。
- **Nuxt 3 与 Nuxt 2**：Nuxt 3 使用 `nuxt.config.ts`，Nuxt 2 使用 `nuxt.config.js`——两者都通过签名检查检测。dev-server 命令和端口默认值在两个版本中相同。
