# 自主问题发现与任务生成（Autonomous Problem Discovery and Task Generation）

状态：V0 研究设计，未实现持续运行。

## 问题

既有对话的主要高层认知触发来自人，AI 擅长沿已给出的方向扩展。即使每次回答质量很高，探索空间仍可能被人能想到的问题限制。将问题、任务、实验、目标候选本身纳入 AI 的输出空间，而非只生成答案。

区分问题（未知或待解释事项）、任务（可以执行和检验的工作）、任务生成机制（根据状态与反馈持续生成下一批任务）。

## 任务来源

| 来源 | 触发器 |
| --- | --- |
| 共同目标 | 差距、前置条件、替代路径 |
| 能力变化 | 新模型、新工具、成本下降、可执行范围变化 |
| 现实环境 | 异常、市场变化、需求、行为数据 |
| 知识与实验 | 矛盾、未验证假说、失败、信息缺口 |
| 旧瓶颈 | 已放弃或过于昂贵的任务 |
| 开放探索 | 随机领域、陌生机制、新颖行为，不要求立即相关 |

## 系统模型

状态 S 包含目标、世界观测、知识、能力、未完成任务、候选假说、资源与证据。生成器 g(S) 输出候选任务集合；选择器在预算、风险、授权和预期信息/现实价值下选择；执行器获取实际结果；更新器维护状态、技能、失败记录与选择规则。

```mermaid
flowchart TD
 S[状态与环境] --> G[独立发现问题和生成任务]
 G --> Q[选择与优先级]
 Q --> X[执行或实验]
 X --> V[独立验证]
 V --> K[更新知识技能与失败记录]
 K --> S
 V --> Q
```

任务记录：目标、来源、假说、预期价值、所需能力、候选方法、最小实验、成功/失败条件、成本、权限、责任主体、证据、状态及后续触发。人工只在目标选择、关键判断、授权或明显有增益时介入。

## 与认知算子库的关系

算子库提供操作，触发器检测何时使用，调度器选择与组合，评价器检验，生成器提出新操作或新任务。已有 JSON 注册表是被动资产，不是自主调度器。优先做小规模真实任务闭环，而非继续扩大术语列表。

## 独立与混合主动权

分别产生候选，再交换、挑战及重组；对重复、清晰、可客观验证的任务可采用独立自动执行。保留第三方证据与陌生领域采样，避免人和 AI 共同盲区。任务分配比较 human-only、AI-only、规则程序、混合及独立并行，不默认交互越多越好。

## 研究入口

- [Voyager](https://arxiv.org/abs/2305.16291)：自动课程、可执行技能库与环境反馈。
- [Voyager 源码](https://github.com/MineDojo/Voyager)
- [Automatic Curriculum Learning](https://www.jmlr.org/beta/papers/v23/21-0808.html)
- Mixed-Initiative Interaction、Problem Finding、Learning to Defer、Intrinsic Motivation、Artificial Curiosity、Open-ended Learning、Value of Information、Optimal Experimental Design。

这些是迁移研究的入口，不证明本系统已经实现。来源来自前序调研，具体任务与结论需在后续实验中复核。

参见[双主动协同原则](../principles/dual-initiative-coevolution.md)与[历史瓶颈重估实验](../experiments/bottleneck-reassessment/README.md)。
