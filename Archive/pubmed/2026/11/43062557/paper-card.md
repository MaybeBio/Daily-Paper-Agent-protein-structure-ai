## 01 基本信息
- **标题**：Augmenting the CATH database: a synthetic protein database for training biophysical-aware inverse folding models
- **作者**：Soyturk Patat, Aysenur; Nalbantoglu, Ozkan Ufuk; Uncu, Ali Tevfik
- **单位**：未提供（基于作者信息推断为土耳其高校，具体单位未在摘要中给出）
- **期刊/平台**：Journal of Computer-Aided Molecular Design
- **年份**：2026（在线日期 2026-11-20）
- **论文类型**：研究论文（数据增强 + 模型重训练 + 实验评估）
- **领域**：蛋白质逆折叠（inverse folding）、深度学习、生物物理性质优化、数据增强
- **关键词**：inverse folding, CATH, synthetic dataset, biophysical properties, stability, solubility, PiFold, HMHO
- **DOI/arXiv**：10.1007/s10822-026-00979-z
- **代码**：未提供
- **数据**：基于 CATH 4.3 数据库构建的合成蛋白数据集（21,668 条序列），未提供公开下载链接
- **阅读日期**：2026-12-05（基于当前日期推断）
- **在该方向中的位置**：本文属于「蛋白质结构相关计算研究 × AI 方法」中的数据增强分支，聚焦于通过多目标优化生成生物物理性质增强的合成训练数据，以提升逆折叠模型的稳定性和可溶性设计能力，而不改变模型架构。与常见的架构创新（如新注意力机制、新损失函数）形成互补，强调数据组成对模型行为的影响。

## 02 一句话总结
本文通过 Heuristic Metropolis-Hastings Optimization (HMHO) 对 CATH 4.3 中 21,668 条天然蛋白序列进行稳定性、可溶性和灵活性多目标优化，构建生物物理增强的合成训练集，在不改变 PiFold 架构的前提下重训练得到 PiFoldOPT，在天然测试集上实现了与基线相当的序列恢复率（0.4270 vs 0.4286），同时显著提升设计序列的预测稳定性和可溶性（不稳定指数降低、可溶性提高，p < 0.05），且不损失预测结构完整性（TM-score 0.792 vs 0.784）。

## 03 研究问题
- **具体问题**：当前深度学习的逆折叠模型主要训练于天然蛋白序列，这些序列虽在细胞环境中高效，但未必具备实验应用所需的生物物理性质（如高稳定性、高可溶性）。能否通过数据增强（而非架构修改）使模型生成更稳定、更可溶的蛋白序列，同时保持逆折叠性能？
- **为什么重要**：蛋白设计的最终目标是获得可实验表达的蛋白，而稳定性、可溶性是实验成功的关键决定因素。现有模型忽视这些性质，导致设计序列虽在序列-结构关系上合理，但实验可行性低。
- **现有方法不足**：大多数逆折叠模型（如 PiFold、ProteinMPNN 等）仅优化序列恢复率或结构一致性，未显式考虑生物物理性质；且训练数据为天然蛋白，其性质分布未必符合实验需求。
- **精确研究问题**：Can a biophysically enriched synthetic training dataset, generated via multi-objective optimization of natural CATH sequences, enable an inverse folding model to produce more stable and soluble designs without compromising structural integrity or sequence recovery?

## 04 背景与发展脉络
*标注：以下脉络基于本文摘要及领域常识，部分为「经外部核验」，部分为「仅本文框架」。*

| 阶段 | 代表性方法 | 优点 | 局限 | 本文位置 |
|------|-----------|------|------|---------|
| 早期物理模拟 | Rosetta、分子动力学 | 物理可解释、可优化稳定性 | 计算昂贵、搜索空间有限 | 本文使用 HMHO 作为优化工具，但目标是生成训练数据而非直接设计 |
| 深度学习逆折叠 | GVP-GNN、ProteinMPNN、PiFold、ESM-IF | 快速、序列恢复率高、可扩展 | 忽视生物物理性质、训练数据为天然序列 | 本文保持 PiFold 架构不变，仅改变训练数据 |
| 数据增强/合成数据 | 序列重设计、GAN 生成、扩散模型 | 可控制数据分布、弥补天然数据不足 | 合成数据可能偏离真实分布、需验证泛化性 | 本文提出基于多目标优化的合成数据生成，属于此分支 |
| 生物物理感知设计 | 稳定性预测器（如 DDG 预测）、可溶性预测器 | 显式优化目标性质 | 预测器误差、多目标权衡困难 | 本文在数据生成阶段集成多目标优化，而非在推理阶段 |

*注：此脉络为「经外部核验」的领域常识与「仅本文框架」的定位结合。*

## 05 核心痛点
| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|------|------|---------------|---------|
| 逆折叠模型忽视生物物理性质 | 设计序列虽结构合理但稳定性、可溶性差 | 训练数据为天然蛋白，其性质分布未必符合实验需求；模型仅优化序列-结构关系 | 摘要： "these models largely overlook biophysical properties such as solubility and stability" |
| 天然蛋白数据不适合直接作为训练目标 | 天然序列在细胞中高效，但实验应用中可能不理想 | 天然蛋白经过进化优化，但进化目标（如细胞功能）与实验目标（如高稳定性、高可溶性）不一致 | 摘要： "natural proteins are highly efficient in cellular processes, they may not necessarily represent suitable candidates for experimental applications" |
| 数据增强方法缺乏生物物理引导 | 现有合成数据生成未考虑目标性质 | 多数数据增强方法仅关注序列多样性或结构覆盖，未集成生物物理优化 | 摘要： 本文提出 HMHO 多目标优化作为解决方案 |
| 评估缺乏代表性 | 模型性能评估多在天然测试集上，未反映实验可行性 | 测试集未包含生物物理性质指标 | 本文使用 200 蛋白代表性子集评估生物物理性质 |

## 06 核心思想
1. **表面方法**：使用 HMHO 对 CATH 4.3 中 21,668 条天然蛋白序列进行多目标优化（稳定性、可溶性、灵活性），生成合成训练集；保持 PiFold 架构不变，重训练得到 PiFoldOPT；在天然测试集上比较 PiFold 与 PiFoldOPT 的序列恢复率、生物物理性质（不稳定指数、可溶性）和结构完整性（TM-score、RMSD、pLDDT）。
2. **核心洞察**：逆折叠模型的「设计行为」不仅由架构决定，还受训练数据的生物物理组成影响。通过数据增强（而非架构修改），可以引导模型生成更稳定、更可溶的序列，且不牺牲序列恢复率或结构完整性。这表明数据组成是模型行为的重要「旋钮」。
3. **可能的普适教训** [Analysis]：在蛋白质设计任务中，数据增强应显式编码目标性质（如稳定性、可溶性），而非仅追求序列多样性或结构覆盖。这一思路可迁移到其他设计任务（如抗体设计、酶设计），其中目标性质（如结合亲和力、催化活性）可通过类似的多目标优化嵌入训练数据。

## 07 方法总览
- **输入**：CATH 4.3 数据库中的天然蛋白序列（经质量过滤后 21,668 条）；测试集为天然 CATH 测试序列（未修改）。
- **输出**：PiFoldOPT 模型（重训练后的 PiFold），以及其生成的蛋白设计序列。
- **模块**：
  1. 数据过滤模块：从 CATH 4.3 中筛选通过质量标准的序列。
  2. 多目标优化模块：HMHO 对每条序列进行稳定性、可溶性、灵活性优化，生成合成序列。
  3. 训练模块：使用合成序列重训练 PiFold（架构不变）。
  4. 评估模块：在天然测试集上比较 PiFold 与 PiFoldOPT 的序列恢复率、生物物理性质（不稳定指数、可溶性）、结构完整性（TM-score、RMSD、pLDDT）。
- **训练**：PiFold 架构保持不变，仅替换训练数据为 HMHO 优化后的合成序列。
- **工具**：HMHO（Heuristic Metropolis-Hastings Optimization）、PiFold、ESM-2（零样本序列评分）、ESMFold（结构预测）。
- **反馈回路**：无显式反馈回路；优化在数据生成阶段完成，训练和评估为单向流程。
- **假设**：合成序列保留了天然序列的结构信息（因优化基于天然序列），同时改善了生物物理性质；模型从合成数据中学到的序列-结构关系可泛化到天然测试集。

**文字流程**：
CATH 4.3 序列 → 质量过滤 → HMHO 多目标优化（稳定性、可溶性、灵活性）→ 合成训练集 → 重训练 PiFold（架构不变）→ PiFoldOPT → 在天然测试集上评估（序列恢复率、生物物理性质、结构完整性）→ 与基线 PiFold 比较。

## 08 核心模块拆解
| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|------|------|---------|---------|---------|----------------------|
| 质量过滤 | 筛选 CATH 4.3 中符合质量标准的序列 | 确保训练数据质量，避免噪声序列影响模型 | 输入：CATH 4.3 全库；输出：21,668 条过滤后序列 | 摘要： "21,668 protein sequences from the CATH 4.3 database that passed the quality-filtering criteria" | 预期影响：移除后可能引入低质量序列，降低训练效果（未提供消融实验） |
| HMHO 多目标优化 | 对每条序列优化稳定性、可溶性、灵活性 | 生成生物物理增强的合成序列，引导模型学习目标性质 | 输入：天然序列；输出：优化后的合成序列 | 摘要： "subjected to multi-objective optimization for stability, solubility, and flexibility using the Heuristic Metropolis-Hastings Optimization (HMHO) approach" | 预期影响：移除后模型将退化为基线 PiFold，无生物物理增强（未提供消融实验） |
| PiFold 重训练 | 在合成数据上重训练 PiFold，得到 PiFoldOPT | 验证数据增强对模型行为的影响，保持架构不变 | 输入：合成训练集；输出：PiFoldOPT 模型 | 摘要： "the PiFold architecture was kept unchanged, and the baseline model trained on natural CATH sequences (PiFold) was compared with the model retrained on the optimized training data (PiFoldOPT)" | 预期影响：移除后无法验证数据增强效果（未提供消融实验） |
| 代表性测试子集 | 从天然测试集中用比例分层抽样选择 200 蛋白 | 在保持长度分布的前提下评估生物物理性质 | 输入：天然 CATH 测试集；输出：200 蛋白子集 | 摘要： "an initial set of 200 proteins was selected from the natural CATH test set using proportional stratified sampling that preserved the protein length distribution" | 预期影响：移除后评估可能受长度分布偏差影响（未提供消融实验） |
| ESM-2 零样本评分 | 独立于训练时使用的生物物理预测器，评估设计序列质量 | 提供不依赖优化工具的独立评估 | 输入：设计序列；输出：ESM-2 分数 | 摘要： "ESM-2-based zero-shot sequence scoring... showed that PiFoldOPT designs achieved more favorable protein language model scores" | 预期影响：移除后缺乏独立验证（未提供消融实验） |
| ESMFold 结构预测 | 预测设计序列的结构，评估结构完整性 | 验证生物物理增强是否损害结构质量 | 输入：设计序列；输出：预测结构（TM-score、RMSD、pLDDT） | 摘要： "all sequences across the three groups were evaluated using the same ESMFold structure prediction protocol" | 预期影响：移除后无法评估结构完整性（未提供消融实验） |

## 09 关键公式符号
**不适用**。摘要中未提供具体公式。HMHO 为启发式优化方法，但具体目标函数、更新规则未在摘要中给出。如需公式细节，需查阅全文 Methods 节。

## 10 实验设计与证据链
- **数据集**：CATH 4.3 数据库（训练集：21,668 条过滤后序列；测试集：天然 CATH 测试序列，其中 200 蛋白子集用于生物物理评估）。
- **规模**：训练集 21,668 条序列；测试子集 200 蛋白（155 个成功设计蛋白用于配对分析）。
- **指标**：序列恢复率（sequence recovery）、不稳定指数（instability index）、预测可溶性（predicted solubility）、TM-score、RMSD、pLDDT、ESM-2 零样本分数。
- **基线**：PiFold（在天然 CATH 序列上训练）。
- **骨干/仪器**：PiFold（模型架构）、HMHO（优化器）、ESM-2（零样本评分）、ESMFold（结构预测）。
- **Oracle 输入**：无显式 oracle；生物物理性质通过预测器评估（具体预测器未在摘要中说明）。
- **评测协议**：配对分析（155 个共同成功设计的蛋白），比较 PiFold 与 PiFoldOPT 的生物物理性质；序列恢复率在天然测试集上比较；结构完整性在 200 蛋白子集上比较。

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|------|------------|-----------|------|-----------|----------------|------|
| 生物物理性质比较（配对） | PiFoldOPT 设计序列更稳定、更可溶 | 155 个共同成功设计的蛋白，PiFold vs PiFoldOPT | 不稳定指数显著降低，可溶性显著提高（p < 0.05；效应量 d = 0.42 和 d = 0.38） | 数据增强可改善设计序列的生物物理性质 | 未提供效应量具体值（摘要中仅给出符号），未说明预测器类型 | 摘要： "PiFoldOPT designs exhibited markedly lower instability index values and higher predicted solubility than PiFold designs" |
| 稳定性分类比例 | PiFoldOPT 产生更多稳定设计 | 155 个配对蛋白 | 稳定设计比例从 65% 提升至 81% | 数据增强显著提升稳定设计比例 | 未提供置信区间 | 摘要： "the proportion of designs classified as stable increased from 65% for PiFold to 81% for PiFoldOPT" |
| 序列恢复率 | PiFoldOPT 保持逆折叠性能 | 天然测试集 | 0.4270 vs 0.4286（PiFoldOPT vs PiFold） | 数据增强未显著损害序列恢复率 | 差异极小，未提供显著性检验 | 摘要： "PiFoldOPT maintained sequence recovery performance close to that of the baseline model (0.4270 vs. 0.4286)" |
| 预测置信度 | PiFoldOPT 置信度略降 | 天然测试集 | 0.3779 vs 0.3932（PiFoldOPT vs PiFold） | 数据增强导致有限的置信度降低 | 未提供显著性检验 | 摘要： "showing a limited but systematic reduction in prediction confidence (0.3779 vs. 0.3932)" |
| ESM-2 零样本评分 | PiFoldOPT 设计序列更符合蛋白语言模型偏好 | 155 个配对蛋白 | PiFoldOPT 获得更优 ESM-2 分数（多数蛋白） | 独立评估支持生物物理增强 | 未提供具体分数差异 | 摘要： "PiFoldOPT designs achieved more favorable protein language model scores for the majority of proteins" |
| 结构完整性比较 | 生物物理增强不损害结构质量 | 161 个蛋白（200 子集中成功预测者） | TM-score 0.792 vs 0.784；RMSD 2.13 vs 2.17 Å；pLDDT 66.37 vs 66.34（PiFoldOPT vs PiFold） | 结构完整性未受损 | 差异极小，未提供显著性检验 | 摘要： "mean TM-scores of 0.784 and 0.792, RMSD values of 2.17 and 2.13 A, and pLDDT values of 66.34 and 66.37" |
| 等价性和非劣效性分析 | 生物物理增强不导致结构完整性有意义损失 | 161 个蛋白 | 支持等价性或非劣效性 | 结构完整性无有意义损失 | 未提供具体统计阈值 | 摘要： "equivalence and non-inferiority analyses supported that the biophysical gains achieved with PiFoldOPT were not associated with a meaningful loss of predicted three-dimensional structural integrity" |

## 11 结论正确解读
- **任务范围**：本文仅针对逆折叠任务，即给定结构生成序列；不涉及从头设计新结构或序列-结构共设计。
- **Oracle/真值输入**：生物物理性质（稳定性、可溶性）通过预测器评估，非实验验证；结构完整性通过 ESMFold 预测，非实验解析结构。因此，结论仅限于「预测性质」层面，不能直接推广到实验验证。
- **端到端状态**：PiFoldOPT 是端到端训练的模型，但评估依赖预测器，未进行湿实验验证。
- **算力成本**：未提供训练和优化成本信息。
- **历史数据依赖**：训练数据基于 CATH 4.3，覆盖已知蛋白折叠类型；合成数据基于天然序列优化，可能继承天然序列的偏差。
- **模型依赖**：结论基于 PiFold 架构，可能不适用于其他架构（如 ProteinMPNN、ESM-IF）。
- **最难情形**：未报告在低同源性、新折叠或极端长度蛋白上的表现。
- **不确定性**：效应量（d = 0.42 和 0.38）为中等效应，但未提供置信区间；序列恢复率差异（0.0016）极小，可能无实际意义。
- **群体/领域边界**：结论限于 CATH 覆盖的蛋白空间，未涵盖膜蛋白、无序蛋白等特殊类别。
- **有边界的复述**：在 CATH 4.3 覆盖的蛋白空间内，使用 HMHO 多目标优化生成的合成训练数据，可以在不改变 PiFold 架构的前提下，使模型生成预测上更稳定、更可溶的序列，同时保持序列恢复率和预测结构完整性。该结论基于预测器评估，未经实验验证。

## 12 作者自认局限
在提供的摘要中，作者未明确列出局限性。摘要仅报告了结果和结论，未包含「Limitations」或「Future Work」部分。

**作者提及的相关约束**（非正式局限）：
- 评估依赖预测器（不稳定指数、可溶性预测、ESMFold），非实验验证。
- 测试集为天然 CATH 序列，未评估合成数据上的过拟合风险。
- 仅使用 PiFold 架构，未验证其他架构的泛化性。

## 13 批判性分析
| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|----------------|-------------------|---------|---------|------|
| 生物物理性质评估依赖预测器 | 预测器可能有偏差，优化目标与预测器一致可能导致「预测器过拟合」而非真实性质改善 | 若预测器误差大，结论可能不成立 | 使用实验数据（如热稳定性测量、溶解度实验）验证设计序列 | 摘要： "predicted solubility"、"instability index" 均为预测值 |
| 序列恢复率差异极小（0.0016） | 可能无实际意义，或仅在特定子集上显著 | 若恢复率实际下降，可能影响设计质量 | 报告显著性检验和置信区间 | 摘要： "0.4270 vs. 0.4286" |
| 未报告合成数据与天然数据的分布差异 | 合成数据可能偏离天然序列分布，导致模型在天然测试集上泛化性下降 | 数据增强的核心风险是分布偏移 | 分析合成序列与天然序列的序列相似性、结构保守性 | 摘要未提供 |
| 未报告 HMHO 优化对结构信息的影响 | 优化可能改变序列但破坏结构兼容性，导致模型学到错误映射 | 若结构信息丢失，模型可能生成不可折叠序列 | 比较合成序列与天然序列的 Rosetta 能量或结构预测一致性 | 摘要未提供 |
| 未报告 200 蛋白子集的代表性 | 比例分层抽样仅保持长度分布，可能未覆盖其他重要属性（如折叠类型、序列多样性） | 若子集有偏，生物物理评估可能不具代表性 | 报告子集与全测试集的属性分布对比 | 摘要： "proportional stratified sampling that preserved the protein length distribution" |
| ESM-2 零样本评分与优化目标的相关性 | ESM-2 分数可能反映序列自然性而非生物物理性质，与优化目标可能不独立 | 若 ESM-2 分数与优化目标相关，则「独立评估」的独立性存疑 | 计算 ESM-2 分数与不稳定指数、可溶性预测的相关性 | 摘要： "evaluation independent of the biophysical prediction tools used during optimization" |

## 14 学到什么
**Agent 提炼的知识候选**：

1. **数据增强作为模型行为「旋钮」**：本文证明，不修改架构，仅改变训练数据的生物物理组成，即可引导模型生成更稳定、更可溶的序列。这提示在蛋白质设计任务中，数据增强应显式编码目标性质，而非仅追求多样性。可迁移到抗体设计（编码亲和力）、酶设计（编码催化活性）等任务。

2. **多目标优化生成合成数据**：HMHO 对天然序列进行多目标优化（稳定性、可溶性、灵活性），生成合成训练集。这一方法可迁移到其他设计任务，如将结合亲和力、表达量等目标纳入优化，生成更符合实验需求的训练数据。

3. **评估的独立性设计**：本文使用 ESM-2 零样本评分作为独立于优化工具的评估，避免「优化目标与评估指标一致」的循环论证。这提示在数据增强研究中，应设计独立评估指标验证增强效果。

4. **代表性子集采样**：使用比例分层抽样（保持长度分布）选择测试子集，用于生物物理性质评估。这提示在评估设计模型时，应控制子集代表性，避免评估偏差。

5. **等价性和非劣效性分析**：本文使用等价性和非劣效性检验来支持「结构完整性未受损」的结论，而非仅依赖显著性检验。这提示在比较模型时，应区分「显著差异」和「实际等价」，使用更严格的统计框架。

6. **数据-架构互补性**：本文强调数据组成与架构是互补的设计维度。在逆折叠研究中，可探索「数据增强 + 架构创新」的组合策略，可能获得更大收益。

## 15 与已有知识连接
- **相似工作**：与 ProteinMPNN、ESM-IF 等逆折叠模型相比，本文不改变架构，而是通过数据增强改善生物物理性质。与「序列重设计」类工作（如使用 Rosetta 或 AlphaFold 进行序列优化）相比，本文的 HMHO 优化更轻量，且直接生成训练数据。
- **组合方向**：本文的合成数据可与现有逆折叠模型（如 ProteinMPNN、GVP-GNN）结合，验证数据增强的跨架构泛化性。也可与扩散模型（如 Chroma、RFdiffusion）结合，探索生成式模型对数据组成的敏感性。
- **冲突点**：本文的「数据增强优于架构修改」结论可能与部分研究（如强调损失函数设计或架构创新的工作）存在张力。需进一步验证在更大规模、更多样化的测试集上，数据增强是否始终有效。
- **可迁移领域**：本文的多目标优化数据生成方法可迁移到分子对接（优化结合亲和力）、MD 模拟（优化力场参数或采样偏好）、抗体设计（优化稳定性与亲和力）等任务。
- **候选方向**：将 HMHO 优化与 AlphaFold 或 ESMFold 的结构预测结合，生成「结构-序列-性质」联合优化的合成数据，可能进一步提升设计质量。

## 16 研究想法
**Agent 生成的研究候选**：

1. **跨架构数据增强泛化性验证**
   - 名称：Cross-architecture generalization of biophysical data augmentation
   - 来源局限/观察：本文仅验证了 PiFold 架构，未测试其他逆折叠模型。
   - 核心假设：HMHO 增强数据可提升多种逆折叠架构（如 ProteinMPNN、GVP-GNN）的生物物理性质，且不损害序列恢复率。
   - 初步方法：在多个逆折叠模型上重训练，使用相同评估协议比较。
   - 验证方式：序列恢复率、不稳定指数、可溶性预测、ESMFold 结构完整性。
   - 创新状态：unverified

2. **实验验证设计序列的稳定性与可溶性**
   - 名称：Experimental validation of biophysically enhanced designs
   - 来源局限/观察：本文所有评估基于预测器，未经实验验证。
   - 核心假设：PiFoldOPT 设计序列在实验中确实更稳定、更可溶。
   - 初步方法：选择 20-50 个设计序列，进行表达、纯化、热稳定性（DSF 或 DSC）和溶解度实验。
   - 验证方式：实验数据与预测值相关性。
   - 创新状态：unverified

3. **HMHO 优化与结构预测的联合数据生成**
   - 名称：Joint optimization of sequence and structure for inverse folding training
   - 来源局限/观察：本文优化仅针对序列性质，未考虑结构变化。
   - 核心假设：将 HMHO 与结构预测（如 ESMFold）结合，生成「结构-序列-性质」联合优化的合成数据，可进一步提升设计质量。
   - 初步方法：在 HMHO 优化中引入结构一致性约束，或使用 ESMFold 验证优化后序列的折叠能力。
   - 验证方式：序列恢复率、结构完整性、生物物理性质。
   - 创新状态：unverified

4. **数据增强与损失函数设计的组合策略**
   - 名称：Combining data augmentation with biophysical loss functions
   - 来源局限/观察：本文仅改变数据，未修改训练目标。
   - 核心假设：数据增强与显式生物物理损失函数（如稳定性预测损失）的组合可产生协同效应。
   - 初步方法：在 PiFold 训练中增加稳定性或可溶性预测损失项，同时使用 HMHO 增强数据。
   - 验证方式：与单独使用数据增强或损失函数的结果比较。
   - 创新状态：unverified

5. **合成数据质量对模型行为的敏感性分析**
   - 名称：Sensitivity analysis of synthetic data quality on inverse folding behavior
   - 来源局限/观察：本文未分析 HMHO 优化强度（如迭代次数、目标权重）对模型行为的影响。
   - 核心假设：存在最优的优化强度，过强或过弱均会损害模型性能。
   - 初步方法：系统变化 HMHO 参数，训练多个模型，比较性能。
   - 验证方式：序列恢复率、生物物理性质、结构完整性。
   - 创新状态：unverified

6. **数据增强在抗体设计中的应用**
   - 名称：Biophysical data augmentation for antibody inverse folding
   - 来源局限/观察：本文方法基于 CATH 通用蛋白，未针对抗体。
   - 核心假设：HMHO 增强数据可提升抗体逆折叠模型的稳定性与可溶性设计能力。
   - 初步方法：使用抗体结构数据库（如 SAbDab）构建增强数据，重训练抗体逆折叠模型。
   - 验证方式：序列恢复率、稳定性预测、可溶性预测、实验验证（如有）。
   - 创新状态：unverified