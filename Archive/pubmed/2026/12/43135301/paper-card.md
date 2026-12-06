## 01 基本信息
- **标题**：StructGRPO: Structure-Feedback Reinforcement Learning for Fixed-Backbone Protein Sequence Design
- **作者**：Li, Yuxi; Dong, Benzhi; Wang, Xiduo; Xu, Dali
- **单位**：未提供（推测含东北林业大学，因演示系统域名为 bioinfor.nefu.edu.cn）
- **期刊/平台**：Computational and Structural Biotechnology Journal
- **年份**：2026（在线日期 2026-12-04）
- **论文类型**：方法学（Method）+ 实验验证
- **领域**：蛋白质固定骨架序列设计（Fixed-Backbone Protein Sequence Design）/ 反向折叠（Inverse Folding）× 强化学习（RL）× 结构反馈
- **关键词**：固定骨架蛋白序列设计、结构反馈强化学习、超图神经网络、ESMFold、GRPO
- **DOI/ID**：10.34133/csbj.0280
- **代码**：https://github.com/lyx220010/StructGRPO
- **数据**：CATH 4.2 S40 非冗余蛋白结构域数据集；实验设计数据来自 Sumida et al. (hyperTEV 和肌红蛋白设计)
- **阅读日期**：2026-05-14
- **在该方向中的位置**：本文属于「蛋白质结构相关计算研究 × AI 方法」中的**固定骨架序列设计**子方向，核心创新在于将结构反馈（ESMFold 重折叠）与 GRPO 风格强化学习结合，形成闭环优化，区别于纯监督学习的 ProteinMPNN/ESM-IF 等基线方法。

## 02 一句话总结
针对固定骨架蛋白序列设计任务，StructGRPO 通过超图神经网络编码骨架几何、ProteinMPNN 风格策略网络生成序列、ESMFold 重折叠提供结构反馈，并用 GRPO 风格目标进行策略优化，在 CATH 4.2 测试集上实现了与 InstructPLM 和 ProteinZeroGRPO 相当的 scTM/scRMSD 性能，同时保持更高的候选序列多样性。

## 03 研究问题
- **具体问题**：给定一个固定的蛋白骨架（仅 Cα 坐标及局部几何信息），如何生成能折叠回该骨架的氨基酸序列？
- **为什么重要**：固定骨架序列设计是蛋白质工程、酶设计、疫苗免疫原设计等应用的核心步骤；生成序列的**可折叠性**（foldability）直接决定下游实验成功率。
- **现有方法不足**：
  - 监督学习方法（ProteinMPNN、ESM-IF、PiFold）以天然序列恢复为目标，但训练目标与「折叠回目标骨架」这一真实目标存在偏差（train-test mismatch）。
  - 现有 RL 方法（如 ProteinZeroGRPO）虽引入结构反馈，但未显式建模多残基高阶几何关系（超图结构）。
- **精确研究问题（Can...?）**：Can structure-feedback reinforcement learning with hypergraph-based backbone encoding improve the predicted self-consistency (scTM/scRMSD) of designed sequences for fixed backbones compared with supervised-only baselines, while maintaining sequence diversity?

## 04 背景与发展脉络
> 注：此脉络基于本文引言与文献综述，标注为「仅本文框架」；未逐一外部核验。

| 阶段 | 代表方法 | 优点 | 局限 | 本文位置 |
|---|---|---|---|---|
| 物理/能量函数时代 | RosettaDesign | 可解释、有物理约束 | 计算昂贵、搜索空间大 | 本文不采用 |
| 深度监督学习时代 | GVP-GNN, ESM-IF, ProteinMPNN, PiFold | 高效、序列恢复率高 | 训练目标与折叠性不一致；无结构反馈 | 本文作为预训练初始化 |
| 扩散生成时代 | RFdiffusion（骨架生成）+ ProteinMPNN（序列设计） | 可生成新骨架 | 序列设计仍为监督式 | 本文聚焦序列设计环节 |
| 结构反馈 RL 时代 | ProteinZeroGRPO, ThermoRL | 直接优化折叠一致性 | ProteinZeroGRPO 未用超图建模高阶几何；ThermoRL 聚焦突变优化 | **本文：超图编码 + 结构反馈 RL 闭环** |

## 05 核心痛点
| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|---|---|---|---|
| 监督目标与设计目标错配 | 高序列恢复率但重折叠 scTM 不理想 | 监督学习仅优化天然序列似然，未显式优化折叠一致性 | Introduction: "most approaches still rely on supervision from natural sequences, resulting in a mismatch between their training objectives and the design goal" |
| 缺乏高阶几何建模 | 仅用成对距离/边关系，忽略多残基协同几何约束 | 传统 GNN 以 pairwise message passing 为主，难以捕获多体相互作用 | Introduction: "ProteinZeroGRPO does not explicitly model higher-order multiresidue geometry using hypergraphs" |
| RL 训练不稳定 | 从随机策略开始 RL 难以探索有效序列 | 序列空间巨大，无监督初始化时奖励信号稀疏 | Ablation: "removing supervised pretraining causes the most severe performance degradation" (AAR 0.052 vs 0.501) |
| 结构反馈计算成本高 | 每步 RL 需多次 ESMFold 推理 | ESMFold 前向传播耗时 | Limitations: "structure-feedback RL requires repeated ESMFold refolding... increasing training time and GPU memory consumption" |

## 06 核心思想
1. **表面方法**：一个四组件闭环框架——(a) 超图神经网络编码骨架几何；(b) ProteinMPNN 风格策略网络生成序列；(c) ESMFold 重折叠预测结构；(d) 多目标奖励 + GRPO 风格策略优化。
2. **核心洞察**：
   - **超图 > 普通图**：用 KNN 超边建模多残基高阶几何关系，比 pairwise edge 更丰富地刻画局部骨架约束。
   - **闭环反馈 > 开环监督**：将「生成序列 → 重折叠 → 与目标骨架比对」这一真实评估流程纳入训练目标，直接优化 scTM/scRMSD。
   - **组内相对优势**：GRPO 风格无需价值网络，用同骨架多候选序列的奖励相对比较作为优势估计，降低方差。
3. **可能的普适教训 [Analysis]**：在生成任务中，若最终评估指标可微或可快速近似（如重折叠一致性），应优先将其纳入训练目标而非仅作为事后评估；高阶几何建模（超图）在结构相关任务中可能优于 pairwise 图建模。

## 07 方法总览
- **输入**：目标骨架的 Cα 坐标、虚拟 Cβ 坐标、N→Cα 和 Cα→C 方向向量、二面角 φ/ψ、有效残基掩码（16 维特征/残基）
- **输出**：每个残基位置的 20 种氨基酸概率分布（可采样多条候选序列）
- **模块**：
  1. **HGNN 编码器**：KNN 超图（Kh=16）+ 接触图（τ=8.0 Å）双分支传播 + 特征融合 + 多头自注意力（4 头）
  2. **ProteinMPNN 风格策略网络**：6 编码器层 + 3 解码器层，KNN 图（Kp=48），非自回归并行解码
  3. **ESMFold 重折叠**：对每条候选序列预测结构
  4. **奖励计算**：scTM、scRMSD、pLDDT、疏水核心比、AAR 加权组合
  5. **GRPO 优化器**：组内相对优势 + 策略梯度 + 参考策略 KL 正则
- **训练流程**：
  1. 监督预训练（10,000 步，batch=16）
  2. RL 微调（10,000 步，batch=2，每骨架采样 G=8 候选）
  3. 测试时温度 Teval=0.5，每骨架采样 8 条序列
- **工具**：PyTorch 2.0，NVIDIA A100 GPU，ESMFold（重折叠），MMseqs2（序列去冗余），ColabFold v1.5.2（AlphaFold2 独立验证）
- **假设**：单链蛋白、≤300 残基、CATH 结构域；ESMFold 预测可作为折叠性的有效代理

## 08 核心模块拆解
| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|---|---|---|---|---|---|
| HGNN 编码器（KNN 超边 + 接触边 + MHA） | 编码骨架高阶几何与长程依赖 | 捕获多残基协同约束，超越 pairwise 建模 | 输入：16 维/残基几何特征；输出：d=128 维残基嵌入 | Ablation 表 2：完整模型优于无 MHA 变体 | 预期：scTM 下降，scRMSD 上升（几何信息不足）[预期效应，未直接消融] |
| ProteinMPNN 风格策略网络 | 生成氨基酸分布 | 将几何嵌入映射为序列概率 | 输入：HGNN 嵌入 + KNN 图（Kp=48）；输出：21 类分布（20 AA + X） | 表 1：AAR 0.485-0.510 | 移除则无法生成序列 [结构性必需] |
| ESMFold 重折叠 | 提供结构反馈 | 将序列映射回结构，计算自洽性 | 输入：候选序列；输出：预测 Cα 坐标 + pLDDT | 表 1 所有 scTM/scRMSD 指标 | 移除则退化为纯监督学习（表 2 预训练仅 scTM 0.664） |
| 多目标奖励 | 综合评估序列质量 | 单一指标不足以覆盖折叠性、置信度、疏水核心、天然恢复 | 输入：scTM, scRMSD, pLDDT, 疏水比, AAR；输出：加权标量 | 表 4：与实验数据相关性分析 | 预期：权重改变影响优化偏好 [未消融] |
| GRPO 优化器 | 策略梯度更新 | 无需价值网络，组内相对优势降方差 | 输入：G=8 候选奖励；输出：策略参数更新 | 表 2：RL 显著提升 scTM（0.664→0.850） | 移除则无 RL 微调，性能大幅下降（表 2 预训练 vs 完整） |
| 温度调度 | 控制采样集中度 | 避免过早收敛或过度探索 | 输入：训练步数；输出：采样温度 | 附录 D：Teval=0.1 时多样性下降 | 预期：无调度则多样性-质量平衡受损 [附录 D 支持] |

## 09 关键公式符号
| 公式 | 符号含义 | 用途 | 直觉 | 来源指针 |
|---|---|---|---|---|
| B = {Cα, Cβ, u_N→Cα, u_Cα→C, φ, ψ, m} | 骨架几何表示 | 编码器输入 | 完整描述每个残基的局部坐标系 | Eq. (1) |
| x_i = [Cα, Cβ, u_N→Cα, u_Cα→C, sinφ, cosφ, sinψ, cosψ] | 16 维几何特征 | 节点初始特征 | 角度用 sin/cos 避免周期性跳变 | Eq. (2) |
| P = D_v^{-1/2} H W D_e^{-1} H^T D_v^{-1/2} | 超图归一化传播矩阵 | 超图卷积 | 对称归一化保持数值稳定 | Eq. (7) |
| HGNNConv(X, P) = P X Θ | 超图卷积层 | 特征传播 | 超边聚合多节点信息 | Eq. (8) |
| π_θ(a_i \| B) = Softmax(ℓ_i) | 策略分布 | 序列生成 | 每个位置独立采样 | Eq. (35) |
| S_θ(s \| B) = (1/L) Σ log π_θ(a_i \| B) | 序列对数概率 | 策略梯度 | 平均化消除长度偏差 | Eq. (37) |
| R(s, B) = w_scTM·R_scTM + w_rmsd·R_rmsd + w_plddt·R_plddt + w_hyd·R_hyd + w_aaR·R_aaR | 多目标奖励 | RL 优化目标 | 权重 w = [1.2, 0.8, 1.0, 0.2, 0.4] | Eq. (46) |
| R_rmsd = exp(−RMSD/5.0) | RMSD 奖励 | 结构偏差惩罚 | 指数映射使小 RMSD 差异更敏感 | Eq. (42) |
| R_hyd = Σ m_i·I(a_i∈A_hyd)·b_i / (Σ m_i·I(a_i∈A_hyd) + ε) | 疏水核心奖励 | 鼓励疏水残基埋藏 | 基于预测结构局部接触数 | Eq. (44) |
| Loss_policy = −(1/G) Σ min(ρ_g A_g, clip(ρ_g, 1−ε_c, 1+ε_c) A_g) | 策略损失 | 策略更新 | GRPO 风格裁剪，ρ_g 为几何平均概率比 | Eq. (53) |
| Loss_ref = (β/G) Σ Δ̃_g² | 参考 KL 惩罚 | 防止策略漂移 | Δ̃_g 为裁剪后的分数差 | Eq. (58) |

## 10 实验设计与证据链
- **数据集**：CATH 4.2 S40 非冗余结构域；1,310 个拓扑组按 80:10:10 划分训练/测试/验证；测试集 2,250 个目标，每目标采样 8 条序列，共 18,000 条设计序列
- **基线**：ProteinMPNN、ESM-IF、InstructPLM、ProteinZeroGRPO（表 1 中 5 种方法含 StructGRPO 共 5 种）
- **评估协议**：ESMFold 重折叠 → Kabsch 叠加 → scTM/scRMSD；AAR 计算；多样性为序列间平均归一化汉明距离；独立验证用 AlphaFold2（ColabFold v1.5.2 + MMseqs2 MSA）
- **训练配置**：预训练 10,000 步（batch=16），RL 10,000 步（batch=2，G=8），AdamW，lr=1e-5，测试温度 Teval=0.5

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|---|---|---|---|---|---|---|
| 主实验（表 1） | StructGRPO 在 scTM/scRMSD 上优于监督基线 | 5 方法同测试集、同评估协议 | 短链：scTM 0.811；中长链：scTM 0.863，scRMSD 1.364 Å | RL 结构反馈提升折叠一致性 | 未做统计显著性检验；仅 ESMFold 评估 | 表 1 |
| 消融（表 2） | 各组件均有贡献 | 移除 MHA/预训练/方向特征/温度衰减；HGNN-to-decoder；预训练仅 | 完整模型 scTM 0.850 vs 预训练仅 0.664；无预训练 AAR 0.052 | 预训练+RL 均关键；MHA/方向特征有贡献 | 未报告各消融的置信区间 | 表 2 |
| 多样性分析 | RL 不牺牲多样性 | 多样性 vs 基线 | 多样性 0.403-0.443，高于 ProteinZeroGRPO | 结构反馈 RL 保持探索广度 | 多样性-质量权衡未系统分析 | 表 1 |
| 实验数据关联（表 4） | 奖励与实验测量相关 | hyperTEV 催化效率、肌红蛋白血红素保留 | 复合奖励排序与 hyperTEV 活性排序一致（ρ=1.000, n=3）；肌红蛋白 ρ=0.547 | 计算指标与实验趋势相关 | 样本量极小（n=3, n=14）；非因果 | 表 4 |
| AlphaFold2 独立验证（表 5） | ESMFold 反馈泛化到其他预测器 | 100 目标（50 短 + 50 中长），同序列用 AlphaFold2 重折叠 | scTM≥0.7：94%（ESMFold）vs 90%（AF2）；scRMSD≤2Å：52% vs 62% | 折叠一致性跨预测器稳健 | AF2 与 ESMFold 均为计算代理，非实验验证 | 表 5 |
| 可视化（图 2） | 定性展示结构比对 | 9 个目标，StructGRPO vs ProteinMPNN | 8/9 案例 StructGRPO scTM 更高 | 定性支持主结论 | 非随机选择，仅展示 | 图 2 |

## 11 结论正确解读
- **任务范围**：仅限单链、≤300 残基的 CATH 结构域；不覆盖多聚体、膜蛋白、非天然骨架
- **评估边界**：所有 scTM/scRMSD 均为计算预测（ESMFold/AF2），非实验解析结构；「折叠一致性」是计算代理指标
- **性能声明**：与 ProteinZeroGRPO 相比，scTM/scRMSD 数值接近（差异在 SEM 范围内），但多样性更高；与 ProteinMPNN/ESM-IF 相比，scTM 显著更高
- **实验数据关联**：仅探索性分析（n=3 和 n=14），不能作为因果证据；复合奖励与实验测量正相关但未达调整后显著阈值
- **RL 有效性**：表 2 显示 RL 相对预训练提升 scTM 0.186，但未报告 RL 训练曲线、奖励 hacking 分析或不同奖励权重敏感性
- **正确表述**：StructGRPO 在计算代理指标上优于监督基线，与最强 RL 基线相当，同时保持更高多样性；实验关联为探索性发现

## 12 作者自认局限
| 局限 | 具体表现 | 作者提出的未来方向 | 来源 |
|---|---|---|---|
| 奖励函数未涵盖全部稳定性因素 | 疏水核心奖励仅基于局部接触近似，未完全捕捉溶剂可及性、侧链堆积、疏水挫折、热力学稳定性 | 引入能量项（如 FoldX ΔΔG、Rosetta energy）到奖励中 | Discussion, Limitations 第一点 |
| 未评估功能位点保守性 | 复合奖励不直接评估功能重要残基的保留 | 在奖励中加入功能位点约束 | Discussion, Limitations 第一点 |
| ESMFold 反馈受训练数据覆盖限制 | 对稀有/非天然折叠、核酸-蛋白复合物等分布外系统可能失效 | 在更多样化的结构空间上评估 | Discussion, Limitations 第二点 |
| 仅限单链 ≤300 残基 | 未评估长链、多结构域蛋白 | 扩展到更长蛋白和多结构域系统 | Discussion, Limitations 第三点 |
| 计算成本高 | RL 需重复 ESMFold 推理，训练时间和 GPU 内存消耗大 | 奖励模型蒸馏、并行推理加速 | Discussion, Limitations 第三点 |
| 泛化性未验证 | 未测试设计骨架、对称寡聚体、膜蛋白、配体结合蛋白 | 在这些复杂场景中评估 | Discussion, Limitations 第四点 |

## 13 批判性分析
| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|---|---|---|---|---|
| 主实验未报告统计显著性 | 表 1 中 StructGRPO 与 ProteinZeroGRPO 的 scTM 差异可能不显著（SEM 重叠） | 若差异不显著，则核心贡献仅为多样性提升 | 对 10 次运行做配对 t 检验或 Wilcoxon 检验 | 表 1 数值 |
| 消融实验仅报告点估计 | 无置信区间或显著性检验，无法判断组件贡献是否稳健 | 组件贡献可能是噪声 | 报告多次运行的均值±SD 及效应量 | 表 2 |
| 多样性-质量权衡未深入分析 | 高多样性可能来自低质量序列的随机探索，而非有效扩展序列空间 | 多样性指标需与功能/稳定性指标联合解读 | 分析多样性最高的序列子集的 scTM 分布 | 表 1 多样性列 |
| 实验关联样本量极小（n=3） | hyperTEV 的 ρ=1.000 在 n=3 时无统计意义 | 不能作为奖励有效性的证据 | 扩大实验数据集或使用交叉验证 | 表 4 |
| ESMFFold 作为训练反馈和评估工具存在循环依赖 | 训练时用 ESMFold 优化，评估时用 ESMFold 打分，可能过拟合 ESMFold 偏好 | 真实折叠性需实验验证或独立预测器 | 已用 AlphaFold2 部分缓解，但两者共享训练数据分布 | 表 5 |
| 未报告 RL 训练稳定性指标 | 无奖励曲线、策略熵变化、梯度范数等 | RL 训练可能不稳定，影响可复现性 | 补充训练曲线和超参数敏感性 | 方法部分未提供 |
| 与 InstructLM 的比较不完整 | 表 1 中 InstructPLM 的 scTM 与 StructGRPO 接近，但未讨论计算成本差异 | 若 InstructPLM 更高效且性能相当，则 RL 优势有限 | 对比推理时间和训练成本 | 表 1 |

## 14 学到什么
**Agent 提炼的知识候选**：

1. **闭环结构反馈范式**：将「序列 → 重折叠 → 结构比对」纳入训练目标，而非仅作为事后评估。可迁移到其他生成任务（如骨架生成、loop 建模），用快速结构预测器（ESMFold/OmegaFold）作为可微或可采样的奖励信号。
2. **超图编码骨架几何**：KNN 超边（Kh=16）建模多残基高阶关系，优于 pairwise edge。可迁移到任意需要编码 3D 结构的模型（如扩散模型的条件编码、GNN 打分函数）。
3. **GRPO 风格组内相对优势**：无需价值网络，用同骨架多候选的奖励相对比较估计优势，降低方差。适用于奖励计算昂贵（如结构预测）的场景，可迁移到其他 RL 驱动的设计任务。
4. **多目标奖励加权**：scTM + scRMSD + pLDDT + 疏水核心 + AAR 的组合，兼顾全局折叠、局部精度、置信度、物理合理性、序列恢复。可迁移到设计任务的奖励工程。
5. **监督预训练 + RL 微调两阶段**：预训练提供稳定初始化，RL 在有限步数内（10,000 步）即可显著提升结构一致性。可迁移到其他序列生成任务。
6. **温度调度控制探索-利用平衡**：训练中渐进降低采样温度，测试时 Teval=0.5 平衡多样性与质量。可迁移到采样策略设计。
7. **独立预测器验证**：用 AlphaFold2 作为 ESMFold 的独立验证，缓解循环依赖。任何用预测器做反馈的方法都应考虑交叉验证。

## 15 与已有知识连接
- **ProteinMPNN (Dauparas et al. 2022)**：本文策略网络采用 ProteinMPNN 风格架构（6 编码器 + 3 解码器，KNN 图消息传递），但编码器替换为 HGNN + MHA。可对比：监督基线 vs RL 微调的性能差异。
- **ESM-IF (Hsu et al. 2022)**：同为监督式反向折叠模型，本文作为基线对比。
- **InstructPLM (2024)**：指令微调蛋白质语言模型用于序列设计，本文对比其性能。
- **ProteinZeroGRPO (2025)**：最接近的工作，同样使用 ESMFold 反馈 + GRPO，但本文创新点为超图编码。两者 scTM 接近，本文多样性更高。
- **GRPO (Shao et al. 2024)**：原用于 LLM 推理的组相对策略优化，本文将其适配到蛋白质序列设计。
- **AlphaFold2 (Jumper et al. 2021)**：作为独立验证预测器；ESMFold (Lin et al. 2023) 作为训练反馈预测器。
- **超图神经网络 (Feng et al. 2019)**：HGNN 框架，本文扩展为注意力增强的双分支（KNN 超边 + 接触边）。
- **CATH 数据库 (Orengo et al. 1997)**：本文使用的结构域分类数据集。
- **Sumida et al. (2024)**：实验表征的 ProteinMPNN 设计数据集，用于探索性奖励-实验关联分析。

## 16 研究想法
**Agent 生成的研究候选**：

1. **候选名称**：Multi-Predictor Ensemble Feedback for RL-based Sequence Design
   - **来源局限/观察**：本文仅用 ESMFold 作为反馈预测器，存在循环依赖风险（表 5 显示 AF2 与 ESMFold 结果有差异）
   - **核心假设**：用多个结构预测器（ESMFold + AlphaFold2 + OmegaFold）的集成奖励可提高泛化性，减少对单一预测器偏好的过拟合
   - **初步方法**：奖励 = Σ w_i · scTM_i（各预测器独立重折叠），权重可学习或固定；训练时交替使用不同预测器
   - **验证方式**：在 CATH 测试集上对比单预测器 vs 集成反馈的 scTM 分布；用实验表征序列子集验证
   - **创新状态**：unverified

2. **候选名称**：Hypergraph-based Backbone Encoding for Diffusion-based Sequence Design
   - **来源局限/观察**：本文超图编码仅用于 RL 策略网络，未与扩散模型结合；RFdiffusion 等骨架生成模型仍用 pairwise GNN
   - **核心假设**：超图编码可提升扩散模型对高阶结构约束的感知，改善生成骨架的可设计性
   - **初步方法**：将 HGNN 编码器嵌入扩散模型的条件编码器，替换原有 GNN；在 CATH 上评估生成骨架的 scTM 和可设计性
   - **验证方式**：对比 HGNN-扩散 vs 原扩散模型的生成骨架经 ProteinMPNN 设计后的重折叠成功率
   - **创新状态**：unverified

3. **候选名称**：Reward Shaping with Energy-based Stability Terms
   - **来源局限/观察**：作者明确承认奖励未包含热力学稳定性（Discussion Limitations 第一点），疏水核心奖励仅为近似
   - **核心假设**：在奖励中加入 FoldX ΔΔG 或 Rosetta 能量项可提升设计序列的实验折叠率
   - **初步方法**：奖励 = w1·scTM + w2·(−ΔΔG_FoldX) + w3·R_hyd + ...；在 RL 训练中交替计算 FoldX（每 N 步）以控制成本
   - **验证方式**：对设计序列进行实验表达和折叠验证；对比有无能量项的序列集合
   - **创新状态**：unverified

4. **候选名称**：Length-Adaptive Temperature Scheduling for RL-based Design
   - **来源局限/观察**：本文发现中长链（150-300 残基）性能优于短链，但未解释原因；温度调度为全局固定策略
   - **核心假设**：短链蛋白需要更高探索温度（序列空间相对更受限），长链需要更低温度（结构约束更强）
   - **初步方法**：T = f(chain_length) 的单调函数；在 RL 训练中按长度分组设置不同温度
   - **验证方式**：对比固定温度 vs 长度自适应温度的 scTM/多样性权衡曲线
   - **创新状态**：unverified

5. **候选名称**：Experimental Feedback Loop for Reward Calibration
   - **来源局限/观察**：表 4 的探索性分析显示奖励与实验数据相关但样本量极小（n=3, n=14）
   - **核心假设**：将实验表征数据（催化效率、热稳定性）纳入奖励校准可显著提升设计质量
   - **初步方法**：主动学习循环——设计 → 实验表征 → 更新奖励权重 → 重新训练策略
   - **验证方式**：在 hyperTEV 和肌红蛋白系统上迭代 2-3 轮，对比每轮设计的实验成功率
   - **创新状态**：unverified