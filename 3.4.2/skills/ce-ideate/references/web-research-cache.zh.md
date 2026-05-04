# 网络研究缓存 (V15)

在检查 V15 缓存后派发 `web-researcher` 或在派发后将新研究追加到缓存时，请阅读此文档。此处的行为是有条件的——大多数调用要么命中缓存，要么写入一次后继续。

## Cache file shape

```json
[
  {
    "key": {
      "mode": "repo|elsewhere-software|elsewhere-non-software",
      "focus_hint_normalized": "<lowercase, whitespace-collapsed focus hint or empty string>",
      "topic_surface_hash": "<short hash of the user-supplied topic surface>"
    },
    "result": "<web-researcher output as plain text>",
    "ts": "<iso8601>"
  }
]
```

## Reuse check

在派发 `web-researcher` 之前，在 bash 中解析 scratch 根目录（即 `<scratch-dir>` 的父目录），并列出同级 run-id 目录——同一会话内的细化循环可以合法地按主题而非 run-id 重用另一运行的缓存：

```bash
SCRATCH_ROOT="/tmp/compound-engineering/ce-ideate"
find "$SCRATCH_ROOT" -maxdepth 2 -name 'web-research-cache.json' -type f 2>/dev/null
```

`find` 在没有缓存文件时返回 0 并输出为空，因此首次运行不会中止重用检查步骤。

读取每个匹配文件。如果任何条目的 `key` 与当前派发匹配（完全相同的模式变体——`repo`、`elsewhere-software` 或 `elsewhere-non-software`——以及相同的大小写不敏感归一化 focus hint 和相同的 topic surface hash），则跳过派发并将缓存的 `result` 传递给合并的基础摘要。模式变体必须完全匹配：`elsewhere-software` 和 `elsewhere-non-software` 是不同的域，不能交叉重用。在摘要中注明：“正在重用本会话的先前网络研究——请使用 're-research' 进行刷新。”

在 `re-research` 覆盖时，删除匹配条目并重新派发。

## Append after fresh dispatch

在一次新的派发后，将新结果追加到当前运行的缓存文件 `<scratch-dir>/web-research-cache.json`，使用 Phase 1 中的绝对路径（如有需要，创建目录和文件）。会话中的下一次调用可以通过上述 `find` 列表重用它。

## Topic surface hash

主题表面是用户提供的内容，网络研究基于此：

- **Elsewhere 模式（`elsewhere-software`、`elsewhere-non-software`）：** 用户的主题提示加上任何 Phase 0.4 intake 回答（代理正在研究的实际主题）。这两个子模式分别键入——同一主题哈希在软件和非软件之间重新分类必须强制重新派发，因为研究领域不同。
- **Repo 模式：** focus hint 加上一个稳定的仓库辨别符。这在 focus 为空时保持缓存键有意义——同一仓库中的两个裸提示调用合法共享研究，但键仍能区分仓库。由于每个仓库的运行缓存文件现在都位于共享的 OS-temp 根目录下，像 `app` 或 `frontend` 这样的裸基名会在不相关的仓库之间冲突。使用以下回退链解析辨别符并对结果进行哈希（sha256 的前 8 个十六进制字符足够）：

1. `git remote get-url origin` — 在机器之间稳定，对同一远程的协作者正确。
2. `git rev-parse --show-toplevel` — 绝对仓库路径；机器本地但在 git 检出中始终可用。
3. 当前工作目录的绝对路径 — 当不在 git 仓库时的最后手段。

在哈希之前进行规范化：小写，压缩空白。（仓库辨别符哈希是从原始命令输出计算的；仅 focus hint 和主题文本被规范化。）

## Degradation

如果在当前平台上跨调用无法访问缓存文件（文件系统隔离、沙箱、短暂工作目录等），则降级为“无重用，每次派发”。在合并的基础摘要中说明此限制，并在不重用的情况下继续，而不是发明平台可能不存在的功能。
