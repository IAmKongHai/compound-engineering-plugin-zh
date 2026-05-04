# HITL 审核模式

人机协作迭代循环，用于通过 Proof 共享的 Markdown 文档。  
可以由上游技能 (`ce-brainstorm`, `ce-ideate`, `ce-plan`) 调用，交付其生成的草稿；也可以直接由用户调用，要求对已存在于磁盘上的 Markdown 文件进行迭代（“share this to proof and iterate”，“HITL this doc with me”）。  
两种情况的机制相同：上传本地文档，让用户在 Proof 的 Web UI 中注释，作为线程回复和跟踪编辑的形式摄取反馈，并将最终文档同步回磁盘。  
此模式假设已存在本地 Markdown 文件。没有“从零开始”的入口——如果用户想要一个全新的文档，先使用正常的 Proof 创建工作流创建一个，然后再调用 HITL。  
在请求 HITL 审核模式时加载此文件——无论是由上游调用者还是直接由用户。

## 调用合同

**Inputs:**

- **Source file path**（必填）：本地 Markdown 文件的绝对路径或相对仓库路径。当上游调用者调用此模式时，它会显式传递路径。若用户直接调用（“share that doc to proof and let's iterate”），则从对话上下文推断路径——即用户刚引用、创建或编辑的文件。如果不确定，请询问用户是哪一个文件。
- **Doc title**（必填）：Proof 文档的显示标题。上游调用者会显式传递；在直接用户调用时，默认使用文件的 H1 标题，若无 H1 则退回到文件名（去掉扩展名）。
- **Recommended next step**（可选，调用者特定）：调用者希望在最终终端输出中回显的简短字符串（例如，“Recommended next: `/ce-plan`”）。在直接用户调用时不使用——终端报告仅总结迭代并询问下一步。

代理身份固定，不可更改：每个 API 调用都使用代理 ID `ai:compound-engineering` 和显示名称 `Compound Engineering`。调用者不能覆盖此设置。

**Return shape**（用于上游调用者恢复交接；在直接调用时也显示给用户终端）：

- `status`: `proceeded` | `done_for_now` | `aborted`
- `localPath`: 源文件路径（与输入相同）
- `localSynced`: 若第5阶段将审核后的文档写回 `localPath`，则为 `true`；若用户拒绝同步且本地文件已过时，则为 `false`。仅在 `proceeded` 时出现。
- `docUrl`: Proof 文档的 tokenUrl
- `openThreadCount`: 文档中仍未解决的线程数量
- `revision`: 结束同步后的最终文档修订号（仅在 `proceeded` 时出现）

## 阶段 1：上传并等待

1. 将本地 Markdown 文件读入内存。将此内容记为 `uploadedMarkdown`——第5阶段将与之比较，以检测会话期间是否有任何更改。  
2. `POST https://www.proofeditor.ai/share/markdown`，请求体为 `{title, markdown}` → 捕获 `slug`、`accessToken`、`tokenUrl`  
3. `POST /api/agent/{slug}/presence`，请求头 `X-Agent-Id: ai:compound-engineering`、`x-share-token: <token>`，请求体 `{"name":"Compound Engineering","status":"reading","summary":"Uploaded doc for review"}`  
4. 在终端中显著显示：  

   ```text
   Doc ready for review: <tokenUrl>
   ```

5. 使用平台的阻塞式提问工具询问用户：`AskUserQuestion` 在 Claude Code（如果其模式未加载，先调用 `ToolSearch` 并 `select:AskUserQuestion`），`request_user_input` 在 Codex，`ask_user` 在 Gemini，`ask_user` 在 Pi（需要 `pi-ask-user` 扩展）。如果工具包中不存在阻塞工具或调用错误（例如 Codex 编辑模式），则回退到仅在聊天中呈现选项——不是因为模式加载需要。永不静默跳过问题。  

   **问题：**“在 Proof 中高亮文本以留下评论。代理将读取每条评论，在线程中回复或应用修复，然后将更改同步回您的本地文件。接下来怎么办？”  

   **选项：**  
   - **我已完成反馈 — 阅读并应用**  
   - **我没有反馈 — 继续**  

   如果用户仍在审阅，则保持提示打开——阻塞式提问自然等待。第三个“仍在工作”选项将是一个无操作包装器。  

   在 **我没有反馈 — 继续**：跳转到第5阶段（结束同步）；返回给调用者 `status: proceeded`。  
   在 **我已完成反馈**：继续到第2阶段。

## 阶段 2：摄取通道

一次对当前文档状态的单次通道。确定性、幂等性，可从标记推导——无会话缓存，无侧车状态。  
在通道开始时，将 presence 更新为 `status: "acting"`，并附上简短摘要，例如 `"Reading your feedback"`，以便任何观看 Proof 选项卡的人看到代理正在实时处理他们的评论。在第3阶段终端报告之前，将 status 更新为 `"waiting"`，让选项卡显示“球在你手中”，同时终端询问下一步。与第1阶段相同的 `POST /presence` 调用，只是不同的 `status`/`summary`。

### 2.1 读取新状态

```
GET /api/agent/{slug}/state
Headers: x-share-token: <token>
```

捕获：  
- `markdown`（当前正文——包括任何用户直接编辑和已接受的建议）  
- `revision`  
- `marks`（以 markId 为键的对象）  
- `mutationBase.token`——本轮变更所需的 baseToken  

### 2.2 确定需要关注的标记

过滤 `marks`，仅保留满足 **全部** 条件的条目：  
- `by` 以 `human:` 开头（由人类撰写，而非代理）  
- `resolved` 为 `false`  
- 要么 `thread` 中没有任何 `ai:*` 身份的条目，**或** `thread` 中最新条目由 `human:*` 撰写，且其 `at` 时间戳比最新的 `ai:*` 条目更晚（用户对先前代理回复作出了回应）  

跳过其他所有情况。代理撰写的标记、已解决的线程，以及已回复且没有新的人工回应的线程已完成。

### 2.3 读取每个标记并决定如何回应

HITL 的目的在于为用户提供一种自然的方式来引导文档，而无需将每个决策拖到终端。大多数反馈可以自动应用。只有在代理确实无法单独做出自信判断时才升级。  
真实反馈混合了多种类型——“这是错误的，改名为 Y”既是异议也是指令；“为什么 X？我更喜欢 Z”既是问题也是建议。不要强行分类。阅读评论文本、锚定的 `quote` 以及任何先前的线程回复，然后决定：  

**代理能否直接自信地应用修复？** 祈使句（“rename X to Y”， “remove this”， “add a section about Z”）通常符合条件。执行编辑，回复一行摘要说明更改内容，随后解决。  

**这是一个有明确答案的问题吗？** 在线程中回答。如果答案可以独立成立，则解决。若回答引出用户需要权衡的新决策，则保持开放并在终端报告中呈现。  

**这是一个分歧吗？**（“这是错误的”， “与 §2 矛盾”， “这行不通”）。将主张与当前内容进行评估。若代理同意，则修正并回复 “Agreed — updated to X”。若代理不同意，则给出理由并保持开放。不要在未评估的情况下默默应用异议——其根本意义在于用户标记它 *因为* 他们认为计划错误。  

**意图确实不清楚吗？** 首先尝试最合理的解释，执行并回复 “I read this as X — let me know if I should revert.” 当风险低时，这比来回更便宜。仅在不同解释导致显著不同结果时才请求澄清。提问时，若选项离散可使用平台的阻塞式提问工具进行快速多选；若更自然为自由形式回复，则留作开放线程评论。无论如何，线程保持开放，以便下一轮拾取用户回复。  

**不变式：** 每个需要关注的标记在通道结束时都在其线程中得到代理回复。未回复 = “仍待处理”——下一轮会重新分类。这使循环在没有侧车的情况下保持幂等：标记状态即为状态。即使代理不同意或无法决定，也要回复（给出理由或提问）而非静默跳过。  

**并行化独立线程操作。** 对不同标记的 `comment.reply` 和 `comment.resolve` 不冲突——它们触及不同的线程状态，一个标记的 stale `baseToken` 不会污染另一个（重试 `STALE_BASE` 代价低，按标记本地）。当有超过约 3 个需要关注的标记且分类为普通回复或解决时，可并行派发——可在一次回合中使用多次工具调用，或通过子代理（Claude Code 的 `Agent`/`Task`，Codex 的 `spawn_agent`，Pi 的 `subagent`）。保持块级变更（`suggestion.add`、`/edit/v2`）顺序执行或批量通过一次 `/edit/v2` 调用——并发块编辑会使彼此的 `baseToken` 失效并强制重试，它们的交互更易于按顺序推理。

### 2.4 应用编辑

用户正在协作编辑文档，而非等待批准。每个变更都与实时客户端协同工作——仅整个文档的 `rewrite.apply` 被限制。选择与意图匹配的工具：  

**默认：`suggestion.add` 并设置 `status: "accepted"`** 用于基于引用锚点的内容更改（改写、重命名、澄清、纠正、内联添加一句）。一次调用即可创建跟踪建议标记并提交更改。用户看到已提交文本（无需等待批准），标记作为审计轨迹保留，带有每次编辑的归属和一键拒绝-回滚。此为 HITL 自动应用编辑的正确原语——为用户提供可逆轨迹，无需再次审阅。  

```json
{"type":"suggestion.add","kind":"replace","quote":"<anchor>","content":"<new>","by":"ai:compound-engineering","status":"accepted","baseToken":"<token>"}
```

使用 `kind: "insert" | "delete" | "replace"` 视情况而定；三者均支持 `status: "accepted"`。  

**仅在轨迹明显错误或技术受阻时使用 `/edit/v2` 静默**：  
- **需要原子性**——多个协调编辑必须一起提交或全部不提交（例如，插入新章节 + 更新另一块中的引用 + 删除过时段落）。`/edit/v2` 接收 `operations` 数组，原子提交；单独的 `suggestion.add` 调用可能部分成功。  
- **预先自我纠正**——代理在用户查看文档之前修正自己的输出（例如，在摄取通道中途发现错误）。跟踪标记会暗示“曾有旧版本”，这对用户而言具有误导性。  
- **纯结构插入且无引用锚点**——在不存在现有文本作为锚点的情况下添加全新块/章节。`suggestion.add` 需要 `quote`；`/edit/v2` 提供 `insert_before` / `insert_after`，以块 `ref` 为键。  
- **结构化列表项或块删除**——`suggestion.add` 的 `kind: "delete"` 仅删除列表项内部文本；项目符号（`*`、`-` 或数字 `1.`）仍留为孤立行。使用 `/edit/v2 delete_block` 删除整个块，或使用 `find_replace_in_block` 以干净方式切除项目及其周围空白。  

```bash
# 获取块引用和 baseToken 的快照
curl -s "https://www.proofeditor.ai/api/agent/{slug}/snapshot" -H "x-share-token: <token>"
# 应用
curl -X POST "https://www.proofeditor.ai/api/agent/{slug}/edit/v2" \
  -H "Content-Type: application/json" -H "x-share-token: <token>" \
  -H "X-Agent-Id: ai:compound-engineering" -H "Idempotency-Key: <uuid>" \
  -d '{"by":"ai:compound-engineering","baseToken":"<token>","operations":[...]}'
```

Per-op body shape (singular `block` for `replace_block`; plural `blocks:[{markdown},...]` for anything that can add content; the server returns 422 on the wrong shape):

```json
{"op":"replace_block","ref":"b8","block":{"markdown":"new content"}}
{"op":"insert_after","ref":"b3","blocks":[{"markdown":"new block"}]}
{"op":"insert_before","ref":"b3","blocks":[{"markdown":"new block"}]}
{"op":"delete_block","ref":"b6"}
{"op":"find_replace_in_block","ref":"b4","find":"old","replace":"new","occurrence":"first"}
{"op":"replace_range","fromRef":"b2","toRef":"b5","blocks":[{"markdown":"..."}]}
```

Block `ref` 值会随修订漂移——在每次 `/edit/v2` 调用前，如果自上次快照后有任何写入，请重新获取 `/snapshot` 以获取新 refs。
**批量机械扫荡 — 优先使用一次 `/edit/v2` 调用而不是 N 次 `suggestion.add` 调用。** 当统一更改影响超过约 5 个块（emdash 扫荡、跨文档术语重命名、标题样式规范化）时，将其批量处理为单个 `/edit/v2`，包含多个 `operations`。一次往返，一次原子提交，一条审计记录 — 与 N 次单独的 ops-endpoint 调用、N 次 baseToken 读取（没有下面的缓存）以及 N 次跟踪标记相比，后者是同一逻辑更改的多次操作。使用 `suggestion.add` + `accepted` 当编辑是不同且有锚点时（每个都值得自己的拒绝-回滚路径）；当它们是同一机械规则的变体时使用 `/edit/v2` 批处理。

**使用待处理的 `suggestion.add`（无状态）** 当更改足够需要判断敏感，代理想在提交前获得明确的用户批准 — 在 HITL 中很少见，因为自动应用编辑的目的就是减少往返。大多数判断敏感的情况更适合通过留下线程并提出澄清性问题来处理。

**`rewrite.apply` 在实时审查期间不需要。** 它已经被 `LIVE_CLIENTS_PRESENT` 阻止。

**变更要求（每一次写入，包括回复和解决）：**

- 顶层字段是 `/ops` 上的 `type`；`/edit/v2` 上的 `operations[].op`。不要混用。
- 包含来自 `/state.mutationBase.token`（或 `/snapshot.mutationBase.token` 用于 `/edit/v2`）的 `baseToken`。
- 设置 `by: "ai:compound-engineering"` 并在头部添加 `X-Agent-Id: ai:compound-engineering`。
- 包含一个 `Idempotency-Key` 头（每个逻辑写入使用新的 UUID）。在已验证的相同负载重试时重用相同的键；对新的逻辑写入使用新的键。
- 回复：`{"type":"comment.reply","markId":"<id>","by":"ai:compound-engineering","text":"..."}`。解决：`{"type":"comment.resolve","markId":"<id>","by":"ai:compound-engineering"}`。如有需要重新打开：`{"type":"comment.unresolve", ...}`。

**在任何错误后重试时先验证，再重试。** Proof API 可以规范提交并仍然返回非 2xx 或带有 `collab.status: "pending"` 的 202；网络超时可能在服务器已写入后触发。未先验证就重试是导致重复标记（同一评论两次、同一建议两次）的最常见原因，随后需要手动清理。

- 对于 `STALE_BASE` / `BASE_TOKEN_REQUIRED` / `MISSING_BASE` / `INVALID_BASE_TOKEN`：预提交，令牌相关。重新读取 `/state`，使用新的 `baseToken` 发送相同的负载，重试一次。下面的 `mutate()` 辅助函数会自动重试这些。
- 对于 `ANCHOR_NOT_FOUND` / `ANCHOR_AMBIGUOUS`：预提交，但 `quote` 不再唯一匹配。仅重新读取不足；调用者必须在重试前收紧或重新生成锚点。辅助函数会抛出错误而不是自动重试。
- 对于 `INVALID_OPERATIONS` / `INVALID_REQUEST` / `INVALID_REF` / `INVALID_BLOCK_MARKDOWN` / `INVALID_RANGE` / `INVALID_MARKDOWN` / 422：负载错误。不要重试 — 修正负载并发送新的写入。
- 对于 `COLLAB_SYNC_FAILED` / `REWRITE_BARRIER_FAILED` / `PROJECTION_STALE` / `INTERNAL_ERROR` / 5xx / 网络错误 / 超时 / **202 并带有 `collab.status: "pending"`**：写入可能已成功。重新读取 `/state`，与预期更改进行差异比较（标记是否存在？建议是否已应用？引用是否已替换？），仅在服务器实际上未提交时才重试。如果差异显示写入已生效，即使响应说不成功，也将该调用视为成功。

**当循环中断时。** 如果在重新读取并进行验证后仍持续失败，或两次读取对状态不一致，调用 `POST https://www.proofeditor.ai/api/bridge/report_bug`，并提供请求 ID、slug 和原始响应体，然后再回退。不要静默跳过 — 这会丢失用户依赖的审计轨迹。

## 第 3 阶段：终端报告

基于异常。不要重放用户已在 Proof 文档中看到的内容 — 每个线程的完整推理都在那儿。终端用于用户接下来需要做出的决策。

每份报告涵盖三件事，用自然的方式描述当前状态：

- **已处理的内容**（例如，已解决的评论数量，是否有自动应用的编辑）
- **仍然开放的** — 如果还有任何升级，分别给出一行锚定引用和一行代理的回复或问题。完整上下文保留在 Proof 线程中
- **文档 URL** — 始终包含；用户可能已关闭标签页

保持整个报告一目了然。自然会出现三种常见形态：

- 一次干净通过，所有内容已处理，压缩为一行加文档 URL
- 一次升级通过，先给出一行已处理摘要，然后紧凑列出开放线程
- 一次没有新反馈的通过，仅说明并指向文档

用与情境匹配的语气来表述，而不是套用模板 — “已处理 4 条，仍需你处理 1 条” 和 “全部 5 条已处理，文档已就绪” 都可以。

## 第 4 阶段：下一信号提示

使用平台的阻塞式提问工具向用户提问：Claude Code 中的 `AskUserQuestion`（如果其模式未加载，先调用 `ToolSearch` 并 `select:AskUserQuestion`），Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展）。仅在工具包中不存在阻塞工具或调用错误（例如 Codex 编辑模式）时才回退到在聊天中呈现选项 — 而不是因为需要加载模式。永不静默跳过提问。

**问题：** “将已审查的文档同步回 `<localPath>`？Proof 已包含你的审查更改；本地仍保留预审复制。”

提供覆盖这些意图的选项 — 使用具体的面向用户的标签，而非代理内部术语（不要使用“end-sync”、“ingest pass”等）。仅包含符合当前状态的选项。保持标签为祈使句且第三人称（不要使用 “I'll” / “I'm” — 在工具驱动的菜单中无法判断说话者是用户还是代理），并保持 `[短标签] — [描述]` 的形状在每个选项中保持一致。不会提供“仍在工作，稍后回来”选项：阻塞式问题已在等待，因此该选项将是无操作包装器。

- **讨论** → `讨论 — 在终端中逐步浏览开放线程`
  通过终端讨论开放线程；代理将决策回显到 Proof 线程。仅在存在升级时有用。
- **继续** → `保存 — 将已审查的文档保存回本地文件`
  前往第 5 阶段结束同步。如果升级仍然开放，在标签中注明（例如 `Save with 3 threads still open`），让用户明确接受权衡，而不是通过嵌套确认。
- **再一次** → `重新检查 — 在 Proof 中查找新评论`
  重新读取状态并重新摄取。即使在一次干净通过后也值得提供，因为用户可能在报告渲染时添加了评论。
- **暂时完成** → `暂停 — 停止而不保存`
  停止而不同步；返回给调用者 `status: done_for_now`，不进行结束同步。

## 第 5 阶段：结束同步

在用户选择 **继续** 时运行。在提示任何内容之前，检查 Proof 内容是否实际上与上传的内容不同 — 如果没有，则没有需要同步的内容，也没有理由询问。

1. 获取当前状态：`GET /api/agent/{slug}/state`，使用 `x-share-token: <token>`。将完整响应体保存到临时文件（`$STATE_TMP`），以便后续可以将 markdown 字节直接流式写入磁盘，而不通过 `$(...)`（这会去除尾部换行）。从该文件中提取 `state.revision` 到 `$REVISION`。读取该文件中的 `state.markdown`，用于步骤 2 的比较。

2. 将 `state.markdown` 与 `uploadedMarkdown`（在第 1 阶段捕获）进行比较。

   **如果相同** — 会话期间没有内容更改。完全跳过同步提示。显示：

   ```
   没有更改需要同步。本地文件未更改。
   文档: <tokenUrl>
   ```

   设置 presence `status: completed`，summary `"审查完成，无更改"`。返回给调用者 `status: proceeded`，`localSynced: true`（本地与 Proof 匹配 — 无需写入，本地不 stale），`revision: <state.revision>`，以及其余标准字段。

   **如果不同** — 继续到步骤 3。

3. 使用平台的阻塞式提问工具：Claude Code 中的 `AskUserQuestion`（如果其模式未加载，先调用 `ToolSearch` 并 `select:AskUserQuestion`），Codex 中的 `request_user_input`，Gemini 中的 `ask_user`，Pi 中的 `ask_user`（需要 `pi-ask-user` 扩展）。仅在工具包中不存在阻塞工具或调用错误（例如 Codex 编辑模式）时才回退到在聊天中呈现选项 — 而不是因为需要加载模式。永不静默跳过提问。

   **问题：** “将已审查的文档同步回 `<localPath>`？Proof 已包含你的审查更改；本地仍保留预审复制。”

   **选项：**

   - **是的，立即同步**（默认，推荐）
   - **暂不，我稍后拉取**（返回给调用者 `localSynced: false`）

   为什么需要额外提示：用户可能在数小时前开始审查，已失去对本地文件的跟踪。简短确认使文件写入可见，而不是在之前点击 Proceed 时的静默副作用。调用者通过 `localSynced` 信号，后续工作流可以警告本地已 stale。

   在 **是的，立即同步** 时，写入获取的 markdown 到本地 — 参见 `Workflow: Pull a Proof Doc to Local` 在 `SKILL.md`：

   ```bash
   # $STATE_TMP 是保存第 1 步 /state 响应的临时文件。
   TMP="${SOURCE}.proof-sync.$$"
   jq -jr '.markdown' "$STATE_TMP" > "$TMP" && mv "$TMP" "$SOURCE"
   rm "$STATE_TMP"
   ```

   使用 `jq -jr` 直接从已保存的状态文件流式读取 `.markdown` 字节 — 不要将 markdown 捕获到 shell 变量中，因为 `$(...)` 会去除尾部换行并破坏写入。`$REVISION`（在步骤 1 中单独提取）安全保留为变量；它是一个不透明标量。

   在 **暂不** 时，跳过写入（仍然清理 `$STATE_TMP`）。

   设置 presence `status: completed`，summary `"审查已同步到 <localPath>"`（或 `"审查完成，本地未更新"` 如果同步被拒绝）以便 Proof UI 显示循环已完成。

   显示以下之一：

   同步成功：
   ```
   文档已同步到 <localPath>（修订版 <N>）。
   文档: <tokenUrl>
   ```

   拒绝同步：
   ```
   审查完成。本地文件保持原样 — 准备好后从 Proof 拉取。
   文档: <tokenUrl>
   ```

   返回给调用者：

   ```
   status: proceeded
   localPath: <source>
   localSynced: true | false
   docUrl: <tokenUrl>
   openThreadCount: <K>
   revision: <N>
   ```

不要删除 Proof 文档。它仍然是持久的审查记录；调用者的工作流可能想要链接回它。
## 食谱

### BaseToken 感知的变更

从最近一次 `/state` 读取中重用 `baseToken`。仅在 `STALE_BASE` / `BASE_TOKEN_REQUIRED` 时重新读取。对于一次摄取过程，这意味着在第 2.1 阶段只读取一次 `/state`，随后所有变更都使用该值，而不是为每个变更读取 N 次。

有两种重试类别，它们的行为不同。下面的助手仅涵盖安全类别；含糊类别需要调用方提供验证器，因为“这次写入是否成功”取决于负载内容（查看 markId、引用替换、线程回复等）。

```bash
SLUG=<slug>
TOKEN=<accessToken>
AGENT_ID=ai:compound-engineering
BASE=<cached from most recent /state or /snapshot read>

mutate() {
  local PAYLOAD="$1"  # 不包含 baseToken 的 jq 模板
  local IDEM_KEY BODY RESP CODE
  # 每个逻辑写入（每次 mutate() 调用）使用新的 Idempotency-Key。随后仅在该单次写入的重试中重用该键——不跨不同负载，否则服务器会将不同写入视为重复并静默丢弃后续编辑。
  IDEM_KEY=$(uuidgen)
  BODY=$(jq -n --arg base "$BASE" --argjson payload "$PAYLOAD" '$payload + {baseToken: $base}')
  RESP=$(curl -s -X POST "https://www.proofeditor.ai/api/agent/$SLUG/ops" \
    -H "Content-Type: application/json" \
    -H "x-share-token: $TOKEN" \
    -H "X-Agent-Id: $AGENT_ID" \
    -H "Idempotency-Key: $IDEM_KEY" \
    -d "$BODY")
  CODE=$(printf '%s' "$RESP" | jq -r '.code // .error // empty')
  # 预提交阶段的 token 相关错误——可以安全地使用相同负载和新的 baseToken 自动重试。锚点错误（ANCHOR_NOT_FOUND、ANCHOR_AMBIGUOUS）也属于预提交，但需要更精确的引用，因此会被抛出而不是自动重试。
  if [ "$CODE" = "STALE_BASE" ] \
    || [ "$CODE" = "BASE_TOKEN_REQUIRED" ] \
    || [ "$CODE" = "MISSING_BASE" ] \
    || [ "$CODE" = "INVALID_BASE_TOKEN" ]; then
    BASE=$(curl -s "https://www.proofeditor.ai/api/agent/$SLUG/state" \
      -H "x-share-token: $TOKEN" | jq -r '.mutationBase.token')
    BODY=$(jq -n --arg base "$BASE" --argjson payload "$PAYLOAD" '$payload + {baseToken: $base}')
    RESP=$(curl -s -X POST "https://www.proofeditor.ai/api/agent/$SLUG/ops" \
      -H "Content-Type: application/json" \
      -H "x-share-token: $TOKEN" \
      -H "X-Agent-Id: $AGENT_ID" \
      -H "Idempotency-Key: $IDEM_KEY" \
      -d "$BODY")
  fi
  printf '%s' "$RESP"
}
```

`Idempotency-Key` 在每次调用的顶部生成（每个逻辑写入一个键）。同一次调用内的重试会重用该键，以便服务器可以合并重复的 TCP 级别发送，但后续针对不同负载的 `mutate()` 会获得自己的键。若在函数外部生成键，则所有调用共享同一键，服务器会将第二次及之后的写入视为第一次的重复并静默丢弃。

**含糊失败（不在上述预提交错误集合之外的任何情况——`COLLAB_SYNC_FAILED`、`INTERNAL_ERROR`、5xx、网络超时、202 并带有 `collab.status: "pending"`）：** 不要从此助手重试。在调用方重新读取 `/state`，将标记/内容与预期更改进行差异比较，只有当差异证明没有任何更改落地时才重新发起写入。示例模式：

```bash
# 在 comment.add 出现含糊失败后，引用为 "X" 文本为 "Y"：
STATE=$(curl -s "https://www.proofeditor.ai/api/agent/$SLUG/state" \
  -H "x-share-token: $TOKEN")
LANDED=$(printf '%s' "$STATE" | jq --arg q "X" --arg t "Y" \
  '[.marks[]? | select(.by == "ai:compound-engineering" and .quote == $q and (.thread[0].text // .text) == $t)] | length')
if [ "$LANDED" -gt 0 ]; then
  echo "已应用 — 跳过重试。"
else
  # 可以使用新的 BASE 安全重试。
  ...
fi
```

匹配负载识别字段（`comment.add` 的引用 + 文本；`suggestion.add` 的引用 + 内容；`comment.reply` 的 markId + 文本；`/edit/v2` 的块序号 + markdown）。当没有此类不变量时，优先保留写入未完成并在终端报告中显示，而不是冒着产生重复的风险。

### 检查响应时的 jq 小陷阱

在使用 jq 的 `//` 备用运算符从 API 响应中提取字段时，需在对象构造器内部加括号——jq 会把 `{markId: .markId // .result.markId}` 解析为语法错误。请使用 `{markId: (.markId // .result.markId)}`，或在对象外部提取值：`jq -r '.markId // .result.markId'`。

### 身份

所有操作必须包含：  
- 请求体中 `by: "ai:compound-engineering"`  
- 请求头中 `X-Agent-Id: ai:compound-engineering`（存在性必需；建议用于操作以保持一致归因）  

显示名称 `Compound Engineering` 通过 `POST /presence` 并携带 `{"name":"Compound Engineering", ...}` 绑定。上传后仅需设置一次；随后所有操作都会继承。
