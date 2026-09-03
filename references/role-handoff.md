# Role Handoff Contract

## 建模手 -> 编程手

交付目录：`handoffs/model-to-code/Qx/`

至少包括：

- `model_card.md`
- `symbol_table.md`
- `assumptions.md`
- `baseline.md`
- `implementation_contract.md`
- `sensitivity_plan.md`
- `validation_plan.md`
- 对应的 C/D 门禁记录

编程手只能依据通过门禁的版本开始正式实现。发现模型不可实现、单位冲突或约束矛盾时，写回问题清单并退回建模手。

## 编程手 -> 论文手

交付目录：`handoffs/code-to-paper/Qx/`

至少包括：

- `results_summary.md`
- `results.json` 或等价结构化结果
- `sensitivity_report.md`
- `robustness_report.md`
- `figure_manifest.json`
- `reproduction.md`
- 对应的 E/F/G 门禁记录

论文手不得从聊天记录、临时输出或未登记文件中自行摘取关键数字。

## 论文手 -> 验收手

交付目录：`handoffs/paper-to-audit/`

至少包括：

- 论文源文件和编译产物；
- 正式图表及其来源清单；
- 结果—图表—正文映射；
- 参考文献和正文引用映射；
- H 门禁记录。

## 交接状态

每个交接包记录：`DRAFT`、`READY_FOR_REVIEW`、`ACCEPTED`、`RETURNED`。只有 `ACCEPTED` 才能触发下游正式工作。
