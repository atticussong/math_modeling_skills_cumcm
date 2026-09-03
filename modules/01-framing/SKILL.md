---
name: cumcm-problem-framing
description: 将数学建模题目和附件拆解为可验证的子问题合同，完成数据审计、题意覆盖检查和 B 阶段交接。
---

# 题目解析与数据审计

本 skill 负责 A/B 阶段。它把原始题面转化为后续建模、实验和论文都能引用的结构化事实，不预先选择算法。

## 输入

至少需要：

- 已通过或正在进行的 A0 规则核验；
- 官方题面及全部附件；
- 用户补充的任务目标、语言和工具约束；
- `planning/session_config.json`。

题面、附件或版本不完整时，先记录缺口，不得用常识填补数值、字段或约束。

## A 阶段：启动配置

确认并记录：

- 题目版本、题号和文件清单；
- 题目使用的单位、坐标系、时间口径和符号；
- 子问题数量和依赖关系；
- Python 环境、数据位置、结果目录和复现方式；
- 需要人工确认的歧义、数据授权或外部资料。

输出 `analysis/project_manifest.md` 和更新后的 `planning/session_config.json`。

## B 阶段：题意拆解

对每个 `Qx` 建立问题合同，必须区分：

```text
question_id
question_text_ref
goal_and_success_criteria
given_inputs
unknowns
required_outputs
hard_constraints
soft_preferences
evaluation_metrics
dependencies
ambiguities
```

拆解时遵循：

- 每个题目要求都必须映射到一个输出或验证项；
- 背景描述不能误当成优化目标；
- 示例、建议和硬性约束必须分开；
- “求最优”“说明规律”“给出策略”“预测结果”等任务类型必须明确区分；
- 不在本阶段决定使用哪种算法。

## 数据审计

建立 `analysis/data_audit.md`，记录：

- 文件和表格清单、字段含义、单位和数据类型；
- 缺失、重复、异常、离群、截断和时间顺序问题；
- 训练/验证/测试或样本划分要求；
- 可直接使用的字段与需要派生的变量；
- 数据口径对目标函数、约束和结论的潜在影响；
- 不确定数据、不可识别参数和需要外部来源的字段。

任何清洗或转换都要记录原始字段、转换规则和影响范围，不得静默覆盖原数据。

## B 阶段小门禁

门禁记录写入 `planning/gates/A.json` 和 `planning/gates/B.json`。两者都必须检查：

- `topic-coverage`：题面所有小问和输出要求均已映射；
- `no-drift`：没有增加未经确认的目标、遗漏约束或改变题意；
- `source-complete`：题面与附件版本明确；
- `input-output-complete`：每个小问的输入和输出明确；
- `data-audit-complete`：字段、单位、缺失和异常已记录；
- `ambiguities-visible`：歧义和未确认项已公开；
- `modeling-ready`（B）：产物足以交给 `02-modeling`。

任一核心项没有证据时，门禁为 `FAIL` 或 `WAITING_HUMAN`，不得进入数学建模阶段。

## 输出

```text
analysis/project_manifest.md
analysis/problem_frame.md
analysis/data_audit.md
planning/manifests/Qx.json
planning/gates/A.json
planning/gates/B.json
```

完成后的路由：

- `02-modeling`：B 通过；
- 当前模块：题面、附件或歧义仍需确认；
- `00-competition-rules`：A0 规则尚未核验。

