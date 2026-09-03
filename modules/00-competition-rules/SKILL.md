---
name: cumcm-competition-rules
description: 核验数学建模竞赛当届官方规则、题面、论文模板、提交要求和截止时间，并形成可审计的 A0 门禁记录。
---

# 竞赛规则核验

本 skill 负责全局 A0 阶段。它只确认外部规则和提交约束，不替代题目解析、模型选择或论文写作。

## 核验优先级

按以下顺序寻找证据：

1. 当届竞赛官方通知、官网公告和官方题面；
2. 官方论文模板、格式说明、提交系统说明和常见问题；
3. 用户提供的组委会文件；
4. 可信的往届资料，仅用于解释术语，不得替代当届规则。

无法确认的内容必须标记为 `UNVERIFIED`，不能用经验推断成已确认规则。

## 必查项目

- 竞赛名称、年份、赛区或组别；
- 题目发布与答题时间窗口；
- 论文语言、模板、页数或文件大小限制；
- 允许或禁止使用的工具、软件、联网资源和生成式 AI 规则；
- 提交文件类型、命名方式、压缩要求和截止时间；
- 论文匿名、署名、承诺书或代码附件要求；
- 迟交、补交、版本替换和成绩认定规则。

## 输出

写入 `planning/rules_audit.md`，至少包含：

```text
规则项目
当前结论
证据来源
证据日期
适用范围
未确认事项
对当前项目的影响
```

同步更新 `planning/session_config.json`：

- `competition.year`、`problem_id` 和组别；
- `official_rules_verified`；
- `unverified_items`；
- `updated_at`。

## A0 门禁

门禁记录写入 `planning/gates/A0.json`，必须检查：

- `rules-source-traceable`：每个关键规则有来源；
- `current-edition-verified`：没有用往届规则冒充当届规则；
- `submission-contract-complete`：提交格式和截止要求已登记；
- `unverified-items-visible`：未确认事项已公开列出；
- `topic-coverage`：规则核验覆盖当前竞赛和题目范围；
- `no-drift`：没有把个人偏好写成竞赛规定。

`official_rules_verified` 为 `false` 时，只能进行资料准备和题目解析，不得进入正式论文排版或最终提交验收。

