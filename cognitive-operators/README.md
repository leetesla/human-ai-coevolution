# 认知算子库（Cognitive Operator Library）

把思维模型转化为可执行、可组合、可评价的操作，而不是只保存概念解释。V0 以 Markdown 索引及 [机器可读 JSON 注册表](registry.json) 为起点。注册表不是可运行的自动调度器，所有算子均为待验证候选。

每项算子包含 ID、名称、作用对象、触发条件、执行步骤、提示词、示例、失败边界、验证方式、研究线索和状态。source 字段对应[文献地图](../literature/cognitive-science-and-thinking.md)中的索引或[开放式探索](../principles/open-ended-exploration.md)。

| 算子 | 触发条件 | 认知作用 |
| --- | --- | --- |
| 目标还原（goal-reduction） | 遇到卡点或隐含中间目标 | 区分终点与手段，向上追溯目标，再独立生成路径 |
| 表征转换（representation-switch） | 原表示使关系难以识别 | 用图、因果、状态、坐标、程序或其他表示重新描述 |
| 约束松弛（constraint-relaxation） | 存在未经证明的必要条件 | 逐项区分真实约束与自设约束，试验去除后果 |
| 减法（subtraction） | 系统复杂或反复增加组件 | 尝试删除步骤、指标、模块及自设条件 |
| 路径变换（path-transform） | 单一路径停滞 | 绕过、替换、反向、分解、并行、压缩、重组 |
| 结构类比（structural-analogy） | 领域内解法不足 | 提取关系结构，跨域检索，映射并检查失效边界 |
| 能力转用与组合（capability-exaptation） | 既有工具用途固化 | 列出基本功能与输入输出，寻找新对象及组合 |
| 竞争性假说（competing-hypotheses） | 解释过早收敛 | 生成互斥或互补解释，寻找具有区分力的证据 |
| 形态分析（morphological-search） | 存在多个可变化维度 | 列举维度取值并做交叉一致性筛选 |
| 认知性行动（epistemic-action） | 思考缺乏数据或能力实测 | 进行低成本可逆实验，观察并更新认知 |
| 元推理（metareasoning） | 多个方法竞争或收益递减 | 比较下一步认知操作的预期价值与成本 |
| 抽象与特殊化（abstraction-specialization） | 问题过于具体或复杂 | 提取不变量与通用结构，或构造更简单实例 |
| 远域随机与反常假设（random-provocation） | 思路高度同质 | 引入陌生概念或反常假设，提取可检验机制 |
| 独立验证（independent-validation） | 候选机制已生成 | 用独立数据、反例、模拟与实验检验 |
| 知识层级扩展（knowledge-taxonomic-expansion） | 已知概念但领域地图不完整 | 向上寻找父类，向下寻找子类，横向寻找兄弟概念与替代方法；核对多种分类体系 |
| 知识关系扩展（knowledge-relation-expansion） | 已发现高价值概念、论文或项目 | 沿引用、被引、作者、数据集、工具、实践、竞争方法等关系探索；维护去重前沿 |
| 外部知识地图注入（external-knowledge-map） | 搜索结果高度重复或未知领域不可见 | 抽样扫描外部学科、行业、专利、任务及工具分类；保留远域候选 |
| [利用外部已有结构触发联想](../research/external-structures.md)（external-structures） | 研究对象已有可查的结构，或按主题检索反复得到相似答案 | 从条目及其关系推导可观察的事实和新用途，用反例检查原计划 |
| [实践者经验追踪](../research/learning-from-practitioners.md)（practitioner-learning） | 进入陌生领域或多轮检索仍在重复 | 对照前后记录，还原判断变化，提取新问题并独立检验 |
| 知识类型覆盖审计（knowledge-type-audit） | 研究集中于少数信息类别 | 检查概念、方法、工具、数据、人物、社区、案例、失败、机会及能力等维度；补充空白 |
| 递归知识前沿搜索（knowledge-frontier-search） | 新知识不断生成后续入口 | 记录来源、关系、深度、状态和成本；按信息价值及多样性选择下一节点，保留随机探索 |
| 知识深度分配（knowledge-depth-allocation） | 知识候选多而注意力有限 | 先获取名称、用途和适用条件；按决策价值增加原理、实践及深入研究 |

知识扩充算子的研究线索见[知识发现文献地图](../literature/knowledge-discovery.md)，其 source 为 knowledge-discovery。具体执行和评价参见[系统性知识扩充](../research/systematic-knowledge-expansion.md)。

## 组合方法

目标还原 → 表征转换 → 约束检查 → 结构类比 → 能力转用 → 认知性行动 → 独立验证。

这仅是一个候选组合。算子可改变顺序、并行、删除或重组；不强制线性执行。通过元推理分配预算，并允许提出新算子。原则：优先比较结构不同的候选路径，不追求算子调用数量。

## 评价

有效新发现、求解正确性、路径多样性、验证成本、跨任务泛化、失败风险。保留每次调用轨迹，使用未见任务检验，记录失效边界与版本。参见[认知算子搜索实验](../experiments/cognitive-operator-search/README.md)。
