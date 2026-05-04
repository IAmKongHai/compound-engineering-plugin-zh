# YAML 前置信息架构

`schema.yaml` 位于此目录，是由 `ce-compound` 编写的 `docs/solutions/` 前置信息的规范合同。

将此文件用作快速参考：

- 必填字段
- 枚举值
- 验证期望
- 类别映射
- 跟踪分类（bug vs knowledge）

## Tracks

`problem_type` 决定适用的 **track**。每个 track 有不同的必填和可选字段。

| Track | problem_types | Description |
|-------|--------------|-------------|
| **Bug** | `build_error`, `test_failure`, `runtime_error`, `performance_issue`, `database_issue`, `security_issue`, `ui_bug`, `integration_issue`, `logic_error` | 已诊断并修复的缺陷和失败 |
| **Knowledge** | `best_practice`, `documentation_gap`, `workflow_issue`, `developer_experience`, `architecture_pattern`, `design_pattern`, `tooling_decision`, `convention` | 实践、模式、约定、决策、工作流程改进和文档。优先使用最适用的值；`best_practice` 是回退值。 |

## 必填字段（两种 track）

- **module**：受影响的模块或区域
- **date**：ISO 日期，格式为 `YYYY-MM-DD`
- **problem_type**：上述 Tracks 表中列出的值之一
- **component**：`rails_model`、`rails_controller`、`rails_view`、`service_object`、`background_job`、`database`、`frontend_stimulus`、`hotwire_turbo`、`email_processing`、`brief_system`、`assistant`、`authentication`、`payments`、`development_workflow`、`testing_framework`、`documentation`、`tooling` 中的一个
- **severity**：`critical`、`high`、`medium`、`low` 中的一个

## Bug Track 字段

必填：

- **symptoms**：包含 1-5 个可观察症状（错误、功能失常）的 YAML 数组
- **root_cause**：`missing_association`、`missing_include`、`missing_index`、`wrong_api`、`scope_issue`、`thread_violation`、`async_timing`、`memory_leak`、`config_error`、`logic_error`、`test_isolation`、`missing_validation`、`missing_permission`、`missing_workflow_step`、`inadequate_documentation`、`missing_tooling`、`incomplete_setup` 中的一个
- **resolution_type**：`code_fix`、`migration`、`config_change`、`test_fix`、`dependency_update`、`environment_setup`、`workflow_improvement`、`documentation_update`、`tooling_addition`、`seed_data_update` 中的一个

## Knowledge Track 字段

除了共享字段外，没有额外的必填字段。以下所有字段均为可选：

- **applies_when**：此指导适用的条件或情况
- **symptoms**：促使此指导的可观察差距或摩擦
- **root_cause**：根本原因（如果有特定原因）
- **resolution_type**：更改类型（如适用）

## 可选字段（两种 track）

- **related_components**：其他相关组件
- **tags**：搜索关键词，小写并用连字符分隔

## 可选字段（仅 Bug track）

- **rails_version**：Rails 版本，格式为 `X.Y.Z`

## 向后兼容性

在 track 系统之前创建的文档可能在 knowledge-type 的 `problem_type` 上包含 `symptoms`/`root_cause`/`resolution_type`。这些是有效的旧版文档：

- Bug-track 字段出现在 knowledge-track 文档上是无害的。在刷新时不要删除它们，除非文档因其他原因正在重写。
- 在创建**新**文档时，请遵循上述 track 规则。

## 类别映射

- `build_error` -> `docs/solutions/build-errors/`
- `test_failure` -> `docs/solutions/test-failures/`
- `runtime_error` -> `docs/solutions/runtime-errors/`
- `performance_issue` -> `docs/solutions/performance-issues/`
- `database_issue` -> `docs/solutions/database-issues/`
- `security_issue` -> `docs/solutions/security-issues/`
- `ui_bug` -> `docs/solutions/ui-bugs/`
- `integration_issue` -> `docs/solutions/integration-issues/`
- `logic_error` -> `docs/solutions/logic-errors/`
- `developer_experience` -> `docs/solutions/developer-experience/`
- `workflow_issue` -> `docs/solutions/workflow-issues/`
- `best_practice` -> `docs/solutions/best-practices/`
- `documentation_gap` -> `docs/solutions/documentation-gaps/`
- `architecture_pattern` -> `docs/solutions/architecture-patterns/`
- `design_pattern` -> `docs/solutions/design-patterns/`
- `tooling_decision` -> `docs/solutions/tooling-decisions/`
- `convention` -> `docs/solutions/conventions/`

## 验证规则

1. 根据 Tracks 表使用 `problem_type` 确定 track。
2. 所有共享必填字段必须存在。
3. Bug-track 必填字段（`symptoms`、`root_cause`、`resolution_type`）必须在 bug-track 文档中出现。
4. Knowledge-track 文档除了共享字段外没有额外的必填字段。
5. 现有 knowledge-track 文档中的 Bug-track 字段是无害的（参见向后兼容性）。
6. 枚举字段必须完全匹配允许的值。
7. 数组字段必须遵守最小/最大项数。
8. `date` 必须匹配 `YYYY-MM-DD`。
9. 若存在 `rails_version`，必须匹配 `X.Y.Z`，且仅适用于 bug-track 文档。

## YAML 安全规则

严格的 YAML 1.2 解析器（`yq`、`js-yaml` 严格模式、PyYAML）会拒绝以保留指示字符开头的数组项作为未加引号的标量。在为任何字符串数组字段（`symptoms`、`applies_when`、`tags`、`related_components` 或任何未来的数组字段）编写项目时，如果以以下任意字符开头，请使用双引号包裹该值：

`` ` ``, `[`, `*`, `&`, `!`, `|`, `>`, `%`, `@`, `?`
```

如果值包含子字符串 `": "`，也请加引号——该标点会混淆流式解析器。

示例 — 之前（违反严格 YAML）：

```yaml
symptoms:
  - `sudo dscacheutil -flushcache` does not restore in-container mDNS
```

示例 — 之后（可正常解析）：

```yaml
symptoms:
  - "`sudo dscacheutil -flushcache` does not restore in-container mDNS"
```

此规则适用于所有字符串数组前置信息字段。标量字符串字段（如 `description:`）有自己的引号规则（参见插件 `AGENTS.md` 中的 "YAML Frontmatter"）。
