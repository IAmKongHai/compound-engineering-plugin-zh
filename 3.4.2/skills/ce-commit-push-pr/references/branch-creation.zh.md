# 从默认分支创建分支

当步骤 4 在默认分支上触发时，本地 `<base>`（例如本地 `main`）作为起点是不可靠的。导致这种情况的有两种失败模式：

- **Stale-base contamination.** 另一个代理会话、工作树或后台进程可能已将本地 `<base>` 推进到 `origin/<base>` 之后，包含与此工作无关的提交。直接从本地 HEAD 分支会将这些提交带入新的功能分支以及最终的 PR。
- **Forgot-to-branch.** 用户在本地 `<base>` 上编写了真正的提交，意图将其放入功能分支。从 `origin/<base>` 分支会悄悄丢弃这些提交。

仅凭本地 git 状态无法区分这两种情况——未推送的提交看起来相同。作者邮箱在多会话设置中不可靠，因为每个会话共享 `user.email`。因此，当存在未推送的提交时，技能会将此选择呈现给用户。

## 决策流程

按顺序执行步骤。每个步骤的结果决定是否继续执行下一个步骤。

### 1. Fetch fresh remote base

```bash
git fetch --no-tags origin <base>
```

- **Fetch succeeds:** 继续执行步骤 2。
- **Fetch fails:** 跳到本文件底部的“Fetch failure fallback”。

### 2. Check for unpushed local commits on `<base>`

```bash
git log origin/<base>..HEAD --oneline
```

- **Empty output:** 没有未推送的提交 — 使用 `BASE_REF=origin/<base>` 继续执行步骤 3。
- **Non-empty output:** 本地 `<base>` 上存在未推送的提交。向用户展示提交列表并询问（按平台的阻塞式提问工具 — 参见 `SKILL.md` 顶部的“Asking the user”约定）：

> "本地 `<base>` 有 N 个未推送的提交未包含在 `origin/<base>` 中。将它们带到新的功能分支，还是保留在本地 `<base>` 上？"

两种选项：

- **Carry forward**（意图：“我忘记先分支”） — 设置 `BASE_REF=HEAD`。新分支从当前本地 HEAD 开始，保留这些提交。
- **Leave on `<base>`**（意图：“来自另一会话的 stale-base 污染”） — 设置 `BASE_REF=origin/<base>`。新分支干净地开始；这些提交保留在本地 `<base>` 上，供用户单独处理。

如果阻塞工具不可用且必须回退到聊天，默认仅在用户回复后才 **保留在 `<base>`** — 永远不要默默进行。将外部提交带入 PR 是比再次询问更糟糕的失败。

### 3. Create the feature branch

```bash
git checkout -b <branch-name> "$BASE_REF"
```

- **Checkout succeeds:** 分支已创建，继续执行 `SKILL.md` 中的步骤 4.2。
- **Checkout fails because uncommitted changes would be overwritten:** 本地 `<base>` 与 `origin/<base>` 在用户也编辑过的文件上产生分歧。使用 stash、重试、弹出：

  ```bash
  git stash push -u -m "ce-commit-push-pr: pre-branch <branch-name>"
  git checkout -b <branch-name> "$BASE_REF"
  git stash pop
  ```

  如果 `git stash pop` 报告冲突（极少出现同文件冲突的情况），将冲突输出和 stash 引用展示给用户，以便他们手动解决。不要尝试自动解决。

  注意：此 stash-retry-pop 适用于 `BASE_REF` 为 `HEAD` 或 `origin/<base>` 的情况。在 `HEAD` 情况下，覆盖冲突不太可能（索引已在 HEAD），但相同的恢复序列仍然安全。

## Fetch failure fallback

如果 `git fetch --no-tags origin <base>` 失败（网络、身份验证、无远程），技能无法验证基准的新鲜度或远程检测未推送的提交。回退到：

```bash
git checkout -b <branch-name>
```

这将从当前本地 HEAD 分支。请在用户面向的摘要中注明基准的新鲜度未被验证。不要尝试未推送提交检查 — 在没有新的 `origin/<base>` 的情况下，答案不可靠。
