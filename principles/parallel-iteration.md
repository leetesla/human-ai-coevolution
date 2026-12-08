# 并行探索与自动迭代

## 原则

在具备反馈与评价机制的任务中，增加并行探索数量、迭代深度及方法多样性，可以扩大被实际考察的解空间。累积有效知识、技能和工具，有机会产生以前难以实现的新能力。

## 机制

```mermaid
flowchart TD
    A["目标、数据与评价标准"] --> B["多个独立候选路线"]
    B --> C["并行实现与试验"]
    C --> D["独立验证与比较"]
    D --> E["选择、保留与重组"]
    E --> F["生成下一代候选"]
    F --> B
```

并行探索具有两种主要价值：同时完成相互独立的任务，以及用不同假设和方法解决同一个问题。后者能够发现互补解、反例和遗漏。

## 实践要求

- 让不同路线具有真正的表示、假设、数据或算法差异。
- 建立可比较的输入条件、评价标准及资源预算。
- 使用客观评价器、实际测试或独立审查获得反馈。
- 保存有价值且具有差异性的候选与失败经验。
- 根据任务价值、边际改进和资源消耗调节迭代规模。
- 保存复现所需的模型版本、数据和运行信息。

量变可以产生质变，其前提包括有效的探索机制、足够的多样性及可以累积的真实改进。应通过实验比较迭代收益与计算成本，并研究适合不同问题的资源分配方式。


## 认知多样性与固着

多个 AI 输出不等于多个独立思路。采用不同表征、独立上下文、跨领域类比、竞争性假说及独立评价，避免先展示某个答案导致锚定。研究提示在部分创作和设计任务中生成式 AI 可能降低整体多样性或加剧固着，见[文献地图](../literature/cognitive-science-and-thinking.md)。

## 参考

- [Anthropic, How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system)
- [Multiagent Debate (ICML 2024)](https://proceedings.mlr.press/v235/du24e.html)
- [Scaling LLM Test-Time Compute Optimally (ICLR 2025)](https://proceedings.iclr.cc/paper_files/paper/2025/hash/1b623663fd9b874366f3ce019fdfdd44-Abstract-Conference.html)
