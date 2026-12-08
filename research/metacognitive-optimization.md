# 元认知优化（Metacognitive Optimization）

状态：V0 研究方向，优先级 S。

## 从思考到选择思考方式

普通求解选择行动或答案；元推理选择如何思考、何时切换方法、何时直接实验、何时停止。以人机联合系统为优化对象，不能默认过去适合单个人的策略仍适合 AI 时代。

借鉴 Resource-Rational Analysis 和 Rational Metareasoning：认知操作有成本、预期信息价值及决策价值。一个简化的策略是选择预期决策改进减去时间、注意力和计算成本最大的操作。它只是概念模型，收益未知时需要估计或探索，并考虑风险和机会成本。

## 调度机制

| 观测信号 | 候选操作 |
| --- | --- |
| 同一方法多次失败 | 目标还原、诊断卡点、重新表示、多路径 |
| 结果相似、候选缺少多样性 | 独立探索、随机远域类比、形态分析 |
| 信息不足或不可辨识 | 认知性行动、主动取证、竞争性假说 |
| 规则难以形式化 | 直接测试 AI、程序综合、混合验证 |
| 结果可信度低 | 反证、外部验证、独立审查 |
| 推理成本过高 | 简化、减法、低成本实验或停止 |
| 能力环境变化 | 重估旧瓶颈、功能转用、组合搜索 |

对高风险或不可逆的行动，提高验证要求；对低成本可逆的认知性行动，可以更早尝试。并非所有任务都需要完整协议。

## 元认知评价

记录触发条件、选用算子、候选路径、成本、独立评价和结果。比较固定流程与自适应调度；使用相同任务、近似资源预算和独立测试集。分别测量准确率、有效新发现、跨任务迁移、冗余及错误率。以外显反馈进行优化，不声称能够直接观测模型内部全部认知过程。

## 相关研究

- [Resource-rational analysis](https://doi.org/10.1111/tops.12142)
- [Strategy selection as rational metareasoning](https://pubmed.ncbi.nlm.nih.gov/29106268/)
- [Rational Simplification and Rigidity in Human Planning](https://doi.org/10.1177/09567976231200547)：从表征选择和规划成本讨论认知僵化。
- [On Distinguishing Epistemic from Pragmatic Action](https://doi.org/10.1207/s15516709cog1804_1)：行动可以帮助获得知识或简化思考，而不只是直接完成目标。
- [The Rational Use of Cognitive Resources](https://press.princeton.edu/books/hardcover/9780691259956/the-rational-use-of-cognitive-resources)

参见[元推理实验](../experiments/metareasoning/README.md)、[解除固着实验](../experiments/defixation/README.md)和[认知算子库](../cognitive-operators/README.md)。
