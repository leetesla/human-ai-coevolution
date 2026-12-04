# 当代 AI 能力利用与人机协作讨论

调研日期：2026-12-04

## Tobi Lütke：Insufficiently Ambitious Prompting

Shopify 创始人 Tobi Lütke 在 2026 年 11 月 22 日接受 David Senra 访谈，探讨了 AI 时代的软件工程与认知变化。

主要思路包括：

- 提示词的野心可能受到旧有执行成本与工作习惯约束。
- AI 可以帮助重新定义问题，发现隐含状态机，并将复杂系统表示为数学模型。
- 可以使用 TLA+ 等工具验证特定形式化模型的性质。
- 随着生成和执行能力增强，验收、测试与验证工程的价值会上升。

这一访谈促进了项目对 AI 能力校准、并行迭代和人机联合增强的研究。

- [相关中文推文](https://x.com/chunxiangai/status/2128500701357846713)
- [原访谈及文字记录](https://www.davidsenra.com/episode/tobi-lutke-2)，35:59 起讨论提示词野心，约 42:59 起涉及验证和隐式状态机。

## Ethan Mollick：Co-Intelligence

Mollick 强调主动在不同任务中尝试 AI，根据经验持续更新能力认知，并根据任务研究人机协作方式。

与 BCG 合作的研究将协作方式概括为 Centaur（分工）和 Cyborg（深度交织），并提出 AI 能力边界的锯齿状特征。2023 年实验涉及 758 名咨询顾问，在能力边界之内观察到了显著的速度和质量提升。

- [One Useful Thing](https://www.oneusefulthing.org/)
- [Co-Intelligence 访谈（Stanford GSB）](https://www.youtube.com/watch?v=sOeNWib_nvo)
- [Navigating the Jagged Technological Frontier](https://aiinstitute.hbs.edu/navigating-the-jagged-technological-frontier/)
- [The Shape of the Thing（2026）](https://www.oneusefulthing.org/p/the-shape-of-the-thing)

## Andrej Karpathy：Software 3.0

研究通过自然语言、上下文和工具构造新的 AI 应用方式，以及如何选择适合任务的自主程度。

- [Software Is Changing (Again)](https://www.youtube.com/watch?v=LCEmiRjPEtQ)

## 工程实践

- [OpenAI — Harness Engineering（2026）](https://openai.com/index/harness-engineering/)：通过环境、测试、规约和反馈支持 Agent 完成完整工程任务。
- [Anthropic — Building Effective Agents（2024）](https://www.anthropic.com/research/building-effective-agents)：串行、并行、调度及评价优化等工作流。
- [Anthropic — Multi-agent Research System（2025）](https://www.anthropic.com/research/multi-agent-research-system)：并行调研及多智能体协作实践。
- [Simon Willison — Agentic Engineering Patterns](https://simonwillison.net/guides/agentic-engineering-patterns/)：测试驱动与可复用工程方法。

## 能力评价与协作研究

- [METR — Measuring AI Ability to Complete Long Software Tasks](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/)：衡量 AI 完成长时间任务的能力。
- [OpenAI GDPval](https://openai.com/index/gdpval/)：用真实工作产物评价模型在多种职业任务中的表现。
- [AI, Take the Wheel（2026）](https://arxiv.org/abs/2605.28255)：研究人如何选择委托任务及接受 AI 建议，观察过度依赖和利用不足。
- [When Combinations of Humans and AI Are Useful（2024）](https://doi.org/10.1038/s41562-024-02024-1)：对 106 项实验的元分析发现，人机组合平均增强了人类表现，但平均结果未超过单独表现较好的一方；协作效果和任务类型相关。

这些研究共同表明，评价人机协作需要具体任务、真实反馈及适当的独立基线。
