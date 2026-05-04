# 解决方案模板

选择与 `problem_type` 跟踪匹配的模板（参见 `references/schema.yaml`）。

---

## Bug 跟踪模板

适用于：`build_error`、`test_failure`、`runtime_error`、`performance_issue`、`database_issue`、`security_issue`、`ui_bug`、`integration_issue`、`logic_error`

<!-- YAML 安全：数组项（symptoms、applies_when、tags、related_components）以 ` [ * & ! | > % @ ? 或包含 ": " 开头的，必须用双引号包裹。参见 references/yaml-schema.md > "YAML Safety Rules"。 -->

```markdown
---
title: [Clear problem title]
date: [YYYY-MM-DD]
category: [docs/solutions subdirectory]
module: [Module or area]
problem_type: [schema enum]
component: [schema enum]
symptoms:
  - [Observable symptom 1]
root_cause: [schema enum]
resolution_type: [schema enum]
severity: [schema enum]
tags: [keyword-one, keyword-two]
---

# [Clear problem title]

## Problem
[1-2 sentence description of the issue and user-visible impact]

## Symptoms
- [Observable symptom or error]

## What Didn't Work
- [Attempted fix and why it failed]

## Solution
[The fix that worked, including code snippets when useful]

## Why This Works
[Root cause explanation and why the fix addresses it]

## Prevention
- [Concrete practice, test, or guardrail]

## Related Issues
- [Related docs or issues, if any]
```

---

## Knowledge 跟踪模板

适用于：`best_practice`、`documentation_gap`、`workflow_issue`、`developer_experience`

<!-- YAML 安全：数组项（symptoms、applies_when、tags、related_components）以 ` [ * & ! | > % @ ? 或包含 ": " 开头的，必须用双引号包裹。参见 references/yaml-schema.md > "YAML Safety Rules"。 -->

```markdown
---
title: [Clear, descriptive title]
date: [YYYY-MM-DD]
category: [docs/solutions subdirectory]
module: [Module or area]
problem_type: [schema enum]
component: [schema enum]
severity: [schema enum]
applies_when:
  - [Condition where this applies]
tags: [keyword-one, keyword-two]
---

# [Clear, descriptive title]

## Context
[What situation, gap, or friction prompted this guidance]

## Guidance
[The practice, pattern, or recommendation with code examples when useful]

## Why This Matters
[Rationale and impact of following or not following this guidance]

## When to Apply
- [Conditions or situations where this applies]

## Examples
[Concrete before/after or usage examples showing the practice in action]

## Related
- [Related docs or issues, if any]
```
