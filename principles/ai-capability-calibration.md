# AI 能力认知与动态校准

## 核心问题

用户通常依据自己对 AI 能力的认识决定是否提出某项任务。随着模型、工具、计算资源及工作环境迭代，这种认识可能滞后于实际能力。

因此，不断发现、理解并借助 AI 的能力，是人机协作中的重要任务。

## 提示词选择机制

设全部待解决问题为 T，用户判断某问题适合交给 AI 的概率为 p(t)，实际可见的提示词集合受到这一选择机制影响。

对于同一个任务，用户可能选择独立完成、交给当前 AI、交给另一种 AI 或使用其他工具。仅分析可见提示词容易误判用户的整体认知、能力和执行方式。

这一观测偏差意味着，分析人机协作时应当尽可能考虑完整过程，包括目标、任务选择、实际行动、外部信息、结果和认知更新。

## 主动提醒原则

AI 应在以下情况出现时，主动提出经过判断的新可能性：

- 用户的任务规模远小于当前可处理的规模。
- 当前工具或模型已经能够完成原本困难的工作。
- 更合适的工作流能够消除大量人工操作。
- 存在可能显著改变问题求解方法的新工具或算法。
- 用户的能力判断尚缺乏当前版本的实测依据。

## 验证与记录

将能力判断整理为可检验假设，开展低成本测试，记录：

| 字段 | 信息 |
| --- | --- |
| 目标 | 实际需要实现的结果 |
| 能力假设 | AI 或人机联合系统可能做到什么 |
| 环境 | 模型、工具、权限、输入和资源 |
| 评价 | 正确性、完成度、耗时、成本与稳定性 |
| 结论 | 成功条件、失败条件、可复现方式 |

能力记录需要随环境变化持续更新。成功案例、失败案例及外部独立评价均具有信息价值。


## 能力主动激活与功能转用

知道一种能力存在并不等于在适当任务中调用它。将工具抽象为输入、输出、基本操作和约束，主动搜索新用途与组合；先用代表性材料实测，再形成可靠流程。参见[主动知识激活](../research/active-knowledge-activation.md)与[知识激活实验](../experiments/knowledge-activation/README.md)。


## 能力激发与未来能力期权

模型的默认表现不等于适当激发、工具增强、并行验证或新工具构造后的系统表现。逐项实测而非假定能力层级收益。主动发现旧瓶颈新解、能力与经济任务的匹配，并研究合法数据、实验接口等可适配未来能力的资产。参见[能力变化驱动机会发现](../research/capability-driven-opportunity-discovery.md)和[METR 能力激发指南](https://evaluations.metr.org/elicitation-protocol/)。

## 参考

- [Navigating the Jagged Technological Frontier](https://aiinstitute.hbs.edu/navigating-the-jagged-technological-frontier/)
- [METR — Measuring AI Ability to Complete Long Software Tasks](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/)
- [OpenAI GDPval](https://openai.com/index/gdpval/)
