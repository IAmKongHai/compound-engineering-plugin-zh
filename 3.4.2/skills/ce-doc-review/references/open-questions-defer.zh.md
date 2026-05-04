# 开放问题延期

此参考定义了 Defer 操作在文档中的追加机制。当用户在发现（来自走查或批量预览 Append-to-Open-Questions 路径）上选择 Defer 时，该发现的条目会追加到文档审查结束时的 `## Deferred / Open Questions` 部分。

仅限交互模式。由 `references/walkthrough.md`（每个发现的 Defer 选项）和 `references/bulk-preview.md`（路由选项 C Proceed）触发。

---

## 附加流程

### 第1步：定位或创建开放问题部分

扫描文档中是否已有 `## Deferred / Open Questions` 标题（对完整标题文本进行大小写敏感匹配）。按位置的行为如下：

- **标题位于文档末尾（最后一个 `##` 级别章节）：** 在该章节末尾追加新内容。
- **标题位于文档中间（不是最后一个 `##` 级别章节）：** 仍在该位置的现有标题内追加。不要在末尾创建重复标题——用户已故意放置该章节。
- **标题缺失：** 在文档末尾创建 `## Deferred / Open Questions`。如果文档有尾部水平分隔符（`---`）或尾部页脚（表格、链接部分），则在其上方插入新章节。如果文档仅有 frontmatter 且无正文，则在 frontmatter 块之后创建该章节（而非字节 0）。

### 第2步：定位或创建带时间戳的子章节

在开放问题部分内，扫描是否存在与当前审查日期匹配的子章节标题：`### From YYYY-MM-DD review`。行为如下：

- **子章节存在：** 追加新条目到该子章节。单个审查会话内的多次 Defer 操作会累积在同一子章节下。
- **子章节缺失：** 在开放问题部分创建 `### From YYYY-MM-DD review` 作为最后一个子章节。为可读性，在标题前插入一行空行。

日期格式为 ISO 8601 日历日期（`YYYY-MM-DD`）。如果在同一会话内同一文档在同一天出现多次审查，它们仍共享同一子章节。跨日同一文档审查会得到不同的子章节，这是预期行为。

### 第3步：格式化并追加条目

针对每个被延期的发现，追加一个带有以下字段的项目符号条目。可见内容是面向读者的摘要；条目上的 HTML 注释保留 dedup-key 字段，以便第 4 步的复合键检查能够在重试和同日重新运行时可靠执行，而不需要条目格式本身携带机器化元数据：

```
- **{title}** — {section} ({severity}, {reviewer}, confidence {confidence})

  {why_it_matters}

  <!-- dedup-key: section="{normalized_section}" title="{normalized_title}" evidence="{evidence_fingerprint}" -->
```

字段来自发现的模式：

- `{title}` — 发现的标题字段
- `{section}` — 发现的章节字段，保持不变（可读）
- `{severity}` — P0 / P1 / P2 / P3
- `{reviewer}` — 产生该发现的角色（去重后，具有最高置信度锚点的角色；如果有多个共标记角色，则全部显示）
- `{confidence}` — 整数锚点（`50`、`75` 或 `100`），不带小数点或百分号
- `{why_it_matters}` — 完整的 why_it_matters 文本，保留子代理模板中的框架指导

HTML 注释字段（机器可读，用于第 4 步去重）：

- `{normalized_section}` — `normalize(section)`（小写、去除标点、压缩空白）
- `{normalized_title}` — `normalize(title)`（同样的规范化）
- `{evidence_fingerprint}` — 发现首条证据引文的前约 120 个字符，保留单词边界，然后为单行 HTML 注释嵌入进行清理；若发现无证据则为空字符串。清理（按顺序执行，在 120 字符切片之前，以保持最终指纹在预算内）：
  1. 将任何连续空白（包括换行、回车和制表符）压缩为单个空格。
  2. 去除任何 `-->`（HTML 注释终止符）和任何孤立的 `<!--` 序列；将每个替换为单个空格。这可防止证据过早关闭 dedup-key 注释或注入嵌套注释。
  3. 将双引号字符替换为 `\"`（如前所述的引号转义）。
  4. 修剪前后空白。

清理后的指纹必须为单行且不包含嵌入的 `-->`，以便 dedup-key 注释在第 4 步的复合键重建时可解析。计算新发现的指纹时请执行此清理；从现有条目读取时，将解析出的 `evidence="..."` 值视为已清理并逐字比较。

不要在追加条目中包含 `suggested_fix` 或完整的 `evidence` 数组。它们存在于审查运行产物中（如适用），不属于文档的开放问题部分——该条目是供后续返回阅读者的关注摘要，而非完整决策包。HTML 注释 dedup-key 行是实现可靠幂等性所需的最小机器化元数据，故意放在单行，采用简单的 `key="value"` 形式，以便重试时无需 Markdown 解析器即可解析。

### 第4步：复合键冲突的幂等性

如果在同一 `### From YYYY-MM-DD review` 子章节下已存在具有相同复合键的条目，则不要追加重复条目。这可能发生在：

- 同一审查会话再次将相同发现路由到 Defer（虽然罕见，但在走查 Defer 后通过 best-judgment-the-rest 可能发生）
- 协调器在部分失败后重试

**去重的复合键：** `normalize(section) + normalize(title) + evidence_fingerprint`，从每个现有条目的 `<!-- dedup-key: ... -->` HTML 注释中重建（参见第 3 步条目格式）。对于即将追加的新发现，从发现的模式数据中计算相同字段；对于现有条目，从 HTML 注释中解析。三字段全部匹配。

- `normalize(section)` 和 `normalize(title)` 使用与合成步骤 3.3 去重相同的规范化（小写、去除标点、压缩空白）
- `evidence_fingerprint` 是发现首条证据引文的前约 120 个字符，按第 3 步清理（空白压缩为单个空格，去除 `-->` 和孤立的 `<!--`，引号转义）。同一切片用于决策前导——参见 `SKILL.md` 中的 “Decision primer”。若新发现无证据，则仅回退到 section+title。若现有条目的 HTML 注释中 `evidence=""`，则将该条目视为无证据，并同样回退到 section+title 进行比较。若现有条目的 dedup-key 注释格式错误（例如换行或 `-->` 序列将注释拆分为多行，且未预先清理），则按下面的 legacy-fallback 规则处理，而不是尝试部分重建。

仅使用标题进行去重是不够的：同一文档中的两个不同发现（即使在同一审查日期）如果其章节和证据不同，也可能合法共享一个短标题。仅使用 `{title}` 会悄悄丢弃其中一个——失去用户可见的待办上下文。复合键镜像 R29/R30 匹配谓词（`section + title + evidence-substring overlap`），因此跨轮和同轮去重行为一致。

**无 dedup-key 注释的旧条目：** 在此格式之前编写的条目（若有存活）缺少 HTML 注释。第 4 步遇到此类条目时，回退到仅标题比较——不完美，但比追加重复更好。这是对旧数据的向后兼容行为，而非正式格式。

在冲突时，在完成报告的 Coverage 部分记录无操作，以便用户看到重复已被抑制。跨子章节冲突（相同复合键、不同日期）不去重——每个审查都允许重新提出相同关注。

---

## 并发编辑安全性

文档编辑通过平台的编辑工具完成（Claude Code 中的 Edit 或等效工具）。在每次追加前，从磁盘重新读取文档，以减少用户在编辑器中并发写入冲突的窗口。如果文档的 mtime 或内容在先前读取与追加尝试之间意外更改，则中止追加，并通过下面的失败路径呈现情况。用户可能在审查会话期间在编辑器中编辑，若同时写入会导致文档损坏。

协调器仅在内存中保留最近一次读取，而非持久锁——交互式审查不需要锁协调；它需要先观察后写入。

---

## 失败路径

当追加无法完成时——文档在磁盘上只读、路径无效、平台的编辑工具返回错误、检测到并发编辑冲突，或其他任何写入失败——通过平台的阻塞问题工具将失败呈现给用户，附带以下子问题：

**问题根源：** `无法将发现追加到开放问题。代理应如何处理？`

**选项（恰好三个；固定顺序）：**

```
A. Retry the append
B. Record the deferral in the completion report only (don't mutate the document)
C. Convert this finding to Skip
```

**分派：**

- **A 重试** — 再次尝试追加。若重复失败，则回到同一子问题。
- **B 仅记录** — 跳过文档变更；在完成报告中记录 Deferred 操作，并注明追加失败。发现不会出现在文档中，但用户会在报告中看到已延期。
- **C 转为 Skip** — 将发现记录为 Skip，并给出解释原因（“追加到开放问题失败：<error>”）。该发现在本次会话剩余时间内视为无操作。

静默失败不可接受。如果用户未对子问题作出回应（会话结束、终端断开），默认选择 B，以保持内存决策状态一致，即使文档未写入。
## 上游可用性信号

walk-through 和 bulk-preview 在提供 Defer 选项之前会检查 append-availability。当文档已知不可写（例如，初始读取显示它位于只读文件系统上）时，orchestrator 在 Phase 4 开始时缓存 `append_available: false` 信号，并在 walk-through 菜单和路由问题的选项 C 中抑制 Defer。参见 `references/walkthrough.md` 中的 “适配” 了解菜单行为，以及 `references/bulk-preview.md` 中的 “边缘情况” 了解预览行为。

当 append-availability 在 Phase 4 开始时为 true，但单个 append 在流程中途失败时，上述失败路径会处理该特定发现——这不会翻转会话级缓存信号（如果失败是暂时的，其他发现仍可能成功追加）。

---

## 示例追加内容

起始文档状态：

```markdown
## Risks

...existing content...

## 延期/开放问题

### 来自 2026-04-10 审查

- **别名兼容剧院关注** — 风险 (P1, scope-guardian, confidence 75)

  别名存在，但没有记录的外部消费者...

  <!-- dedup-key: section="risks" title="alias compatibilitytheater concern" evidence="the alias exists without documented external consumers" -->
```

在 2026-04-18 会话中追加两条发现后：

```markdown
## Risks

...existing content...

## 延期/开放问题

### 来自 2026-04-10 审查

- **别名兼容剧院关注** — 风险 (P1, scope-guardian, confidence 75)

  别名存在，但没有记录的外部消费者...

  <!-- dedup-key: section="risks" title="alias compatibilitytheater concern" evidence="the alias exists without documented external consumers" -->

### 来自 2026-04-18 审查

- **单元 2/3 合并判断** — 范围边界 (P2, scope-guardian, confidence 75)

  这两个单元更新一起部署的消费者站点。拆分会增加依赖跟踪，但不允许独立交付。

  <!-- dedup-key: section="scope boundaries" title="unit 23 merge judgment call" evidence="the two units update consumer sites that deploy together" -->

- **迁移策略的草案替代方案** — 单元 3 文件 (P2, coherence, confidence 75)

  修复选项列表 (a) 到 (c) 作为替代方案，但 (b) 和 (c) 是“接受回归”的表述，未能解决发现所描述的问题。

  <!-- dedup-key: section="unit 3 files" title="strawman alternatives on migration strategy" evidence="the fix options list a through c as alternatives but b and c" -->
```
