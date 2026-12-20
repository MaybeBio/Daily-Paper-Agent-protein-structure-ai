## 01 基本信息

- **标题**：Adapting Co-Folding Models for Structure-Based Protein-Protein Docking Through Flow Matching
- **作者**：Xu, Da; Chu, Lee-Shin; Gray, Jeffrey J
- **单位**：未提供（根据通讯作者 Gray 推断为 Johns Hopkins University，但原文未明确标注）
- **期刊/平台**：PRX Life
- **年份**：2026
- **论文类型**：方法学（Method）论文
- **领域**：蛋白质-蛋白质对接（Protein-Protein Docking）× 生成式 AI（Flow Matching）
- **关键词**：co-folding models, structure-based docking, flow matching, AlphaFold-Multimer, antibody-antigen
- **DOI/arXiv 号**：10.1103/zfn9-18y7
- **代码**：https://github.com/Graylab/AF2Dock
- **数据**：模型权重 Zenodo 17782958；训练集 PINDER [21]；测试集 PINDER-AF2 benchmark [21] 和抗体/纳米抗体集 [22]
- **阅读日期**：未提供
- **在本课题方向中的位置**：本文处于「蛋白质结构预测 × 生成式模型」交叉点，核心贡献是将 AlphaFold-Multimer 从 MSA 依赖的共折叠模型改造为基于 flow matching 的生成式结构对接模型，属于「结构预测模型 → 构象采样/生成」的迁移范式，与扩散模型对接（DiffDock-PP、DFMDock）形成直接竞争，同时探索了与共折叠模型（AF-M、AF3）的互补性。

## 02 一句话总结

本文通过将 AlphaFold-Multimer 的模板模块替换为 docking module，并用 flow matching 目标端到端训练，构建了生成式结构对接模型 AF2Dock，在 PINDER-AF2 benchmark 和抗体/纳米抗体测试集上达到与现有对接方法相当或更优的性能，但与共折叠模型 AF-M/AF3 相比仍有差距，且预测与共折叠模型正交互补。

## 03 研究问题

- **具体问题**：能否将依赖 MSA 的共折叠模型（如 AlphaFold-Multimer）改造为不依赖 MSA 的生成式结构对接模型，用于基于未结合单体结构的蛋白质-蛋白质对接？
- **为什么重要**：抗体-抗原、pMHC-TCR 等复合物缺乏共进化信号，MSA 方法在这些靶标上表现不佳；而结构对接不依赖 MSA，可应用于更广泛的靶标。
- **现有方法不足**：
  - 共折叠模型（AF-M、AF3）依赖 MSA，在抗体-抗原等靶标上受限；
  - 现有扩散对接模型（DiffDock-PP、DFMDock）仅支持刚体对接，且性能远低于共折叠模型；
  - 物理对接方法（HDock、ZDock）精度有限。
- **精确研究问题**：Can a co-folding model (AlphaFold-Multimer) be adapted into a generative structure-based docking model via flow matching, achieving competitive performance without MSA inputs?

## 04 背景与发展脉络

> 注：以下脉络基于本文引言及引用，经外部核验标注。

1. **共折叠模型时代（2021-至今）**：AlphaFold2 [1] → AlphaFold-Multimer [1] → AlphaFold3 [2] 等模型通过 MSA 提取共进化信号预测复合物结构。优点：精度高；局限：依赖 MSA，在缺乏共进化信号的靶标（如抗体-抗原）上受限。*（经外部核验）*
2. **MSA 非依赖方法探索**：Chai-1 [3] 等模型尝试仅用 ESM embedding 替代 MSA。*（经外部核验）*
3. **生成式对接模型（2023-至今）**：DiffDock-PP [12] 首次将扩散模型用于蛋白质对接；DFMDock [13] 统一采样与排序。优点：不依赖 MSA；局限：仅刚体对接，性能低于共折叠模型。*（经外部核验）*
4. **AlphaFold 能量函数挖掘**：Roney & Ovchinnikov 的 AF2Rank [16] 和 Mirabello 等的 AF-M 模板实验 [17] 证明 AlphaFold 在无 MSA 时仍能通过结构特征评估结构质量。*（经外部核验）*
5. **本文位置**：在上述脉络中，本文首次将 flow matching 与 AlphaFold 架构结合，将共折叠模型改造为生成式对接模型，填补了「MSA 非依赖 + 生成式采样 + 全原子柔性」的空白。

## 05 核心痛点

| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|------|------|----------------|----------|
| MSA 依赖限制共折叠模型应用 | 抗体-抗原等靶标上 AF-M/AF3 性能下降 | 抗体-抗原缺乏共进化信号，MSA 中无相关共变信息 | Introduction 第 1-2 段 |
| 现有扩散对接模型性能不足 | DiffDock-PP、DFMDock 显著低于共折叠模型 | 仅支持刚体对接，无法建模结合诱导的构象变化 | Introduction 第 3 段；Results 图 2 |
| 对接模型无法有效探索亚基柔性 | 使用预测单体输入时，AF2Dock 输出与输入 ps-iRMSD 远小于输入与 GT 的差异 | 模型倾向于保留输入构象，无法产生结合所需的构象变化 | Results 图 3a；Discussion 第 1 段 |
| ipTM 排序不可靠 | 预测正确结构但排序失败，Top-1/Top-5 成功率低于 oracle | ipTM 对假阳性结构过度自信 | Results 图 5；Discussion 第 2 段 |
| 输入结构错误导致对接失败 | 预测单体结构中 CDRH3 环构象错误导致对接失败 | 输入结构误差在对接中无法被纠正 | Results 图 S9a；Discussion 第 3 段 |

## 06 核心思想

### 1) 表面方法
将 AlphaFold-Multimer 的模板模块替换为 docking module，该模块同时执行结构嵌入和去噪，用 flow matching 目标训练模型，使模型学会从噪声复合物结构生成结合构象。

### 2) 核心洞察
- **AlphaFold 已内化结构-能量关系**：AF-M 在无 MSA 时仍能通过结构特征评估质量（AF2Rank 等证据），说明其能量函数不依赖共进化信号。
- **Flow matching 天然适配对接**：对接可视为从随机刚体位置/构象到结合构象的生成过程，flow matching 提供连续概率路径，与扩散模型相比更灵活。
- **模板模块 → 去噪模块的语义转换**：模板模块原本用于嵌入已知结构信息，改造为 docking module 后，其输入从「辅助信息」变为「待去噪的噪声结构」，实现了从条件预测到生成采样的转变。

### 3) 可能的普适教训 [Analysis]
- **模型改造优于从零训练**：在预训练模型基础上做最小架构改动（替换一个模块）比从头训练生成模型更高效，尤其当预训练模型已学到丰富的结构-序列关系。
- **生成目标与评估指标对齐**：flow matching 的损失函数与对接评估指标（DockQ、RMSD）不完全对齐，但通过辅助损失（FAPE、ipTM）可部分弥合。
- **柔性建模是瓶颈**：即使生成模型能采样多样构象，若无法有效改变输入单体构象，对接精度仍受限于输入质量。

## 07 方法总览

- **输入**：未结合的单体结构（holo/apo/预测结构）+ 氨基酸序列 + ESM-C embedding
- **输出**：结合复合物结构（全原子坐标）+ 置信度分数（ipTM）
- **模块**：
  1. **Docking module**（替换模板模块）：结构嵌入 + 去噪，含 structure embedder、conditioning embedder、pair denoiser
  2. **AF-M 其余组件**：Evoformer、Structure module（未修改）
- **训练**：三阶段
  - Stage 1：仅用 holo 单体输入，训练 docking module，冻结 AF-M 权重
  - Stage 2：随机采样 holo/apo/预测单体，训练 docking module，冻结 AF-M 权重
  - Stage 3：全参数微调（docking module + AF-M）
- **损失函数**：flow matching 条件最优传输路径 + AF-M 原始损失（FAPE 等）
- **推理**：从先验分布采样噪声复合物 → 沿学习的速度场积分（10 步）→ 生成结合构象 → 用 ipTM 排序
- **关键假设**：
  1. AF-M 的能量函数可迁移到无 MSA 场景
  2. Flow matching 的迭代去噪可替代 MSA 提供的共进化信息
  3. 受体对齐的刚体插值 + 内部柔性扰动足以覆盖结合构象空间

**文字流程**：输入单体结构 → 计算结构特征（距离矩阵、方向向量）→ docking module 嵌入并去噪 → 输出去噪后的 pair representation → Evoformer 处理 → Structure module 折叠 → 输出复合物结构 → ipTM 排序

## 08 核心模块拆解

| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|------|------|----------|----------|----------|------------------------|
| Structure embedder | 将噪声结构编码为 pair representation | 将结构信息转化为模型可处理的表示 | 输入：噪声结构坐标；输出：噪声 pair representation | Methods 节 "Docking module"；Algorithm S1 | 预期：模型无法感知输入结构，退化为无条件生成 |
| Conditioning embedder | 生成时间步 t 的条件嵌入 | 为去噪过程提供时间感知 | 输入：结构特征 + 时间 t；输出：conditioning embedding | Methods 节 "Docking module"；Algorithm S2 | 预期：模型无法区分不同噪声水平，去噪失败 |
| Pair denoiser | 对噪声 pair representation 进行条件去噪 | 核心创新：将模板嵌入改为去噪 | 输入：噪声 pair representation + conditioning；输出：去噪 pair representation | Methods 节 "Docking module"；Algorithm S3；图 1c | 实测：模型退化为单步预测，性能大幅下降（消融实验，图 S11-S12） |
| Evoformer（冻结/微调） | 处理 pair representation 和序列特征 | AF-M 核心组件，负责结构-序列关系建模 | 输入：去噪 pair representation + 序列；输出：更新后的表示 | 未修改架构 | 预期：完全移除则无法折叠 |
| Structure module | 从表示生成 3D 坐标 | AF-M 的坐标输出模块 | 输入：Evoformer 输出；输出：全原子坐标 | 未修改架构 | 预期：无法输出结构 |
| Flow matching 训练目标 | 定义从噪声到数据的概率路径 | 提供生成式训练信号 | 输入：噪声-数据对；输出：速度场损失 | Methods 节 "Flow-matching objective"；公式 1-11 | 实测：替换为直接回归损失后性能下降（消融实验，图 S11-S12） |

## 09 关键公式符号

| 公式 | 符号含义 | 用途 | 直觉 | 来源指针 |
|------|----------|------|------|----------|
| dx_t = u_t(x_t)dt | x_t：时间 t 的样本；u_t：速度场 | 定义概率路径的 ODE | 样本沿速度场从噪声流向数据 | 公式 1 |
| L_FM(θ) = E_{t,p_t(x_t)}‖v_t(x_t;θ) - u_t(x_t)‖² | v_t：神经网络预测的速度场；θ：网络参数 | Flow matching 目标 | 让网络预测真实速度场 | 公式 2 |
| L_CFM(θ) = E_{t,p_1(x_1),p_t(x_t|x_1)}‖v_t(x_t;θ) - u_t(x_t|x_1)‖² | x_1：数据样本；u_t(x_t|x_1)：条件速度场 | 条件 flow matching | 用条件路径近似边际路径 | 公式 3 |
| x_t|x_1 = (1-t)·x_0 + t·x_1 | x_0：噪声样本 | 条件最优传输路径 | 线性插值噪声和数据 | 公式 6 |
| u_t(x_t|x_1) = (x_1 - x_t)/(1-t) | — | 条件速度场 | 插值路径的导数 | 公式 7 |
| v_t(x_t;θ) = (x̂(x_t,t;θ) - x_t)/(1-t) | x̂：网络预测的去噪样本 | 重参数化 | 将速度预测转为去噪预测 | 公式 8 |
| L(θ) = E[1/(1-t)²‖x̂(x_t,t;θ) - x_1‖²] | — | 简化目标 | 直接预测去噪样本 | 公式 9 |
| L(θ) = E[AFMLoss(x̂(x_t,t;θ), x_1)] | AFMLoss：FAPE 等 | 实际训练目标 | 用 AF-M 损失替代 MSE | 公式 11 |
| c_t|c_1 = (1-t)·c_0 + t·c_1 | c：配体质量中心 | 平移插值 | 线性插值位置 | 公式 12 |
| R_t|R_1 = exp_{R_1}[(1-t)·log_{R_1}(R_0)] | R：旋转矩阵 | 旋转插值 | 测地线插值旋转 | 公式 13 |
| x̄_t|x̄_1 = (1-t)·x̄_0 + t·x̄_1 | x̄：内部坐标 | 内部柔性插值 | 线性插值原子坐标 | 公式 14 |

## 10 实验设计与证据链

**数据集/群体**：
- 训练集：PINDER 训练集（230 万双蛋白复合物），含 holo、apo、AF2 预测单体结构
- 测试集 1：PINDER-AF2 benchmark（180 holo + 30 apo + 127 预测单体复合物）
- 测试集 2：抗体/纳米抗体测试集（49 抗体 + 60 纳米抗体复合物），来自 [22]

**指标**：成功率（success rate），按 DockQ 阈值分类（可接受/中等/高质量）

**基线**：
- 共折叠模型：AF-M（标准 MSA 模式）、AF3
- 结构对接模型：单序列 AF-M（自定义模板输入）、DiffDock-PP、DFMDock
- 物理对接：HDock、ZDock

**评测协议**：
- 对每个靶标采样多个结构，按 ipTM 排序取 Top-1/Top-5
- Oracle 成功率 = 所有采样结构中最高 DockQ 的命中率（不考虑排序）

**实验列表**：

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|------|-------------|------------|------|------------|-------------------|------|
| PINDER-AF2 benchmark 主实验 | AF2Dock 在结构对接任务上达到或超过现有方法 | 对比单序列 AF-M、DiffDock-PP、DFMDock、HDock、ZDock | AF2Dock 在 holo 输入下优于所有结构对接基线；在预测输入下与 DiffDock-PP 相当或更优 | AF2Dock 是有效的结构对接方法 | 不能声称 AF2Dock 在所有条件下都最优 | Results 图 2 |
| 与共折叠模型对比 | AF2Dock 与 AF-M/AF3 预测互补 | 对比 AF-M、AF3 的成功率 | AF2Dock 成功率低于 AF-M/AF3，但存在正交成功靶标 | 两种方法预测互补 | 不能声称 AF2Dock 优于共折叠模型 | Results 图 2、图 4 |
| 抗体/纳米抗体测试 | AF2Dock 在抗体-抗原靶标上表现 | 对比所有基线 | 纳米抗体上 AF2Dock 优于所有其他结构对接方法；抗体上表现中等 | AF2Dock 适合纳米抗体靶标 | 不能声称 AF2Dock 在抗体上最优 | Results 图 5 |
| 消融：移除全参数微调 | 全参数微调对性能至关重要 | 对比仅训练 docking module 的变体 | 移除后成功率显著下降 | 全参数微调是关键组件 | 未提供具体数值 | Results 图 S11-S12 |
| 消融：移除 ESM embedding | ESM embedding 的作用 | 对比无 ESM 变体 | holo 输入下无 ESM 变体更好；预测输入下两者相当 | ESM 并非总是有益 | 未提供具体数值 | Results 图 S11-S12 |
| 消融：插值过程 | flow matching 插值的作用 | 对比无插值变体 | 插值过程提升成功率 | Flow matching 训练有效 | 未提供具体数值 | Results 图 S14 |
| 外部打分测试 | 外部打分可改善排序 | 用 Rosetta Isc、Piston、AFMRank 重排序 | 各打分器表现不同，无一致改善 | 排序仍是挑战 | 未提供具体数值 | Results 图 S15-S21 |
| 内插值（inpainting）测试 | 移除错误 CDRH3 可改善对接 | 对比完整输入 vs 移除 CDRH3 | 部分靶标改善，部分恶化 | 内插值效果不一致 | 未提供具体数值 | Results 图 S9-S10 |

## 11 结论正确解读

- **任务范围**：仅限双蛋白复合物对接（two-body docking），未涉及多聚体或核酸-蛋白复合物。
- **输入条件**：需要已知未结合单体结构（holo/apo/预测），不适用于仅序列输入的预测场景。
- **Orcale/真值输入**：训练时使用 PINDER 中的真实复合物结构作为 x₁；测试时使用已知单体结构作为输入。
- **端到端状态**：模型是端到端训练的，但推理依赖 ipTM 排序，排序质量是瓶颈。
- **算力成本**：未提供具体训练/推理时间；推理需 10 步积分 × 每步网络前向，成本高于单次 AF-M 前向。
- **历史数据依赖**：训练依赖 PINDER 数据集，该数据集基于 PDB 结构聚类，存在结构库偏差。
- **模型依赖**：基于 OpenFold 实现，不同 AF-M 版本可能影响结果。
- **最难情形**：需要大幅构象变化的靶标（如 induced fit 结合）、预测单体输入质量差的靶标。
- **不确定性**：未报告置信区间或多次运行方差；成功率在 apo 测试集上波动大（仅 30 个靶标）。
- **边界化复述**：AF2Dock 在无需 MSA 的条件下，对双蛋白复合物的结构对接达到与现有方法相当或更优的性能，尤其擅长纳米抗体靶标；但其成功率仍低于使用 MSA 的共折叠模型，且无法有效建模亚基柔性变化。

## 12 作者自认局限

| 局限 | 具体表现 | 作者提出的未来方向 | 来源 |
|------|----------|-------------------|------|
| 无法有效探索亚基柔性 | 使用预测单体输入时，输出与输入 ps-iRMSD 远小于所需构象变化 | 训练时使用更多样化的单体结构；更明确的内部柔性先验 | Discussion 第 1 段 |
| 排序不可靠 | ipTM 对假阳性结构过度自信，Top-1/Top-5 成功率低于 oracle | 探索更好的排序方法或组合多个打分器 | Discussion 第 2 段 |
| 仅限双蛋白复合物 | 未测试多聚体或更复杂体系 | 扩展到多聚体对接 | Discussion 第 4 段 |
| 训练数据多样性有限 | PINDER 中单体结构多样性不足 | 使用物理模拟或深度学习生成更多样化的单体构象 | Discussion 第 1 段 |

## 13 批判性分析

| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|----------------|---------------------|----------|----------|------|
| 与共折叠模型对比不公平 | AF2Dock 使用未结合单体输入，而 AF-M/AF3 使用 MSA + 序列输入，信息量不同 | 成功率差异可能源于输入信息差异而非模型能力 | 在相同输入条件下对比（如 AF-M 单序列模式） | Results 图 2 |
| 纳米抗体优势可能源于数据偏差 | PINDER 中纳米抗体复合物结构相似度高，训练/测试可能重叠 | 性能优势可能高估 | 检查训练/测试集序列或结构重叠 | Results 图 5 |
| 消融实验仅报告成功率 | 未报告 DockQ 分布或错误模式 | 成功率可能掩盖系统性偏差 | 分析失败案例的错误类型 | Results 图 S11-S12 |
| 外部打分测试样本量小 | 未报告具体靶标数 | 结论可能不稳健 | 扩大测试集 | Results 图 S15-S21 |
| 未与最新共折叠模型（如 AF3 单序列模式）对比 | AF3 可能已具备类似能力 | 本文贡献可能被高估 | 与 AF3 单序列模式直接对比 | 未提供 |
| 训练策略的普适性存疑 | 方法依赖 AF-M 的预训练权重，迁移到其他模型可能不适用 | 方法可推广性未知 | 在 AF2 或 RoseTTAFold 上重复实验 | 未提供 |

## 14 学到什么

**Agent 提炼的知识候选**：

1. **模型改造策略**：将预训练条件预测模型（AF-M）改造为生成模型时，最小化架构改动（仅替换一个模块）并保留其余预训练组件，可显著降低训练难度。可迁移到其他结构预测模型的生成式改造。

2. **Flow matching 用于构象采样的设计模式**：将刚体变换（平移/旋转）和内部坐标插值分离处理，分别定义概率路径，可有效处理蛋白质对接中的多尺度自由度。可迁移到 MD 模拟增强采样或构象生成任务。

3. **训练数据采样策略**：三阶段训练（holo → 混合 → 全微调）可稳定训练过程，先学简单任务再逐步增加难度。可迁移到其他结构生成模型的训练策略设计。

4. **正交性评估方法**：通过对比不同方法在相同靶标上的成功/失败模式，可识别互补性，为模型集成提供依据。可迁移到结构预测模型的集成策略设计。

5. **输入特征的选择性使用**：ESM embedding 并非总是有益，在特定靶标（纳米抗体）上可能引入噪声。提示在结构生成任务中，特征选择需针对靶标类型调优。

6. **柔性建模的评估指标**：ps-I-RMSD 可有效分离刚体对接精度与内部构象变化能力，是评估柔性对接模型的关键诊断指标。可迁移到构象采样任务的评估设计。

## 15 与已有知识连接

- **AlphaFold-Multimer [1]**：本文的基础模型，直接改造其模板模块。AF-M 的 MSA 依赖性是本文的出发点。
- **AlphaFold3 [2]**：AF3 的 pairformer 架构与扩散模块是本文 docking module 设计的参考。
- **Flow Matching [19, 26, 27]**：本文训练目标的数学基础，条件最优传输路径来自 [19]。
- **FrameFlow / FoldFlow [28]**：将 flow matching 应用于蛋白质构象生成的前作，本文借鉴其条件路径设计。
- **DiffDock-PP [12]** 和 **DFMDock [13]**：现有扩散对接模型，本文的直接对比基线。
- **AF2Rank [16]** 和 **AlphaFold-Unmasked [17]**：证明 AF 能量函数不依赖 MSA 的关键证据，支撑本文的核心假设。
- **PINDER [21]**：本文训练和测试数据集，提供结构聚类划分的复合物数据。
- **Docking Benchmark 4.0 [32]**：用于定义难度分类（刚体/中等/困难），本文用于分析不同难度下的性能。
- **AlphaRED [40]**：物理松弛后处理策略，本文引用为改善诱导拟合的未来方向。

## 16 研究想法

**Agent 生成的研究候选**：

1. **候选名称**：FlexDock-MD —— 将 AF2Dock 与 MD 模拟结合的混合柔性对接框架
   - **来源局限/观察**：AF2Dock 无法有效探索亚基柔性（作者自认局限），而 MD 模拟擅长局部构象变化
   - **核心假设**：AF2Dock 生成粗粒度对接姿态 + MD 模拟进行局部诱导拟合，可优于任一单独方法
   - **初步方法**：AF2Dock 采样 Top-K 姿态 → 对每个姿态进行短 MD 模拟（显式溶剂或隐式溶剂）→ 用 MM-GBSA 或 Rosetta 能量重排序
   - **验证方式**：在 Docking Benchmark 5.0 上对比 AF2Dock、AF3 和本方法的成功率；分析 ps-I-RMSD 变化
   - **创新状态**：unverified

2. **候选名称**：OrthoDock-Ensemble —— 利用 AF2Dock 与共折叠模型的预测正交性构建集成对接系统
   - **来源局限/观察**：AF2Dock 与 AF-M/AF3 预测正交（图 4、图 6），但简单组合未改善排序
   - **核心假设**：基于预测间分歧度量的置信度校准可优于单一 ipTM
   - **初步方法**：对同一靶标运行 AF2Dock 和 AF-M，计算预测间 RMSD 分歧 → 训练一个轻量级排序器（如 XGBoost）整合 ipTM、分歧度、界面残基保守性等特征
   - **验证方式**：在抗体/纳米抗体测试集上对比 Top-1 成功率；分析排序器特征重要性
   - **创新状态**：unverified

3. **候选名称**：ESM-Aware Docking Module —— 自适应特征门控的 docking module
   - **来源局限/观察**：ESM embedding 在纳米抗体上反而有害（图 7a），提示特征使用需靶标自适应
   - **核心假设**：可学习的特征门控机制可自动决定何时使用序列 embedding
   - **初步方法**：在 docking module 中引入门控网络，根据输入结构质量（如 pLDDT）动态调节 ESM 特征权重
   - **验证方式**：对比 base AF2Dock 在抗体/纳米抗体/常规复合物上的成功率；分析门控权重与靶标类型的关系
   - **创新状态**：unverified

4. **候选名称**：Multi-Scale Flow Matching for Conformational Ensembles
   - **来源局限/观察**：AF2Dock 的 flow matching 路径仅覆盖刚体变换 + 小扰动，无法采样大尺度构象变化
   - **核心假设**：多尺度 flow matching（先采样刚体姿态，再采样内部构象）可覆盖更广的构象空间
   - **初步方法**：设计两阶段 flow：第一阶段在 SE(3) 上采样刚体姿态，第二阶段在内部坐标上采样构象变化，两阶段联合训练
   - **验证方式**：在构象变化大的靶标（如 kinase 激活）上测试 ensemble 多样性（RMSD 覆盖度）和近天然结构命中率
   - **创新状态**：unverified

5. **候选名称**：Inpainting-Aware Training for Flexible Docking
   - **来源局限/观察**：内插值策略效果不一致（图 S9-S10），可能因为模型未针对内插值训练
   - **核心假设**：在训练时显式加入内插值增强，可提升模型对缺失/错误区域的修复能力
   - **初步方法**：训练时随机移除界面残基或低 pLDDT 区域，让模型学习从部分结构生成完整复合物
   - **验证方式**：对比标准训练 vs 内插值增强训练在 CDRH3 移除场景下的成功率
   - **创新状态**：unverified