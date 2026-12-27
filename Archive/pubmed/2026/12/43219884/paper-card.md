## 01 基本信息
- **标题**: Exploration of De Novo Protein Properties and Identification of Similar Natural Proteins
- **作者与单位**: Klier, Johannes; Rieger, Dominic; Ertelt, Moritz; Fiedler, Erik; Haupts, Ulrich; Meiler, Jens; Schoeder, Clara T.（单位未提供）
- **期刊/预印本平台**: Chembiochem : a European journal of chemical biology
- **年份**: 2026-12-21（在线日期）
- **论文类型**: 研究论文
- **领域**: 蛋白质设计、结构生物信息学、机器学习分类
- **关键词**: de novo protein design; protein classification; AlphaFold database; thermostability; archaea; protein dynamics
- **DOI/arXiv 号**: 10.1002/cbic.70628
- **代码**: https://github.com/schoederlab/denovolikeness/
- **数据**: https://doi.org/10.5281/zenodo.18714723
- **阅读日期**: 未提供
- **在课题方向中的位置**: 本文聚焦于区分 de novo 设计与天然蛋白质的结构特征，训练分类器并用于搜索 AlphaFold 数据库，属于「蛋白质结构预测/设计 × 机器学习分类」交叉方向，为理解 de novo 蛋白在天然蛋白空间中的位置提供了计算框架。

## 02 一句话总结
利用结构衍生特征（trRosetta 置信度、接触比例、接触序）训练二分类神经网络，区分 de novo 与天然蛋白结构域，并用于搜索 AlphaFold 数据库，发现远缘古菌中富含 de novo 样天然蛋白，且实验表征证实这些蛋白具有类似 de novo 设计的高稳定性和理想化折叠特征。

## 03 研究问题
- **具体问题**: de novo 设计的蛋白质与天然蛋白质在结构特征上是否存在可量化的系统性差异？这些差异能否用于在天然蛋白质组中识别具有 de novo 样特征的蛋白？
- **为什么重要**: 理解 de novo 蛋白与天然蛋白的结构差异有助于改进蛋白质设计方法，揭示设计空间与进化空间的边界，并为功能化设计提供天然模板。
- **现有方法不足**: 已有研究多聚焦于 de novo 蛋白的折叠准确性验证，缺乏系统性的结构特征对比；且 de novo 蛋白定义不统一，缺乏可量化的判别标准。
- **精确研究问题**: Can structure-derived features from trRosetta predictions and contact topology reliably distinguish de novo designed proteins from natural proteins, and can this classifier identify de novo-like natural proteins across phylogenetically diverse proteomes?

## 04 背景与发展脉络
*（标注：以下脉络部分基于本文框架，部分经外部核验）*

| 阶段 | 代表性方法 | 优点 | 局限 | 本文位置 |
|------|-----------|------|------|---------|
| 早期计算设计 | Rosetta 能量最小化 | 物理可解释 | 计算昂贵、成功率低 | 背景 |
| 深度学习结构预测 | AlphaFold2, trRosetta, RoseTTAFold | 高精度结构预测 | 预测置信度与设计质量关联未充分挖掘 | 特征来源 |
| 生成式设计 | RFdiffusion, Chroma, ProteinMPNN | 高成功率、快速采样 | 倾向于生成理想化、简化拓扑 | 研究对象 |
| 设计蛋白数据库 | Protein Design Archive (PDA) | 系统收集 de novo 设计 | 定义不统一、标注主观 | 验证基准 |
| 本文方法 | 结构特征 + 神经网络分类器 | 可量化、可迁移 | 依赖 trRosetta 预测质量 | 本文贡献 |

## 05 核心痛点

| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|------|------|---------------|---------|
| de novo 蛋白定义不统一 | PDA 中标注标准各异，部分条目并非严格 de novo | 各研究组对 de novo 的判定标准不同，缺乏共识 | Results 节 "A key limitation of the PDA was that it labeled all de novo-associated entries extracted from the PDB without adhering to a standardized definition" |
| 数据集高度不平衡 | 天然蛋白 7346 vs de novo 蛋白 232 | 实验验证的 de novo 结构数量有限 | Results 节 "The dataset was highly imbalanced (7346 vs. 232)" |
| 传统指标区分度不足 | 单一指标（如 Cβ 距离）无法稳定区分两类蛋白 | 需要多特征组合才能捕捉 de novo 蛋白的理想化特征 | Results 节 "Cβ distances alone exhibited significant differences, but... was superseded by the dist_acc score" |
| 分类器在外部数据集上性能下降 | PDA 过滤后仅 61% 正确分类 | 过滤标准严格导致数据量减少，且 PDA 标注异质性高 | Results 节 "the classifier correctly identified approximately 61% of the filtered dataset as de novo" |
| 实验验证中蛋白聚集 | 部分蛋白在 SEC 中出现低聚 | 选择时未考虑寡聚化倾向 | Results 节 "For some of the expressed proteins, lower oligomerization occurred and was not further analyzed" |

## 06 核心思想

**1) 表面方法**:
- 收集实验验证的 de novo 蛋白（232个）和天然蛋白（7346个）结构域
- 计算 6 个结构衍生特征：trRosetta 的 -logP(structure|sequence)、-logP(contacts|sequence)、dist_acc、接触比例、非接触比例、绝对接触序（CO）
- 训练二分类神经网络（含 SMOTE 过采样），输出 de novo 概率分数
- 用该分类器扫描 AlphaFold 数据库中多个物种的蛋白质组
- 对 8 个高 de novo 分数天然蛋白进行实验表征（表达、纯化、CD、晶体结构）

**2) 核心洞察**:
- de novo 蛋白与天然蛋白在结构特征上仍可被显著区分，尽管现代设计方法已能生成高置信度结构
- de novo 样特征在远缘古菌（如 DPANN、Asgardarchaeota）中富集，提示这些生物在极端环境中可能进化出更"理想化"的蛋白
- 分类器识别出的天然蛋白确实表现出 de novo 样实验特征（高表达、高稳定性），验证了结构特征与生物物理性质的相关性

**3) 可能的普适教训 [Analysis]**:
- 结构预测置信度指标（如 trRosetta 分数）不仅是验证工具，还可作为设计空间的"指纹"来刻画蛋白性质
- 分类器输出的连续分数比二元分类更有价值，可用于排序和筛选
- 将计算分类与实验验证闭环结合，是建立可靠生物标志物的有效范式

## 07 方法总览

**输入**: 蛋白质序列（40-250 aa）及对应结构（实验或 AlphaFold 预测）

**输出**: de novo 概率分数（0-1），用于分类和排序

**模块**:
1. 数据集构建：de novo 蛋白（PDB + Koepnick et al. 2022）、天然蛋白（PDB 子集，CD-HIT 70% 去冗余）
2. 特征计算：trRosetta 预测 → -logP(structure|sequence)、-logP(contacts|sequence)、dist_acc；结构分析 → 接触比例、非接触比例、绝对接触序
3. 分类器训练：两层神经网络 + SMOTE 过采样 + 五折交叉验证
4. 蛋白质组扫描：AlphaFold DB 结构 → 特征计算 → de novo 分数预测
5. 实验验证：基因合成、E. coli 表达、Ni-NTA 纯化、SEC、CD 热变性、晶体结构解析

**工具**: TensorFlow/Keras（分类器）、trRosetta（特征）、CD-HIT（聚类）、PyRosetta（接触序）、AlphaFold DB（结构来源）

**假设**:
- trRosetta 预测置信度能反映蛋白折叠的理想化程度
- 结构特征在 40-250 aa 单结构域蛋白范围内可迁移
- AlphaFold 预测结构足够准确以计算可靠的结构特征

**文字流程**:
收集 de novo 和天然蛋白结构域 → 计算 6 个结构特征 → 训练二分类神经网络 → 用分类器扫描多个物种的 AlphaFold 蛋白质组 → 按 de novo 分数排序 → 选择 8 个代表性蛋白进行克隆表达 → 纯化后测 CD 热稳定性 → 对高表达蛋白进行晶体结构解析 → 比较实验结构与 AlphaFold 预测

## 08 核心模块拆解

| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|------|------|---------|---------|---------|----------------------|
| 数据集构建 | 建立 de novo 与天然蛋白的训练集 | 分类器需要标注数据 | 输入：PDB + 文献；输出：232 de novo + 7346 天然 | Results 节 "we collected 232 de novo proteins and 7346 natural proteins" | 数据集质量直接决定分类器上限 |
| 特征计算 | 将结构转化为可量化指标 | 捕捉 de novo 蛋白的理想化特征 | 输入：结构 + 序列；输出：6 维特征向量 | Results 节 图 1 显示各特征显著差异 | 特征选择不当将导致分类性能下降 |
| 神经网络分类器 | 学习特征到类别的映射 | 多特征非线性组合优于单一阈值 | 输入：6 维特征；输出：de novo 概率 | Results 节 图 2B AUC > 0.9 | 无法量化 de novo 相似度 |
| SMOTE 过采样 | 缓解类别不平衡 | 天然蛋白数量远多于 de novo | 输入：原始训练集；输出：平衡训练集 | Methods 节 "SMOTE using the imbalanced-learn library" | 模型可能偏向多数类 |
| AlphaFold DB 扫描 | 大规模预测天然蛋白的 de novo 分数 | 识别天然蛋白组中的 de novo 样蛋白 | 输入：物种蛋白质组结构；输出：de novo 分数分布 | Results 节 图 3B 显示物种间差异 | 无法发现天然 de novo 样蛋白 |
| 实验验证 | 检验分类器预测的生物学相关性 | 计算预测需实验确认 | 输入：8 个候选蛋白；输出：表达、稳定性、结构数据 | Results 节 表 1、图 4-5 | 分类器预测停留在计算层面 |

## 09 关键公式符号

**1) 接触数定义**:
$$\delta_k = \sum_{i=1}^{L} \sum_{j=1}^{L} (d_{ij}^k)$$

- $\delta_k$: 距离为 k Å 的 Cβ-Cβ 配对总数
- $d_{ij}^k$: 残基 i 和 j 之间 Cβ 距离为 k Å 的指示函数
- $L$: 序列长度

**2) 接触比例**:
$$\text{Percentage\_in\_contact} = \frac{\sum_{i=2}^{8} \delta_i}{\sum_{j=2}^{20} \delta_j}$$

- 分子: Cβ 距离 ≤ 8 Å 的残基对总数
- 分母: Cβ 距离在 2-20 Å 之间的残基对总数

**3) 非接触比例**:
$$\text{Percentage\_not\_in\_contact} = \frac{\delta_0}{\sum_j \delta_j}$$

- $\delta_0$: Cβ 距离 > 20 Å 的残基对数量
- 分母: 所有残基对数量

**4) 分类器输出**:
$$P(\text{de novo}|\mathbf{x}) = \sigma(W_2 \cdot \text{ReLU}(W_1 \cdot \mathbf{x} + b_1) + b_2)$$

- $\mathbf{x}$: 6 维特征向量
- $W_1, W_2$: 权重矩阵
- $\sigma$: sigmoid 激活函数

## 10 实验设计与证据链

**数据集/群体**:
- 训练集：232 de novo 蛋白（PDB + Koepnick et al.）+ 7346 天然蛋白（PDB 子集）
- 验证集：PDA 数据库（过滤后 186 个条目）
- 蛋白质组扫描：DPANN (Nanoarchaeota)、Asgardarchaeota (Thorarchaeota)、Cyanobacteria (Moorena sp.)、Streptomyces (S. noursei)、E. coli、A. thaliana、C. elegans、S. cerevisiae、M. musculus、H. sapiens

**指标**:
- 分类性能：AUC、Fβ (β=2)、混淆矩阵
- 实验表征：表达量、SEC 洗脱体积、CD 熔融温度 (TM)、晶体结构 RMSD

**基线**:
- 随机森林 (Fβ=0.57)、SVM (Fβ=0.65)、线性回归 (Fβ=0.54)、神经网络 (Fβ=0.62)
- PLM (Fβ=0.82) 作为对比但未采用

**评测协议**:
- 五折交叉验证
- PDA 外部验证
- 实验验证 8 个候选蛋白

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|------|-------------|-----------|------|-----------|----------------|------|
| 特征分布比较 | de novo 与天然蛋白结构特征有差异 | Mann-Whitney U 检验，6 个特征 | 5 个特征显著差异 (p<0.005) | de novo 蛋白结构可区分 | 单一特征不足以完全分离 | Results 图 1 |
| 分类器训练 | 神经网络可学习 de novo 特征 | 5 折交叉验证，SMOTE 过采样 | AUC > 0.9 所有折 | 分类器有效 | 未报告精确度/召回率 | Results 图 2B |
| PDA 外部验证 | 分类器可泛化到外部 de novo 数据集 | 186 个过滤后 PDA 条目 | 61% 正确分类 | 分类器有一定泛化能力 | 性能显著低于训练集 | Results 节 |
| 蛋白质组扫描 | de novo 样蛋白在远缘物种中富集 | 10 个物种，de novo 分数 >0.5 比例 | 古菌最高 (5.40% DPANN, 3.95% Asgard) | 进化距离与 de novo 样特征相关 | 样本量有限，物种选择有偏 | Results 图 3B |
| 实验表征 | 分类器识别的天然蛋白具有 de novo 样性质 | 8 个蛋白，E. coli 表达 | 7/8 可溶表达，TM 45-95°C | 计算预测与实验性质一致 | 未测功能；2 个蛋白低聚 | Results 表 1、图 4-5 |
| 晶体结构验证 | AlphaFold 预测准确 | 2 个蛋白结构解析 | RMSD 0.302-0.461 Å | 预测结构可靠 | 仅 2 个结构 | Results 图 5 |

## 11 结论正确解读

**任务范围**: 仅针对 40-250 aa 的单结构域蛋白；de novo 蛋白定义基于序列相似性 <30% + 实验验证；分类器输入为结构特征而非序列。

**oracle/真值输入**: 训练标签为"是否 de novo 设计"，基于文献标注和 BLAST 序列相似性；实验验证中使用了 AlphaFold 预测结构作为特征计算输入。

**端到端状态**: 分类器 + 数据库扫描 + 实验验证已闭环，但未实现从序列直接预测 de novo 样性质（需先预测结构）。

**算力成本**: 未提供具体训练时间/资源；trRosetta 特征计算和 AlphaFold 数据库扫描为计算密集型步骤。

**历史数据依赖**: 训练集依赖 PDB 中已实验验证的 de novo 结构，数量有限（232个）；PDA 数据库标注标准不统一。

**模型依赖**: 分类器依赖 trRosetta 预测质量；AlphaFold 预测结构用于特征计算，预测误差可能影响分类结果。

**最难情形**: 高接触序（复杂拓扑）的天然蛋白可能被误分类为 de novo；低置信度 AlphaFold 预测区域的特征计算不可靠。

**群体/领域边界**: 结论仅适用于单结构域、球状蛋白；多结构域蛋白、膜蛋白、 intrinsically disordered proteins 未覆盖。

**有边界的复述**: 在 40-250 aa 单结构域蛋白范围内，基于 trRosetta 置信度和接触拓扑的特征可区分 de novo 设计与天然蛋白（AUC>0.9）；该分类器在 PDA 外部数据集上正确率约 61%；远缘古菌蛋白质组中 de novo 样蛋白比例最高（~5%）；实验验证的 8 个蛋白中 7 个可溶表达且具有中等到高稳定性（TM 45-95°C），2 个晶体结构与预测高度一致（RMSD < 0.5 Å）。

## 11 结论正确解读

**任务范围**: 仅针对 40-250 aa 的单结构域蛋白；de novo 蛋白定义基于序列相似性 <30% + 实验验证；分类器输入为结构特征而非序列。

**oracle/真值输入**: 训练标签为"是否 de novo 设计"，基于文献标注和 BLAST 序列相似性；实验验证中使用了 AlphaFold 预测结构作为特征计算输入。

**端到端状态**: 分类器 + 数据库扫描 + 实验验证已闭环，但未实现从序列直接预测 de novo 样性质（需先预测结构）。

**算力成本**: 未提供具体训练时间/资源；trRosetta 特征计算和 AlphaFold 数据库扫描为计算密集型步骤。

**历史数据依赖**: 训练集依赖 PDB 中已实验验证的 de novo 结构，数量有限（232个）；PDA 数据库标注标准不统一。

**模型依赖**: 分类器依赖 trRosetta 预测质量；AlphaFold 预测结构用于特征计算，预测误差可能影响分类结果。

**最难情形**: 高接触序（复杂拓扑）的天然蛋白可能被误分类为 de novo；低置信度 AlphaFold 预测区域的特征计算不可靠。

**群体/领域边界**: 结论仅适用于单结构域、球状蛋白；多结构域蛋白、膜蛋白、intrinsically disordered proteins 未覆盖。

**有边界的复述**: 在 40-250 aa 单结构域蛋白范围内，基于 trRosetta 置信度和接触拓扑的特征可区分 de novo 设计与天然蛋白（AUC>0.9）；该分类器在 PDA 外部数据集上正确率约 61%；远缘古菌蛋白质组中 de novo 样蛋白比例最高（~5%）；实验验证的 8 个蛋白中 7 个可溶表达且具有中等到高稳定性（TM 45-95°C），2 个晶体结构与预测高度一致（RMSD < 0.5 Å）。

## 12 作者自认局限

| 局限 | 具体表现 | 作者提出的未来方向 | 来源 |
|------|---------|-------------------|------|
| de novo 蛋白定义不统一 | PDA 标注标准各异，需额外过滤 | 建立标准化 de novo 蛋白定义 | Discussion 节 "The definition of de novo proteins remains a bottleneck in this work" |
| 数据集过滤导致样本量减少 | PDA 从 537 降至 186 个条目 | 扩大实验验证的 de novo 蛋白数据集 | Results 节 "the dataset remained notably heterogeneous" |
| Fβ 指标对 β 值敏感 | β 值选择影响模型评估 | 探索更稳健的评估指标 | Discussion 节 "the metric is highly sensitive to the chosen β value" |
| 未表征蛋白功能 | 8 个蛋白仅测了稳定性，未测功能 | 功能表征作为后续工作 | Discussion 节 "The actual function of all eight proteins was not characterized in this study" |
| 部分蛋白寡聚化 | 2 个蛋白在 SEC 中出现低聚 | 选择时考虑寡聚化倾向 | Results 节 "lower oligomerization occurred and was not further analyzed" |

## 13 批判性分析

| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|----------------|-------------------|---------|---------|------|
| 训练集 de novo 蛋白数量极少（232个） | 分类器可能过拟合特定设计方法（如 Rosetta） | 影响泛化到新设计方法（如 RFdiffusion）的能力 | 用不同设计方法生成的蛋白分别测试分类器 | Results 节 "232 de novo proteins" |
| 特征全部依赖 trRosetta 预测 | 预测误差可能系统性偏向 de novo 蛋白（设计更"可预测"） | 可能高估 de novo 与天然蛋白的差异 | 使用实验结构计算特征对比 | Methods 节 "trRosetta" |
| 蛋白质组扫描仅 10 个物种 | 物种选择可能引入偏差（如古菌代表性不足） | 影响"系统发育距离与 de novo 样特征相关"结论的普适性 | 扩大物种采样，特别是真核微生物 | Results 节 图 3B |
| 实验验证仅 8 个蛋白 | 样本量小，且选择偏向高表达候选 | 可能高估 de novo 样天然蛋白的实验成功率 | 随机选择更多候选进行盲测 | Results 节 "Eight sequences were selected" |
| 分类器阈值 0.5 未优化 | 不同应用场景可能需要不同阈值 | 影响实际使用效果 | 绘制 PR 曲线，提供阈值选择指南 | Methods 节 "threshold of 0.5" |
| 未与序列-based 方法对比 | 结构特征可能不如序列特征（如 ESM embedding）有效 | 无法判断方法优越性 | 与 ESM、ProtBERT 等序列 embedding 分类对比 | Discussion 节 未提及 |

## 14 学到什么

**Agent 提炼的知识候选**:

1. **结构特征指纹化**: trRosetta 的 -logP(structure|sequence) 和 dist_acc 可作为蛋白"设计理想度"的量化指标，可迁移到其他设计评估任务（如筛选生成模型输出）。

2. **分类器作为搜索工具**: 训练好的二分类器可输出连续分数，用于在大型数据库（如 AlphaFold DB）中筛选具有特定结构特征的蛋白，这种"分类器即搜索引擎"的范式可迁移到其他蛋白功能预测任务。

3. **SMOTE 处理不平衡数据**: 在 de novo 蛋白稀缺的情况下，SMOTE 过采样有效提升了分类性能，这一策略可迁移到其他稀有类别蛋白分类问题。

4. **实验验证闭环**: 计算分类 → 数据库扫描 → 实验表征的完整流程，为计算预测提供了可靠的生物学验证，这种闭环设计值得在计算生物学研究中推广。

5. **系统发育距离与结构特征关联**: 远缘古菌中 de novo 样蛋白富集的现象提示，结构"理想化"程度可能与进化压力相关，这一观察可启发蛋白设计中的进化引导策略。

6. **特征选择原则**: 优先选择有物理意义、可解释的结构特征（如接触序、接触比例），而非纯黑盒特征，便于结果解释和方法迁移。

## 15 与已有知识连接

- **AlphaFold2 (Jumper et al., 2021)**: 本文使用 AlphaFold DB 预测结构作为特征计算输入，与 AF2 的 pLDDT 置信度指标互补，pLDDT 低区域对应本文未解析的柔性区域。
- **trRosetta (Yang et al., 2020)**: 本文直接使用 trRosetta 的预测分布计算 -logP 特征，与 Norn et al. (2021) 的 hallucination 方法同源。
- **Protein Design Archive (PDA)**: 与 PDA 数据库 (2024) 直接相关，本文指出了其标注不一致的问题，并提出了过滤策略。
- **RFdiffusion (Watson et al., 2023)**: 本文讨论的 de novo 蛋白特征（低接触序、高置信度）与 RFdiffusion 生成蛋白的已知特征一致，可交叉验证。
- **ESM (Lin et al., 2023)**: 本文对比了 PLM 分类性能（Fβ=0.82），但选择保留结构特征的可解释性，与纯序列 embedding 方法形成互补。
- **蛋白质稳定性与进化 (Wolfenden, 2014)**: 本文关于古菌 de novo 样蛋白富集的发现，与超嗜热蛋白高稳定性的已知规律一致。
- **候选方向 [Analysis]**: 本文方法可扩展到 (1) 多结构域蛋白的 de novo 样特征分析；(2) 与 MD 模拟结合，研究 de novo 样蛋白的动力学差异；(3) 用于评估生成式设计模型的输出多样性。

## 16 研究想法

**Agent 生成的研究候选**:

1. **名称**: De novo 样特征与蛋白动力学柔性的关联研究
   - **来源局限/观察**: 本文仅用静态结构特征分类，未考虑动力学；de novo 蛋白可能缺乏功能所需构象变化
   - **核心假设**: de novo 样蛋白（高置信度、低接触序）具有更低的构象熵和更少的动力学功能位点
   - **初步方法**: 对本文 8 个实验蛋白及 de novo 对照进行 MD 模拟（如 1 μs），计算 B-factor、PCA 柔性谱、构象聚类数
   - **验证方式**: 比较 de novo 样天然蛋白与典型 de novo 设计的动力学指标分布；检查功能位点（如活性位点）的柔性是否被保留
   - **创新状态**: unverified

2. **名称**: 基于 de novo 样分数的蛋白功能预测器
   - **来源局限/观察**: 本文发现 de novo 样蛋白多为简单功能（如转录因子），提示结构理想化程度与功能复杂度相关
   - **核心假设**: de novo 样分数可作为蛋白功能复杂度的代理指标，辅助功能注释
   - **初步方法**: 用本文分类器对 Swiss-Prot 注释蛋白打分，关联 GO 功能类别与 de novo 样分数；训练多任务模型预测功能类别
   - **验证方式**: 在独立测试集上比较与 BLAST/InterPro 的功能预测准确率
   - **创新状态**: unverified

3. **名称**: 生成式设计输出与天然 de novo 样蛋白的混合筛选策略
   - **来源局限/观察**: 本文识别出天然 de novo 样蛋白，但未探索其作为设计模板的潜力
   - **核心假设**: 天然 de novo 样蛋白可作为生成式设计的"天然模板"，提高设计成功率
   - **初步方法**: 从本文高分蛋白中选取模板，用 RFdiffusion 进行 motif 移植或骨架重建；比较以天然 de novo 样蛋白 vs 普通天然蛋白为模板的设计成功率
   - **验证方式**: 实验表达 + 结构验证（CD、SEC、晶体）
   - **创新状态**: unverified

4. **名称**: 结构特征 vs 序列 embedding 的 de novo 分类对比
   - **来源局限/观察**: 本文 PLM 表现优于结构特征（Fβ=0.82 vs 0.62），但作者选择结构特征
   - **核心假设**: 结构特征与序列 embedding 捕捉 de novo 蛋白的不同方面，融合可提升性能
   - **初步方法**: 将本文 6 维特征与 ESM-2 embedding 拼接，训练融合分类器；消融实验分析各自贡献
   - **验证方式**: 在 PDA 和独立测试集上比较 AUC、Fβ
   - **创新状态**: unverified

5. **名称**: 古菌 de novo 样蛋白组的系统发育与功能分析
   - **来源局限/观察**: 本文发现古菌中 de novo 样蛋白富集，但未深入分析其功能类别和进化起源
   - **核心假设**: 古菌 de novo 样蛋白与热适应性相关，且可能通过水平基因转移在古菌间传播
   - **初步方法**: 对 DPANN 和 Asgard 的 de novo 样蛋白进行系统发育树构建、GO 富集分析、共保守性分析
   - **验证方式**: 比较不同温度适应古菌的 de novo 样蛋白比例；检查 de novo 样蛋白的物种分布是否与生态位相关
   - **创新状态**: unverified