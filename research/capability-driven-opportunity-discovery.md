# 能力变化驱动的机会发现（Capability-driven Opportunity Discovery）

状态：V0 假说与研究路径；非收益预测、非已验证商业策略。

## 思想转换

传统需求路径：发现需求 → 判断可实现性 → 开发与销售。替代路径：收集现实经济任务 → 测试当前 AI 能力 → 对比成本、质量和市场价值 → 找到新解锁任务 → 验证真实需求及交付。

AI Benchmark 可作为现实任务样本和自动化机会线索，不只作为模型评分工具。样本历史价格不是当前待领取订单，benchmark 表现不是完整商业交付能力。

| 数据源 | 潜在用途 |
| --- | --- |
| [GDPval](https://huggingface.co/datasets/openai/gdpval) | 多职业知识工作任务 |
| [SWE-Lancer](https://openai.com/index/swe-lancer/) | 具历史报酬的软件外包任务 |
| [AutomationBench](https://zapier.com/benchmarks) | 企业业务自动化流程 |
| [EnterpriseOps-Gym](https://enterpriseops-gym.github.io/) | 企业任务和工具组合 |
| [Mercor Benchmark Map](https://www.mercor.com/research/labor-index/benchmark-map/) | 职业与任务评估覆盖映射 |

以上为前序调研收集的候选来源。本次同步未逐项重新核验数据规模、可用性、许可或最新版本，实际使用前应核查。

## 机会模型

对于经济任务 T，记录市场价值 V、人类完成成本 Ch、AI 总执行成本 Ca、AI 质量 Qa、任务频率 F、交付与获客成本 D、风险及验证成本。不能只以 Ch-Ca 估算可获利润；考虑真实支付意愿、市场竞争、重试、审查、法律与运营成本。

能力监测 → 经济任务匹配 → 旧瓶颈重新评估 → 最小交付实验 → 独立验证 → 选择、产品化或淘汰 → 沉淀技能和资产。对模型版本、工具环境和成本变化设置可复查记录，而不是假设能力持续线性增长。

## 能力期权（AI Capability Options）

战略类比，不是金融衍生品。今天构建成本可控、可适配多种未来能力的资产，从而保留未来利用新能力的可能性，例如合法可用数据、真实任务集、历史失败记录、实验环境、可编程执行接口、用户关系和分发渠道。

智能增强可能使瓶颈转移到数据、反馈、验证、信任、分发、所有权及现实执行接口。判断互补资产的实际价值、替代风险、维护成本、数据授权和未来使用场景。不可因想象中的 AI 能力增长而无条件囤积资产。

## 最小实验

选一组公开、许可明确、具客观交付要求的任务；按不同模型、工具和执行路径测试，记录质量、总成本、失败、人工时间和可交付性。对照历史基线；另选独立任务避免过拟合。对于有希望的机会，再用合法真实需求、可付费主体和小规模交付检验，区分技术可行与经济可行。

不投入未经授权的真实资金、不自行对外承诺交付。以实际结果决定是否扩大范围。

相关：[能力认知校准](../principles/ai-capability-calibration.md)、[历史瓶颈重估](../experiments/bottleneck-reassessment/README.md)、[开放智能基础设施](open-intelligence-infrastructure.md)。
