# 主动知识激活（Active Knowledge Activation）

状态：V0 研究方向，优先级 S（项目内部优先级）。

## 核心问题

拥有知识与能力、检索得到它们、意识到它们与当前目标有关、正确迁移并执行，是不同阶段。知识已经存在不保证它会参与求解。链上聪明钱包案例中，已有数据获取和 LLM 分析能力，但未及时尝试直接从交易数据推断候选盈利机制。参见[案例与瓶颈协议](../principles/open-ended-exploration.md)。这一解释是对观察的假说，而非心理因果定论。

## 与知识扩充的区别

激活主要在当前可访问知识与能力空间中选择、关联和调用元素；扩充改变该空间，引入此前未识别的概念、来源、领域或关系。二者可交替进行。参见[系统性知识扩充](systematic-knowledge-expansion.md)，其中定义外部地图注入、知识前沿与覆盖评价。

## 建模

设 K 为可利用知识，A 为可调用能力，R 为当前问题表示，G 为目标。激活策略 q(G,R,K,A) 产生候选知识、能力和关系映射。评价激活是否带来可验证的新增路径，不只看相关性。

可搜索对象包括：已有案例、关系同构问题、隐含机制、未调用能力、已有开源方案、组合空间、功能转用、反例、其他学科及陌生思想传统。用语义相似性发现入口，用关系结构判断迁移适用性。

## 跨领域类比协议

1. 还原基础目标，提取实体、关系、因果、状态转移、约束及未知量。
2. 独立生成源领域，优先覆盖与当前领域距离较远且结构相似的方向；也保留随机或反常候选。
3. 搜索真实的源问题与已有方法、论文、工具、代码。区分模型回忆和可核实来源。
4. 显式建立源—目标映射，标出保持的关系、不可迁移的条件及缺失信息。
5. 迁移、组合、变异、泛化或重构方法；生成可执行候选路径。
6. 设计能够否证迁移假设的最小实验，保留失败和有价值的中间发现。

| 源领域 | 对经济行为逆向的候选启发 | 边界 |
| --- | --- | --- |
| 考古 | 由遗迹推断行为过程 | 证据不完整，不保证唯一解释 |
| 控制论 | 系统辨识，从输入输出推断动态机制 | 可辨识性及未观测变量限制 |
| 编译原理 | 从底层记录恢复高层语义 | 语义映射需依赖协议规则 |
| 语言学 | 从样本推断生成规则 | 行为分布可能非平稳 |
| 科学发现 | 竞争性假说、区分性实验 | 相关性不等于因果 |
| 程序综合 | 从样本生成候选可执行机制 | 样本外检验和约束必不可少 |

## 已有研究

- [Yasunaga 等，Large Language Models as Analogical Reasoners，ICLR 2024](https://arxiv.org/abs/2310.01714)：自动生成相关示例再求解，提供类比提示的实证起点。
- [Gentner，Structure-Mapping，1983](https://doi.org/10.1207/s15516709cog0702_3)：重点映射关系结构，而非表面相似。
- [Gick & Holyoak，Schema Induction and Analogical Transfer，1983](https://doi.org/10.1016/0010-0285(83)90002-6)：由实例归纳抽象图式及类比迁移。
- [Human analogical guidance amplifies LLM performance through cross-domain knowledge activation，Nature Communications，2026](https://doi.org/10.1038/s41467-026-70873-7)：在特定模型、历史语料和技术问题实验中，显式类比引导帮助利用已有跨领域知识；不能泛化为所有任务。
- [Unlocking LLM Creativity in Science through Analogical Reasoning，2026 arXiv 版本](https://arxiv.org/abs/2605.11258)：面向开放科学问题的关系结构类比与新颖候选生成，结果限于作者的任务与评价体系，不代表已证实的实际科学或经济收益。
- [Fluid Transformers and Creative Analogies，2023](https://doi.org/10.1145/3591196.3593516)：研究 LLM 辅助跨领域类比创造及问题重构。
- [Can LLMs Aid Analogical Reasoning for Strategic Decisions?，2026](https://doi.org/10.1287/stsc.2025.0426)：比较人和模型的战略类比能力；生成与选择、迁移的能力应分别评价。

## 能力层级（项目内部假设）

L0 直接回答；L1 回忆类似案例；L2 主动生成类比；L3 搜索结构同构问题；L4 提取并迁移成熟方案；L5 组合多领域机制；L6 创造新认知算子；L7 自动优化知识激活策略。层级不代表确定的收益或智能排名。

## 可直接复用的提示词

> 在求解前还原基础目标，提取关系结构、因果、约束和状态转移；暂时忽略原问题所属领域与默认路径。从不同学科、自然现象、技术、历史与思想传统独立搜索结构相似的问题及真实已有解法。显式建立源—目标映射，说明类比的失效条件。迁移、组合、变异方法，并检查尚未调用的 AI 或其他工具能力。区分证据、类比和猜想，提出最小可验证实验。除当前答案外，提炼可以迁移到其他任务的认知操作。

参见[类比推理实验](../experiments/analogical-reasoning/README.md)与[知识激活实验](../experiments/knowledge-activation/README.md)。

## 待扩展

Analogical Retrieval、Structure Mapping Engine、Case-Based Reasoning、Literature-Based Discovery、Computational Creativity、Conceptual Blending、Associative Search、Hypothesis Generation、Exaptation。检索不能只依赖领域名称；尝试用关系结构、任务输入输出与所需功能检索。
