# 人机协同进化

状态：综合研究框架。

## 研究对象

由人、AI 模型、数据、知识、程序、外部工具、任务环境和评价机制组成的联合系统。

人的目标、判断、价值观和现实经验为系统提供方向；AI 提供广泛的认知、计算、创造与执行能力。二者的协作机制也可以作为独立的研究和改进对象。

```mermaid
flowchart TD
    A["个人目标与判断"] --> C["联合智能系统"]
    B["AI、知识与工具"] --> C
    C --> D["现实行动与实验"]
    D --> E["可观测结果"]
    E --> F["更新模型、技能与协作方式"]
    F --> A
    F --> B
```

## 研究维度

- 能力认知能否及时随模型版本和工具变化更新？
- 怎样分配人类注意力与 AI 计算资源？
- 哪些任务适合人独立处理、AI 自主执行或交互协作？
- 怎样形成持续学习的个人知识、能力和工具系统？
- 怎样利用已经增强的能力，增强系统进一步改善自身的能力？

## 评价

从目标实现、完成质量、成本、可靠性、可迁移性和个人价值等层次评价联合系统。对于不同任务，应与合适的人类独立基线、AI 独立基线及其他协作方案进行比较。


## 双主动协同与共同认知盲区

共同目标下，人和 AI 分别独立探索，发现彼此未意识到的问题，相互挑战并通过现实反馈共同进化。两者可能有共同盲区，因此引入外部知识、其他主体、随机探索和独立实验。人的局限与 AI 的局限都是初始条件，不是整个可构造系统的上限。协作机制本身也需进化。详见[核心原则](../principles/dual-initiative-coevolution.md)及[开放智能基础设施](open-intelligence-infrastructure.md)。

## 相关研究

- [Engelbart — Bootstrapping](https://dougengelbart.org/content/view/194/168/about/bootstrapping-strategy.html)
- [Navigating the Jagged Technological Frontier](https://aiinstitute.hbs.edu/navigating-the-jagged-technological-frontier/)
- [When Combinations of Humans and AI Are Useful](https://doi.org/10.1038/s41562-024-02024-1)
