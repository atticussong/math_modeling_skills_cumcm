---
name: cumcm-experiment
description: 用 Python 将已确认的数学模型转化为可复现原型和正式实验，并完成灵敏性、稳健性、约束与结果验证。
---

# Python 实验与结果验证

本 skill 负责 E/F 阶段。它只能执行已经通过 C/D 门禁并记录人工决定的模型，不得在编码过程中擅自更换目标、假设、评价指标或主模型。

## 进入条件

必须具备：

- `methods/Qx/qx_decisions.jsonl` 中已确认的人工决定；
- `analysis/model_cards/Qx.md` 和 Python 交接合同；
- 已审计的数据与输入路径；
- `planning/gates/Qx_C.json`、`planning/gates/Qx_D.json` 为 `PASS`；
- 明确的 `main_candidate`、`usable_baseline` 和回退触发条件。

缺少任一项时，路由回 `02-modeling` 或 `03-model-grilling`，不得先写正式求解代码。

## E 阶段：最小可运行原型

### 算法实现参考

编程前可读取建模阶段指定的 `references/算法说明/` 文档，重点查看相应算法的参数、边界条件、复杂度、Python 实现要点和推荐验证方式。只读取与当前模型相关的文档，不默认加载七类全部内容。

算法文档不能覆盖已确认的模型合同；若实现需要改变目标、约束、参数含义或评价指标，必须退回 `02-modeling` 和 `03-model-grilling`。

### 1. 建立代码计划

为每个 `Qx` 写 `code/Qx/qx_code_plan.md`，包含：

```text
approved_decision_id
inputs_and_units
outputs_and_metrics
main_method
baseline_method
fallback_trigger
constraint_checks
validation_cases
random_seed_policy
reproduction_command
```

### 2. 实现原则

- 默认使用 Python，优先标准库、NumPy、SciPy、pandas、matplotlib 等已有环境；
- 使用项目根目录安全的相对路径，不覆盖原始数据；
- 主模型和基线分别实现，保证输入、输出和评价指标可直接比较；
- 固定随机种子，记录 Python 版本、依赖版本、运行时间和警告；
- 在最小数据或最小规模上先验证公式、单位、边界和约束；
- 不为未批准的候选方法生成正式代码；
- 回退模型只有在触发条件被真实证据满足后才激活。

推荐结构：

```text
code/Qx/qx_code_plan.md
code/Qx/qx_baseline.py
code/Qx/qx_main.py
code/Qx/run_all.py
```

### 3. E 门禁

写入 `planning/gates/Qx_E.json`，必须有证据证明：

- `topic-coverage`：原型输入输出覆盖题目要求；
- `no-drift`：实现没有改变已确认的模型含义；
- `syntax-runtime`：代码实际运行且无未处理异常；
- `input-contract`：字段、单位、形状、缺失值处理正确；
- `constraint-check`：关键约束有显式检查；
- `main-baseline-comparable`：主模型和基线可在同一口径下比较；
- `reproducibility`：种子、环境和复现命令已记录。

任何必查项失败，都先修复原型或回退建模，不得直接扩大实验规模。

## F 阶段：正式实验

### 正式结果

正式运行前冻结：代码版本、输入数据版本、参数配置、随机种子、评价指标和输出目录。结果至少保存：

```text
results/Qx/experiments/roundN/tables/
results/Qx/experiments/roundN/metrics/
results/Qx/experiments/roundN/run_summary.json
```

`run_summary.json` 至少包含决定 ID、方法角色、输入输出、环境、运行状态、耗时、主要指标、警告、错误和回退触发状态。禁止用占位数字或“代码生成成功”代替真实运行结果。

### 灵敏性分析

灵敏性只改变模型内部因素，例如参数、权重、阈值、初始条件或关键假设。建模阶段登记的每个关键因素至少运行一组有依据的变化范围，并报告：

- 变化设置和基准值；
- 目标函数、预测值、排序或策略的变化幅度；
- 影响方向和可能的非线性/临界点；
- 是否改变结论或需要降低结论强度。

### 稳健性检验

稳健性改变外部扰动或实现条件，例如数据扰动、样本划分、随机种子、算法设置、情景或备用算法。至少选择与题目风险相匹配的一类真实运行检验，并报告核心结论是否仍成立。

灵敏性和稳健性必须分开保存，不能用一次参数扫描替代稳健性检验。

### 结果验证

至少包含适合题型的两类验证：

- 解析、边界、守恒、量纲或已知特例验证；
- 与基线、独立实现、交叉计算、留出数据或约束残差比较。

验证失败时必须说明失败原因和回退路径，不得选择性删除不利结果。

## F 门禁

写入 `planning/gates/Qx_F.json`，必须检查：

- `topic-coverage`：正式结果回答全部小问；
- `no-drift`：结果解释没有超出题意或实验支持范围；
- `real-execution`：结果来自真实运行；
- `sensitivity-complete`：关键参数/假设已检验；
- `robustness-complete`：相关数据、随机性、算法或情景风险已检验；
- `validation-evidence`：关键结论有独立验证证据；
- `traceability`：结果可追溯到代码、数据、参数和运行记录；
- `fallback-status`：回退条件是否触发及其处理明确。

若结论对关键因素高度敏感，路由回 `02-modeling` 重新审视模型；若代码或输入有问题，路由回 E 修复；若结果可靠，才能交给 `05-visualization` 和 `06-paper`。

## 输出与审查

输出：

```text
code/Qx/qx_code_plan.md
code/Qx/*.py
code/Qx/reviews/qx_python_review.json
results/Qx/experiments/roundN/
reports/Qx_sensitivity.md
reports/Qx_robustness.md
planning/gates/Qx_E.json
planning/gates/Qx_F.json
```

完成后必须执行一次独立代码审查，逐项核对语法运行、输入合同、方法一致性、复现性和输出合同。审查不通过时，不能进入正式图表或论文阶段。
