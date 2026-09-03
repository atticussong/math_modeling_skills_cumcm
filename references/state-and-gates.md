# State and Gate Contract

## 1. 设计原则

阶段状态和质量门禁分开维护：

- 状态说明“现在在哪里、缺什么、下一步是什么”；
- 门禁说明“当前阶段是否通过，以及通过证据”；
- AI 建议、人工决定、运行结果和审计结论必须分开记录；
- 没有证据的 `PASS` 无效；产物发生实质变化后，受影响的 `PASS` 自动失效。

## 2. 会话级状态

文件：`planning/session_config.json`

```json
{
  "schema_version": 1,
  "competition": {
    "name": "全国大学生数学建模竞赛",
    "year": null,
    "problem_id": null,
    "official_rules_verified": false,
    "unverified_items": []
  },
  "defaults": {
    "language": "Python",
    "paper_language": "中文",
    "run_standard": "submission",
    "math_first": true
  },
  "questions": ["Q1", "Q2", "Q3"],
  "current_focus": "Q1",
  "global_blockers": [],
  "updated_at": "ISO-8601"
}
```

`official_rules_verified` 为 `false` 时，不得进入正式论文排版或提交验收。

## 3. 子问题状态

文件：`planning/manifests/Qx.json`

```json
{
  "schema_version": 1,
  "question_id": "Q1",
  "current_stage": "B",
  "status": "IN_PROGRESS",
  "scope": {
    "question_text_ref": "analysis/problem_frame.md#Q1",
    "required_outputs": [],
    "answered_requirements": [],
    "unanswered_requirements": [],
    "drift_risks": []
  },
  "artifacts": {
    "problem_frame": null,
    "data_audit": null,
    "model_card": null,
    "decision_ledger": "planning/decision_ledger.jsonl",
    "code": null,
    "results": null,
    "sensitivity": null,
    "robustness": null,
    "figures": [],
    "paper_section": null
  },
  "gates": {
    "A0": "PENDING",
    "A": "PENDING",
    "B": "PENDING",
    "C": "PENDING",
    "D": "PENDING",
    "E": "PENDING",
    "F": "PENDING",
    "G": "PENDING",
    "H": "PENDING",
    "I": "PENDING"
  },
  "decisions_pending": [],
  "blockers": [],
  "next_action": {
    "owner": "human_or_ai",
    "module": null,
    "reason": null
  },
  "updated_at": "ISO-8601"
}
```

允许的 `status`：`NOT_STARTED`、`IN_PROGRESS`、`WAITING_HUMAN`、`BLOCKED`、`COMPLETE`。

允许的门禁结论：`PENDING`、`PASS`、`FAIL`、`BLOCKED`、`STALE`。

## 3.1 全局状态与子问题状态

模板中的 `Qx.json` 为了保持结构统一，列出全部阶段编号；实际判定时按以下范围解释：

| 范围 | 主要门禁 | 说明 |
|---|---|---|
| 全局 | A0 | 当届竞赛规则、模板、截止时间和提交要求对整题生效 |
| 子问题 | B、C、D、E、F、G | 每个 Qx 独立判断题意覆盖、模型、决策、代码、结果和图表 |
| 子问题 + 全局汇总 | H | 先检查每个子问题论文小节，再检查整篇论文结构、引用和格式 |
| 全局 | I | 对最终论文、全部代码、结果、图表和提交包统一验收 |

如果全局 A0 或 I 未通过，任何单个子问题的 `PASS` 都不能代表项目完成。

## 4. 阶段门禁记录

文件：`planning/gates/Qx_<stage>.json`

每个门禁独立记录证据：

```json
{
  "schema_version": 1,
  "question_id": "Q1",
  "gate_id": "C",
  "stage": "数学优先建模",
  "verdict": "PASS",
  "checks": [
    {
      "id": "C-model-card",
      "requirement": "模型卡包含变量、单位、假设、目标、约束、求解和验证方案",
      "verdict": "PASS",
      "evidence": ["analysis/model_cards/Q1.md"]
    },
    {
      "id": "C-topic-coverage",
      "requirement": "当前方案覆盖本子问题全部要求",
      "verdict": "PASS",
      "evidence": ["analysis/problem_frame.md#Q1"]
    },
    {
      "id": "C-no-drift",
      "requirement": "没有偏离题意、增加未经确认的目标或遗漏约束",
      "verdict": "PASS",
      "evidence": ["analysis/model_cards/Q1.md"]
    }
  ],
  "failures": [],
  "invalidated_by": [],
  "checked_by": "agent_or_human",
  "checked_at": "ISO-8601"
}
```

## 5. 通用小门禁

每个阶段都必须包含以下两个检查：

1. `topic-coverage`：是否完整回答题目要求；
2. `no-drift`：是否偏离题意、遗漏约束、擅自增加目标或使用未经确认解释。

阶段特有检查再叠加到这两个通用检查上。

## 6. 阶段特有检查

| 门禁 | 必查内容 |
|---|---|
| A0 | 当届官方规则、模板、页数、格式、截止时间 |
| A | 题目附件、工具、语言和项目结构 |
| B | 子问题、字段、单位、缺失、异常、评价指标 |
| C0 | 数学结构提取、降阶、边界/退化和复杂方法必要性 |
| C | 数学推导、模型合同、主模型、基线、灵敏性计划 |
| D | 候选比较、影响说明、风险、回退方案、人工确认 |
| E | Python 原型可运行、输入输出契约、约束成立 |
| F | 正式结果、灵敏性、稳健性、随机性和复现记录 |
| G | 图表论点、数据来源、可读性、重叠和截断检查 |
| H | 论文结构、公式、数值、图表、引用一致 |
| I | 编译、复现、完整性、一致性、提交格式 |

## 7. 状态转移

只有当前门禁为 `PASS`，才能进入下一阶段。出现以下情况时必须回退：

- 模型不可实现：回到 C；
- 关键结果不稳定：回到 C 或 E；
- 灵敏性过高导致结论不可靠：回到 C、F 或 H；
- 图表无法支持论点：回到 G 或 F；
- 论文数值冲突：回到 F 或 H。

任何被后续修改影响的门禁标记为 `STALE`，必须重新检查。
