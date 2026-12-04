# 验证工程（Verification Engineering）

状态：研究框架。

随着 AI 生成候选方案和执行任务的能力提升，如何评价、检验、选择和积累有效成果成为关键问题。

## 评价与验证

| 对象 | 可采用的反馈方式 |
| --- | --- |
| 软件 | 单元测试、集成测试、属性测试、性能测量、形式化规约 |
| 数学 | 独立推导、反例、计算与形式化证明 |
| 知识研究 | 原始来源、证据交叉验证、竞争性解释 |
| 产品 | 用户研究、实际使用、市场反馈 |
| 学习 | 未见任务、保持率和迁移能力 |
| 决策 | 实际观察、情境模拟及后续结果 |

## 体系设计

- 明确目标、可接受结果和适用范围。
- 设计基线及独立评价标准。
- 让并行候选在相近条件下接受比较。
- 使用新数据或未见任务评估泛化。
- 记录错误、反例和不确定性。
- 将反馈传回求解流程，形成可复现的迭代。

评价模型本身需要校准。语言模型的自我反思可以产生有用线索，客观可执行测试与独立现实反馈能够提升结论的可信度。

## TLA+ 与状态建模

TLA+ 是基于数学与时序逻辑的规约语言，可用于建模状态、状态转移、不变量及活性条件。TLC 可以探索特定模型的可达状态。模型验证质量取决于规约、覆盖范围及模型与现实系统的对应关系。

## 参考

- [Leslie Lamport — TLA+ Tools](https://lamport.org/tla/tools.html)
- [How Amazon Web Services Uses Formal Methods](https://www.amazon.science/publications/how-amazon-web-services-uses-formal-methods)
- [Large Language Models Cannot Self-Correct Reasoning Yet](https://proceedings.iclr.cc/paper_files/paper/2024/hash/8b4add8b0aa8749d80a34ca5d941c355-Abstract-Conference.html)
- [OpenAI — Harness Engineering](https://openai.com/index/harness-engineering/)
