---
name: ce-proof
description: 通过 Proof（proofeditor.ai 上的协作 Markdown 编辑器）创建、共享、查看、评论、编辑并运行人机交互审查循环。使用时用户想在 Proof 中渲染或查看本地 Markdown 文件、获取共享 Markdown 的 URL、在 Proof 文档上协作迭代、在 Proof 中评论或建议编辑、对规范/计划/草稿进行人机交互审查、将 Proof 文档同步回本地，或从 proofeditor.ai URL 工作。触发词包括“view this in proof”、“share to proof”、“iterate with proof”或“HITL this doc”，以及 ce-brainstorm / ce-ideate / ce-plan 交接的人机审查。也匹配明确请求渲染/共享 Markdown 审查界面的情况，即使用户未命名 Proof。不要在“proof”表示证据、数学/逻辑证明、举证责任、概念验证，或仅“proofread this”请求（期望内联文本审查）时触发。
allowed-tools:
  - Bash
  - Read
  - Write
  - WebFetch
---

# Proof - 协作 Markdown 编辑器

Proof 是一个供人类和代理协作编辑的文档编辑器。它支持两种模式：

1. **Web API** - 通过 HTTP 创建和编辑共享文档（无需安装）
2. **Local Bridge** - 通过 localhost:9847 驱动 macOS Proof 应用

## 身份与归属

对 Proof 文档的每一次写入都必须归属。两个字段携带代理的身份：

- **机器 ID (`by` 在每个操作中，`X-Agent-Id` 头部)：** `ai:compound-engineering` — 稳定、全小写、连字符分隔、机器可解析。出现在标记、事件和 API 响应中。
- **显示名称 (`name` 在 `POST /presence` 中)：** `Compound Engineering` — 人类可读，显示在 Proof 的存在芯片和评论作者徽章中。

通过使用 `X-Agent-Id` 头部向 presence 发送 POST 请求一次性设置每个文档会话的显示名称；Proof 将该名称绑定到该代理 ID，持续整个会话。这些值是此技能任何调用者的默认值；运行 HITL 审查（`references/hitl-review.md`）的调用者如果需要不同的子代理拥有文档，可以传递不同的 `identity` 对。不要使用 `ai:compound` 或其他临时变体——身份保持统一，除非调用者明确覆盖。

## 人机交互审查模式

对现有本地 Markdown 文件进行人机交互迭代：上传到 Proof，让用户在 Proof 的 Web UI 中注释，作为线程回复和跟踪编辑的反馈，并将最终文档同步回磁盘。有两个入口点，机制相同——在任何情况下加载 `references/hitl-review.md` 以获取完整的循环规范（调用合同、标记分类、幂等摄取通道、基于异常的终端报告、结束同步原子写入）。

- **直接用户请求** — 用户直接提及本地 Markdown 文件并请求通过 Proof 协作迭代的短语，例如 "share this to proof so we can iterate"、"iterate with proof on this doc"、"HITL this file with me"、"let's get feedback on this in proof"、"open this in proof editor so I can review"。文件为用户刚创建、编辑或引用的任何 Markdown；若不明确，请询问文件。此为一级入口点——无需上游调用者。
- **上游技能交接** — `ce-brainstorm`、`ce-ideate` 或 `ce-plan` 完成草稿后，将其交给人机审查，明确传递文件路径和标题。

## Web API（主要用于共享）

### 创建共享文档

不需要身份验证。返回带访问令牌的可共享 URL。

```bash
# 创建共享文档
curl -X POST https://www.proofeditor.ai/share/markdown \
  -H "Content-Type: application/json" \
  -d '{"title":"My Doc","markdown":"# Hello\n\nContent here."}'
```

**响应格式：**

```json
{
  "slug": "abc123",
  "tokenUrl": "https://www.proofeditor.ai/d/abc123?token=xxx",
  "accessToken": "xxx",
  "ownerSecret": "yyy",
  "_links": {
    "state": "https://www.proofeditor.ai/api/agent/abc123/state",
    "ops": "https://www.proofeditor.ai/api/agent/abc123/ops"
  }
}
```

使用 `tokenUrl` 作为可共享链接。`_links` 给出确切的 API 路径。

### 读取共享文档

```bash
curl -s "https://www.proofeditor.ai/api/agent/{slug}/state" \
  -H "x-share-token: <token>"
```

### 编辑共享文档

所有操作都发送到 `POST https://www.proofeditor.ai/api/agent/{slug}/ops`

**注意：** 使用 `/api/agent/{slug}/ops` 路径（来自创建响应中的 `_links`），而不是 `/api/documents/{slug}/ops`。

**受保护文档的身份验证：**

- 头部：`x-share-token: <token>` 或 `Authorization: Bearer <token>`
- 令牌来自 URL 参数：`?token=xxx` 或创建响应中的 `accessToken`
- 头部：`X-Agent-Id: ai:compound-engineering`（存在时必需；在 ops 中包含以保持一致归属）

**线格式提醒。** `/api/agent/{slug}/ops` 使用顶层 `type` 字段；`/api/agent/{slug}/edit/v2` 使用 `operations` 数组，每个条目都有 `op`。不要混用——向 `/ops` 发送 `op` 会返回 422。

**每个变更都需要 `baseToken`。** 重复使用最近一次 `/state` 或 `/snapshot` 读取的 `mutationBase.token`——令牌不会在几秒内失效，`STALE_BASE` 是可恢复错误。在 `BASE_TOKEN_REQUIRED` 或 `STALE_BASE` 时，重新读取并使用相同负载和新的 `baseToken` 重试一次。仅在本会话中没有先前读取时才进行预变更读取。参见 `references/hitl-review.md` 中的 baseToken 配方。

`/edit/v2` 块引用是另一个问题：它们可能在修订之间漂移，因此在块编辑前，如果自上一次快照以来有任何写入，请重新获取 `/snapshot` 以获取新引用。

**变更错误后的重试纪律——重试前先验证。** 错误响应并不证明没有写入。

- `STALE_BASE`、`BASE_TOKEN_REQUIRED`、`MISSING_BASE`、`INVALID_BASE_TOKEN` — 预提交，令牌相关。重新读取 `/state` 并使用相同负载和新的 `baseToken` 重试一次。通用 mutate 帮助程序可以自动重试这些。
- `ANCHOR_NOT_FOUND`、`ANCHOR_AMBIGUOUS` — 预提交，但 `quote` 不再唯一匹配内容。仅重新读取并不能帮助；调用者必须在重试前收紧或重新生成锚点。不要盲目自动重试。
- `INVALID_OPERATIONS`、`INVALID_REQUEST`、`INVALID_REF`、`INVALID_BLOCK_MARKDOWN`、`INVALID_RANGE`、`INVALID_MARKDOWN`、422 — 预提交，但负载错误。不要盲目重试；先修复负载。
- `COLLAB_SYNC_FAILED`、`REWRITE_BARRIER_FAILED`、`PROJECTION_STALE`、`INTERNAL_ERROR`、5xx、网络超时，以及任何 **202 且 `collab.status: "pending"`** — 即使调用看似失败，规范文档可能已被写入。在任何重试前，重新读取 `/state` 并检查所需标记/编辑是否已存在；仅在不存在时重试。
- `Idempotency-Key`（见下文）可防止在同一请求上重复应用（例如 TCP 级别重试）。如果你构造新的请求体并发送第二次调用——那是新的逻辑写入，使用新键——则无效。

重复标记事件通常来自在超时后重试 `comment.add` 或 `suggestion.add` 而未验证。若有疑问：重新读取、比较差异，然后决定。

**`Idempotency-Key` 头**建议在每次变更上使用，以实现安全的自动化重试；当 `/state.contract.idempotencyRequired` 为 true 时必需。重试相同逻辑写入（相同负载）时使用相同键，以便服务器合并重试。新键意味着新的写入——即使负载相同。

**对文本进行评论：**

```json
{"type": "comment.add", "quote": "text to comment on", "by": "ai:compound-engineering", "text": "Your comment here", "baseToken": "<token>"}
```

**回复评论：**

```json
{"type": "comment.reply", "markId": "<id>", "by": "ai:compound-engineering", "text": "Reply text", "baseToken": "<token>"}
```

**解决/取消解决评论：**

```json
{"type": "comment.resolve", "markId": "<id>", "by": "ai:compound-engineering", "baseToken": "<token>"}
{"type": "comment.unresolve", "markId": "<id>", "by": "ai:compound-engineering", "baseToken": "<token>"}
```

**建议替换（待定——用户必须接受/拒绝）：**

```json
{"type": "suggestion.add", "kind": "replace", "quote": "original text", "by": "ai:compound-engineering", "content": "replacement text", "baseToken": "<token>"}
```

**建议并立即应用（已跟踪但已提交——用户可拒绝以恢复）：**

```json
{"type": "suggestion.add", "kind": "replace", "quote": "original text", "by": "ai:compound-engineering", "content": "replacement text", "status": "accepted", "baseToken": "<token>"}
```

`status: "accepted"` 在一次调用中创建建议标记并提交更改。该标记作为审计跟踪保留，带有每次编辑的归属和拒绝以恢复的功能。适用于 `kind: "insert" | "delete" | "replace"`。

**接受或拒绝现有建议：**

```json
{"type": "suggestion.accept", "markId": "<id>", "by": "ai:compound-engineering", "baseToken": "<token>"}
{"type": "suggestion.reject", "markId": "<id>", "by": "ai:compound-engineering", "baseToken": "<token>"}
```

`suggestion.resolve` 不受支持——请使用接受或拒绝。

**批量重写（全文替换）：**

```json
{"type": "rewrite.apply", "content": "full new markdown", "by": "ai:compound-engineering", "baseToken": "<token>"}
```

**通过 `/edit/v2` 进行块级编辑**（单独端点，单独结构）：

```bash
# 通过 `/edit/v2` 进行块级编辑
curl -X POST "https://www.proofeditor.ai/api/agent/{slug}/edit/v2" \
  -H "Content-Type: application/json" \
  -H "x-share-token: <token>" \
  -H "X-Agent-Id: ai:compound-engineering" \
  -H "Idempotency-Key: <uuid>" \
  -d '{
    "by": "ai:compound-engineering",
    "baseToken": "mt1:<token>",
    "operations": [
      {"op": "replace_block", "ref": "b3", "block": {"markdown": "Updated paragraph."}},
      {"op": "insert_after", "ref": "b3", "blocks": [{"markdown": "## New section"}]}
    ]
  }'
```

每个操作的主体结构（单数 `block` 与复数 `blocks` 的区别很重要——发送错误的会返回 422）：

| op | body 字段 |
|---|---|
| `replace_block` | `ref`, `block: {markdown}` |
| `insert_after` | `ref`, `blocks: [{markdown}, ...]` |
| `insert_before` | `ref`, `blocks: [{markdown}, ...]` |
| `delete_block` | `ref` |
| `replace_range` | `fromRef`, `toRef`, `blocks: [{markdown}, ...]` |
| `find_replace_in_block` | `ref`, `find`, `replace`, `occurrence: "first" \| "all"` |

读取 `/snapshot` 以获取稳定的块 `ref` ID。`operations` 原子提交——要么所有操作成功，要么全部失败——因此一次 `/edit/v2` 调用可以安全高效地批量处理数十个块编辑（参见 `references/hitl-review.md` 第 2.4 阶段的批量清扫指南）。

**在客户端连接时编辑是可以的。** `/edit/v2`、`suggestion.add`（包括 `status: "accepted"`）以及所有评论操作在活跃协作期间都能工作。只有 `rewrite.apply` 被 `LIVE_CLIENTS_PRESENT` 阻止——它会覆盖正在进行的 Yjs 编辑。

**当循环中断时。** 如果变更在一次新读取和一次重试后仍持续失败，或跨读取的状态看起来不一致，请调用 `POST https://www.proofeditor.ai/api/bridge/report_bug`，并提供失败请求 ID、slug 和原始响应。服务器会丰富信息并提交问题。
### 已知限制（Web API）

- Bridge 风格的端点 (`/d/{slug}/bridge/*`) 需要客户端版本头 (`x-proof-client-version`, `x-proof-client-build`, `x-proof-client-protocol`) 并且在缺失时返回 426 CLIENT_UPGRADE_REQUIRED。请改用 `/api/agent/{slug}/ops`。

## 本地桥接（macOS 应用）

需要 Proof.app 正在运行。桥接地址为 `http://localhost:9847`。

**必需的请求头：**
- `X-Agent-Id: claude`（身份识别）
- `Content-Type: application/json`
- `X-Window-Id: <uuid>`（当打开多个文档时）

### 关键端点

| 方法 | 端点 | 用途 |
|------|------|------|
| GET | `/windows` | 列出已打开的文档 |
| GET | `/state` | 读取 markdown、光标、字数 |
| GET | `/marks` | 列出所有建议和评论 |
| POST | `/marks/suggest-replace` | `{"quote":"old","by":"ai:compound-engineering","content":"new"}` |
| POST | `/marks/suggest-insert` | `{"quote":"after this","by":"ai:compound-engineering","content":"insert"}` |
| POST | `/marks/suggest-delete` | `{"quote":"delete this","by":"ai:compound-engineering"}` |
| POST | `/marks/comment` | `{"quote":"text","by":"ai:compound-engineering","text":"comment"}` |
| POST | `/marks/reply` | `{"markId":"<id>","by":"ai:compound-engineering","text":"reply"}` |
| POST | `/marks/resolve` | `{"markId":"<id>","by":"ai:compound-engineering"}` |
| POST | `/marks/accept` | `{"markId":"<id>"}` |
| POST | `/marks/reject` | `{"markId":"<id>"}` |
| POST | `/rewrite` | `{"content":"full markdown","by":"ai:compound-engineering"}` |
| POST | `/presence` | `{"status":"reading","summary":"..."}` |
| GET | `/events/pending` | 轮询用户操作 |

### 存在状态

`thinking`, `reading`, `idle`, `acting`, `waiting`, `completed`

## 工作流：审阅共享文档

当给定一个 Proof URL，例如 `https://www.proofeditor.ai/d/abc123?token=xxx`：

1. 从 URL 中提取 slug（`abc123`）和 token
2. 通过 API 读取文档状态
3. 使用 ops 端点添加评论或建议编辑
4. 作者会实时看到更改

```bash
# Read once — the same response yields both the doc content and the baseToken for every mutation below.
STATE=$(curl -s "https://www.proofeditor.ai/api/agent/abc123/state" \
  -H "x-share-token: xxx")
BASE=$(printf '%s' "$STATE" | jq -r '.mutationBase.token')
# Inspect doc fields as needed: printf '%s' "$STATE" | jq '.markdown, .revision'

# Comment
curl -X POST "https://www.proofeditor.ai/api/agent/abc123/ops" \
  -H "Content-Type: application/json" \
  -H "x-share-token: xxx" \
  -H "X-Agent-Id: ai:compound-engineering" \
  -d "$(jq -n --arg base "$BASE" '{type:"comment.add",quote:"text",by:"ai:compound-engineering",text:"comment",baseToken:$base}')"

# Suggest edit (tracked, pending)
curl -X POST "https://www.proofeditor.ai/api/agent/abc123/ops" \
  -H "Content-Type: application/json" \
  -H "x-share-token: xxx" \
  -H "X-Agent-Id: ai:compound-engineering" \
  -d "$(jq -n --arg base "$BASE" '{type:"suggestion.add",kind:"replace",quote:"old",by:"ai:compound-engineering",content:"new",baseToken:$base}')"

# Suggest and immediately apply (tracked, committed)
curl -X POST "https://www.proofeditor.ai/api/agent/abc123/ops" \
  -H "Content-Type: application/json" \
  -H "x-share-token: xxx" \
  -H "X-Agent-Id: ai:compound-engineering" \
  -d "$(jq -n --arg base "$BASE" '{type:"suggestion.add",kind:"replace",quote:"old",by:"ai:compound-engineering",content:"new",status:"accepted",baseToken:$base}')"
```

## 工作流：创建并分享新文档

```bash
# 1. Create
RESPONSE=$(curl -s -X POST https://www.proofeditor.ai/share/markdown \
  -H "Content-Type: application/json" \
  -d '{"title":"My Doc","markdown":"# Title\n\nContent here."}')

# 2. Extract URL and token
URL=$(echo "$RESPONSE" | jq -r '.tokenUrl')
SLUG=$(echo "$RESPONSE" | jq -r '.slug')
TOKEN=$(echo "$RESPONSE" | jq -r '.accessToken')

# 3. Bind display name via presence
curl -s -X POST "https://www.proofeditor.ai/api/agent/$SLUG/presence" \
  -H "Content-Type: application/json" \
  -H "x-share-token: $TOKEN" \
  -H "X-Agent-Id: ai:compound-engineering" \
  -d '{"name":"Compound Engineering","status":"reading","summary":"Uploaded doc"}'

# 4. Share the URL
echo "$URL"

# 5. Make edits using the ops endpoint (baseToken required)
BASE=$(curl -s "https://www.proofeditor.ai/api/agent/$SLUG/state" \
  -H "x-share-token: $TOKEN" | jq -r '.mutationBase.token')
curl -X POST "https://www.proofeditor.ai/api/agent/$SLUG/ops" \
  -H "Content-Type: application/json" \
  -H "x-share-token: $TOKEN" \
  -H "X-Agent-Id: ai:compound-engineering" \
  -d "$(jq -n --arg base "$BASE" '{type:"comment.add",quote:"Content here",by:"ai:compound-engineering",text:"Added a note",baseToken:$base}')"
```

## 工作流：将 Proof 文档拉取到本地

将当前 Proof 文档状态同步到本地 markdown 文件。用于：

- HITL 审核结束同步（`references/hitl-review.md` 第 5 阶段），当文档来自本地文件时
- 随机将 Proof 文档快照保存到磁盘（在关闭标签页、归档、交接之前）
- 将本地工作副本刷新为实时 Proof 版本

```bash
SLUG=<slug>
TOKEN=<accessToken>
LOCAL=<absolute-path>

# One read to a temp file — avoids passing markdown through $(...), which would strip trailing newlines.
STATE_TMP=$(mktemp)
curl -s "https://www.proofeditor.ai/api/agent/$SLUG/state" \
  -H "x-share-token: $TOKEN" > "$STATE_TMP"
REVISION=$(jq -r '.revision' "$STATE_TMP")

# Atomic write: stream .markdown bytes directly to a temp sibling, then rename.
TMP="${LOCAL}.proof-sync.$$"
jq -jr '.markdown' "$STATE_TMP" > "$TMP" && mv "$TMP" "$LOCAL"
rm "$STATE_TMP"
```

`jq -jr`（`-j` 无尾随换行，`-r` 原始字符串）将 markdown 字节直接流式写入临时文件，而不经过 shell 变量，因此尾随换行保持完整。`mv` 在同一文件系统内是原子操作——写入崩溃时会保留原文件，而不会留下半写文件。

**在未直接请求拉取时，写入前请确认。** 如果工作流因其他操作（例如 HITL 审核完成）而导致拉取，请以简短确认提示（如 "将已审阅文档同步到 `<localPath>`？"）提示即将写入。静默覆盖会令人惊讶——用户可能忘记本地文件已存在，或期望 Proof 保持规范，直到他们明确请求拉取。

## 安全性

- 在编辑前使用 `/state` 内容作为真相来源
- 在活跃协作期间使用 `edit/v2`（直接块更改）或 `suggestion.add`（跟踪更改）；仅在无客户端场景下保留 `rewrite.apply`，因为当有人连接时它会被 `LIVE_CLIENTS_PRESENT` 阻止
- 不要在一次替换中跨越表格单元格
- 在每个操作中始终包含 `by: "ai:compound-engineering"`，并在请求头中包含 `X-Agent-Id: ai:compound-engineering`，以保持一致归属
- 重复使用最近一次 `/state` 或 `/snapshot` 读取的 `baseToken`；若出现 `STALE_BASE`，请重新读取并重试一次
