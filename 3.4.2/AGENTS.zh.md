# 插件说明

这些说明适用于在 `plugins/compound-engineering/` 下工作时。  
它们补充了仓库根目录下的 `AGENTS.md`。

# 复合工程插件开发

## 运行时与编写时上下文

**此插件的 `AGENTS.md` 和 `CLAUDE.md` 文件属于编写时上下文——它们不会随插件一起打包。**  
技能被打包并安装到最终用户的环境中（他们自己的仓库，或甚至可能不是 git 仓库的文件夹），在那里它们会针对 *用户的* `AGENTS.md`/`CLAUDE.md` 运行，而不是本仓库的。

后果：

- 影响技能 *运行时* 行为的行为规则必须位于技能本身内部——在 `SKILL.md` 或其 `references/` 下的文件中。放置在此文件中的指导在运行时是不可见的。
- 当两个或更多技能共享行为原则时，应将指导复制到每个技能中（短规则内联，较长规则放在 `references/`）。不存在跨技能共享文件机制（参见下文的“技能中的文件引用”）。
- 不要建议将 ce-ideate、ce-brainstorm、ce-plan 或任何其他技能的运行时指导放在此 AGENTS.md 或仓库根目录的 AGENTS.md 中。这些文件仅用于指导贡献者如何编辑插件。

## 版本控制要求

**重要**：常规 PR 不应为此插件发布版本。

仓库使用自动化发布流程来准备插件发布，包括版本选择和变更日志生成。由于多个 PR 可能在下一个发布之前合并，贡献者无法在单个 PR 内知道最终发布的版本。

**如果 `bun run release:validate` 报告漂移，请参阅 `docs/solutions/workflow/release-please-version-drift-recovery.md`，其中包含文件关系图、恢复决策树（前向同步 vs. 后向回滚 vs. `release-as` 锁定）以及示例。该文档回答了以下规则未涉及的问题：*为什么这些文件受发布管理、它们如何通过 `extra-files` 和 `linked-versions` 同步，以及在违反以下规则时该怎么办*。**

### 贡献者规则

- **不要**在普通功能 PR 中手动提升 `.claude-plugin/plugin.json` 的版本。
- **不要**在普通功能 PR 中手动提升 `.cursor-plugin/plugin.json` 的版本。
- **不要**在普通功能 PR 中手动提升 `.codex-plugin/plugin.json` 的版本——release-please 通过 `.github/release-please-config.json` 中的 `extra-files` 管理此版本，与 Claude 和 Cursor 条目并行。
- **不要**在普通功能 PR 中手动提升 `.claude-plugin/marketplace.json` 插件版本。
- **不要**手动编辑 `.agents/plugins/marketplace.json`，除非是添加或删除插件。插件列表、名称和描述在 Claude、Cursor 和 Codex 市场之间的漂移会被 `bun run release:validate` 捕获。
- **不要**在普通功能 PR 中在根目录的 `CHANGELOG.md` 中切割发布章节。
- 在实际更改中更新实质性文档，例如 `README.md`、组件表、使用说明或计数，以防它们变得不准确。

### 预提交检查清单

在提交任何更改之前：

- [ ] `.claude-plugin/plugin.json` 中没有手动提升发布版本
- [ ] `.cursor-plugin/plugin.json` 中没有手动提升发布版本
- [ ] `.codex-plugin/plugin.json` 中没有手动提升发布版本
- [ ] `.claude-plugin/marketplace.json` 中没有手动提升发布版本
- [ ] 根目录 `CHANGELOG.md` 中没有手动添加发布条目
- [ ] `bun run release:validate` 通过（强制 Claude/Cursor/Codex 清单一致性）
- [ ] 验证 `README.md` 组件计数
- [ ] `README.md` 表格准确（代理、命令、技能）
- [ ] `plugin.json` 描述与当前计数匹配

### 目录结构

```
agents/
└── ce-*.agent.md  # All agents live flat under agents/, prefixed with ce-

skills/
├── ce-*/          # Core workflow skills (ce-plan, ce-code-review, etc.)
└── */             # All other skills
```

代理按主题在 `README.md` 中分组（Review、Document Review、Research、Design、Workflow、Docs），以便读者导航——这些分组是概念性的，而非文件系统子目录。

> **注意：**命令已在 v2.39.0 中迁移到技能。所有以前的 `/command-name` 斜杠命令现在位于 `skills/command-name/SKILL.md` 下，并在 Claude Code 中以相同方式工作。其他目标可能会以不同方式转换或映射这些引用。

## 调试插件错误

本插件的开发者也通过其市场安装（`~/.claude/plugins/`）使用它。当开发者报告在使用技能或代理时遇到的错误时，已安装的版本可能比仓库旧。请在 `~/.claude/plugins/` 下使用通配符搜索组件名称，并将已安装内容与仓库版本进行差异比较。

- **仓库已修复**：开发者的安装已过时。告诉他们重新安装插件或使用 `--plugin-dir` 从仓库检出加载技能。不需要代码更改。
- **两个版本都有错误**：按正常方式进行修复。

重要：仅因为开发者的已安装插件可能已过时，并不意味着旧版本和当前仓库版本都没有错误。正确的修复方式仍是修复仓库版本。

## 命名规范

**所有技能和代理**使用 `ce-` 前缀，以明确标识它们为复合工程组件：

- `/ce-brainstorm` - 在规划之前探索需求和方法
- `/ce-plan` - 创建实施计划
- `/ce-code-review` - 进行全面代码审查
- `/ce-work` - 系统执行工作项
- `/ce-compound` - 文档化已解决的问题

**为什么使用 `ce-`？**Claude Code 内置了 `/plan` 和 `/review` 命令。`ce-` 前缀（即复合工程的缩写）立即表明这些组件属于此插件。使用连字符而非冒号可避免 Windows 上的文件系统问题，并使目录名称与前置信息名称保持一致。

**代理**遵循相同的约定：`ce-adversarial-reviewer`、`ce-learnings-researcher` 等。在技能中引用代理时，使用裸 `ce-<agent-name>` 形式（例如 `ce-adversarial-reviewer`）——`ce-` 前缀足以在插件之间保持唯一性。

## 已知外部限制

**Proof HITL 会出现幽灵“AI 合作者”代理**（记录于 2026-04-16，可能会更改）：Proof API 会在合成的 `ai:auto-<hash>` 身份下自动加入任何无标题的 `/state` 读取，因此由 `skills/proof/` HITL 工作流创建的文档会显示一个与 `Compound Engineering` 并列的幻影参与者。唯一的抑制方法是创建时设置 `ownerId: "agent:ai:compound-engineering"`——但这会将文档所有权转移给代理，并阻止用户将其添加到 Proof 库中，因此我们不使用它。将其视为美观噪音；不要重新引入 `ownerId` 解决方案。已在上游跟踪：https://github.com/EveryInc/proof/issues/951。

## 技能设计原则

技能是智能代理的安全护栏，而不是非智能代理的逐步控制器。以下原则来自真实世界测试，应指导未来的技能编辑。

**将处方级别校准到失败模式。** 三个大致级别：

- **硬规则** 用于确定性安全（例如，“不要悄悄 `cd` 到另一个仓库并在那里写输出”）。代理的判断不应变化——失败模式足够糟糕，机械遵守是正确的。
- **带示例的强指导** 用于需要判断的情况，在这些情况下有明确的教学偏好（例如，“命名决策；不要扩展它”，并给出好坏对比）。具体示例比抽象原则更易学习，但应在原则层面锚定，以便代理能够泛化。
- **信任** 用于处方可能造成伤害的情况：代码库探索策略、提问数量、何时依赖记忆、文案措辞。过度处方剥夺代理的智能和记忆。

在两个方向上将级别与失败模式匹配。过度处方会产生机械输出；不足处方会导致行为不一致和漂移的产物。正确的测试是：你能否列举出处方所防止的具体不良结果？如果可以，处方是合理的。如果规则仅“为安全”而没有具体失败模式，则倾向于信任。

**SKILL.md 内容在会话开始时缓存；引用按需加载。** 含义：

- 对于必须可靠触发的规则（即负载规则），请在 SKILL.md 的相关阶段顶部放置强语言，而不仅仅在引用中。引用可以被跳过；SKILL.md 始终加载。
- 当同一规则在 SKILL.md 和引用中重复时，必须一起更新。漂移会导致代理行为混乱——代理会遵循加载的那份副本。
- SKILL.md 中描述与引用相同内容的内联内容会让引用显得可选（“我已经有足够的内联内容”）。对于应始终加载的引用，尽量减少内联替代，或仅保留加载指令。

**将正交决策拆分为顺序问题。** 当阻塞性问题的选项跨越多个决策轴（例如，“在哪里操作”加上“使用哪个技能”）时，用户必须同时考虑这两个轴，单个选项最终会被低估。按顺序的菜单一次处理一个决策会产生更清晰的交互形状——用户先解决一个轴，然后看到下一个的后续。位置与技能路由、范围层级与深度以及其他多轴问题都受益于这种分离。

**过程消耗保持在产物之外。** 工程过程元数据——“在 Phase X.Y 捕获”注释、指向下一个技能的 `## Next Steps`、斜体来源行——不属于面向用户的文档。文档阅读者只想要文档；他们不需要追踪哪个工程阶段产生了哪一部分。将技能状态保留在聊天中（在那里它是交互式且可操作的），将持久内容保留在产物中。

**区分过程消耗与审计内容。** 为代理自身记账而存在的部分是消耗；为下游阅读者需要了解产物作者信息而存在的部分是审计内容，属于文档。最清晰的例子是非交互模式——当没有同步用户确认代理的推断时，这些未经验证的赌注必须在产物中明显标记（例如 `## Assumptions` 部分），以便下游审查将其视为赌注，而不是误认为用户已确认的决定。阅读者需要这些信息来完成工作；代理的阶段编号并不需要。当评估“这是否是过程消耗”时，询问删除该部分是否会降低下游阅读者正确评估产物的能力。如果是，则它是审计内容；保留它。

**通过运行而非仅阅读来测试规范。** 真实世界的测试运行会暴露桌面审查遗漏的失败模式：加载可靠性、跨会话插件缓存、代理解释漂移、菜单形状的混淆、与用户仓库布局的边缘交互。当测试揭示意外行为时，在收紧规范之前先问三个问题：

- 代理的行为实际上是否错误，还是它表达了比编码规则更好的判断？
- 规范在 SKILL.md 与引用之间是否漂移，导致代理看到不一致的规则？
- 这是加载可靠性（规则从未到达）还是规则内容（规则到达但产生错误输出）？

修复取决于答案。有时“修复规范”意味着放宽过度处方，而不是添加更多规则。有时正确答案是“接受差异——代理的适应在此案例中是正确的”。
## 技能合规检查清单

### YAML Frontmatter（必需）

- [ ] `name:` 必须存在且与目录名匹配（小写-连字符）
- [ ] `description:` 必须存在，并描述 **它的作用和使用时机**（根据官方规范：“用图解说明代码。用于探索代码如何工作。”）
- [ ] `description:` 长度不得超过 1024 个字符——某些编码环境会拒绝更长的技能描述。由 `tests/frontmatter.test.ts` 强制执行。
- [ ] `description:` 的值若包含冒号，必须用单引号或双引号包裹——未加引号的冒号会破坏 `js-yaml` 严格解析并导致 `install --to opencode/codex` 崩溃。运行 `bun test tests/frontmatter.test.ts` 进行验证。
- [ ] `description:` 的值不得包含原始尖括号标记，如 `<skill-name>`、`<tag>` 或 `<placeholder>`——Cowork 的插件验证器将描述解析为 HTML，并用通用的“插件验证失败”横幅拒绝未知标签（参见 issue #602）。Claude Code 能容忍它们，因此错误仅在下游出现。请用反引号包裹标记（`` `<skill-name>` ``）或改写。由 `tests/frontmatter.test.ts` 强制执行。

### 参考文件包含（若存在 references/ 则必需）

- [ ] 不要使用类似 `[filename.md](./references/filename.md)` 的 Markdown 链接——代理会将其解释为带有相对工作目录路径的读取指令，而工作目录永远不是技能目录，导致失败。
- [ ] **默认：使用反引号路径。** 大多数参考文件应使用反引号路径引用，以便代理按需加载：  
  ```
  `references/architecture-patterns.md`
  ```  
  这保持技能轻量，避免在加载时膨胀 token 量。适用于：大型参考文档、路由表目标、代码脚手架、可执行脚本/模板。
- [ ] **例外：对小型结构文件（约 150 行以下，如模式、输出契约、子代理调度模板）使用 `@` 内联**，因为技能无法在没有它们的情况下运行。使用 `@` 文件包含在单独一行：  
  ```
  @./references/schema.json
  ```  
  这会相对于 SKILL.md 解析路径，并在模型看到之前替换内容。如果文件超过约 150 行，优先使用反引号路径，即使它始终需要。
- [ ] 对于代理需要 *执行* 的文件（脚本、shell 模板），始终使用反引号路径——`@` 会将脚本内联为文本内容，而不是保持为可执行文件。

### 条件和后序提取

- [ ] 在触发时加载的技能内容会在随后的每条消息中携带——每一次工具调用、代理调度和响应。此携带成本会在整个会话中累积。对于调度许多工具或代理调用的技能，在它们是条件性的（仅在特定条件下执行）或后序性的（仅在多次调用后需要）时，将块提取到 `references/`，并占技能的显著比例（约 20%+）。技能调用越多，提取越积极。用 1-3 行占位符替换已提取的块，说明条件并给出反引号路径引用（例如“读取 `references/deepening-workflow.md`”）。切勿使用 `@` 提取块——它会在加载时内联内容，破坏提取。

### 写作风格

- [ ] 使用祈使/不定式形式（动词先行的指令）
- [ ] 避免第二人称（“you should”）——使用客观语言（“要完成 X，做 Y”）

### 理由纪律

- [ ] `SKILL.md` 中的每一行都会在每次调用时加载。仅在理由会改变代理运行时行为时才包含理由——如果没有该句子行为不变，则删去。
- [ ] 将理由保持在覆盖它的最高层级位置；在其生效点重新陈述行为指令。500 行的技能不应依赖代理在第 400 行记住第 9 行。可移植性说明、对代理不会犯的错误的防御，以及关于本仓库编写规则的元评论应放在提交信息或 `docs/solutions/`，而非技能主体。

### 跨平台用户交互

- [ ] 当技能需要向用户提问时，指示使用平台的阻塞式提问工具，并列出已知等价工具（Claude Code 的 `AskUserQuestion`，Codex 的 `request_user_input`，Gemini 的 `ask_user`，Pi 通过 `pi-ask-user` 扩展的 `ask_user`）
- [ ] 对于 Claude Code，还需指示通过 `ToolSearch` 加载 `AskUserQuestion`，并先使用 `select:AskUserQuestion`，如果其模式尚未加载——`AskUserQuestion` 是延迟工具，启动时不可用。待定模式加载不是回退到文本的有效理由。
- [ ] 包含回退：当工具箱中不存在阻塞工具或调用出错（例如 Codex 编辑模式下 `request_user_input` 不可用，或 `ToolSearch` 无匹配）时，在聊天中呈现编号选项并等待用户回复——永不静默跳过问题。
- [ ] **对合法选项溢出的狭窄例外**：当菜单包含 5 个或更多真正相关的选项——每个都是独立的目的地或工作流，无法移除而不失去真实用户选择时——在聊天中呈现编号列表，而不是裁剪为 4 个选项限制。此做法需谨慎使用，而非作为逃避阻塞工具的便利。默认仍为阻塞工具。在调用此例外前，先验证 (a) 无法裁剪任何选项，(b) 无法合并任何两个选项，(c) 无选项更适合以上下文散文呈现（例如菜单旁的提示）。若上述任何简化可行，则优先采用。若适用此例外，包含提示接受自由文本输入（例如“选择一个数字或描述你想要的。”），以保持编号列表的开放性。
- [ ] **平台行为说明（2026 年 4 月，可能变更）**：上述细节反映当前行为——Claude Code 中 `AskUserQuestion` 为延迟工具，Codex 中 `request_user_input` 仅在 Plan 模式下可用。如果 Anthropic 将 `AskUserQuestion` 改为非延迟工具，或 Codex 在编辑模式下公开 `request_user_input`，请重新审视此指导，而非长期沿用此变通方案。使用前请验证这些约束是否仍然成立。

### 交互式提问工具设计

- [ ] 每个选项标签必须自包含——某些工具箱仅渲染标签，而不显示附带描述；标签本身必须传达该选项的功能。
- [ ] 保持总选项数不超过 4（`AskUserQuestion` 在我们目标的平台上限制为 4）。
- [ ] 不要提供“仍在工作”/“我会回来”选项——阻塞工具已在等待；此类选项为无操作包装器。如果用户需要去做事，只需保持提示打开。
- [ ] 在标签和提示中以第三人称引用代理（“the agent”）——第一人称“me”/“I'll”在工具介导的交流中含糊不清，无法判断说话者是用户、代理还是工具。
- [ ] 用用户意图来措辞标签，而非系统内部状态——每个选项应完成“我想要 ___”，从用户视角出发；避免在标签中泄露模式名称，如“end-sync”或“phase-3”。
- [ ] 将问题提示用作首次机制的教学面板——在提示中教授机制（例如“在 Proof 中高亮文本以留下评论”），而非可能被隐藏的选项描述中。
- [ ] 重命名显示标签时，同时重命名其对应的路由块（`**If user selects "X":**`）——模型按字面标签字符串匹配选择，若未同步重命名会悄无声息地破坏路由。
- [ ] 当选项共享前缀时，优先在前面放置区分词——“Proceed to planning” 与 “Proceed directly to work” 在截断时看似相同；将区分词放在前 3-4 个词中。
- [ ] 当目标不明确时，命名目标——例如“保存到我的本地文件”优于“保存到我的文件”，当存在多个工件（Proof 文档、本地 markdown、缓存副本）时。
- [ ] 保持菜单中语气一致——在同一组中混合使用祈使句（“Pause”）与用户语气状态（“I'm done — save…”）会显得像不同代理所写。

### 跨平台任务跟踪

- [ ] 当技能需要创建或跟踪任务时，描述意图（例如“创建任务列表”）并列出已知等价工具（Claude Code 的 `TaskCreate`/`TaskUpdate`/`TaskList`，Codex 的 `update_plan`）
- [ ] 不要引用 `TodoWrite` 或 `TodoRead`——它们是已被 `TaskCreate`/`TaskUpdate`/`TaskList` 替代的旧版 Claude Code 工具。

### 跨平台子代理调度

- [ ] 当技能调度子代理时，指示使用平台的子代理原语，并列出已知等价工具（Claude Code 的 `Agent`/`Task`，Codex 的 `spawn_agent`，Pi 通过 `pi-subagents` 扩展的 `subagent`）
- [ ] 优先使用受限并行执行：遵守平台活跃子代理限制，排队溢出工作，并将与限制相关的生成错误视为背压。为不支持并行调度的平台提供顺序回退。
- [ ] 优先使用本插件提供的子代理（`ce-*`）而非平台内置。内置在各目标上名称不同（例如 Claude Code 的 `Explore` 在 Codex 通过 `spawn_agent` 的 `agent_type` 为 `explorer`，在 Pi 通过 `pi-subagents` 为 `scout`）——使用我们自己的可避免枚举成本。例外：当内置提供值得保留的显著优势时，在调用点内联列举每个平台的等价工具，以便模型在每个目标上正确路由。
### 技能中的脚本路径引用

- [ ] 在 bash 代码块中，使用相对路径引用同目录脚本（例如 `bash scripts/my-script ARG`）——不要使用 `${CLAUDE_PLUGIN_ROOT}` 或其他平台特定变量
- [ ] 所有平台都将脚本路径相对于技能目录解析；不需要环境变量前缀
- [ ] 用反引号路径引用脚本（例如 `` `scripts/my-script` ``），以便代理能定位它；不需要 Markdown 链接，因为 bash 代码块已经提供了调用

### 跨平台引用规则

此插件一次编写，然后转换为其他代理平台。命令和代理在转换过程中会被转换，但 `plugin.skills` 通常几乎按原样复制。

- [ ] 因此，在命令或代理内容中使用斜杠引用是可以接受的，只要它们指向真实发布的命令；针对目标的转换可以重新映射它们。
- [ ] 在传递的 `SKILL.md` 中，不要假设斜杠引用会为另一个平台重新映射。根据技能按原样复制后仍然有意义的方式编写引用。
- [ ] 当一个技能引用另一个技能时，优先使用语义化措辞，例如“加载 `ce-doc-review` 技能”，而不是斜杠语法。
- [ ] 仅在引用实际发布的命令或工作流（如 `/ce-work` 或 `/ce-compound`）时使用斜杠语法。

### 代理和技能中的工具选择

探索代码库的代理和技能必须优先使用本地工具而非 shell 命令。

原因：过度使用 shell 进行探索会在子代理工作流中产生可避免的权限提示；本地文件搜索、内容搜索和文件读取工具可以避免这种情况。

- [ ] 永远不要指示代理通过 shell 使用 `find`、`ls`、`cat`、`head`、`tail`、`grep`、`rg`、`wc` 或 `tree` 进行常规文件发现、内容搜索或文件读取
- [ ] 用功能类别和平台提示来描述工具，例如“使用本地文件搜索/通配符工具（例如 Claude Code 中的 Glob）”，而不是仅使用 Claude Code 特定工具名称
- [ ] 当 shell 是唯一选项时（例如 `ast-grep`、`bundle show`、git 命令），一次只指示一个简单命令——不进行动作链（`cmd1 && cmd2`、`cmd1 ; cmd2`）也不抑制错误（`2>/dev/null`、`|| true`）。有两个狭窄的例外：if/while 保护中的布尔条件（`[ -n "$X" ] || [ -n "$Y" ]`）是可以的——这属于正常的条件逻辑，而不是动作链。**产生值的预备命令**（`VAR=$(cmd1) && cmd2 "$VAR"`）在 `cmd2` 严格消费 `cmd1` 的输出且拆分需要手动在线程模型上下文中跨 bash 调用传递值时也是可以的（例如 `BODY_FILE=$(mktemp -u) && cat > "$BODY_FILE" <<EOF ... EOF`）。简单管道（例如 `| jq .field`）和输出重定向（例如 `> file`）在不掩盖失败时是可接受的
- [ ] **预解析例外**：`!` 反引号预解析命令在技能加载时运行，而非代理运行时。它们可以使用链式操作（`&&`、`||`）、错误抑制（`2>/dev/null`）和回退哨兵（例如 `|| echo '__NO_CONFIG__'`）来为模型生成干净、可解析的值。这是环境探测（CLI 可用性、配置文件读取）的首选模式，否则会需要在运行时进行链式 shell 调用。Claude Code 的安全检查会拒绝三种形状，必须在 `!` 反引号中避免：

  - **`case ... esac`** 被拒绝为 `Contains case_statement`。请使用 `&&` 链式或管道到 sed，或提取到脚本中。
  - **`[A] && B || C`**（在同一词法深度混合 `&&` 和 `||`）被拒绝为 `ambiguous syntax with command separators`（issue #710）。将 `&&` 链式包装在子 shell 中，使得顶层仅剩 `||`——`(A && B) || C`——或发出原始值，让代理的文本决定。安全形状示例： `` !`(top=$(...); [ -n "$top" ] && cat "$top/file") || echo '__SENTINEL__'` ``
  - **`$(...)` 包含双引号字符串**（例如 `basename \"$(dirname \"$common\")\"`）被拒绝为 `Unhandled node type: string`（issue #709）。将逻辑提取到 `scripts/` 下的脚本中——不要用参数展开替换（见下一个子弹点）。
  - **Bash 参数展开运算符**（`${var%pattern}`、`${var##pattern}`、`${var#pattern}`、`${var%%pattern}`、`${var/pat/repl}`、`${var:-default}` 等）被拒绝为 `Contains expansion`。仅 `${var}` 是可以的；变量名后面的运算符不行。这意味着像 `${common%/.git}`（去尾）或 `${repo##*/}`（去首）这样的路径不能在 `!` 预解析中使用。若要推导目录名或去除路径组件，请提取到脚本中。

  当逻辑非平凡时，优先提取到技能的 `scripts/` 目录下的脚本；安全检查随后仅看到 `bash <quoted-path>`，从而规避当前和未来的安全检查收紧。`tests/skill-shell-safety.test.ts` 中的测试强制执行所有四种模式。

  **对提取脚本的权限门控——从技能主体调用，而非 `!` 预解析。** 预解析形式 `bash \"${CLAUDE_SKILL_DIR}/scripts/<name>.sh\"` 通过安全检查，但在技能加载时触发 Claude Code 的权限检查，且不尊重 `defaultMode: bypassPermissions`。通过 `allowed-tools` 前置列表在 *加载时* 的可靠性不高：经验上，宽泛的 `Bash(bash *)` 模式似乎在 bypass 开启时加载，但像 `Bash(bash *upstream-version.sh)` 这样的窄文件名绑定模式在 bypass 关闭时失败。将脚本调用移到技能主体中，使其通过运行时 Bash 工具执行。为使其真正工作，需要两件事：

  1. **使用 `${CLAUDE_SKILL_DIR}` 指定脚本路径**，而不是裸相对路径。运行时 Bash 工具从用户项目的 CWD 运行，而非技能目录——`bash scripts/<name>.sh` 在经验上会因“找不到文件”而失败。`${CLAUDE_SKILL_DIR}` 环境变量在 `claude --plugin-dir` 和标准 marketplace 缓存安装中均能正确解析。
  2. **声明针对每个脚本文件名的窄 `allowed-tools` 模式**。在运行时，`allowed-tools` 授权已记录为适用，因此没有 `bypassPermissions` 的用户会跳过批准提示。按文件名绑定，而非使用宽泛的 `Bash(bash *)`。

  ```yaml
  allowed-tools: Bash(bash *upstream-version.sh), Bash(bash *currently-loaded-version.sh)
  ```

  ````markdown
  ## 步骤 1：探测 X

  通过 Bash 工具并行运行：

  ```bash
  bash "${CLAUDE_SKILL_DIR}/scripts/upstream-version.sh"
  bash "${CLAUDE_SKILL_DIR}/scripts/currently-loaded-version.sh"
  ```
  ````

  每当 `!` 预解析会调用 `bash <path>` 时使用此方法。仅为已匹配常见用户允许规则（`git status`、`gh api`、`cat <path>`、`command -v <name>`）的命令保留预解析。

- [ ] 当本地工具能完成任务时，不要为常规探索编码 shell 食谱；改为编码意图和首选工具类别
- [ ] 对于仅使用 shell 的工作流（例如 `gh`、`git`、`bundle show`、项目 CLI），当命令简单、任务范围明确且不链式时，明确的命令示例是可接受的

### 将参考材料传递给子代理

当技能协调需要代码库参考材料的子代理时，优先传递文件路径而非文件内容。子代理只读取其需要的部分。对于小型、静态且完整消费的材料（例如约 50 行以内的 JSON 模式），内容传递是可以的。

### 子代理权限模式

在调度子代理时，**除非技能明确需要特定模式（例如计划批准工作流的 `mode: \"plan\"`）**，否则在 Agent/Task 工具调用中省略 `mode` 参数。传递 `mode: \"auto\"` 或其他任何值都会覆盖用户配置的权限设置（例如其用户级配置中的 `bypassPermissions`），这从未是常规子代理调度的预期行为。省略 `mode` 允许使用用户自己的 `defaultMode` 设置。

### 从技能读取配置文件

插件配置位于仓库根目录下的 `.compound-engineering/config.local.yaml`。该文件被 git 忽略（机器本地设置），这会产生两个陷阱：

1. **路径解析**：永远不要相对于 CWD 读取配置——用户可能从子目录调用技能。始终从仓库根目录解析。在预解析命令中，使用 `git rev-parse --show-toplevel` 找到根目录。
2. **工作树**：git 忽略的文件按工作树区分。主检出的配置文件在工作树中不存在。使用 `--show-toplevel` 找到根目录：
   ```
   !`(top=$(git rev-parse --show-toplevel 2>/dev/null); [ -n "$top" ] && cat "$top/.compound-engineering/config.local.yaml" 2>/dev/null) || echo '__NO_CONFIG__'`
   ```
   `[ -n "$top" ]` 保护很重要：在非 git 仓库中，`git rev-parse` 输出为空，未受保护的 `cat "/.compound-engineering/config.local.yaml"` 会尝试读取 `/`。受保护后，子 shell 仅失败，`__NO_CONFIG__` 哨兵接管。

   注意：在工作树中，`--show-toplevel` 返回工作树路径，因此主检出的配置文件将找不到。这是可以接受的——配置是可选的，使用工作树的用户可以在其工作树中添加配置文件。以前的模式使用 `git-common-dir` 与 `${common%/.git}` 结合来推导主仓库根目录作为后备，但 bash 参数展开运算符被拒绝为 "Contains expansion"（见上文预解析例外），因此该方法在没有脚本的情况下已不可行。

   如果两条路径都没有文件，则回退到默认值——永不因缺失配置而失败或阻塞。
### 快速验证命令

```bash
# Check for broken markdown link references (should return nothing)
grep -E '\[.*\]\(\./references/|\[.*\]\(\./assets/|\[.*\]\(references/|\[.*\]\(assets/' skills/*/SKILL.md

# Check description format - should describe what + when
grep -E '^description:' skills/*/SKILL.md
```

## 添加组件

- **新技能：** 创建 `skills/<name>/SKILL.md` 并包含必需的 YAML frontmatter（`name`、`description`）。引用文件放在 `skills/<name>/references/`。将该技能添加到 `README.md` 中相应类别表格，并更新技能计数。
- **新代理：** 创建 `agents/ce-<name>.agent.md` 并包含 frontmatter（必须带 `ce-` 前缀）。将代理添加到 `README.md` 中相应主题部分（Review、Document Review、Research、Design、Workflow、Docs），并更新代理计数。

### 向此仓库添加新插件

在与 `compound-engineering` 和 `coding-tutor` 并列添加新插件时，仓库将以三种市场格式发布（Claude、Cursor、Codex）。三者必须保持一致，否则 `bun run release:validate` 在下次运行时会失败。检查清单：

- `.claude-plugin/marketplace.json` — 在 `plugins[]` 中添加插件
- `.cursor-plugin/marketplace.json` — 在 `plugins[]` 中添加插件
- `.agents/plugins/marketplace.json` — 在 `plugins[]` 中添加插件（Codex 模式：嵌套 `source: { source: "local", path: "./plugins/<name>" }`、`policy`、`category`）
- `plugins/<name>/.claude-plugin/plugin.json` — 创建包含 `name`、`version`、`description` 的文件
- `plugins/<name>/.cursor-plugin/plugin.json` — 创建包含相同 `name`、`version`、`description` 的文件
- `plugins/<name>/.codex-plugin/plugin.json` — 创建包含相同 `name`、`version`、`description` 的文件，并添加 Codex 特定字段（如有技能则 `skills: "./skills/"`，以及 `interface{}` 块）
- `.github/release-please-config.json` — 添加 `plugins/<name>` 包条目，并为所有三个 plugin.json 路径设置 `extra-files`
- `.github/.release-please-manifest.json` — 为新包添加初始版本条目
- `src/release/metadata.ts` — 在 `syncReleaseMetadata` 中扩展一个交叉检查目标，用于新插件（遵循 `codexPluginTargets` 模式）
- 运行 `bun run release:validate` 并确认它报告新的清单且无漂移

验证器强制执行：三大市场的插件列表保持一致；每个插件的三个 plugin.json 文件中的 name / version / description 保持一致；以及 Codex 清单中声明的任何 `skills:` 目录的存在。请注意，只有 `description` 的漂移会在 `write: true` 时自动纠正——版本漂移仅为检测，因为 release-please 负责写入。

## Beta 技能

Beta 技能使用 `-beta` 后缀并设置 `disable-model-invocation: true`，以防止意外自动触发。请参阅 `docs/solutions/skill-design/beta-skills-framework.md` 了解命名、验证和推广规则。

**关于非 Beta 使用 `disable-model-invocation` 的注意事项：** 该标志会阻止通过 Skill 工具进行的所有模型发起的调用，包括来自 `/loop` 的计划重新进入。只有用户直接输入斜杠命令才会绕过它。如果某个技能打算被调度（例如 `resolve-pr-feedback`），请不要设置此标志——依赖描述的具体性和参数要求来防止意外自动触发。

### 稳定/ Beta 同步

在修改具有 `-beta` 对应版本（或相反）的技能时，始终检查另一版本，并在提交前**明确说明同步决策**——例如，“已传播到 beta — 共享测试指导”或“未传播 — 这是实验性委托模式 beta 用于测试”。同步到两者、仅稳定版或仅 beta 版均为有效结果。目标是有意识的推理，而非默认规则。

## 已记录的解决方案

`docs/solutions/` 存放过去问题的已记录解决方案——错误、架构模式、设计模式、工具决策、约定、工作流实践以及其他机构知识。条目使用 YAML frontmatter，字段包括 `module`、`tags` 和 `problem_type`。知识跟踪的 `problem_type` 值为 `architecture_pattern`、`design_pattern`、`tooling_decision`、`convention`、`workflow_issue`、`developer_experience`、`documentation_gap` 和 `best_practice`（默认）。错误跟踪的值包括 `build_error`、`test_failure`、`runtime_error`、`performance_issue`、`database_issue`、`security_issue`、`ui_bug`、`integration_issue` 和 `logic_error`。在设计新解决方案前请先搜索此目录，以便机构记忆在变更中累积。

## 文档

请参阅 `docs/solutions/plugin-versioning-requirements.md` 了解详细的版本控制工作流程。
