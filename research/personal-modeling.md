# 个人建模与自我优化

状态：概念框架。

## 研究目标

将个人的活动、认知和环境交互理解为动态系统，逐步构建能够帮助个人理解自身、改善决策和开展学习的模型。

可用简化状态转移表示描述：

```math
S_{t+1}=F(S_t,A_t,E_t)
```

其中状态 S 包含知识、能力、资源、偏好、目标及可观测状态，A 是行动，E 是环境。函数 F 是有待从证据估计的机制。

## 多层模型

| 模型 | 研究对象 |
| --- | --- |
| 行为 | 活动模式、时间和注意力分配 |
| 知识 | 概念、技能、知识关系及缺口 |
| 学习 | 获取、保持、迁移和应用能力 |
| 认知 | 问题表示、推理习惯、决策过程 |
| 资源 | 时间、资金、精力与外部工具 |
| 价值 | 偏好、兴趣、目标与权衡 |
| 元认知 | 发现和改进自身思维方法的机制 |

## 优化过程

1. 确定个人真正关注的目标和问题。
2. 获取经本人授权的必要观测和反馈。
3. 建立多个竞争性模型，记录未观测因素和不确定性。
4. 形成预测或可检验的问题。
5. 根据本人评价及实际结果开展有限实验。
6. 根据结果更新模型和目标。

个人模型的有效性取决于观测条件和适用范围。提示词、行为轨迹及自我报告均可能存在选择效应，需结合本人判断与其他真实信息。

## 相关研究

- [A Stage-Based Model of Personal Informatics Systems](https://personalinformatics.ianli.com/lab/model)
- [A Framework for Personal Science](https://quantifiedself.com/blog/personal-science/)
- [Generative Agents](https://arxiv.org/abs/2304.03442)
- [Stanford HAI — Simulating Human Behavior with AI Agents](https://hai.stanford.edu/policy/simulating-human-behavior-with-ai-agents)

参见[自我建模实验](../experiments/self-modeling/README.md)。
