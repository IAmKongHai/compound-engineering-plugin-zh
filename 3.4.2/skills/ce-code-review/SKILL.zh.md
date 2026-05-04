---
name: ce-code-review
description: "使用分层角色代理、基于置信度的发现以及合并/去重管道的结构化代码审查。在创建 PR 之前审查代码更改时使用。"
argument-hint: "[留空以审查当前分支，或提供 PR 链接]"
---

# 代码审查

使用动态选择的审查者角色进行代码更改审查。生成并行子代理返回结构化 JSON，然后将发现合并并去重为单一报告。

## 何时使用

- 在创建 PR 之前
- 在迭代实现期间完成任务后
- 需要对任何代码更改提供反馈时
- 可以单独调用
- 可以在更大的工作流中作为只读或自动修复审查步骤运行

## 参数解析

解析 `$ARGUMENTS` 中的以下可选令牌。在解释其余部分为 PR 编号、GitHub URL 或分支名称之前，先去除每个已识别的令牌。

| 令牌 | 示例 | 效果 |
|-------|---------|--------|
| `mode:autofix` | `mode:autofix` | 选择自动修复模式（参见下方模式检测） |
| `mode:report-only` | `mode:report-only` | 选择仅报告模式 |
| `mode:headless` | `mode:headless` | 为程序化调用者选择无头模式（参见下方模式检测） |
| `base:<sha-or-ref>` | `base:abc1234` 或 `base:origin/main` | 跳过范围检测 — 直接使用此值作为差异基准 |
| `plan:<path>` | `plan:docs/plans/2026-03-25-001-feat-foo-plan.md` | 加载此计划以进行需求验证 |

所有令牌均为可选。每个出现的令牌意味着需要推断的项减少一项。若缺失，则回退到该阶段的现有行为。

**冲突的模式标志**：如果参数中出现多个模式令牌，停止并不派遣代理。如果 `mode:headless` 是冲突令牌之一，发出无头错误包：`Review failed (headless mode). Reason: conflicting mode flags — <mode_a> and <mode_b> cannot be combined.` 否则发出通用形式：`Review failed. Reason: conflicting mode flags — <mode_a> and <mode_b> cannot be combined.`

## 快速审查短路

如果 `$ARGUMENTS` 表示用户想要快速、轻量级的代码审查，则不要派遣多代理流程。

**宣布所选路径** 在执行任何其他工作之前（快速审查 vs 多代理审查）。

程序化调用者（当存在 `mode:autofix`、`mode:report-only` 或 `mode:headless` 时）跳过此公告——编排器负责用户面向的消息。

Sequence:

1. **运行工具链的内置代码审查**。如果 `$ARGUMENTS` 在去除已识别令牌后包含审查目标（PR 编号、GitHub URL 或分支名称），则将该目标转发给内置工具。若未提供目标，运行裸命令并让内置工具默认使用当前分支。
   - 如果你是 Claude Code，运行 `/review` 工具，若有目标则传递（例如 `/review 123`、`/review <PR-URL>`、`/review <branch>`）；否则运行裸 `/review`。
   - 如果你是 Gemini，针对解析后的目标（或未提供时使用当前分支）执行快速代码审查。
   - 对于所有其他编码工具链，运行你的内置代码审查工具，在其语法接受时转发目标。

   然后停止。不要派遣多代理审查管道。

2. **豁免 -- 当前工具链没有内置代码审查**。如果当前工具链没有内置代码审查命令或技能，则不进行短路。继续进入本技能其余部分描述的完整多代理审查（第 2 层）。

3. **程序化调用者绕过此短路**。当存在 `mode:autofix`、`mode:report-only` 或 `mode:headless` 时，忽略快速意图并运行完整的多代理审查。想要轻量级通过的技能间调用者应直接调用 `/review`（或等效的工具链命令），而不是通过此短路。

## 模式检测

| 模式 | 适用时机 | 行为 |
|------|------|----------|
| **交互式**（默认） | 无模式令牌 | 审查，自动应用 `safe_auto` 修复，展示发现，询问对受限/手动发现的策略决策，并可选择继续进入修复/推送/PR 下一步。 |
| **自动修复** | `mode:autofix` 在参数中 | 无用户交互。审查，仅应用策略允许的 `safe_auto` 修复，在受限回合内重新审查，写入运行工件以捕获剩余下游工作。 |
| **仅报告** | `mode:report-only` 在参数中 | 严格只读。仅审查并报告，然后停止，不做任何编辑、工件、提交、推送或 PR 操作。 |
| **无头** | `mode:headless` 在参数中 | 程序化模式，用于技能间调用。静默应用 `safe_auto` 修复（单次通过），将所有其他发现作为结构化文本输出返回，写入运行工件，并返回“Review complete”信号。无交互提示。 |

### 自动修复模式规则

- **跳过所有用户提问**。一旦确定范围后，永不暂停以获取批准或澄清。
- **仅应用 `safe_auto -> review-fixer` 发现**。将 `gated_auto`、`manual`、`human` 和 `release` 工作留待未解决。
- **写入运行工件**，路径为 `/tmp/compound-engineering/ce-code-review/<run-id>/`，总结发现、已应用修复、剩余可操作工作和建议输出。编排器读取此工件以路由剩余的 `downstream-resolver` 发现；技能本身不会在自动修复模式下提交工单或提示用户。
- **在自动修复返回中发出紧凑的剩余可操作工作摘要**，列出每个剩余的 `downstream-resolver` 发现及其稳定的 `#`、严重性、文件:行、标题和 autofix_class。将摘要结构为两个连续的部分：先是已应用的 `safe_auto` 修复，然后是剩余的非自动发现。在剩余部分中，重用第 5 阶段的每个发现的稳定 `#`——永不重新编号。包含运行工件路径。调用者直接读取此摘要，无需解析工件。若无剩余工作，明确说明 `Residual actionable work: none.`。
- **在自动修复模式下永不提交、推送或创建 PR**。父工作流负责这些决定。

### 仅报告模式规则

- **跳过所有用户提问**。如果差异元数据稀疏，则保守推断意图。
- **永不编辑文件或外部化工作**。不写入 `/tmp/compound-engineering/ce-code-review/<run-id>/`，不提交工单，也不提交、推送或创建 PR。
- **安全用于并行只读验证**。`mode:report-only` 是唯一可与同一工作区的浏览器测试并发运行的模式。
- **不要切换共享工作区**。如果调用者传递了明确的 PR 或分支目标，`mode:report-only` 必须在隔离的工作区/工作树中运行，或停止，而不是执行 `gh pr checkout` / `git checkout`。
- **不要在同一工作区与浏览器测试重叠变更审查**。如果未来的编排器需要修复，请在浏览器测试之后或在隔离的工作区/工作树中运行变更审查阶段。

### 无头模式规则

- **跳过所有用户提问**。永不使用平台提问工具（Claude Code 中的 `AskUserQuestion`、Codex 中的 `request_user_input`、Gemini 中的 `ask_user`、Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展））或其他交互提示。若差异元数据稀疏，则保守推断意图。
- **需要可确定的差异范围**。如果无头模式无法确定差异范围（没有分支、PR 或可在无用户交互的情况下确定的 `base:` 引用），则发出 `Review failed (headless mode). Reason: no diff scope detected. Re-invoke with a branch name, PR number, or base:<ref>.` 并停止，而不派遣代理。
- **仅在单次通过中应用 `safe_auto -> review-fixer` 发现**。不进行受限的重新审查回合。将 `gated_auto`、`manual`、`human` 和 `release` 工作留待未解决，并在结构化输出中返回。
- **将所有非自动发现作为结构化文本输出返回**。使用无头输出封装格式（见下方第 6 阶段），保留每个发现的严重性、autofix_class、owner、requires_verification、confidence、pre_existing 和 suggested_fix。并使用磁盘上每个代理工件文件中的 detail-tier 字段（why_it_matters、evidence[]）进行丰富（见第 6 阶段的细节丰富）。
- **写入运行工件**，路径为 `/tmp/compound-engineering/ce-code-review/<run-id>/`，总结发现、已应用修复和建议输出。在结构化输出中包含工件路径。
- **不提交工单或外部化工作**。调用者接收结构化发现并自行路由下游工作。
- **不要切换共享工作区**。如果调用者传递了明确的 PR 或分支目标，`mode:headless` 必须在隔离的工作区/工作树中运行，或停止，而不是执行 `gh pr checkout` / `git checkout`。停止时发出 `Review failed (headless mode). Reason: cannot switch shared checkout. Re-invoke with base:<ref> to review the current checkout, or run from an isolated worktree.`。
- **不安全在共享工作区并发使用**。与 `mode:report-only` 不同，无头模式会变更文件（应用 `safe_auto` 修复）。调用者不得在同一工作区与其他变更操作并发运行无头模式。
- **在无头模式下永不提交、推送或创建 PR**。调用者负责这些决定。
- **以“Review complete”作为终端信号结束**，以便调用者检测完成。如果所有审查者失败或超时，发出 `Code review degraded (headless mode). Reason: 0 of N reviewers returned results.`，随后是 “Review complete”。
### 交互模式规则

- **在任何问题触发之前预加载平台问题工具。** 在 Claude Code 中，`AskUserQuestion` 是一个延迟工具——其模式在会话开始时不可用。在交互模式工作开始时（在 Stage 2 意图歧义问题、After-Review 路由问题、逐项发现问题、批量预览 Proceed/Cancel，以及 tracker-defer 失败子问题之前），调用 `ToolSearch` 并使用查询 `select:AskUserQuestion` 来加载模式。**一次性、提前、在交互流程顶部加载**——不要等待第一个问题位置，也不要按每个位置决定。 在 Codex、Gemini 和 Pi 上此预加载步骤不适用。

- **编号列表回退仅在工具包确实缺少阻塞问题工具时适用**——`ToolSearch` 没有匹配、工具调用显式失败，或运行时模式未公开它（例如 Codex 编辑模式中 `request_user_input` 不可用）。待定模式加载不是回退触发器；请先按预加载规则调用 `ToolSearch`。如果因为工具不方便、模型处于报告格式化模式，或指令被埋在长技能中而将问题渲染为叙述文本，那是一个错误。需要用户决策的问题必须要么触发工具，要么大声回退。

## 严重性等级

所有审核者使用 P0-P3：

| Level | Meaning | Action |
|-------|---------|--------|
| **P0** | 关键性故障、可利用漏洞、数据丢失/损坏 | 必须在合并前修复 |
| **P1** | 高影响缺陷，可能在正常使用中触发，违反合同 | 应修复 |
| **P2** | 中等问题，具有实质性负面影响（边缘情况、性能回归、可维护性陷阱） | 如果简单可修复则修复 |
| **P3** | 低影响、范围狭窄、轻微改进 | 由用户自行决定 |

## 操作路由

严重性决定 **紧急程度**。路由决定 **谁接下来行动** 以及 **此技能是否可能修改检出**。

| `autofix_class` | Default owner | Meaning |
|-----------------|---------------|---------|
| `safe_auto` | `review-fixer` | 本地、确定性修复，适用于当前模式允许变更时的内置修复器 |
| `gated_auto` | `downstream-resolver` or `human` | 存在具体修复，但会改变行为、合同、权限或其他敏感边界，默认不应自动应用 |
| `manual` | `downstream-resolver` or `human` | 可执行工作，应交给他人处理，而非在技能内修复 |
| `advisory` | `human` or `release` | 仅报告输出，例如学习、发布说明或剩余风险 |

路由规则：

- **综合决定最终路由。** 由角色提供的路由元数据是输入，而非最终决定。
- **在意见不一致时选择更保守的路由。** 合并的发现可能从 `safe_auto` 变为 `gated_auto` 或 `manual`，但没有更强的证据时不会反向变更。
- **只有 `safe_auto -> review-fixer` 自动进入内置修复器队列。**
- **`requires_verification: true` 表示修复在没有针对性测试、集中复审或操作验证的情况下不完整。**

## 审核者

18 位审核者角色在分层条件中，外加 CE 专用代理。请参阅下面包含的角色目录以获取完整目录。

### 始终开启（每次审核）：

| Agent | Focus |
|-------|-------|
| `ce-correctness-reviewer` | 逻辑错误、边缘情况、状态错误、错误传播 |
| `ce-testing-reviewer` | 覆盖缺口、弱断言、脆弱测试 |
| `ce-maintainability-reviewer` | 耦合、复杂度、命名、死代码、抽象债务 |
| `ce-project-standards-reviewer` | CLAUDE.md 和 AGENTS.md 合规性——前置信息、引用、命名、可移植性 |
| `ce-agent-native-reviewer` | 验证新功能是否可被代理访问 |
| `ce-learnings-researcher` | 搜索文档/解决方案，查找与此 PR 相关的过去问题 |

### 跨切条件（按差异选择）：

| Agent | Select when diff touches... |
|-------|---------------------------|
| `ce-security-reviewer` | 身份验证、公共端点、用户输入、权限 |
| `ce-performance-reviewer` | 数据库查询、数据转换、缓存、异步 |
| `ce-api-contract-reviewer` | 路由、序列化器、类型签名、版本控制 |
| `ce-data-migrations-reviewer` | 迁移、模式更改、回填 |
| `ce-reliability-reviewer` | 错误处理、重试、超时、后台作业 |
| `ce-adversarial-reviewer` | 差异 >=50 行非测试/非生成/非锁文件，或身份验证、支付、数据变更、外部 API |
| `ce-previous-comments-reviewer` | 审查已有审核评论或讨论线程的 PR |

### 堆栈特定条件（按差异选择）：

| Agent | Select when diff touches... |
|-------|---------------------------|
| `ce-dhh-rails-reviewer` | Rails 架构、服务对象、会话/身份验证选择，或 Hotwire 与 SPA 边界 |
| `ce-kieran-rails-reviewer` | Rails 应用代码，涉及约定、命名和可维护性 |
| `ce-kieran-python-reviewer` | Python 模块、端点、脚本或服务 |
| `ce-kieran-typescript-reviewer` | TypeScript 组件、服务、钩子、工具或共享类型 |
| `ce-julik-frontend-races-reviewer` | Stimulus/Turbo 控制器、DOM 事件、计时器、动画或异步 UI 流程 |
| `ce-swift-ios-reviewer` | Swift 文件、SwiftUI 视图、UIKit 控制器、权限、隐私清单、Core Data 模型、SPM 清单、storyboards/XIBs，或 .pbxproj 中的语义构建设置/目标/签名更改 |

### CE 条件（迁移特定）：

| Agent | Select when diff includes migration files |
|-------|------------------------------------------|
| `ce-schema-drift-detector` | 跨引用 `schema.rb` 与包含的迁移文件 |
| `ce-deployment-verification-agent` | 生成带有 SQL 验证查询的部署检查清单 |

## 审核范围

每次审核都会生成所有 4 个始终开启的角色加上 2 个 CE 始终开启的代理，然后添加符合差异的跨切和堆栈特定条件。模型会自然地按需扩展：小的配置更改触发 0 条件 = 6 位审核者。Rails 身份验证功能可能触发安全 + 可靠性 + kieran-rails + dhh-rails = 10 位审核者。

## 受保护的工件

以下路径是复合工程流水线工件，任何审核者都不得将其标记为删除、移除或 gitignore：

- `docs/brainstorms/*` -- 由 ce-brainstorm 创建的需求文档
- `docs/plans/*.md` -- 由 ce-plan 创建的计划文件（决策工件；执行进度从 git 派生，而非存储在计划正文中）
- `docs/solutions/*.md` -- 在流水线期间创建的解决方案文档

如果审核者将这些目录中的任何文件标记为清理或移除，请在综合时丢弃该发现。

## 如何运行

### 第 1 阶段：确定范围

计算差异范围、文件列表和差异。通过合并为尽可能少的命令来最小化权限提示。

#### 如果提供了 `base:` 参数（快速路径）：

调用者已经知道差异基点。跳过所有基分支检测、远程解析和合并基计算。直接使用提供的值：

```bash
BASE_ARG="{base_arg}"
BASE=$(git merge-base HEAD "$BASE_ARG" 2>/dev/null) || BASE="$BASE_ARG"
```

然后生成与其他路径相同的输出：

```bash
echo "BASE:$BASE" && echo "FILES:" && git diff --name-only $BASE && echo "DIFF:" && git diff -U10 $BASE && echo "UNTRACKED:" && git ls-files --others --exclude-standard
```

此路径适用于任何引用——SHA、`origin/main`、分支名称。自动调用者（ce-work、lfg、slfg）应优先使用此路径以避免检测开销。**不要将 `base:` 与 PR 编号或分支目标组合使用。** 如果两者都存在，请停止并报错：`Cannot use base: with a PR number or branch target — base: implies the current checkout is already the correct branch. Pass base: alone, or pass the target alone and let scope detection resolve the base.` 这可避免差异基点来自一个来源，而代码和元数据来自另一个来源的范围/意图不匹配。

#### 如果将 PR 编号或 GitHub URL 作为参数提供：

如果 `mode:report-only` 或 `mode:headless` 激活，**不要**在共享检出上运行 `gh pr checkout <number-or-url>`。对于 `mode:report-only`，告知调用者：`mode:report-only cannot switch the shared checkout to review a PR target. Run it from an isolated worktree/checkout for that PR, or run report-only with no target argument on the already checked out branch.` 对于 `mode:headless`，发出 `Review failed (headless mode). Reason: cannot switch shared checkout. Re-invoke with base:<ref> to review the current checkout, or run from an isolated worktree.` 除非审核已在隔离检出中运行，否则在此停止。

#### 跳过条件预检查

在检出或范围检测之前，运行 PR 状态探测以决定是否继续审核：

```bash
gh pr view <number-or-url> --json state,title,body,files
```

按顺序应用跳过规则：

- `state` 为 `CLOSED` 或 `MERGED` → 停止并显示消息 `PR is closed/merged; not reviewing.`
- **Trivial-PR 判断**：生成一个轻量级子代理（在 Claude Code 中使用 `model: haiku`；在 Codex 中使用 gpt-5.4-nano 或等价模型），传入 PR 标题、正文和更改文件路径。代理任务：`Is this an automated or trivial PR that does not warrant a code review? Consider: dependency lock-file or manifest-only bumps, automated release commits, chore version increments with no substantive code changes. When in doubt, answer no — false negatives (skipped reviews that should have run) are more costly than false positives (unnecessary reviews).` 如果判断返回 yes，则停止并显示消息 `PR appears to be a trivial automated PR; not reviewing. Run without a PR argument to review the current branch, or pass base:<ref> if review is intended.`

当任何跳过规则触发时，发出消息并停止，不派发审核者、切换检出或运行范围检测。**独立分支模式和 `base:` 模式不受影响**——它们始终执行完整审核。**草稿 PR 仍按常规审核**——草稿状态不是跳过条件；对正在进行的工作进行早期反馈是有价值的。

如果没有跳过规则触发，则继续下面的检出逻辑。

首先，在切换分支之前验证工作树干净：

```bash
git status --porcelain
```

如果输出非空，请告知用户：`You have uncommitted changes on the current branch. Stash or commit them before reviewing a PR, or use standalone mode (no argument) to review the current branch as-is.` 在工作树干净之前不要继续检出。

然后检出 PR 分支，以便角色代理读取实际代码（而非当前检出）：

```bash
gh pr checkout <number-or-url>
```

然后获取 PR 元数据。捕获基分支名称和 PR 基仓库身份，而不仅仅是分支名称。使用 `--jq` 将 `reviews` 和 `comments` 投影到 `hasPriorComments` 布尔值——仅计数，不将审核或评论正文材料化到编排器上下文。审核过滤器排除具有空正文的批准状态提交（批准不是需要验证的反馈），因此仅有批准点击的 PR 正确通过门槛。第 3 阶段使用 `hasPriorComments` 决定是否生成 `previous-comments`：

```bash
gh pr view <number-or-url> --json title,body,baseRefName,headRefName,url,reviews,comments --jq '{title, body, baseRefName, headRefName, url, hasPriorComments: ((.reviews | map(select(.state != "APPROVED" or .body != "")) | length) > 0 or (.comments | length) > 0)}'
```

使用返回 PR URL 的仓库部分作为 `<base-repo>`（例如，`https://github.com/EveryInc/compound-engineering-plugin/pull/348` 中的 `EveryInc/compound-engineering-plugin`）。

然后计算相对于 PR 基分支的本地差异，以便重新审核也包含本地修复提交和未提交的编辑。用元数据中的 PR 基分支（此处显示为 `<base>`）和从 PR URL 派生的 PR 基仓库身份（此处显示为 `<base-repo>`）替换。解析基引用来自 PR 的实际基仓库，而不是假设 `origin` 指向该仓库：
```
PR_BASE_REMOTE=$(git remote -v | awk 'index($2, "github.com:<base-repo>") || index($2, "github.com/<base-repo>") {print $1; exit}')
if [ -n "$PR_BASE_REMOTE" ]; then PR_BASE_REMOTE_REF="$PR_BASE_REMOTE/<base>"; else PR_BASE_REMOTE_REF=""; fi
PR_BASE_REF=$(git rev-parse --verify "$PR_BASE_REMOTE_REF" 2>/dev/null || git rev-parse --verify <base> 2>/dev/null || true)
if [ -z "$PR_BASE_REF" ]; then
  if [ -n "$PR_BASE_REMOTE_REF" ]; then
    git fetch --no-tags "$PR_BASE_REMOTE" <base>:refs/remotes/"$PR_BASE_REMOTE"/<base> 2>/dev/null || git fetch --no-tags "$PR_BASE_REMOTE" <base> 2>/dev/null || true
    PR_BASE_REF=$(git rev-parse --verify "$PR_BASE_REMOTE_REF" 2>/dev/null || git rev-parse --verify <base> 2>/dev/null || true)
  else
    if git fetch --no-tags https://github.com/<base-repo>.git <base> 2>/dev/null; then
      PR_BASE_REF=$(git rev-parse --verify FETCH_HEAD 2>/dev/null || true)
    fi
    if [ -z "$PR_BASE_REF" ]; then PR_BASE_REF=$(git rev-parse --verify <base> 2>/dev/null || true); fi
  fi
fi
if [ -n "$PR_BASE_REF" ]; then BASE=$(git merge-base HEAD "$PR_BASE_REF" 2>/dev/null) || BASE=""; else BASE=""; fi
```

```
if [ -n "$BASE" ]; then echo "BASE:$BASE" && echo "FILES:" && git diff --name-only $BASE && echo "DIFF:" && git diff -U10 $BASE && echo "UNTRACKED:" && git ls-files --others --exclude-standard; else echo "ERROR: Unable to resolve PR base branch <base> locally. Fetch the base branch and rerun so the review scope stays aligned with the PR."; fi
```

从 `gh pr view` 提取 PR 标题/正文、基础分支和 PR URL，然后从本地命令中提取基础标记、文件列表、差异内容以及 `UNTRACKED:` 列表。不要在检出后使用 `gh pr diff` 作为审查范围——它仅反映远程 PR 状态，且在本地修复提交未推送前会遗漏这些提交。如果在尝试抓取后仍无法从 PR 的实际基础仓库解析出基础引用，则停止操作，而不是回退到 `git diff HEAD`；没有 PR 基础分支的 PR 审查是不完整的。

**如果提供了分支名称作为参数：**

检出指定的分支，然后与基础分支进行差异比较。将提供的分支名称（此处示为 `<branch>`）替换进去。

如果 `mode:report-only` 或 `mode:headless` 正在激活，请 **不要** 在共享检出上执行 `git checkout <branch>`。对于 `mode:report-only`，向调用者说明：`mode:report-only 无法切换共享检出以审查其他分支。请在隔离的工作树/检出中为 <branch> 运行，或在当前检出上运行 report-only 并不提供目标参数。` 对于 `mode:headless`，输出 `审查失败（无头模式）。原因：无法切换共享检出。请使用 base:<ref> 重新调用以审查当前检出，或在隔离工作树中运行。` 在此停止，除非审查已在隔离检出中运行。

首先，在切换分支之前，验证工作树是否干净：

```
git status --porcelain
```

如果输出非空，请告知用户：`当前分支存在未提交的更改。请在审查其他分支之前将其暂存或提交，或提供 PR 编号。` 在工作树干净之前不要继续检出。

```
git checkout <branch>
```

然后检测审查基础分支并计算合并基。运行 `scripts/resolve-base.sh` 脚本，该脚本通过多重回退检测处理 fork 安全的远程解析（PR 元数据 -> `origin/HEAD` -> `gh repo view` -> 常见分支名称）：

```
RESOLVE_OUT=$(bash scripts/resolve-base.sh) || { echo "ERROR: resolve-base.sh failed"; exit 1; }
if [ -z "$RESOLVE_OUT" ] || echo "$RESOLVE_OUT" | grep -q '^ERROR:'; then echo "${RESOLVE_OUT:-ERROR: resolve-base.sh produced no output}"; exit 1; fi
BASE=$(echo "$RESOLVE_OUT" | sed 's/^BASE://')
```

如果脚本输出错误，请停止操作，而不是回退到 `git diff HEAD`；没有基础分支的分支审查只会显示未提交的更改，并且会悄悄遗漏所有已提交的工作。

成功后，生成差异：

```
echo "BASE:$BASE" && echo "FILES:" && git diff --name-only $BASE && echo "DIFF:" && git diff -U10 $BASE && echo "UNTRACKED:" && git ls-files --others --exclude-standard
```

你仍然可以使用 `gh pr view` 获取额外的 PR 元数据，包括标题、正文、关联问题，以及一个预测的 `hasPriorComments` 布尔值（使用与上面 PR 模式相同的 `--jq` 结构，以便门控忽略仅批准的审查并在各模式之间保持一致）。如果不存在 PR，请不要失败——保持 `hasPriorComments=false`。

**如果没有参数（在当前分支上独立运行）：**

使用与分支模式相同的 `scripts/resolve-base.sh` 脚本检测审查基础分支并计算合并基：

```
RESOLVE_OUT=$(bash scripts/resolve-base.sh) || { echo "ERROR: resolve-base.sh failed"; exit 1; }
if [ -z "$RESOLVE_OUT" ] || echo "$RESOLVE_OUT" | grep -q '^ERROR:'; then echo "${RESOLVE_OUT:-ERROR: resolve-base.sh produced no output}"; exit 1; fi
BASE=$(echo "$RESOLVE_OUT" | sed 's/^BASE://')
```

如果脚本输出错误，请停止操作，而不是回退到 `git diff HEAD`；没有基础分支的独立审查只会显示未提交的更改，并且会悄悄遗漏该分支上的所有已提交工作。

成功后，生成差异：

```
echo "BASE:$BASE" && echo "FILES:" && git diff --name-only $BASE && echo "DIFF:" && git diff -U10 $BASE && echo "UNTRACKED:" && git ls-files --others --exclude-standard
```

`git diff $BASE`（不带 `..HEAD`）将合并基与工作树进行差异比较，包含已提交、已暂存和未暂存的更改。

**未跟踪文件处理：** 即使 `FILES:`/`DIFF:` 非空，也始终检查 `UNTRACKED:` 列表。未跟踪文件在未暂存前不在审查范围内。如果列表非空，告知用户哪些文件被排除。如果其中任何文件应被审查，则停止并提示用户先 `git add` 它们，然后重新运行。仅在用户明确只审查已跟踪更改时继续。在 `mode:headless` 或 `mode:autofix` 中，不要停下来询问——仅处理已跟踪更改，并在输出的 Coverage 部分记录被排除的未跟踪文件。

### 第 2 阶段：意图发现

了解更改试图实现的目标。意图的来源取决于第 1 阶段采用的路径：

**PR/URL 模式：**

使用 `gh pr view` 元数据中的 PR 标题、正文和关联问题。如正文稀疏，可补充 PR 的提交信息。

**分支模式：**

使用第 1 阶段解析出的合并基，执行 `git log --oneline ${BASE}..<branch>`。

**独立（当前分支）：**

执行：

```
echo "BRANCH:" && git rev-parse --abbrev-ref HEAD && echo "COMMITS:" && git log --oneline ${BASE}..HEAD
```

结合对话上下文（计划部分摘要、PR 描述），写出 2-3 行意图摘要：

```
Intent: 简化税务计算，取代多层级费率查找，改为统一费率计算。不得回归税务豁免处理中的边缘案例。
```

将此意图传递给每个审阅者的生成提示。意图决定了每个审阅者的工作强度，而非选择哪些审阅者。

**当意图不明确时：**

- **交互模式：** 使用平台的阻塞式提问工具（Claude Code 中的 `AskUserQuestion`，Codex 的 `request_user_input`，Gemini 的 `ask_user`，Pi 的 `ask_user`（需要 `pi-ask-user` 扩展））询问一个问题：“这些更改的主要目标是什么？”在确定意图之前不要生成审阅者。**仅 Claude Code：** 如果本会话中尚未加载 `AskUserQuestion`（按交互模式规则预加载），请先调用 `ToolSearch` 并使用查询 `select:AskUserQuestion`，然后再提问。仅在工具包确实缺少阻塞工具或调用出错（例如 Codex 编辑模式）时才回退到聊天中的编号选项——而不是因为需要加载模式。永不悄悄跳过该问题。
- **Autofix/report-only/headless 模式：** 从分支名称、差异、PR 元数据和调用者上下文中保守推断意图。在覆盖率或裁决推理中注明不确定性，而不是阻止操作。

### 第 2b 阶段：计划发现（需求验证）

定位计划文档，以便第 6 阶段验证需求完整性。按优先顺序检查以下来源——在首次命中时停止：

1. **`plan:` 参数。** 如果调用者传递了计划路径，直接使用。读取文件以确认其存在。
2. **PR 正文。** 如果在第 1 阶段已获取 PR 元数据，扫描正文中匹配 `docs/plans/*.md` 的路径。如果恰好找到一个匹配且文件存在，则将其用作 `plan_source: explicit`。如果出现多个计划路径，则视为模糊——降级为 `plan_source: inferred`，使用最近存在于磁盘上的匹配，或在不存在或与 PR 标题/意图不明显相关时跳过。使用前始终验证所选文件是否存在——PR 描述中存在过期或复制的计划链接是常见情况。
3. **自动发现。** 从分支名称中提取 2-3 个关键词（例如 `feat/onboarding-skill` -> `onboarding`、`skill`）。使用 glob `docs/plans/*` 并过滤包含这些关键词的文件名。如果恰好匹配一个，使用它。若有多个匹配或匹配看似模糊（例如通用关键词如 `review`、`fix`、`update` 可能匹配多份计划），**跳过自动发现**——错误的计划比没有计划更糟。若零匹配，则跳过。

**置信度标记：** 记录计划的发现方式：
- `plan:` 参数 -> `plan_source: explicit`（高置信度）
- 单个无歧义 PR 正文匹配 -> `plan_source: explicit`（高置信度）
- 多个/歧义 PR 正文匹配 -> `plan_source: inferred`（低置信度）
- 自动发现单个无歧义匹配 -> `plan_source: inferred`（低置信度）

如果找到计划，读取其 **Requirements** 部分——当前计划中的 `## Requirements`，旧版计划中的 `## Requirements Trace`——以及其中列出的 R-IDs（R1、R2 等），以及 **Implementation Units**（列在 `## Implementation Units` 部分的项目）。将提取的需求列表和 `plan_source` 存储以供第 6 阶段使用。若未找到计划，不要阻止审查——需求验证是可选的。
### 第3阶段：选择评审员

阅读第1阶段的差异和文件列表。4个始终在线人物和2个CE始终在线代理是自动的。对于下面人物目录中每个横向和堆栈特定的条件人物，判断差异是否值得使用。这是代理判断，而不是关键词匹配。

**文件类型意识用于条件选择：** 指令性文本文件（Markdown 技能定义、JSON 模式、配置文件）是产品代码，但不受运行时聚焦评审员的益处。对抗性评审员的技术（竞争条件、级联失败、滥用案例）针对可执行代码行为。仅更改指令性文本文件的差异时，除非文本描述身份验证、支付或数据变更行为，否则跳过对抗性评审。

`previous-comments` 是 PR 专用且受评论门控。仅在满足以下两个条件时选择此人物：

1. 第1阶段收集了 PR 元数据（PR 编号或 URL 作为参数提供，或 `gh pr view` 为当前分支返回元数据）。
2. 第1阶段的 `hasPriorComments` 为真（PR 至少有一次评审提交或问题评论）。

在没有关联 PR 的独立分支评审中跳过，在 PR 尚无先前反馈时跳过——此时人物没有可验证的内容，生成返回空发现的子代理仍会产生完整的子代理启动开销（人物规范、差异、模式以及其自身的 gh 调用）。

堆栈特定人物是叠加的。Rails UI 更改可能需要 `kieran-rails` 加 `julik-frontend-races`；TypeScript API 差异可能需要 `kieran-typescript` 加 `api-contract` 和 `reliability`。

对于 CE 条件代理，检查差异是否包含匹配 `db/migrate/*.rb`、`db/schema.rb` 或数据回填脚本的文件。

在生成之前宣布团队：

```
Review team:
- correctness (始终)
- testing (始终)
- maintainability (始终)
- project-standards (始终)
- ce-agent-native-reviewer (始终)
- ce-learnings-researcher (始终)
- security -- 新端点在 routes.rb 中接受用户提供的重定向 URL
- kieran-rails -- 控制器和 Turbo 流程在 app/controllers 和 app/views 中更改
- dhh-rails -- 差异添加围绕普通 Rails CRUD 的服务对象
- data-migrations -- 添加迁移 20260303_add_index_to_orders
- ce-schema-drift-detector -- 迁移文件存在
```

这只是进度报告，而不是阻塞确认。

### 第3b阶段：发现项目标准路径

在生成子代理之前，找到所有与 `project-standards` 人物相关的标准文件的文件路径（而非内容）。使用本地文件搜索/通配符工具定位：

1. 使用本地文件搜索工具（例如 Claude Code 中的 Glob）在仓库中查找所有 `**/CLAUDE.md` 和 `**/AGENTS.md`。
2. 过滤出其目录是至少一个更改文件的祖先的文件。标准文件管理其下的所有文件（例如，`plugins/compound-engineering/AGENTS.md` 适用于 `plugins/compound-engineering/` 下的所有文件）。

将结果路径列表传递给 `project-standards` 人物，在其评审上下文中使用 `<standards-paths>` 块（参见第4阶段）。该人物自行读取文件，仅针对与更改文件类型相关的部分。这样使编排器的工作成本低（仅路径发现），并避免用审阅者可能不需要的内容膨胀子代理提示。

### 第4阶段：生成子代理

#### 模型分层

三位评审员继承会话模型且不覆盖：`ce-correctness-reviewer`、`ce-security-reviewer` 和 `ce-adversarial-reviewer`。它们执行最高风险分析——逻辑错误、安全漏洞、对抗性失败场景——并应在用户配置的任何能力级别下运行。如果用户使用 Opus，则这些评审员使用 Opus。

所有其他人物子代理和 CE 代理使用平台的中层模型，以降低成本和延迟。请参阅下面的生成子节，了解确切的调度时覆盖——该指令位于此处，以便在并行生成多个代理时在操作点生效。

编排器（此技能）也继承会话模型；它处理意图发现、评审员选择、合并/去重和综合——这些任务受益于用户配置的相同推理能力。

#### 运行 ID

在调度任何代理之前生成唯一的运行标识符。此 ID 将所有代理工件文件和后评审运行工件限定在同一目录下。

```bash
RUN_ID=$(date +%Y%m%d-%H%M%S)-$(head -c4 /dev/urandom | od -An -tx1 | tr -d ' ')
mkdir -p "/tmp/compound-engineering/ce-code-review/$RUN_ID"
```

将 `{run_id}` 传递给每个人物子代理，以便它们将完整分析写入 `/tmp/compound-engineering/ce-code-review/{run_id}/{reviewer_name}.json`。

**仅报告模式：** 跳过运行 ID 生成和目录创建。不要将 `{run_id}` 传递给代理。代理仅返回紧凑 JSON，不写文件，符合仅报告模式的无写入协议。

#### 生成

在调度子代理时省略 `mode` 参数，以便使用用户配置的权限设置。不要传递 `mode: "auto"`。

**调度时模型覆盖。** 除 `ce-correctness-reviewer`、`ce-security-reviewer` 和 `ce-adversarial-reviewer`（继承会话模型）外，在每次调度时传递平台的中层模型（参见模型分层子节）。  
在 Claude Code 中，在 `Agent` 工具调用中添加 `model: "sonnet"`。  
在 Codex 中，在 `spawn_agent` 上传递等效的中层模型（例如，2026 年 4 月的 `gpt-5.4-mini`）。  
在 Pi 中，通过 `pi-subagents` 扩展在 `subagent` 上传递等效模型。  
在调度原语没有模型覆盖参数或可用模型名称未知的平台上，省略覆盖——在父模型上正常运行的评审优于在未知名称上出现错误的调度。  
在并行调度的每个 Agent / `spawn_agent` / `subagent` 调用中检查此项；在 Opus 会话中省略它会无声地将评审成本提高 3-4 倍。

**受限并行调度。** 遵守当前工具箱的活动子代理限制。  
排队已选择的评审员，仅调度工具箱接受的数量，并在评审员完成后填补空闲槽。  
将活动代理/线程/并发限制生成错误视为背压，而非评审员失败：保持评审员排队，槽空后重试。  
仅在成功调度超时/失败后，或调度因非容量原因失败时，才将评审员记录为失败。

使用下面包含的子代理模板生成每个已选择的人物评审员。每个人物子代理接收：

1. 他们的人物文件内容（身份、失败模式、校准、抑制条件）
2. 以下包含的 diff-scope 参考中的共享 diff 范围规则
3. 以下包含的发现模式的 JSON 输出合同
4. PR 元数据：标题、正文和 URL（在审查 PR 时提供，其他情况为空字符串）。以 `<pr-context>` 块传递，以便评审员验证代码与声明的意图。
5. 评审上下文：意图摘要、文件列表、diff
6. 运行 ID 和评审员名称，用于工件文件路径
7. **仅针对 `project-standards`：** 来自第3b阶段的标准文件路径列表，包装在 `<standards-paths>` 块中并附加到评审上下文

人物子代理对项目是 **只读** 的：它们审查并返回结构化 JSON。它们不编辑项目文件或提出重构。唯一允许的写入是将完整分析保存到输出合同中指定的运行工件路径（位于 `/tmp/compound-engineering/ce-code-review/<run-id>/`）。

这里的只读意味着 **非变异**，而不是“无 shell 访问”。评审子代理在需要收集证据或验证范围时，可以使用非变异检查命令，包括读取导向的 `git` / `gh` 用法，如 `git diff`、`git show`、`git blame`、`git log` 和 `gh pr view`。它们不得编辑项目文件、切换分支、提交、推送、创建 PR 或以其他方式变异检出或仓库状态。

每个人物子代理将完整 JSON（所有模式字段）写入 `/tmp/compound-engineering/ce-code-review/{run_id}/{reviewer_name}.json`，并仅返回合并层字段的紧凑 JSON：

```json
{
  "reviewer": "security",
  "findings": [
    {
      "title": "User-supplied ID in account lookup without ownership check",
      "severity": "P0",
      "file": "orders_controller.rb",
      "line": 42,
      "confidence": 100,
      "autofix_class": "gated_auto",
      "owner": "downstream-resolver",
      "requires_verification": true,
      "pre_existing": false,
      "suggested_fix": "Add current_user.owns?(account) guard before lookup"
    }
  ],
  "residual_risks": [...],
  "testing_gaps": [...]
}
```

细节层字段（`why_it_matters`、`evidence`）仅在工件文件中。`suggested_fix` 在两层中都是可选的——在紧凑返回中包含时，编排器可获得自动应用决策的修复上下文。如果文件写入失败，紧凑返回仍提供合并所需的一切。

**CE 永久在线代理**（ce-agent-native-reviewer、ce-learnings-researcher）作为标准 Agent 调用通过与人物代理相同的受限并行调度器调度。为它们提供与人物代理相同的评审上下文包：入口模式、在第1阶段收集的任何 PR 元数据、意图摘要、已知的评审基准分支名称、`BASE:` 标记、文件列表、diff 和 `UNTRACKED:` 范围说明。不要用通用的“审查此”提示调用它们。它们的输出是无结构的，并在第6阶段单独综合。

**CE 条件代理**（ce-schema-drift-detector、ce-deployment-verification-agent）在适用时也作为标准 Agent 调用通过相同的受限并行调度器调度。传递相同的评审上下文包以及适用原因（例如，哪些迁移文件触发了代理）。对于 ce-schema-drift-detector，特别传递解析后的评审基准分支，以便它永不假设 `main`。它们的输出是无结构的，必须与 CE 永久在线代理一样保留用于第6阶段综合。
### 第5阶段：合并发现

1. **验证。** 检查每个紧凑返回是否包含所需的顶层和每个发现的字段，以及值约束。丢弃格式错误的返回或发现。记录丢弃计数。  
   - **顶层必需：** reviewer (string), findings (array), residual_risks (array), testing_gaps (array)。如果缺少任何字段或类型错误，则丢弃整个返回。  
   - **每个发现必需：** title, severity, file, line, confidence, autofix_class, owner, requires_verification, pre_existing  
   - **值约束：**  
     - severity: P0 | P1 | P2 | P3  
     - autofix_class: safe_auto | gated_auto | manual | advisory  
     - owner: review-fixer | downstream-resolver | human | release  
     - confidence: integer in {0, 25, 50, 75, 100}  
     - line: positive integer  
     - pre_existing, requires_verification: boolean  
   - 不要在此处对完整模式进行验证——完整模式（包括 why_it_matters 和 evidence）适用于磁盘上的工件文件，而不是紧凑返回。

2. **去重。** 计算指纹：`normalize(file) + line_bucket(line, +/-3) + normalize(title)`。当指纹匹配时，合并：保留最高严重性，保留最高锚点，记录哪些审阅者标记了它。去重在完整验证集（包括锚点 50）上运行，以便第 3 步中的跨审阅者提升可以将匹配的锚点 50 发现提升到可操作层级。

3. **跨审阅者一致。** 当 2 个或更多独立审阅者标记相同问题（相同指纹）时，将合并的发现提升一个锚点步骤：`50 -> 75`，`75 -> 100`，`100 -> 100`。跨审阅者的佐证比任何单个审阅者的锚点更强的信号；提升将先前的软发现提升到可操作层级，或加强其已可操作的位置。在输出的 Reviewer 列中记录一致性（例如，“security, correctness”）。

4. **分离预先存在的。** 将 `pre_existing: true` 的发现提取到单独的列表中。

5. **解决分歧。** 当审阅者标记相同代码区域但在严重性、`autofix_class` 或 `owner` 上存在分歧时，在 Reviewer 列中注释分歧（例如，“security (P0), correctness (P1) -- kept P0”）。这种透明度帮助用户了解发现为何被路由到此位置。

6. **规范路由。** 对于每个合并的发现，设置最终的 `autofix_class`、`owner` 和 `requires_verification`。如果审阅者存在分歧，则保留最保守的路径。合成可能将发现从 `safe_auto` 缩小到 `gated_auto` 或 `manual`，但不得在没有新证据的情况下扩大。

6b. **推导推荐操作。** 交互模式的演练和最佳判断路径为每个发现提供推荐操作（Apply / Defer / Skip / Acknowledge）。推荐基于规范化的 `autofix_class` 和 `suggested_fix` 的存在，使用以下映射：

| `autofix_class` | `suggested_fix` present? | 推荐操作 |
|-----------------|--------------------------|----------|
| `safe_auto`     | (在路由问题之前自动应用；不显示在最佳判断/演练中) | 应用 |
| `gated_auto`    | 是                      | 应用 |
| `gated_auto`    | 否                       | 推迟 |
| `manual`        | **是**                  | **应用** |
| `manual`        | 否                       | 推迟 |
| `advisory`      | 不适用                    | 确认 |

7. **跨审阅者分歧决策。** 当贡献审阅者暗示同一合并发现的不同操作时，合成使用顺序 `Skip > Defer > Apply > Acknowledge` 选择最保守的。此规则仅在多审阅者分歧时触发；上述每发现映射是单审阅者默认。分歧决策保证相同的审阅工件在不同运行中产生相同的推荐，从而使最佳判断结果可审计，演练的推荐在重新运行时保持稳定。用户仍可通过演练选项覆盖每个发现；此规则仅决定标记为“recommended”的内容。

6c. **模式感知的弱通用质量发现降级。** 某些角色输出是真正的信号，但不值得在主发现中关注。将其重新路由到现有的软桶中，以保持主发现表专注于可操作问题。  
发现符合降级条件时，**所有**以下条件都满足：  
- 严重性为 P2 或 P3（P0 和 P1 始终保留在主发现中）  
- `autofix_class` 为 `advisory`（具体修复发现保留在主发现中）  
- **所有**贡献审阅者都是 `testing` 或 `maintainability`——如果还有其他角色也标记了此发现，则存在跨审阅者佐证，发现无论严重性或 advisory 状态如何都保留在主发现中（以后仅在有证据时扩展弱信号列表）  

当发现符合条件时，根据模式路由：  
- **交互式和仅报告模式**：将发现移出主发现集。如果贡献审阅者是 `testing`，将 `<file:line> -- <title>` 附加到 `testing_gaps`。如果是 `maintainability`，将相同内容附加到 `residual_risks`。记录降级计数用于覆盖率。该发现不出现在第 6 阶段发现表中。（仅使用标题——紧凑返回省略 `why_it_matters`，仅报告模式完全跳过工件文件。软桶条目仅供参考；想要深入的读者可以在存在时打开每个代理的工件。）  
- **无头和自动修复模式**：完全抑制该发现。在覆盖率中记录抑制计数为“模式感知的降级抑制”，以便用户查看已过滤的内容。  

降级是有意狭窄的。保守范围（testing/maintainability + P2/P3 + advisory）是起点；不要凭猜测扩展规则以覆盖其他角色产生的噪声。如果真实审阅运行显示另一个角色持续发出弱信号，则有证据后再扩展。

7. **置信门。** 在去重、提升和降级形成主集合后，抑制剩余锚点低于 75 的发现。例外：锚点 50+ 的 P0 发现仍保留——关键但不确定的问题不能被静默丢弃。按锚点记录抑制计数（以便覆盖率报告“锚点 50 抑制 N 条发现，锚点 25 抑制 M 条”）。此门延迟执行是有意的：锚点 50 的发现需要有机会通过第 3 步（跨审阅者佐证）提升或第 6c 步（模式感知降级到软桶）重新路由，然后才做抑制决策。

8. **划分工作。** 构建三个集合：  
- `in-skill fixer queue`：仅 `safe_auto -> review-fixer`  
- `residual actionable queue`：未解决的 `gated_auto` 或 `manual` 发现，其 owner 为 `downstream-resolver`  
- `report-only queue`：`advisory` 发现以及任何 owner 为 `human` 或 `release` 的发现  

9. **排序和编号。** 按严重性（P0 优先）→ 锚点（降序）→ 文件路径 → 行号排序，然后在整个主发现集的该排序顺序中分配递增的 `#` 值。不要在每个严重性表或自动修复/路由桶内重新开始编号。如果后续章节重复发现（例如 `safe_auto` 修复后出现的剩余可操作工作），请重用相同的稳定 `#`，以便用户——以及下游技能如 `ce-resolve-pr-feedback`——在自动修复循环重写报告后仍能通过 `#` 引用发现。自动修复后重新编号会使任何先前引用失效：复制的片段、引用 `#3` 的后续提示或针对早期渲染提交的工单。

10. **收集覆盖率数据。** 合并所有审阅者的 `residual_risks` 和 `testing_gaps`。

11. **保留 CE 代理工件。** 将学习、agent-native、schema-drift 和 deployment-verification 输出与合并的发现集一起保留。不要仅因为不符合角色 JSON 模式就丢弃非结构化代理输出。

**Formatting rules:**
- `[needs-verification]` 标记仅出现在 `requires_verification: true` 的发现上。
- `Artifact:` 行提供调用者完整运行工件的路径，以机器可读方式访问完整的发现模式。文本包裹是主要交付；工件用于调试和完整保真访问。
- `owner: release` 的发现出现在 Advisory 部分（它们是操作/发布项目，而非代码修复）。
- `pre_existing: true` 的发现无论 `autofix_class` 如何，都出现在 Pre-existing 部分。
- Verdict 出现在元数据头部（故意从交互式格式中重新排序，原本在底部），以便程序化调用者首先获得 verdict。
- 省略任何零项的章节。
- 如果所有评审者失败或超时，发出 `Code review degraded (headless mode). Reason: 0 of N reviewers returned results.`，随后跟随 "Review complete"。
- 以 "Review complete" 结束，作为终端信号，以便调用者检测完成。

## 质量门槛

在交付评审之前，请验证：

1. **每个发现都可操作。** 重新阅读每个发现。如果它说 "consider"、"might want to" 或 "could be improved" 而没有具体修复，改写为具体行动。模糊的发现浪费工程时间。
2. **无误报。** 对每个发现，确认周围代码已被实际阅读。检查 "bug" 是否在同一函数的其他地方已处理，"unused import" 是否在类型注解中使用，"missing null check" 是否已由调用者保护。
3. **严重性已校准。** 样式问题永不为 P0。SQL 注入永不为 P3。重新检查每个严重性分配。
4. **行号准确。** 验证每个引用的行号与文件内容一致。指向错误行的发现比没有发现更糟。
5. **受保护的工件受到尊重。** 丢弃任何建议删除或 gitignore `docs/brainstorms/`、`docs/plans/` 或 `docs/solutions/` 中文件的发现。
6. **发现不重复 linter 输出。** 不要标记项目 linter/formatter 会捕获的内容（缺少分号、错误缩进）。专注于语义问题。

## 语言感知条件

此技能在差异明显需要时使用特定堆栈的评审代理。保持这些代理的主观性。它们不是通用语言检查器；它们在始终开启和跨角色的基础上添加了独特的评审视角。

不要仅凭文件扩展名机械地生成它们。触发条件是该堆栈中有意义的行为、架构或 UI 状态变化。

## 评审后

### 基于模式的后评审流程

在呈现发现和 verdict（第 6 阶段）后，根据模式路由下一步。评审和综合在每种模式下保持不变；仅变更变异和交接行为。

#### 步骤 1：构建行动集合

- **干净评审** 表示抑制和预先分离后没有发现。评审干净时跳过修复/交接阶段。
- **修复队列**：最终发现路由到 `safe_auto -> review-fixer`。
- **残留可操作队列**：未解决的 `gated_auto` 或 `manual` 发现，其最终所有者为 `downstream-resolver`。
- **仅报告队列**：`advisory` 发现以及任何由 `human` 或 `release` 拥有的输出。
- **永不将仅 advisory 的输出转换为修复工作或工单交接。** 部署说明、残留风险和 release 拥有的项目保留在报告中。

#### 步骤 2：按模式选择策略

**交互模式**

- 自动应用 `safe_auto -> review-fixer` 发现，无需询问。它们按定义是安全的。
- **零剩余情况**：如果 `safe_auto` 通过后没有剩余的 `gated_auto` 或 `manual` 发现，完全跳过路由问题。发出一行完成摘要，措辞不暗示 advisory 和 pre-existing 发现（此流程不处理）已被清除。当报告中没有 advisory 或 pre-existing 发现时，`All findings resolved — N safe_auto fixes applied.` 是准确的。当 advisory 和/或 pre-existing 发现仍然存在时，使用限定形式 `All actionable findings resolved — N safe_auto fixes applied. (K advisory, J pre-existing findings remain in the report.)`，省略任何零计数子句。摘要后跟随现有的评审结束 verdict，然后按该处的 gating 规则进入第 5 步。
- **Tracker 预检测**：在渲染路由问题之前，查阅 `references/tracker-defer.md` 获取会话的 tracker 元组 `{ tracker_name, confidence, named_sink_available, any_sink_available }`。探测最多一次 per session，并在整个运行期间缓存。`named_sink_available` 驱动选项 C 的标签（仅在命名 sink 可实际调用时显示内联 tracker 名称）。`any_sink_available` 决定是否提供选项 C（即使命名 tracker 无法访问，但 GitHub Issues via `gh` 可用，也可提供）。
- **验证问题工具预加载（清单，Claude Code 仅适用）**：在 Claude Code 中触发路由问题之前，确认 `AskUserQuestion` 已加载（按本技能顶部的交互模式规则）。如果本会话尚未加载，立即调用 `ToolSearch`，查询 `select:AskUserQuestion`。在未完成此验证前不要继续路由问题。若模式未加载工具，渲染问题为叙述文本是 bug，而非有效回退。在 Codex、Gemini 和 Pi 上此清单不适用——没有 `ToolSearch` 预加载步骤。（如果当前 Codex 运行模式下 `request_user_input` 不可用，使用下面描述的编号列表回退。）
- **路由问题**。使用平台的阻塞问题工具（Claude Code 中的 `AskUserQuestion`，Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展））。问题根句：`What should the agent do with the remaining N findings?` — 使用第三人称指代 “the agent”，而非第一人称 “me” / “I”。选项：

  ```
  (A) Review each finding one by one — accept the recommendation or choose another action
  (B) Auto-resolve with best judgment — apply per-finding fixes the agent can defend, surface the rest
  (C) File a [TRACKER] ticket per finding without applying fixes
  (D) Report only — take no further action
  ```

  按 `references/tracker-defer.md` 渲染选项 C：当 `confidence = high` 且 `named_sink_available = true` 时，用具体名称替换 `[TRACKER]` 并保留完整标签（例如 `File a Linear ticket per finding without applying fixes`）。当 `any_sink_available = true` 但 `confidence = low` 或 `named_sink_available = false`（GitHub Issues via `gh` 作为回退可用）时，使用通用标签 `File an issue per finding without applying fixes`——这是一整标签替换，而非 `[TRACKER]` 令牌替换。当 `any_sink_available = false` 时，**完全省略选项 C** 并在根句中添加一行说明此 checkout 未配置 issue tracker（已探测 Linear、GitHub Issues 等，但不可用）。用面向开发者的措辞——避免 `tracker sink` 行话，避免 `platform`，因为缺失的是 per-project，而非 per-agent-platform。其余三个选项（A、B、D）保留。

  当 `ToolSearch` 明确返回平台问题工具无匹配或工具调用错误（包括 Codex 运行模式下 `request_user_input` 不可用）时，使用编号列表文本回退。它不适用于代理尚未加载工具的情况——此时请按上方验证清单加载。回退适用时，以编号列表呈现选项并等待用户回复——永不静默跳过问题。

- **按选择分派**。按字母（A / B / C / D）路由，而非渲染的标签字符串。选项 C 的标签随 tracker 检测置信度变化（命名 tracker 的 `File a [TRACKER] ticket per finding without applying fixes`，通用回退的 `File an issue per finding without applying fixes`，或在无 sink 时完全省略——参见 `references/tracker-defer.md`），选项 A / B / D 各有单一规范标签。字母是稳定的分派信号；下面的规范标签仅用于文档。低置信度运行渲染选项 C 为通用标签时，路由至与高置信度运行渲染命名 tracker 时相同的分支。
  - (A) `Review each finding one by one` — **在呈现第一个发现之前，完整阅读 `references/walkthrough.md`。** 它是 per-finding 呈现格式和选项菜单的规范规范。不要凭记忆即兴发挥；不要改写格式；不要发明自定义选项变体。然后进入 per-finding walk-through 循环。决策处理：
    - 当用户选择 `Apply` 时，将修复排队到循环结束时的分派——不要立即应用。
    - 当用户选择 `Defer` 时，使用 `references/tracker-defer.md` 内联提交工单。
    - 当用户选择 `Skip` 或 `Acknowledge` 时，将决策记录为无动作。
    - 当用户选择自动解决其余项的选项时，退出循环并对（已排队 Apply 集合 ∪ 剩余未决定发现）进行一次修复分派——此分支无第二次循环结束分派，保持 “一次修复，一致树” 合约。

    当用户在不调用自动解决其余项选项的情况下完成每个发现的 walk-through 时，循环结束时对已排队 Apply 集合进行一次修复子代理分派（第 3 步）。分派后发出统一完成报告。
  - (B) `Auto-resolve with best judgment — apply per-finding fixes the agent can defend, surface the rest` — 立即在完整待处理动作集合（`gated_auto` + `manual` + `advisory`）上分派修复子代理（第 3 步）。无 Stage 5b 验证预通道。无批量预览批准门。修复器应用具有具体 `suggested_fix` 的条目，对 advisory 项执行 no-op，并将无法干净应用修复（或引用证据不再匹配代码）的条目路由到 `failed` 桶，附一行原因。

    **修复器返回后，顺序为：**
    1. **若 `failed` 为空**：发出统一完成报告并按其 gating 规则进入第 5 步。无问题触发。
    2. **若 `failed` 非空**：先触发后运行失败处理问题 *——* 在用户处理失败桶之前发出报告会产生过时或重复报告，因为 `File tickets` 与 `Walk through` 都会改变最终动作状态。根句：`N findings could not be auto-resolved. What should the agent do with them?` 三个选项：
       - `File tickets for these` — 通过 `references/tracker-defer.md` 交互模式路由失败集。若缓存的 tracker 检测元组报告 `any_sink_available = false`，省略此选项，并在根句中添加一行说明此 checkout 未配置 issue tracker（已探测 Linear、GitHub Issues 等，但不可用）。用面向开发者的措辞——避免 `tracker sink` 行话，避免 `platform`，因为缺失的是 per-project，而非 per-agent-platform。
       - `Walk through these one at a time` — 重新进入针对失败集的 walk-through 循环。每个发现的推荐动作通过 Stage 5 步 6b 映射重新计算：具有 `suggested_fix` 的条目推荐 Apply（若用户选择 Apply，则加入内存 Apply 集合；在 walk-through 结束时对这些条目进行聚焦修复分派）；没有 `suggested_fix` 的条目推荐 Defer（对它们不提供 Apply；菜单为 Defer / Skip / `Auto-resolve with best judgment on the rest`）。
       - `Ignore — leave them in the report` — 将失败列表记录为报告中的残留可操作工作。无进一步动作。

       在用户的选择执行后（工单已提交、walk-through 完成或忽略记录），发出统一完成报告。报告反映最终状态，包括任何已提交的工单或在 walk-through 重新进入期间应用的额外修复。

#### 第5步：最终后续步骤

**仅限交互模式。** 在修复-评审循环完成后（干净判决或用户选择停止），根据入口模式提供后续步骤。重用已知的第1阶段已解决评审基准/默认分支；不要仅硬编码 `main`/`master`。

**门槛是本次运行中应用的总修复数，而非路由选项。** 在整个交互调用中跟踪 `fixes_applied_count`。该计数器包括在路由问题之前自动应用的 `safe_auto` 修复（参见第2步交互模式）以及由路由选项A（逐步）或选项B（最佳判断）执行的任何 Apply 决策。路由选项C（文件工单）和D（仅报告）对该计数器不计数；仅跳过/推迟/确认的逐步也不计数，且所有结果路由到 `failed` 或 `advisory` 的最佳判断派遣也不计数。

第5步仅在 `fixes_applied_count > 0` 时运行。如果计数器为零——没有应用 `safe_auto` 修复且路由路径未产生额外 Apply——则完全跳过第5步，并在完成报告后退出。在工作树未更改时询问“推送修复？”是没有意义的。

常见结果：

- `safe_auto` 产生修复且用户选择了任何路由选项 → 第5步运行（计数器 > 0，仅来自 `safe_auto` 通过）。
- 未产生 `safe_auto` 修复且用户选择了选项C或D → 跳过第5步。
- 未产生 `safe_auto` 修复且逐步/最佳判断结束时零 Apply → 跳过第5步。
- 零剩余情况（`safe_auto` 后无 `gated_auto` / `manual`）且至少有一个 `safe_auto` 修复 → 第5步运行；未询问路由问题，但计数器 > 0。

- **PR 模式（通过 PR 编号/URL 进入）：**
  - **推送修复** -- 将提交推送到现有 PR 分支
  - **退出** -- 现在完成
- **分支模式（无 PR 的功能分支，且不是已解决评审基准/默认分支）：**
  - **创建 PR（推荐）** -- 推送并打开拉取请求
  - **不创建 PR 继续** -- 保持在该分支
  - **退出** -- 现在完成
- **在已解决评审基准/默认分支上：**
  - **继续** -- 继续后续步骤
  - **退出** -- 现在完成

如果选择“创建 PR”：首先使用 `git push --set-upstream origin HEAD` 发布分支，然后使用 `gh pr create`，标题和摘要从分支更改中派生。

如果选择“推送修复”：使用 `git push` 推送分支以更新现有 PR。

**自动修复、仅报告和无头模式：** 在报告、工件发射和剩余工作移交后停止。不要提交、推送或创建 PR。

## 回退

如果平台不支持并行子代理，请顺序运行评审者。如果平台支持子代理但限制了活动并发，请使用第4阶段中的受限排队规则，而不是将与限制相关的生成失败视为评审者失败。其余所有内容（阶段、输出格式、合并管道）保持不变。

---

## 已包含参考

### 人物目录

@./references/persona-catalog.md

### 子代理模板

@./references/subagent-template.md

### 差异范围规则

@./references/diff-scope.md

### 发现模式

@./references/findings-schema.json

### 审核输出模板

@./references/review-output-template.md
