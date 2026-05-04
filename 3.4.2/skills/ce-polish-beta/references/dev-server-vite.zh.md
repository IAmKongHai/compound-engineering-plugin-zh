# Vite dev-server 配方（自动检测回退）

在 `detect-project-type.sh` 返回 `vite` 并且没有 `.claude/launch.json` 可供查询时加载。

## 签名

- `vite.config.js`、`vite.config.ts`、`vite.config.mjs` 或 `vite.config.cjs` 存在

## 启动命令

标准：

```bash
npm run dev
```

`package.json` 中的 `dev` 脚本通常直接包装 `vite`。优先使用锁文件所指示的包管理器（参见 Next.js 配方中的锁文件 → 命令映射）。

## 端口

默认：`5173`。Vite 支持 `--port <n>` 和 `VITE_PORT` 环境变量。`references/dev-server-detection.md` 中的级联会从 `package.json` 脚本获取 `--port`，并从 `.env*` 获取 `PORT`。

Vite 的 `--strictPort` 标志会导致开发服务器在请求端口已被占用时失败，而不是自动递增到下一个可用端口。Polish 的 kill-by-port 步骤会在启动前回收端口，因此 `strictPort` 在实践中并不是问题——但如果用户禁用了端口回收并运行多个 Vite 实例，除非在 `vite.config.ts` 中设置 `strictPort: true`，否则会看到端口自动递增。

## 主机绑定

Vite 默认绑定到 `127.0.0.1`。对于在 devcontainer 或 WSL 内运行的 Polish，用户可能需要在 `runtimeArgs` 中添加 `--host 0.0.0.0`。如果相关，清单可以记录此项。

## 模拟生成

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

## 常见陷阱

- **HMR websocket 端口：** Vite 的 HMR 默认使用一个单独的 websocket，继承 dev-server 端口。如果项目在 `vite.config.ts` 中固定了 `server.hmr.port`，Polish 对 dev-server 端口的可达性探测仍然有效，但嵌入式浏览器可能需要额外配置才能访问 HMR。

- **基于 Vite 的框架：** SvelteKit、SolidStart、Qwik City 和 Astro 都使用 Vite，但添加了自己的 dev 脚本。`vite` 签名会捕获它们，`npm run dev` 是所有框架的正确命令。不同的默认端口适用（SvelteKit：5173，Astro：4321，Qwik：5173）——依赖级联从 `package.json` 或 `.env` 获取实际端口。
