# 并行迭代与递归自我改进研究

调研日期：2026-12-04

## 研究索引

| 研究 | 时间 | 贡献 |
| --- | --- | --- |
| [Self-Refine](https://arxiv.org/abs/2303.17651) | 2023 | 自然语言反馈和迭代修改 |
| [Reflexion](https://arxiv.org/abs/2303.11366) | 2023 | 使用文本经验从反馈中改进后续行为 |
| [Multiagent Debate](https://proceedings.mlr.press/v235/du24e.html) | 2024 | 多模型独立求解、辩论及修正 |
| [Automated Design of Agentic Systems](https://arxiv.org/abs/2408.08435) | 2024 | Meta Agent Search 自动设计新 Agent 结构 |
| [FunSearch](https://doi.org/10.1038/s41586-023-06924-6) | 2023–2024 | LLM 生成、数学计算评价与进化搜索 |
| [AI Scientist](https://arxiv.org/abs/2408.06292) | 2024 | 自动研究流程的框架 |
| [AlphaEvolve](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) | 2025 | 用生成模型及评价器进行算法进化 |
| [Darwin Gödel Machine](https://sakana.ai/dgm/) | 2025 | 自主改进智能体的程序和策略 |
| [GEPA](https://arxiv.org/abs/2507.19457) | 2025–2026 | 通过反馈和 Pareto 候选集合进化提示词 |
| [Co-Scientist](https://www.nature.com/articles/s41586-026-10644-y) | 2026 | 多 Agent 对科学假设进行结构化探索和评价 |

## 值得深入研究的机制

### Darwin Gödel Machine

系统维护具有差异性的 Agent 变体，通过测试评价改进，允许从历史版本分支出不同的探索路径。论文所述实验中，SWE-bench 表现由 20% 提升至 50%，Polyglot 编码基准由 14.2% 提升至 30.7%。这些是特定实验设置和基准下的结果。

研究价值在于实现程序本身的可迭代改进，并保留开放式探索过程中产生的不同有效路径。

### ADAS

Meta Agent Search 将智能体设计纳入自动搜索空间。可借鉴其对模块、工作流和评价方式的联合探索，用于比较不同任务求解结构。

### FunSearch 与 AlphaEvolve

将候选生成与可执行评价器结合，使改进能够由客观结果驱动。FunSearch 在组合数学中发现了新的构造。这为自动化知识发现以及算法优化提供了实际案例。

### GEPA

通过运行轨迹分析错误并提出提示词改进，保留具有不同优势的候选，融合互补经验。可用于研究自动化提升 AI 工作方式的可能性。

## 并行规模和反馈

Anthropic 2025 年内部调研基准中，多 Agent 研究系统相较单 Agent 的表现提高 90.2%，同时多 Agent 的 Token 消耗约为普通聊天的 15 倍。这一结果来自其特定工作负载和内部评估。

- [Anthropic 多 Agent 研究系统](https://www.anthropic.com/research/multi-agent-research-system)
- [Scaling LLM Test-Time Compute Optimally (ICLR 2025)](https://proceedings.iclr.cc/paper_files/paper/2025/hash/1b623663fd9b874366f3ce019fdfdd44-Abstract-Conference.html)
- [Large Language Models Cannot Self-Correct Reasoning Yet (ICLR 2024)](https://proceedings.iclr.cc/paper_files/paper/2024/hash/8b4add8b0aa8749d80a34ca5d941c355-Abstract-Conference.html)

后者研究指出，缺乏外部反馈时，自我修正可能降低推理表现。评价体系需要结合独立测试、可观察结果及资源成本。
