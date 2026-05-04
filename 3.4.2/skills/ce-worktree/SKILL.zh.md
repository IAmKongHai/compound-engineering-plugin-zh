---
name: ce-worktree
description: 创建一个隔离的 git 工作树，用于并行功能开发或 PR 审核。适用于开始不应干扰当前检出的工作，或当 `ce-work` 或 `ce-code-review` 提供工作树选项时。
---

# 工作树创建

在 `.worktrees/<branch>` 下创建工作树，并执行 `git worktree add` 单独无法处理的分支特定设置：

- 复制 `.env`、`.env.local`、`.env.test` 等文件自主仓库（跳过 `.env.example`）
- 信任 `mise`/`direnv` 配置，并采用分支感知安全规则，避免审查分支自动授予对不受信任 `.envrc` 内容的信任
- 如果尚未忽略，则将 `.worktrees` 添加到 `.gitignore`
- 不修改主仓库检出——`from-branch` 被获取，而非检出

## 创建工作树

```bash
bash scripts/worktree-manager.sh create <branch-name> [from-branch]
```

默认值：

- `from-branch` 默认是远程的默认分支（如果无法解析则为 `main`）
- 新分支在 `origin/<from-branch>` 上创建（如果远程不可用则使用本地引用）

示例：

```bash
bash scripts/worktree-manager.sh create feat/login
bash scripts/worktree-manager.sh create fix/email-validation develop
```

创建后，使用 `cd .worktrees/<branch-name>` 切换到工作树。

## 其他工作树操作

直接使用 `git` — 不需要包装器，也不提供包装器：

```bash
git worktree list                          # list worktrees
git worktree remove .worktrees/<branch>    # remove a worktree
cd .worktrees/<branch>                     # switch to a worktree
cd "$(git rev-parse --show-toplevel)"      # return to main checkout
```

若要将 `.env*` 文件复制到未包含它们的现有工作树，请在主仓库中运行此命令（不要在工作树内部运行，因为分支名称常包含斜杠，例如 `feat/login`）：

```bash
cp .env* .worktrees/<branch>/
```

## 开发工具信任行为

当存在 mise 或 direnv 配置时，脚本尝试信任它们，以避免钩子和脚本因交互式提示而阻塞。信任基于参考分支进行基线检查：

- **受信任的基础分支** (`main`、`develop`、`dev`、`trunk`、`staging`、`release/*`)：新工作树的配置与该分支比较；未更改的配置将自动信任。允许执行 `direnv allow`。
- **其他分支**（功能分支、PR 审核分支）：配置与默认分支比较；无论如何都跳过 `direnv allow`，因为 `.envrc` 可能会引用 direnv 未验证的文件。

修改过的配置永不自动信任。脚本会打印手动信任命令，供审核后执行。

## 何时创建工作树

在以下情况下创建工作树：

- 在审查 PR 时保持主检出不受其他工作的干扰
- 并行运行多个功能而不产生分支切换开销
- 保持默认分支不处于进行中的状态

不要为可以在主检出分支上完成的单一任务创建工作树。

## 集成

`ce-work` 和 `ce-code-review` 将此功能作为选项提供。当用户在这些流程中选择“worktree”时，调用 `bash scripts/worktree-manager.sh create <branch>`，并使用从工作描述派生的有意义分支名称（例如 `feat/crowd-sniff`、`fix/email-validation`）。避免使用诸如 `worktree-jolly-beaming-raven` 之类的自动生成名称，以免掩盖工作内容。

## 故障排除

**“Worktree already exists”**：路径已被占用。可以切换到它（`cd .worktrees/<branch>`）或在重新创建前删除它（`git worktree remove .worktrees/<branch>`）。

**“Cannot remove worktree: it is the current worktree”**：先 `cd` 出工作树，然后执行 `git worktree remove`。

**“Dev tool trust was skipped”**：脚本会打印手动命令。检查配置差异（`git diff <base-ref> -- .envrc`），然后在工作树目录中执行打印的命令。
