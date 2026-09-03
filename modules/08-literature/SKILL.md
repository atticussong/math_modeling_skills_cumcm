---
name: cumcm-literature
description: 为数学建模竞赛中的模型假设、参数、理论方法和结果解释检索少量高相关且可追溯的文献或官方资料，并回填具体使用位置。
---

# 建模依据检索

本 skill 可在 B--H 阶段按需调用。它服务于模型和论证，不以增加参考文献数量为目标，也不允许文献替代题面、数据审计或本题推导。

## 何时检索

仅在以下需求确实存在时检索：

- 关键物理、工程、统计或领域假设需要权威依据；
- 参数、单位、范围或经验关系需要外部来源；
- 数学方法的适用条件、理论性质或标准评价指标需要说明；
- 结果解释需要与可靠公开资料对照；
- 当届竞赛规则、模板或提交要求需要官方来源。

若题面已经给出充分定义，优先使用题面，不为重复说明而额外检索。

## 来源优先级

1. 官方文件、标准、政府/专业机构资料和原始研究；
2. 同行评议论文、正式教材和权威数据库；
3. 可验证的高校、学会或开源项目文档；
4. 综述、预印本和新闻页面，仅用于线索或背景，不能作为关键事实的唯一依据。

不得引用无法访问、无法定位、没有作者/日期/出处或只由搜索摘要得出的内容。

## 检索与筛选

为每个检索任务先写清：

```text
research_question
required_claim
keywords_and_synonyms
acceptable_source_types
decision_or_section_to_support
```

检索后优先保留少量直接支持当前模型的来源。对每个候选检查：

- 是否直接支持需要的具体主张；
- 是否与题目场景、尺度、时间和对象相符；
- 是否提供足够的方法细节、参数定义或适用条件；
- 是否有偏差、过时、冲突或不可迁移的风险。

来源冲突时公开列出差异，不得挑选单一结论而不说明。若冲突会改变模型方向，交由 `03-model-grilling` 比较并由人确认。

## 引用账本

记录到 `references/source_ledger.md` 或等价结构化文件：

```text
source_id
bibliographic_record
stable_url_or_doi
access_date
claim_supported
exact_location_or_page
use_in_model_or_paper
limitations
verification_status
```

每条文献必须回填到模型卡、参数表、方法卡或论文证据映射的具体位置。没有使用位置的来源不进入正式参考文献。

## 质量要求

- 精确区分“来源事实”“AI 对来源的解释”和“模型假设”；
- 不编造文献、作者、DOI、页码、参数或结论；
- 不把相关性当作因果依据；
- 不以外部案例结果代替本题的代码运行和验证；
- 关键参数使用外部资料时，说明迁移条件和不确定性；
- 外部资料可能改变结论时，纳入灵敏性或稳健性计划。

## 输出与路由

输出：

```text
references/search_notes/<topic>.md
references/source_ledger.md
analysis/model_assumptions.md
paper/references.bib
```

完成后：

- 给 `02-modeling` 提供假设、参数或方法依据；
- 给 `06-paper` 提供可追溯的引用；
- 关键来源冲突或会改变方向时，路由到 `03-model-grilling`。

