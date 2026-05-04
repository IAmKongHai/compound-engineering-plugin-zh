# YAML 前置内容模式

`schema.yaml` 在此目录中是 `docs/solutions/` 前置内容由 `ce-compound` 编写的规范合同。  
将此文件用作快速参考：

- 必需字段
- 枚举值
- 验证期望
- 类别映射
- 轨道分类（bug 与 knowledge）

## 轨道

| 轨道 | 问题类型 | 描述 |
|------|----------|------|
| **Bug** | `build_error`, `test_failure`, `runtime_error`, `performance_issue`, `database_issue`, `security_issue`, `ui_bug`, `integration_issue`, `logic_error` | 已诊断并修复的缺陷和失败 |
| **Knowledge** | `best_practice`, `documentation_gap`, `workflow_issue`, `developer_experience`, `architecture_pattern`, `design_pattern`, `tooling_decision`, `convention` | 实践、模式、约定、决策、工作流改进和文档。优先选择最适用的最窄值；`best_practice` 是回退值。 |

## 必需字段（两轨道）

- **module**: 模块或受影响的区域
- **date**: ISO 日期，格式为 `YYYY-MM-DD`
- **problem_type**: 上表中列出的值之一
- **component**: 其中之一 `rails_model`, `rails_controller`, `rails_view`, `service_object`, `background_job`, `database`, `frontend_stimulus`, `hotwire_turbo`, `email_processing`, `brief_system`, `assistant`, `authentication`, `payments`, `development_workflow`, `testing_framework`, `documentation`, `tooling`
- **severity**: 其中之一 `critical`, `high`, `medium`, `low`

## Bug 轨道字段

**必需：**

- **symptoms**: YAML 数组，包含 1-5 个可观察的症状（错误、功能失常）
- **root_cause**: 其中之一 `missing_association`, `missing_include`, `missing_index`, `wrong_api`, `scope_issue`, `thread_violation`, `async_timing`, `memory_leak`, `config_error`, `logic_error`, `test_isolation`, `missing_validation`, `missing_permission`, `missing_workflow_step`, `inadequate_documentation`, `missing_tooling`, `incomplete_setup`
- **resolution_type**: 其中之一 `code_fix`, `migration`, `config_change`, `test_fix`, `dependency_update`, `environment_setup`, `workflow_improvement`, `documentation_update`, `tooling_addition`, `seed_data_update`

## Knowledge 轨道字段

除共享字段外没有额外必需字段。以下字段均为可选：

- **applies_when**: 适用此指导的条件或情况
- **symptoms**: 触发此指导的可观察缺口或摩擦
- **root_cause**: 根本原因（如有特定原因）
- **resolution_type**: 变更类型（如适用）

## 可选字段（两轨道）

- **related_components**: 其他相关组件
- **tags**: 搜索关键词，小写并用连字符分隔

## 可选字段（仅 Bug 轨道）

- **rails_version**: Rails 版本，格式为 `X.Y.Z`

## 向后兼容性

在轨道系统之前创建的文档可能在知识类型的问题类型上包含 `symptoms`/`root_cause`/`resolution_type`。这些是有效的遗留文档：

- 在知识轨道文档中出现 Bug 轨道字段是无害的。除非文档因其他原因被重写，否则在刷新时不要删除它们。
- 在创建**新**文档时，请遵循上述轨道规则。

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

1. 根据 `problem_type` 并使用轨道表确定轨道。  
2. 所有共享的必需字段必须存在。  
3. Bug 轨道的必需字段（`symptoms`、`root_cause`、`resolution_type`）必须在 Bug 轨道文档中出现。  
4. Knowledge 轨道文档除了共享字段外没有额外的必需字段。  
5. 现有 Knowledge 轨道文档中出现 Bug 轨道字段是无害的（参见向后兼容性）。  
6. 枚举字段必须完全匹配允许的值。  
7. 数组字段必须遵守最小/最大项数。  
8. `date` 必须符合 `YYYY-MM-DD` 格式。  
9. `rails_version`（如果存在）必须符合 `X.Y.Z` 格式，仅适用于 Bug 轨道文档。

## YAML 安全规则

严格的 YAML 1.2 解析器（`yq`、`js-yaml` 严格模式、PyYAML）会拒绝以保留指示字符开头的数组项作为未引号标量。在为任何字符串数组字段（`symptoms`、`applies_when`、`tags`、`related_components` 或任何未来的数组字段）编写项目时，如果以以下任意字符开头，请使用双引号包裹值：

`` ` ``, `[`, `*`, `&`, `!`, `|`, `>`, `%`, `@`, `?`
```

如果值包含子字符串 `": "`，也请使用引号——该标点会混淆流式解析器。

示例 — 之前（违反严格 YAML）：

```
    symptoms:
      - `sudo dscacheutil -flushcache` does not restore in-container mDNS
```

示例 — 之后（可正常解析）：

```
    symptoms:
      - "`sudo dscacheutil -flushcache` does not restore in-container mDNS"
```

此规则适用于所有字符串数组前置内容字段。标量字符串字段（如 `description:`）有自己的引号规则（参见插件 `AGENTS.md` 中的“YAML 前置内容”）。
