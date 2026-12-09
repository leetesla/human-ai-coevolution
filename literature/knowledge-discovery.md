# 知识发现与扩充：文献和工具地图

状态：研究线索索引。来自 2026-12-09 对话及通用方法整理；链接作为后续阅读入口，本次整合未重新核验所有来源，不声称已全面阅读或完成复现。

| 方向 | 研究价值 / 入口 |
| --- | --- |
| Exploratory Search | 不确定查询目标时，通过浏览、学习、迭代形成问题 |
| Systematic Mapping / Scoping Review | 构建领域地图、提取概念、覆盖与缺口 |
| Literature-Based Discovery | [Swanson, Undiscovered Public Knowledge (1986)](https://doi.org/10.1086/601720)，跨隔离文献建立待验证关联 |
| Berrypicking | 搜索随新发现改变，而非固定查询一次完成 |
| Information Foraging | 研究信息获取成本、信息源选择 |
| Horizon Scanning | 关注新兴技术、弱信号和变化 |
| Evidence Mapping | 定位证据分布与空白 |
| Ontology Learning / Bibliometrics | 概念关系提取、引用与主题网络 |
| Active Search | [Cost Effective Active Search](https://papers.neurips.cc/paper_files/paper/2019/hash/df0e09d6f25a15a815563df9827f48fa-Abstract.html)，有限预算寻找正样本 |
| Diverse Active Search | [Multiclass Active Search with Diminishing Returns](https://proceedings.mlr.press/v206/nguyen23d.html)，减少同类发现的边际重复 |
| Semantic query | [LOTUS](https://github.com/lotus-data/lotus)，语义操作与批量 AI 处理 |
| Search term discovery | [litsearchr](https://github.com/elizagrames/litsearchr)，从文献词汇与共现关系扩展检索词 |

## 外部知识地图

- [OpenAlex](https://openalex.org/) / [主题浏览器](https://openalex.org/aboutness/viewer)：学术领域、子领域、主题、论文、作者。
- [Wikidata](https://www.wikidata.org/) 与 Wikipedia 分类：通用实体及关系。
- [ACM CCS](https://www.acm.org/publications/class-2012)：计算学科分类。
- [MSC](https://msc2020.org/)：数学主题分类。
- [GitHub Topics](https://github.com/topics)、[Hugging Face Tasks](https://huggingface.co/tasks)：工程与 AI 能力入口。
- IPC/CPC、ISIC/NAICS、教材目录、大学课程、社区与多语言资料：技术、产业和实践维度。

分类体系相互重叠、动态变化；不固定引用主题总数，不能视为知识全集。

## 跨领域应用线索（待验证）

[PM4Py](https://github.com/process-intelligence-solutions/pm4py) 与 [OCEL](https://www.ocel-standard.org/)（流程挖掘）；[Rotki](https://github.com/rotki/rotki)（加密会计）；[APOLLO](https://github.com/sec-study-dev/apollo) 与 [Ethereum Bot Detection](https://github.com/Tommel71/Ethereum-Bot-Detection)（Bot 行为研究）；[BERT4ETH](https://arxiv.org/abs/2303.18138)（链上行为表示）。这些不是收益保证或经过本项目验证的推荐。

参见[知识扩充框架](../research/systematic-knowledge-expansion.md)与[跨领域认知文献](cognitive-science-and-thinking.md)。

## 主动发现与外部行为数据

- [PROPER Agents 论文入口](https://aclanthology.org/2026.findings-acl.2082/) 与 [候选数据集](https://huggingface.co/datasets/itsgupta/proper-agents-data)：前序对话将其作为隐含问题维度发现的研究线索；书目、方法及可用性尚待独立核验。
- [Awesome Proactive Agent](https://github.com/LowEntropyAI/awesome-proactive-agent)、[ProactiveInquirer](https://dolev31.github.io/ProactiveInquirer/)：主动式 Agent 研究线索。
- [Anthropic Economic Index](https://huggingface.co/datasets/Anthropic/EconomicIndex)：公开聚合 AI 使用数据，可研究任务与职业维度的用法；不是私人对话数据。
- [METR Time Horizons](https://evals.alignment.org/time-horizons/)：观察模型完成特定任务的能力变化；不能外推为任意实际任务能力。

以上来自前序对话的候选链接，本次同步未重新核验全部文献与数据，不将研究主张当作本项目验证结果。更多专业词表及目录见[结构化知识数据源](knowledge-data-sources.md)。
