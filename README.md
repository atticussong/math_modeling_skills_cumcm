# CUMCM Math-First Workflow

这是你的面向数学建模国赛的个人最终版 skills 集。日常只需要从 `SKILL.md` 进入；其余目录分别承担模块、模板、追溯和评估职责。

- `SKILL.md`：总入口和核心原则
- `references/`：框架合同和模块接口
- `references/visualization-skills3/`：正式制图规范，完整保留流程图、二维示意图和三维示意图 skills
- `references/算法说明/`：七大类算法的原理、适用范围、Python 实现要点、可视化建议和选择指南
- `templates/`：会话配置、子问题状态和门禁记录模板
- `modules/`：已经整合并固定接口的细分 skills
- `建模手/`、`编程手/`、`论文手/`：三人协作的角色入口及完整参考资料
- `论文手/references/paperpolisher.md`：论文初稿后的证据约束型润色规范
当前目录已经完成从候选 skills 到个人总 skill 的合成。旧候选和历史评估不属于运行依赖，已从工作区移除。

本 skills 集统一采用正式提交标准模式，不维护一套较宽松的练习流程。练习时可以缩小题目或实验规模，但不关闭核心质量门禁。

## 使用方式

日常只调用 `$cumcm-math-first-workflow`，并附上题目、附件和当前已有产物。总入口会先核验 A0 规则，再按 A--I 阶段推进；建模、编程和论文工作可以异步准备，但只有对应门禁通过后才能冻结下游结论。

推荐的最小启动语句：

```text
使用 $cumcm-math-first-workflow，按正式提交标准处理这道题。先完成规则核验、题目拆解和数据审计，不要直接写大规模代码；先给出数学结构化简、候选模型比较和需要我确认的方向性决定。
```

最终入口：`cumcm-math-first-workflow/SKILL.md`
