# 解决方案模板

选择与 `problem_type` 跟踪匹配的模板（参见 `references/schema.yaml`）。

---

## Bug 跟踪模板

使用场景：`build_error`、`test_failure`、`runtime_error`、`performance_issue`、`database_issue`、`security_issue`、`ui_bug`、`integration_issue`、`logic_error`

<!-- YAML safety: array items (symptoms, applies_when, tags, related_components) starting with ` [ * & ! | > % @ ? or containing ": " must be wrapped in double quotes. See references/yaml-schema.md > "YAML Safety Rules". -->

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

## 问题
[1-2 sentence description of the issue and user-visible impact]

## 症状
- [Observable symptom or error]

## 未尝试的修复
- [Attempted fix and why it failed]

## 解决方案
[The fix that worked, including code snippets when useful]

## 之所以有效
[Root cause explanation and why the fix addresses it]

## 预防
- [Concrete practice, test, or guardrail]

## 相关问题
- [Related docs or issues, if any]
```

---

## Knowledge 跟踪模板

使用场景：`best_practice`、`documentation_gap`、`workflow_issue`、`developer_experience`

<!-- YAML safety: array items (symptoms, applies_when, tags, related_components) starting with ` [ * & ! | > % @ ? or containing ": " must be wrapped in double quotes. See references/yaml-schema.md > "YAML Safety Rules". -->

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

## 背景
[What situation, gap, or friction prompted this guidance]

## 指导
[The practice, pattern, or recommendation with code examples when useful]

## 重要性
[Rationale and impact of following or not following this guidance]

## 适用时机
- [Conditions or situations where this applies]

## 示例
[Concrete before/after or usage examples showing the practice in action]

## 相关
- [Related docs or issues, if any]
```
