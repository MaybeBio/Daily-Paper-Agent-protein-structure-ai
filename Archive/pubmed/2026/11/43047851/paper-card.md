## 01 基本信息
- **标题**: Towards Automated Protein Family Annotation in SCOPe Using Protein Language Models
- **作者与单位**: Traseira, Manuel; Abbass, Jad（单位未提供）
- **期刊/预印本平台**: Bioinformatics and Biology Insights
- **年份**: 2026-11-18
- **论文类型**: 应用研究（方法迁移与基准测试）
- **领域**: 蛋白质结构分类数据库（SCOPe）的自动化注释 × 蛋白质语言模型（pLM）
- **关键词**: SCOPe, protein family annotation, protein language models, ProstT5, CATHe2, remote homology detection
- **DOI/arXiv 号**: 10.1177/11779322261501059
- **代码**: CATHe2 代码（https://GitHub.com/Mouret-Orfeu/CATHe2）；数据划分与复现配置（https://zenodo.org/uploads/22113067）
- **数据**: ASTRAL SCOPe 2.08（MaxId 95%: 35,494 domains / 5,010 families；MaxId 40%: 15,177 domains / 4,703 families）
- **阅读日期**: 2026-05-13
- **在课题方向中的位置**: 该文属于「蛋白质结构分类 × 深度学习」交叉方向，核心贡献是将 CATH 上成功的 CATHe2 框架（pLM 嵌入 + 前馈神经网络）迁移到 SCOPe 层级，验证其在家族（Family）级别分类的有效性。与课题中「结构/序列注释」「远程同源检测」子方向直接相关，可作为跨数据库方法迁移的案例。

## 02 一句话总结
该文将 CATHe2 框架（ProstT5 嵌入 + 前馈神经网络）适配到 SCOPe 层级，仅用氨基酸序列在 ASTRAL SCOPe 2.08 数据集上实现 Top50 家族分类 F1≈80.6%（≤40% 序列一致性），证明 pLM 嵌入在 SCOPe 家族级注释中的可行性，但性能随类别数增加和序列一致性阈值降低而下降。

## 03 研究问题
- **具体问题**: 能否将 CATH 上成功的 CATHe2 框架（pLM 嵌入 + 前馈神经网络）迁移到 SCOPe 数据库，实现仅基于氨基酸序列的自动化家族（Family）级别分类？
- **为什么重要**: SCOPe 是广泛使用的蛋白质结构分类数据库，其注释维护依赖大量人工工作。随着蛋白质结构数据快速增长（PDB 25 万+、AlphaFold DB 2 亿+），自动化注释工具对保持数据库更新至关重要。CATH 已成功采用 AI 方法，而 SCOPe 在此方向明显滞后。
- **现有方法不足**: 
  - DeepSF 针对 SCOP Fold 级别，家族级别仅报告 top-k 准确率，缺乏 F1 等类别平衡指标
  - Bepler & Berger 的 SSA-LSTM/MT-LSTM 采用成对相似性预测框架，不直接输出离散分类标签
  - 多数方法在 ≤95% 序列一致性条件下评估，未充分测试远程同源（≤40%）场景
- **精确研究问题**: Can a pLM-embedding-based classifier (CATHe2) achieve competitive family-level classification performance on SCOPe using amino acid sequences alone, under varying sequence identity thresholds and class numbers?

## 04 背景与发展脉络
*（标注：以下脉络基于本文引言与相关工作，经外部核验部分已注明）*

| 阶段 | 代表方法 | 优点 | 局限 |
|------|----------|------|------|
| 早期序列嵌入 | word2vec 类 k-mer 共现、alignment-based 嵌入 | 计算简单，可捕获全局相似性 | 缺乏位置特异性和上下文依赖，无法建模远程相互作用 |
| 上下文嵌入（2019） | Bepler & Berger 的 SSA-LSTM | 引入双向 RNN 上下文建模，捕获序列上下文依赖 | 成对相似性预测框架，不直接输出分类标签；评估指标为 ranking-based |
| 深度 CNN 分类 | DeepSF (Hou et al.)、DeepHiFam | 端到端学习序列特征，直接输出分类 | DeepSF 家族级评估仅 top-k 准确率，缺乏类别平衡指标；DeepHiFam 在 UniProt/COG 等数据集评估，缺乏严格序列一致性控制 |
| pLM + 前馈网络（CATH） | CATHe / CATHe2 | 利用大规模预训练 pLM 嵌入，在 CATH 超家族分类上达 SOTA（F1≈79-95%） | 依赖 CATH-GeneHMM 构建百万级训练集，SCOPe 无对应资源 |
| **本文位置** | **CATHe2 迁移至 SCOPe** | **首次系统评估 CATHe2 在 SCOPe 家族级分类的性能** | **训练数据规模小（~15K vs ~1M），无验证集，未与 SOTA 基线直接对比** |

*（经外部核验：CATHe2 在 CATH 上的 F1≈79.1% 为作者引用；DeepSF 的 SCOP 1.75 训练数据与 2.06 测试数据为作者描述）*

## 05 核心痛点

| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|------|------|----------------|----------|
| SCOPe 缺乏大规模训练数据 | ASTRAL SCOPe 2.08 ≤40% 仅 15,177 domains，平均每家族 3.23 个样本，中位数仅 1 | SCOPe 无类似 CATH-GeneHMM 的隐马尔可夫模型资源，无法自动生成百万级训练集 | Table 1, 2；Methods 节 "Due to the absence of a SCOPe counterpart to CATH-HMM..." |
| 类别极度不平衡 | 2,454 个家族仅含 1 个 domain（≤40% 数据集），大量家族样本极少 | SCOPe 家族层级细粒度划分导致长尾分布 | Table 1, 2 |
| 家族级分类比超家族更难 | Top50 到 Top1000，F1 从 80.6% 降至 68.5%（≤40%） | 更多类别引入更细粒度区分，小家族训练样本不足 | Results 图 1、图 2 |
| 引入 Other 类导致性能显著下降 | ≤40% Top50+Other 相比 Top50-only 性能大幅降低 | Other 类包含约 1,700 个家族的异构样本，类内方差极大 | Results 图 2；Discussion 节 |
| 远程同源场景下判别信息有限 | ≤40% 数据集性能系统性低于 ≤95% | 序列一致性降低后，序列相似性提供的判别信号减弱 | Results 图 1、图 2 |

## 06 核心思想

**1) 表面方法**：
将 CATHe2 框架（ProstT5 pLM 嵌入 + 前馈神经网络分类器）直接适配到 SCOPe 层级。具体流程：输入氨基酸序列 → ProstT5 生成 1024 维残基级嵌入 → 序列级平均池化 → 全连接层（512 维）→ LeakyReLU → BatchNorm → Dropout(0.5) → 输出层（N 个家族类别 + Softmax）。在 ASTRAL SCOPe 2.08 的 ≤95% 和 ≤40% 两个序列一致性版本上，分别评估 Top50、Top250、Top1000、TopX（X = 样本数≥2 的家族数）四种类别规模，每种规模下设置「仅 TopK 家族」和「TopK + Other 类」两种实验条件。

**2) 核心洞察**：
- pLM 嵌入（ProstT5）在 SCOPe 家族级分类中有效，即使训练数据规模远小于 CATH（~15K vs ~1M），Top50 仍可达 F1≈80.6%（≤40% 条件）
- 错误模式具有层级结构：大多数误分类发生在同一超家族内的不同家族之间（≤40% Top50 中 96% 的误分类仍落在正确超家族内），说明模型捕获了进化关系但难以区分细粒度家族边界
- 性能瓶颈主要来自数据规模与类别不平衡，而非模型架构本身

**3) 可能的普适教训 [Analysis]**：
- 跨数据库迁移（CATH → SCOPe）时，pLM 嵌入的泛化能力是关键资产，但训练数据规模差异会显著影响绝对性能
- 在细粒度分类任务中，层级化错误分析（如检查误分类是否落在父级类别内）比单一准确率指标更能揭示模型的实际能力边界
- 「Other 类」的引入会显著增加分类难度，因为该类内方差可能超过标准类别间的方差——这对实际注释场景（存在大量未分类/稀有类别）有直接启示

## 07 方法总览

**输入**: 氨基酸序列（SCOPe domain 序列，来自 ASTRAL SCOPe 2.08）

**输出**: SCOPe 家族类别标签（N 类之一，或 Other 类）

**模块**:
1. **嵌入生成**: ProstT5 pLM（1024 维残基级嵌入），序列级平均池化得到 domain 级表示
2. **分类器**: 前馈神经网络，架构为 1024 → 512 → N
   - 隐藏层: 全连接(512) + LeakyReLU(α=0.05) + BatchNorm + Dropout(0.5)
   - 输出层: 全连接(N) + Softmax
3. **数据划分**: 80% 训练 / 20% 测试，无验证集（因数据量小）
4. **训练**: Adam 优化器，初始学习率 0.001，categorical cross-entropy loss，最大 200 epochs，学习率衰减（10 epochs 无改善 ×0.1），早停（30 epochs 无改善）

**工具**: CATHe2 代码框架（GitHub），ProstT5 pLM

**关键流程**:
1. 从 ASTRAL SCOPe 2.08 获取 ≤95% 和 ≤40% 两个版本数据集
2. 按家族频率排序，构建 TopK 子集（K = 50, 250, 1000, X）
3. 对每个 TopK 子集，构建「仅 TopK」和「TopK + Other」两种训练/测试划分
4. 使用 ProstT5 生成嵌入，训练分类器，评估 F1-score
5. 对 Top50 ≤40% 条件进行混淆矩阵分析

**假设**:
- 无显式验证集，直接使用测试集进行早停判断（[Analysis] 这可能导致轻微过拟合，但作者未讨论）
- 嵌入在推理时仅使用序列信息，不依赖结构或进化信息

## 08 核心模块拆解

| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|------|------|----------|----------|----------|------------------------|
| ProstT5 嵌入 | 将氨基酸序列转换为 1024 维上下文感知的残基级表示 | pLM 嵌入捕获序列上下文和进化信息，是 CATHe2 在 CATH 上成功的关键 | 输入: 氨基酸序列；输出: 1024 维 domain 级向量（平均池化后） | CATHe2 在 CATH 上 F1≈79.1%（作者引用）；本文在 SCOPe 上取得非平凡性能 | [预期] 替换为更简单的嵌入（如 one-hot + CNN）将显著降低性能，因 pLM 的预训练知识是远程同源检测的核心 |
| 前馈分类器（1024→512→N） | 将嵌入映射到家族类别概率分布 | 简单 MLP 足以在嵌入空间中进行线性/非线性分类 | 输入: 1024 维嵌入；输出: N 类 Softmax 概率 | 本文所有实验结果 | [预期] 移除隐藏层（直接线性分类）可能降低性能，因家族边界在嵌入空间中可能非线性 |
| 数据划分策略（80/20，无验证集） | 划分训练与测试集 | 数据量小（~15K），需最大化训练数据 | 输入: 全部 domain 序列；输出: 训练/测试划分 | Methods 节 | [预期] 无验证集导致早停基于测试集，可能轻微高估泛化性能 |
| Other 类构建 | 将非 TopK 家族归入单一类别 | 模拟真实注释场景中大量稀有家族的存在 | 输入: 非 TopK 家族 domains；输出: Other 类标签 | Algorithm 1；Results 图 2 | [实测] 引入 Other 类导致所有条件下 F1 下降，≤40% 条件下下降更显著 |
| 混淆矩阵分析 | 检查误分类的层级结构 | 理解错误模式是否保留超家族级正确性 | 输入: Top50 ≤40% 预测结果；输出: 混淆矩阵可视化 | Results 图 3 | [分析] 该分析揭示了 96% 误分类仍落在正确超家族内，是理解模型能力边界的关键证据 |

## 09 关键公式符号

本文为纯实验性论文，无新提出的数学公式。核心流程可形式化描述为：

**嵌入生成**:
\[
\mathbf{e}_i = \text{ProstT5}(s_i) \in \mathbb{R}^{1024}
\]
其中 \( s_i \) 为第 i 个 domain 的氨基酸序列，\( \mathbf{e}_i \) 为序列级平均池化后的嵌入向量。

**分类器**:
\[
\hat{\mathbf{y}}_i = \text{Softmax}(W_2 \cdot f(W_1 \mathbf{e}_i + b_1) + b_2)
\]
其中 \( W_1 \in \mathbb{R}^{512 \times 1024} \), \( W_2 \in \mathbb{R}^{N \times 512} \)，\( f \) 为 LeakyReLU + BatchNorm + Dropout 组合。

**损失函数**:
\[
\mathcal{L} = -\frac{1}{M} \sum_{i=1}^{M} \sum_{c=1}^{N} y_{i,c} \log \hat{y}_{i,c}
\]
即 categorical cross-entropy，\( M \) 为训练样本数，\( N \) 为类别数。

**评价指标**:
\[
F1 = \frac{2 \cdot \text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}
\]
（macro-averaged，具体聚合方式未在文中明确说明 [Analysis]）

## 10 实验设计与证据链

**数据集**:
- ASTRAL SCOPe 2.08，两个版本：≤95% 序列一致性（35,494 domains / 5,010 families）和 ≤40% 序列一致性（15,177 domains / 4,703 families）
- 家族规模分布：≤40% 中 2,454 个家族仅含 1 个 domain（中位数 = 1，均值 = 3.23）

**实验条件**（共 16 组）:
- 2 个数据集版本 × 4 个 TopK 值（50, 250, 1000, X）× 2 种设置（仅 TopK / TopK + Other）
- 其中 X = 3,239（≤95%）或 2,249（≤40%），即样本数 ≥ 2 的家族数

**基线**:
- 未直接复现基线模型；与 DeepFit 的家族级准确率（61.2%）和 CATHe2 在 CATH 上的 F1（79.1%）进行间接比较

**评测协议**:
- 80/20 训练/测试划分，无验证集
- 主要指标：F1-score（macro-averaged，具体聚合方式未明确）
- 混淆矩阵分析仅针对 Top50 ≤40% 条件

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|------|-------------|-----------|------|------------|-------------------|------|
| Top50 家族分类（≤40%） | pLM 嵌入能否在远程同源条件下区分家族 | 仅 Top50 家族，无 Other 类 | F1 = 80.6% ± 2.9% | pLM 嵌入在家族级分类中有效 | 不能说明在全部 4,703 个家族上有效 | Results 图 1；Abstract |
| Top1000 家族分类（≤40%） | 类别数增加对性能的影响 | 仅 Top1000 家族，无 Other 类 | F1 = 68.5% ± 2.1% | 性能随类别数增加而下降 | 不能确定下降的具体原因（数据量 vs 类别数） | Results 图 1；Abstract |
| 全家族分类（≤40%，X=2,249） | 覆盖全部多成员家族时的性能 | 仅 TopX 家族，无 Other 类 | F1 = 58.0% ± 1.6% | 模型在全部多成员家族上仍有非平凡性能 | 不能说明对单例家族有效 | Abstract；Results 图 1 |
| Top50 + Other（≤40%） | Other 类对分类的影响 | 与 Top50-only 对比 | F1 显著低于 Top50-only | Other 类引入大量类内异质性，增加分类难度 | 不能确定 Other 类性能差的具体原因 | Results 图 2 |
| ≤95% vs ≤40% 对比 | 序列一致性阈值对性能的影响 | 相同 TopK 下两个数据集对比 | ≤95% 系统性优于 ≤40%（平均高 ~6.4%） | 序列冗余有助于分类 | 不能区分是数据量效应还是序列相似性效应 | Results 图 1、图 2 |
| 混淆矩阵分析（Top50 ≤40%） | 误分类是否保留超家族级正确性 | 91 个误分类样本 | 87 个（~96%）仍落在正确超家族内 | 模型捕获进化关系，但难以区分同超家族内细粒度家族 | 不能推广到其他 TopK 设置 | Results 图 3 |

## 11 结论正确解读

**任务范围**: 该文仅评估了 SCOPe 家族级别的分类任务，不涉及 Fold 或 Superfamily 级别的分类，也不涉及新 domain 的检测（即判断一个序列是否属于已知家族）。

**Oracle/真值输入**: 使用 ASTRAL SCOPe 2.08 的官方注释作为 ground truth。测试集来自同一数据库的划分，而非独立的新注释数据。

**端到端状态**: 方法为「序列 → 家族标签」的端到端分类，但依赖 ProstT5 的预训练知识，并非从零训练的端到端系统。

**算力成本**: 作者未报告训练时间、GPU 型号等计算资源信息。

**历史数据依赖**: 训练数据来自 SCOPe 2.08 的当前注释，未涉及时间序列上的注释更新或迁移。

**模型依赖**: 结果高度依赖 ProstT5 的嵌入质量；更换 pLM 可能改变结论。

**最难情形**: 最困难的情形是 ≤40% 序列一致性 + 全量家族（TopX）+ Other 类，此时 F1 最低（58.0% ± 1.6%）。作者未单独报告 Other 类的 F1，但整体性能下降表明该设置最具挑战性。

**群体/领域边界**: 结论仅适用于 SCOPe 数据库中的 globular domain 序列，不适用于非 globular 区域、跨膜蛋白或 intrinsically disordered regions。

**不确定性**: 所有结果均以 F1 均值和标准差报告（±1.6% 至 ±2.9%），但未报告置信区间或显著性检验。

**有边界的复述**: 在 ASTRAL SCOPe 2.08 数据集上，使用 ProstT5 嵌入 + 前馈神经网络，可以在 Top50 家族分类（≤40% 序列一致性）中达到 F1≈80.6%，在全部 2,249 个多成员家族中达到 F1≈58.0%。性能随类别数增加和序列一致性阈值降低而下降，且引入 Other 类会显著增加任务难度。该方法可作为 SCOPe 自动化注释的辅助工具，但尚不能替代人工注释。

## 12 作者自认局限

| 局限 | 具体表现 | 作者提出的未来方向 | 来源 |
|------|----------|---------------------|------|
| 训练数据规模小 | ASTRAL SCOPe 2.08 仅 ~15K domains（≤40%），远小于 CATH 的 ~1M 训练集 | 未明确提及 | Methods 节 "Due to the absence of a SCOPe counterpart to CATH-HMM..." |
| 无验证集 | 因数据量小，未使用验证集进行模型选择 | 未明确提及 | Methods 节 "no validation subset was used" |
| 未评估基线模型 | 未在 SCOPe 上独立评估 BLAST、逻辑回归等基线 | 未来工作可进行直接基准测试 | Conclusion 节 "direct benchmarking of these alternatives on SCOPe could provide further evidence" |
| 嵌入上下文差异 | ProstT5 在完整蛋白序列上预训练，而推理对象为 isolated domains，可能丢失上下文信息 | 需比较 full-length proteins 与 domains 的嵌入差异 | Conclusion 节 "embeddings derived from isolated domains may not necessarily capture the same contextual information" |
| 未纳入结构信息 | 当前方法仅使用序列信息 | 未来将结合 3D 结构特征 | Conclusion 节 "incorporation of structural information into the classifier" |
| 未评估最新 SCOPe 版本 | 仅使用 2.08 版本 | 未来可评估更新版本 | Conclusion 节 "evaluating more recent SCOPe releases" |

## 13 批判性分析

| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|-----------------|---------------------|----------|----------|------|
| 无验证集，早停基于测试集 | 模型选择可能过拟合测试集，报告的 F1 可能高估泛化性能 | 影响结论的可靠性 | 使用交叉验证或独立验证集重新评估 | Methods 节 "no validation subset was used" |
| 未与 SCOPe 上的基线直接对比 | 无法判断 CATHe2 框架是否优于现有方法；DeepFit 的 61.2% 是在不同数据集和评估协议下获得的 | 影响方法优越性的判断 | 在相同数据划分下复现 DeepFit、BLAST 等基线 | Results 节仅与 CATH 上的 CATHe2 间接比较 |
| 混淆矩阵分析仅针对 Top50 ≤40% | 无法确认错误模式是否在其他设置（如 Top1000、≤95%）中保持一致 | 影响对模型错误结构理解的普适性 | 对其他设置进行同样的混淆矩阵分析 | Results 图 3 仅展示 Top50 ≤40% |
| 未报告 Other 类的单独性能 | Other 类包含大量异构家族，其单独 F1 可能极低，整体 F1 可能掩盖这一问题 | 影响对实际注释场景适用性的判断 | 分别报告 Other 类和 TopK 家族的 F1 | Results 图 2 仅报告整体 F1 |
| 未报告类别级别的性能分布 | 不同家族的 F1 可能差异极大（大样本家族 vs 小样本家族），仅报告宏观平均可能掩盖极端情况 | 影响对模型鲁棒性的理解 | 报告按家族规模分层的 F1 或 per-class F1 分布 | 未提供 |
| 与 DeepFit 的比较不公平 | DeepFit 在 SCOP 1.75 训练、SCOP 2.06 测试，且针对 Fold 级别；本文在 SCOPe 2.08 上训练和测试，针对 Family 级别 | 影响对性能提升的判断 | 在相同任务和数据集上直接对比 | Results 节 "their primary focus is on fold-level prediction" |
| 未讨论类别不平衡的处理策略 | 数据集中大量家族仅含 1-2 个样本，但未采用任何类别加权、过采样或元学习策略 | 影响小样本家族的分类性能 | 尝试类别加权损失、few-shot 学习等方法 | Table 2 显示中位数 = 1 |

## 14 学到什么

**Agent 提炼的知识候选**：

1. **跨数据库框架迁移的可行性**：CATHe2 框架从 CATH 迁移到 SCOPe 时，即使训练数据规模缩小约 60 倍（~1M → ~15K），Top50 分类仍能达到 F1≈80%。这提示 pLM 嵌入的预训练知识可以部分补偿监督数据的不足。**可迁移到本课题**：在蛋白质结构预测或构象生成任务中，可考虑利用大规模预训练模型（如 ESM-2、ProstT5）的嵌入作为特征，在目标域数据有限时仍可获得非平凡性能。

2. **层级化错误分析的价值**：通过混淆矩阵分析发现 96% 的家族级误分类仍落在正确的超家族内，这揭示了模型捕获了进化层级关系但难以区分细粒度边界。**可迁移到本课题**：在蛋白质结构分类或构象聚类任务中，应同时评估多个层级（如 fold/superfamily/family）的预测性能，以理解模型的能力边界——即使细粒度预测失败，粗粒度预测可能仍然可靠。

3. **「Other 类」的挑战**：将大量稀有类别归入单一 Other 类会显著降低整体性能，因为该类内方差极大。**可迁移到本课题**：在蛋白质构象分类或序列设计任务中，处理长尾分布时需谨慎设计「其他」类别，可考虑层次化分类（先粗分类再细分类）或开放集识别方法。

4. **数据规模与类别数的权衡**：性能随类别数增加而单调下降，且 ≤40% 序列一致性条件下下降更陡峭。**可迁移到本课题**：在设计蛋白质结构预测或对接任务的评估协议时，应明确报告不同难度层级（如序列一致性阈值）下的性能，避免仅报告单一条件下的结果。

5. **序列一致性阈值作为难度代理**：≤40% 与 ≤95% 的性能差异（~6.4%）可作为远程同源检测难度的量化指标。**可迁移到本课题**：在蛋白质构象采样或结构预测任务中，可用序列一致性作为任务难度的代理指标，分层报告性能。

6. **简单 MLP 在嵌入空间中的有效性**：仅用单隐层 MLP（1024→512→N）即可在 pLM 嵌入上取得有意义的分类性能，说明嵌入空间本身具有良好的线性可分性。**可迁移到本课题**：在蛋白质结构相关任务中，可先评估预训练嵌入 + 简单分类器的基线性能，再考虑复杂模型架构。

## 15 与已有知识连接

- **CATHe / CATHe2（CATH 上的前作）**: 本文直接基于 CATHe2 框架（Nallapareddy et al. 或相关文献，作者引用为 GitHub 代码），将 CATH 上的超家族分类方法迁移到 SCOPe。CATHe2 在 CATH 上 F1≈79.1%（TopX, X=1,773），本文在 SCOPe 上 TopX（X=2,249）F1=58.0%，性能差距主要归因于训练数据规模差异。

- **DeepFit（SCOP Fold 分类）**: Hou et al. 的 DeepFit 针对 SCOP 1.75 的 Fold 级别分类，使用 1D-CNN + 多特征融合，在 SCOP 2.06 上 top-1 准确率 73.0%。本文在家族级别（更细粒度）达到 66.0% 准确率（TopX ≤40%），但两者任务难度不同，不可直接比较。

- **Bepler & Berger 的 SSA-LSTM / MT-LSTM**: 上下文序列嵌入的早期工作，采用成对相似性预测框架。本文采用分类框架，与前者在问题形式化上不同，但共享「序列嵌入捕获结构相似性」的核心假设。

- **ProstT5**: 基于 ProtT5 的 pLM，支持序列和结构（3D 折叠）的联合嵌入。本文仅使用其序列嵌入模式，未利用结构模式。这与本课题中「结构预测 × 序列嵌入」的结合方向相关。

- **SCOPe 与 CATH 的差异**: SCOPe 依赖人工 curation，层级结构更细粒度；CATH 采用自动化流程，有 Gene3D 等扩展资源。这一差异直接导致训练数据规模的不同，是本文性能低于 CATH 结果的主要原因。

- **远程同源检测**: 本文的 ≤40% 序列一致性设置与远程同源检测（remote homology detection）相关，但作者明确指出该设置不等同于专用远程同源基准（如 twilight zone 检测）。

- **[Analysis] 与 AlphaFold DB 的潜在连接**: 本文方法仅使用序列信息，但 SCOPe 注释基于结构。随着 AlphaFold DB 的扩展，将预测结构纳入注释流程（如结构比对 + 序列嵌入融合）可能是未来方向，本文未涉及。

## 16 研究想法

**Agent 生成的研究候选**：

1. **候选名称**: 层次化 SCOPe 注释框架（Hierarchical SCOPe Annotation with Multi-Level Consistency）
   - **来源局限/观察**: 本文发现 96% 的家族级误分类仍落在正确超家族内，说明模型捕获了层级关系但未显式利用。
   - **核心假设**: 显式建模 SCOPe 层级结构（Class → Fold → Superfamily → Family）可以提升家族级分类性能，尤其是在小样本家族上。
   - **初步方法**: 设计多任务学习框架，共享底层嵌入，同时预测 Class/Fold/Superfamily/Family 四个层级的标签，并在损失函数中加入层级一致性约束（如预测的家族必须属于预测的超家族）。
   - **验证方式**: 在 ASTRAL SCOPe 2.08 ≤40% 数据集上对比单任务 vs 多任务 F1，特别关注小样本家族（样本数 < 5）的性能提升。
   - **创新状态**: unverified

2. **候选名称**: 小样本家族分类的元学习增强（Meta-Learning for Few-Shot SCOPe Family Classification）
   - **来源局限/观察**: SCOPe 家族分布极度长尾（中位数 = 1），大量家族仅含 1-2 个样本，传统监督学习难以处理。
   - **核心假设**: 元学习（如 MAML、Prototypical Networks）可以利用大样本家族的知识，提升小样本家族的分类性能。
   - **初步方法**: 将家族分类构建为 few-shot 任务，使用 Prototypical Networks 或 MAML 在「大样本家族」上训练，在「小样本家族」上测试。
   - **验证方式**: 对比本文的基线方法在小样本家族子集上的 F1，评估元学习方法的相对提升。
   - **创新状态**: unverified

3. **候选名称**: 结构感知的 SCOPe 注释（Structure-Aware SCOPe Annotation via ProstT5 Structural Mode）
   - **来源局限/观察**: 本文仅使用 ProstT5 的序列模式，但 ProstT5 支持 3D 折叠输入；SCOPe 本质上是结构分类数据库。
   - **核心假设**: 将 AlphaFold 预测结构（或实验结构）的 ProstT5 结构嵌入与序列嵌入融合，可提升家族级分类性能，尤其是在远程同源条件下。
   - **初步方法**: 对每个 domain，分别生成序列嵌入和结构嵌入（如适用），拼接或注意力融合后输入分类器；对比序列-only vs 序列+结构。
   - **验证方式**: 在 ≤40% 数据集上对比两种输入的 F1，并分析结构信息对远程同源样本的增益。
   - **创新状态**: unverified

4. **候选名称**: 开放集 SCOPe 注释（Open-Set SCOPe Annotation with Novel Family Detection）
   - **来源局限/观察**: 本文的「Other 类」将所有非 TopK 家族归为一类，但实际注释场景需要识别新家族而非简单归入 Other。
   - **核心假设**: 使用开放集识别（Open-Set Recognition）或异常检测方法，可以区分「已知家族的样本」和「潜在新家族的样本」。
   - **初步方法**: 在 TopK 家族上训练分类器，使用距离度量（如 Mahalanobis 距离）或能量分数判断样本是否属于已知家族；对判定为「新家族」的样本进行聚类分析。
   - **验证方式**: 在 Top50 训练、全部 4,703 家族测试的设置下，评估新家族检测的召回率和聚类纯度。
   - **创新状态**: unverified

5. **候选名称**: 跨数据库迁移学习（Cross-Database Transfer: CATH → SCOPe）
   - **来源局限/观察**: CATH 有约 100 万训练样本，SCOPe 仅约 1.5 万；本文直接使用 CATHe2 框架但未利用 CATH 的预训练模型。
   - **核心假设**: 先在 CATH 上预训练分类器，再在 SCOPe 上微调，可显著提升 SCOPe 家族分类性能，尤其是小样本家族。
   - **初步方法**: 使用 CATHe2 在 CATH 上训练的模型作为初始化，在 SCOPe TopK 数据集上微调；对比随机初始化 vs CATH 预训练初始化的 F1。
   - **验证方式**: 在 ≤40% TopX 设置下对比两种初始化的 F1，并分析迁移学习对不同规模家族的增益差异。
   - **创新状态**: unverified

6. **候选名称**: 家族分类不确定性与主动学习（Uncertainty-Aware Active Learning for SCOPe Annotation）
   - **来源局限/观察**: 本文方法对许多家族仅 1-2 个样本，模型对这些家族的预测置信度可能极低，但作者未利用不确定性信息。
   - **核心假设**: 通过不确定性估计（如 MC-Dropout、深度集成）识别低置信度样本，优先进行人工注释，可最大化注释效率。
   - **初步方法**: 在 TopX 设置下训练模型，对测试集进行不确定性估计；模拟主动学习循环，每次选择不确定性最高的 N 个样本进行「人工注释」（使用 ground truth），重新训练并评估。
   - **验证方式**: 对比随机采样 vs 不确定性采样的 F1 提升曲线，评估主动学习的样本效率。
   - **创新状态**: unverified