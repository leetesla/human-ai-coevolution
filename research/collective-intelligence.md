# 集体智能与多 Agent 协作

状态：研究框架。

## 目标

研究由多个智能单元形成的系统如何利用分工、多样性、反馈和协调机制，产生更高的问题求解能力。

## 协作形式

| 形式 | 机制 |
| --- | --- |
| 并行分工 | 动态或预先拆分相互独立的任务 |
| 多路径求解 | 不同表示和假设下独立生成候选 |
| 相互挑战 | 发现前提、反例和逻辑错误 |
| 独立验证 | 使用评价器、数据与测试比较结果 |
| 共享技能库 | 保存经验证的能力和思维方法 |
| 开放式进化 | 保留多样性的优秀候选并生成新分支 |

## 待研究问题

- 多个使用同类模型的 Agent 是否能够产生真正不同的认知策略？
- 如何利用不同模型、数据和工具减少错误相关性？
- 在何种任务上，并行分工优于单 Agent 的深度推理？
- 哪些成果适合进行重组，哪些应该保持多样性？
- 怎样测量协作收益、协调成本及信息损失？

多 Agent 系统应在相同资源预算与任务条件下和单 Agent 基线比较。独立评价有助于检验讨论后的结论。

## 来源

- [Marvin Minsky, Society of Mind](https://www.cs.uml.edu/ecg/uploads/RobotDesignSpring2008/WER-INFO-64.pdf)
- [Thomas Malone, Superminds](https://cci.mit.edu/superminds-by-thomas-w-malone/)
- [Anthropic, Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
- [Anthropic, Multi-agent Research System](https://www.anthropic.com/research/multi-agent-research-system)
- [Multiagent Debate](https://proceedings.mlr.press/v235/du24e.html)

参见[并行推理实验](../experiments/parallel-reasoning/README.md)。
