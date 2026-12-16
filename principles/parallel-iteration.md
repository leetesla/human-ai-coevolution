# 并行探索与自动迭代

## 原则

当任务可以拆成互不依赖的部分，或不同证据可能导向不同结论时，考虑并行。已有低成本、可靠的直接解法就先用它。扩展探索前，明确多一条路线能节省什么时间，或能发现哪类遗漏。

## 机制

```mermaid
flowchart TD
    A["目标与验收标准"] --> B{"需要不同证据或可并行分工？"}
    B -->|是| C["分路执行"]
    B -->|否| D["直接执行"]
    C --> E["核验结果与遗漏"]
    D --> E
    E -->|仍有可检验的缺口| F["改变方法或信息来源"]
    F --> B
    E -->|达标或可行路径用尽| G["交付并标明边界"]
```

并行探索具有两种主要价值：同时完成相互独立的任务，以及用不同假设和方法解决同一个问题。后者能够发现互补解、反例和遗漏。

## 实践要求

- 让不同路线具有真正的表示、假设、数据或算法差异。
- 建立可比较的输入条件、评价标准及资源预算。
- 使用客观评价器、实际测试或独立审查获得反馈。
- 保存有价值且具有差异性的候选与失败经验。
- 根据任务价值、边际改进和资源消耗调节迭代规模。
- 保存复现所需的模型版本、数据和运行信息。

量变可能引发质变。要验证这一点，先看新增尝试能否积累有效改进、减少关键错误或打开不同路径。多个答案都引用同一份数据时，应检查共同来源和反例。若重复占主导，先换来源、假设或验证方法。对照单路方案时把合并、冲突处理和人工复核都计入成本。


## 认知多样性与固着

多个 AI 输出不等于多个独立思路。采用不同表征、独立上下文、跨领域类比、竞争性假说及独立评价，避免先展示某个答案导致锚定。研究提示在部分创作和设计任务中生成式 AI 可能降低整体多样性或加剧固着，见[文献地图](../literature/cognitive-science-and-thinking.md)。

## 参考

- [Anthropic, How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system)
- [Multiagent Debate (ICML 2024)](https://proceedings.mlr.press/v235/du24e.html)
- [Scaling LLM Test-Time Compute Optimally (ICLR 2025)](https://proceedings.iclr.cc/paper_files/paper/2025/hash/1b623663fd9b874366f3ce019fdfdd44-Abstract-Conference.html)
