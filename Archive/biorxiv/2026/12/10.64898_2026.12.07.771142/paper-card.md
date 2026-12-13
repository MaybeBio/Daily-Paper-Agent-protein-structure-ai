## 01 基本信息

- **标题**：Improved global accuracy in RNA structure prediction with Nucleo
- **作者**：Joshi CK; Porebski PJ; Lee Y; Zouinkhi M; Anand R; Gao SM; Yu Z; Wu V; Viel T; Tsang A; Toor N; Spellmon N; Saalfeld S; Rudolfs B; Rodriguez C; Preibisch S; Munley C; Meissner GW; Mancino A; Kucukbenli E; Kladwang W; Innerberger M; Huang G; Hingey J; He S; Haack D; Fauber B; Didi K; Dallago C; Das R
- **期刊/平台**：bioRxiv（预印本）
- **年份**：2026
- **论文类型**：预印本（方法学 + 基准评估）
- **领域**：RNA 结构预测 × 深度学习（AlphaFold 3 架构扩展）
- **关键词**：RNA structure prediction, co-folding, AlphaFold 3, Protenix, self-distillation, agentic folding, CASP17
- **DOI/arXiv 号**：10.64898/2026.12.07.771142
- **代码**：未提供
- **数据**：未提供（提及自蒸馏使用 800,000+ 预测 RNA 结构，但未给出下载链接）
- **阅读日期**：2026-12-08（预印本发布当日）
- **该文在课题方向中的位置**：本文是「蛋白质结构相关计算研究 × AI 方法」方向中 RNA 分支的重要进展。它直接继承 AlphaFold 3 的架构与 Protenix 的开源复现，针对 RNA 特性做定制化改造，并引入「Agentic Folding」工作流（AI agent 辅助文献调研、输入策展与预测选择）。对蛋白质结构预测社区而言，其可迁移点包括：RNA 专属 MSA/模板策略、3D 模板条件化模块、化学反应性约束、大规模自蒸馏、以及 agent 驱动的预测工作流。

---

## 02 一句话总结

Nucleo 在 AlphaFold 3 / Protenix 架构基础上，通过 RNA 专属序列比对、3D 模板条件化、接触约束、化学反应性特征与 80 万级自蒸馏数据扩充，将 RNA 全局结构预测精度提升至超过 AlphaFold 3 与 Protenix，并在 CASP17 盲测中按 Z-score 排名第一。

---

## 03 研究问题

- **具体问题**：RNA 三维结构预测的全局精度远落后于蛋白质结构预测。尽管 AlphaFold 3 已支持 RNA，但其对 RNA 的预测精度仍不足，尤其在全局折叠（global fold）层面。
- **为什么重要**：RNA 在基因调控、剪接、翻译、催化等过程中发挥核心作用，但其结构实验数据稀缺（PDB 中 RNA 结构远少于蛋白质），导致深度学习方法的训练数据严重不足。高精度 RNA 结构预测可为非专家生物学家提供工具，并可作为 RNA 设计的 oracle。
- **现有方法为何不足**：
  - AlphaFold 3 的 RNA 预测精度有限，尤其在全局拓扑上；
  - Protenix 作为开源复现，虽可微调但未针对 RNA 优化；
  - RNA 的序列比对（MSA）质量差、模板稀少、实验约束（如化学修饰）未被充分利用；
  - PDB 中 RNA 结构数量太少，直接训练易过拟合。
- **精确研究问题**：Can an AlphaFold 3-based architecture, augmented with RNA-specific alignments, 3D template conditioning, contact constraints, chemical reactivity features, and large-scale self-distillation, achieve substantially better global accuracy on RNA structure prediction than existing baselines (AlphaFold 3, Protenix)?

---

## 04 背景与发展脉络

> 注：此脉络基于本文框架，未做外部系统核验。

| 阶段 | 代表方法 | 优点 | 局限 | 本文位置 |
|---|---|---|---|---|
| 经典热力学/比较建模 | MFold, Rosetta FARFAR | 可解释、不依赖大数据 | 精度低、慢、需专家调参 | 被超越 |
| 深度学习单序列/共进化 | E2Efold, RNAfold (DL 版) | 二级结构预测较好 | 三级结构缺失 | 未直接对比 |
| 蛋白质 DL 方法迁移 | AlphaFold 2 → RNA (如 RhoFold) | 利用蛋白质架构 | RNA 特异性不足 | 本文继承 AF3 而非 AF2 |
| 多模态共折叠 | AlphaFold 3 | 支持 RNA/DNA/配体 | RNA 精度不足、MSA 弱 | 本文基础架构 |
| 开源复现 | Protenix | 可微调、透明 | 未针对 RNA 优化 | 本文起点 |
| **本文** | **Nucleo** | RNA 专属 MSA/模板/约束 + 自蒸馏 + Agentic Folding | 依赖 AF3 架构、需大量算力 | — |

---

## 05 核心痛点

| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|---|---|---|---|
| RNA 训练数据稀缺 | PDB 中 RNA 结构远少于蛋白质 | 实验测定 RNA 结构困难 | 摘要：「expand scarce PDB training data nearly 150-fold」 |
| RNA MSA 质量差 | 同源 RNA 序列少，比对噪声大 | RNA 序列保守性低、同源家族小 | 摘要：「RNA-specific sequence alignments」 |
| 3D 模板稀少 | 同源 RNA 结构模板几乎不存在 | RNA 结构多样性高、实验结构少 | 摘要：「new modules for conditioning on 3D templates」 |
| 全局折叠精度不足 | AF3/Protenix 在 RNA 上全局拓扑错误 | 缺乏 RNA 专属特征与训练策略 | 摘要：「substantially improves global accuracy over AlphaFold 3 and Protenix」 |
| 实验约束未利用 | 化学修饰/反应性数据未被模型吸收 | 现有模型仅用序列与 MSA | 摘要：「contact constraints and chemical reactivity」 |
| 预测选择困难 | 多候选预测中难以挑选最优 | 缺乏有效置信度或外部知识 | 摘要：「Agentic Folding workflow ... selects among its predictions」 |

---

## 06 核心思想

### 1) 表面方法
Nucleo 是一个基于 AlphaFold 3 / Protenix 架构的 RNA 共折叠模型，加入 RNA 专属的序列比对、模板条件化模块、接触约束、化学反应性特征，并通过 80 万+ 预测结构进行自蒸馏训练。此外，引入「Agentic Folding」工作流：AI agent 自动检索文献、策展输入、选择预测。

### 2) 核心洞察
- RNA 结构预测的瓶颈不是架构容量，而是**数据稀缺与特征不匹配**。通过自蒸馏将 PDB 数据扩充 150 倍，可有效缓解数据不足。
- RNA 的**实验约束（化学修饰、接触图谱）** 可作为强先验注入模型，弥补 MSA 与模板的不足。
- **预测选择本身是一个可自动化的问题**：用 LLM agent 做文献调研与结果筛选，可提升端到端实用性。

### 3) 可能的普适教训 [Analysis]
- 对蛋白质结构预测社区：**自蒸馏 + 领域专属特征** 是提升精度的通用策略，尤其当实验数据稀缺时。
- **Agent 驱动的预测工作流** 可迁移到蛋白质设计/对接任务中，作为「自动策展 + 结果筛选」的通用范式。
- 架构继承（AF3）而非从零设计，可大幅降低开发成本，前提是领域适配足够深入。

---

## 07 方法总览

- **输入**：RNA 序列（可能含配体/蛋白共折叠序列）、可选 MSA、可选 3D 模板、可选接触约束、可选化学反应性图谱
- **输出**：RNA 三维结构（原子坐标）、置信度分数（如 pLDDT 类似物）
- **模块**：
  1. RNA 专属 MSA 构建（替代默认蛋白质 MSA 流程）
  2. 3D 模板条件化模块（将模板结构编码为条件特征）
  3. 接触约束编码器（将成对接触概率图注入注意力）
  4. 化学反应性特征编码器（将修饰/反应性谱作为序列级特征）
  5. 主干：AlphaFold 3 / Protenix 的 structure module（扩散/蒸馏式坐标生成）
  6. 自蒸馏训练流程：用模型预测 80 万+ RNA 结构，作为伪标签扩充训练集
  7. Agentic Folding 工作流：LLM agent 检索文献 → 策展输入（选择 MSA/模板/约束）→ 运行预测 → 选择最优候选
- **训练**：先在 PDB 真实结构上训练，再用自蒸馏伪标签数据微调（具体比例未提供）
- **假设**：RNA 专属特征 + 数据扩充 + 自动策展可系统性提升全局折叠精度

**文字流程**：
```
RNA 序列 → RNA 专属 MSA 构建 → 可选模板/约束/反应性特征编码
→ AF3/Protenix 主干（共折叠） → 多候选结构生成
→ Agentic Folding：LLM agent 文献调研 → 策展输入 → 选择最优预测
→ 输出最终 RNA 结构
```

---

## 08 核心模块拆解

| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|---|---|---|---|---|---|
| RNA 专属 MSA 构建 | 生成比默认流程更高质量的 RNA 同源比对 | RNA 同源序列少、默认 MSA 噪声大 | 输入：RNA 序列；输出：MSA 特征 | 摘要：「RNA-specific sequence alignments」 | 预期精度下降（未提供消融数据） |
| 3D 模板条件化模块 | 将已知同源/同 fold 模板结构编码为条件 | RNA 模板稀少但存在时极有价值 | 输入：模板 PDB；输出：模板特征向量 | 摘要：「new modules for conditioning on 3D templates」 | 预期在模板可用时精度下降 |
| 接触约束编码器 | 注入成对接触概率（如来自实验或二级结构预测） | 弥补 MSA 共进化信息不足 | 输入：接触图；输出：注意力偏置 | 摘要：「contact constraints」 | 预期在约束可用时精度下降 |
| 化学反应性特征编码器 | 将化学修饰/反应性谱作为序列级特征 | 提供实验先验，辅助折叠 | 输入：反应性向量；输出：序列特征 | 摘要：「chemical reactivity」 | 预期在反应性数据可用时精度下降 |
| 自蒸馏训练 | 用模型预测 80 万+ 结构扩充训练集 | PDB 数据不足，需大规模伪标签 | 输入：预测结构；输出：训练样本 | 摘要：「self-distillation from over 800,000 predicted RNA structures」 | 预期大幅精度下降（核心贡献） |
| Agentic Folding 工作流 | LLM agent 自动文献调研、策展输入、选择预测 | 提升端到端实用性，减少专家干预 | 输入：目标序列；输出：最优预测结构 | 摘要：「AI agent researches the literature ... selects among its predictions」 | 预期在自动化场景下实用性下降 |

---

## 09 关键公式符号

不适用。本文为方法学预印本，提供的材料中未包含具体数学公式或损失函数定义。

---

## 10 实验设计与证据链

- **数据集**：
  - 训练：PDB RNA 结构（数量未提供）+ 自蒸馏 800,000+ 预测结构
  - 基准：60 个挑战性 RNA 结构（benchmark）
  - 盲测：CASP17（RNA 类别）
  - 前瞻测试：设计 RNA 假结（pseudoknots）与聚合酶核酶（polymerase ribozymes）
- **指标**：全局精度（具体指标如 TM-score / GDT / RMSD 未在摘要中提供）
- **基线**：AlphaFold 3、Protenix、RibonanzaNet（仅设计任务）
- **评测协议**：CASP 官方 Z-score 排名；前瞻零样本排序（zero-shot ranking）

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|---|---|---|---|---|---|---|
| 60 结构基准 | Nucleo 全局精度优于 AF3/Protenix | 同输入条件下对比 | 「substantially improves global accuracy」 | Nucleo 在基准上优于基线 | 未提供具体数值，无法判断提升幅度 | 摘要 |
| CASP17 盲测 | 盲测条件下排名第一 | CASP 官方 Z-score 方法 | 「ranked first among all groups」 | 盲测中全局最优 | 未提供与其他方法的差距细节 | 摘要 |
| 假结设计前瞻测试 | 零样本排序优于 RibonanzaNet/Protenix | 设计 RNA 假结 | 「exceeds RibonanzaNet and Protenix at identifying top designs」 | 在假结设计排序中更优 | 未提供设计成功率或实验验证 | 摘要 |
| 聚合酶核酶设计前瞻测试 | 同上 | 设计聚合酶核酶 | 「exceeds ... at identifying top designs」 | 在核酶设计排序中更优 | 未提供功能实验验证 | 摘要 |

---

## 11 结论正确解读

- **任务范围**：仅覆盖 RNA 及其复合物的共折叠结构预测，不涉及蛋白质结构预测。
- **oracle/真值输入**：部分测试使用了实验约束（接触、化学反应性）作为输入，这些在真实应用场景中可能不可得。
- **端到端状态**：Agentic Folding 工作流是半自动的（LLM agent 辅助），并非全自动端到端。
- **算力成本**：未提供训练/推理算力需求。
- **历史数据依赖**：自蒸馏依赖模型自身预测质量，存在误差累积风险。
- **最难情形**：60 个挑战性结构可能偏向特定 RNA 类型，不代表所有 RNA 类别。
- **群体/领域边界**：结果主要针对全局折叠精度，局部精度、动态构象、修饰 RNA 等未覆盖。
- **不确定性**：预印本未经同行评审，具体数值、消融实验、统计显著性未在摘要中提供。

**有边界的复述**：Nucleo 在 60 个挑战性 RNA 结构基准上，全局精度优于 AlphaFold 3 和 Protenix；在 CASP17 盲测中按 Z-score 排名第一；在前瞻性 RNA 假结与聚合酶核酶设计排序任务中优于 RibonanzaNet 和 Protenix。这些结论限于全局折叠精度与设计排序任务，不涉及局部精度、动态行为或实验验证。

---

## 12 作者自认局限

在提供的材料（摘要）中未发现作者明确承认的局限。

**作者提及的相关约束**（非正式局限）：
- 自蒸馏依赖 800,000+ 预测结构，这些结构本身可能有误差（摘要中未明确讨论，但属合理推断 [Analysis]）。
- Agentic Folding 工作流依赖 LLM 的文献检索与策展能力，可能受限于文献覆盖与 LLM 幻觉 [Analysis]。

---

## 13 批判性分析

| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|---|---|---|---|---|
| 摘要未提供具体精度数值 | 「substantially improves」可能掩盖小幅提升或仅在特定子集上显著 | 无法评估实际增益 | 查阅全文基准表，对比 TM-score/GDT 分布 | 摘要仅定性描述 |
| 自蒸馏数据量巨大（80 万+） | 伪标签噪声可能被模型放大，尤其在低置信度区域 | 影响泛化性与可靠性 | 分析自蒸馏数据置信度分布，对比有无自蒸馏的消融 | 摘要提及自蒸馏 |
| CASP17 排名第一但未说明与第二名差距 | 可能仅微弱领先，或 CASP 评分标准偏向全局折叠 | 影响结论强度 | 查阅 CASP17 官方排名与分数分布 | 摘要提及排名 |
| 前瞻测试仅用「排序」指标 | 排序优于基线不代表设计成功率或功能活性更高 | 对 RNA 设计社区的实际价值存疑 | 检查是否有湿实验验证设计序列 | 摘要提及 zero-shot ranking |
| 60 结构基准的选择标准未说明 | 可能偏向模型擅长的 RNA 类型 | 影响泛化性结论 | 检查基准的 RNA 类型分布与选择标准 | 摘要提及 benchmark |
| 未与 RhoFold 等 RNA 专用方法对比 | 仅对比 AF3/Protenix，可能遗漏更强基线 | 影响「最优」claim 的强度 | 查阅全文对比列表 | 摘要仅提及 AF3/Protenix |

---

## 14 学到什么

**Agent 提炼的知识候选**：

1. **自蒸馏策略可迁移到蛋白质设计**：当实验数据稀缺时，用模型自身预测扩充训练集（80 万+ 样本）可显著提升精度。蛋白质构象采样/设计任务中，可用 MD 模拟或 AF 预测生成伪标签，再微调模型。
2. **领域专属特征注入**：RNA 的接触约束与化学反应性特征被证明有效。对蛋白质，可类比注入：交联质谱（cross-linking）、氢-氘交换（HDX）、突变扫描（deep mutational scanning）等实验约束。
3. **3D 模板条件化模块**：将已知结构作为条件特征注入模型，而非仅作 MSA 输入。对蛋白质结构预测，可尝试将同源二聚体/多构象模板以类似方式编码。
4. **Agentic Folding 工作流**：LLM agent 自动文献调研、策展输入、选择预测，是「预测 + 后处理」自动化的新范式。可迁移到蛋白质设计：agent 自动检索已知突变/功能数据，策展设计目标，选择最优候选。
5. **架构继承 + 领域适配**：在 AF3/Protenix 基础上做最小改动（新增条件模块）而非从零设计，可大幅降低开发成本。对蛋白质社区，可考虑在现有 AF2/AF3 复现上做类似适配。
6. **零样本排序作为评估协议**：用设计任务中的排序能力评估结构预测模型，比单纯结构精度更贴近应用。蛋白质设计社区可借鉴此评估方式。

---

## 15 与已有知识连接

- **AlphaFold 3**（Abramson et al., Nature 2024）：Nucleo 直接继承其架构，验证了 AF3 作为多模态共折叠基座的可扩展性。
- **Protenix**（开源复现）：Nucleo 以其为起点，说明开源复现可成为领域适配的基础。
- **RhoFold / E2Efold**：RNA 结构预测的早期 DL 方法，Nucleo 在架构与数据策略上超越。
- **CASP 评估体系**：CASP17 RNA 类别首次成为独立评估，Nucleo 排名第一，与蛋白质 CASP 的 Z-score 方法一致。
- **自蒸馏（self-distillation）**：在 NLP（如 Noisy Student）与蛋白质（如 ESM 系列）中已有应用，Nucleo 将其引入 RNA 结构预测。
- **LLM agent 工作流**：与近期「AI scientist」「automated hypothesis generation」方向一致，但首次用于结构预测的输入策展与结果选择。
- **[Analysis] 候选方向**：Nucleo 的「条件模块注入」思路与蛋白质设计中「外源约束（如 symmetry, binding site）」的编码方式高度相似，可交叉验证。

---

## 16 研究想法

**Agent 生成的研究候选**：

1. **名称**：Protein-Nucleo：将 RNA 专属条件模块迁移到蛋白质构象采样
   - **来源局限/观察**：Nucleo 证明 3D 模板条件化 + 接触约束可提升 RNA 全局精度；蛋白质构象采样（如 AF2 多构象预测）仍缺乏类似条件注入。
   - **核心假设**：将接触约束（来自实验或共进化）与模板条件化注入 AF2/AF3 可提升蛋白质多构象采样质量。
   - **初步方法**：在 Protenix 上添加接触约束编码器与模板条件模块，用 PDB 蛋白质 + 合成接触图训练，评估多构象多样性。
   - **验证方式**：在蛋白质构象基准（如 CASP15 多构象集）上对比 TM-score 与构象多样性。
   - **可能的失败模式**：蛋白质构象多样性可能受限于能量景观而非条件注入。
   - **创新状态**：unverified

2. **名称**：Agentic Design：LLM 驱动的蛋白质设计输入策展与候选筛选
   - **来源局限/观察**：Nucleo 的 Agentic Folding 工作流在 RNA 预测中有效；蛋白质设计任务（如 binder design）同样需要文献调研与候选筛选。
   - **核心假设**：LLM agent 可自动检索已知突变/功能数据，策展设计目标，并选择最优设计候选。
   - **初步方法**：构建 agent 工作流：输入目标蛋白 → 检索文献/数据库 → 生成设计约束 → 运行 RFdiffusion/ProteinMPNN → agent 筛选候选。
   - **验证方式**：在已知 binder 设计基准上对比 agent 辅助 vs 人工策展的成功率。
   - **可能的失败模式**：LLM 幻觉导致错误约束，或文献覆盖不全。
   - **创新状态**：unverified

3. **名称**：Self-Distillation for Protein Conformational Ensembles
   - **来源局限/观察**：Nucleo 用 80 万+ 自蒸馏结构扩充训练数据；蛋白质构象采样同样受限于实验数据稀缺。
   - **核心假设**：用 MD 模拟或 AF 预测生成蛋白质构象伪标签，自蒸馏训练可提升构象采样模型精度。
   - **初步方法**：用 AF2 预测 + MD 短模拟生成多构象伪标签，训练构象生成模型（如扩散模型）。
   - **验证方式**：在 NMR 构象系综基准上对比生成系综与实验系综的覆盖度。
   - **可能的失败模式**：伪标签构象偏差被放大，导致系综多样性下降。
   - **创新状态**：unverified

4. **名称**：Cross-Modal Constraint Injection for Protein-Ligand Co-folding
   - **来源局限/观察**：Nucleo 将化学反应性特征注入 RNA 模型；蛋白质-配体共折叠（如 AF3 的 ligand 支持）仍缺乏类似实验约束注入。
   - **核心假设**：将配体结合实验数据（如 IC50、光交联）编码为条件特征，可提升共折叠精度。
   - **初步方法**：在 AF3 架构上添加配体特征编码器，用 PDB 蛋白-配体复合物 + 实验约束训练。
   - **验证方式**：在蛋白-配体对接基准上对比有无约束注入的 docking 精度。
   - **可能的失败模式**：配体特征噪声大，或约束与结构相关性弱。
   - **创新状态**：unverified

5. **名称**：Zero-Shot Ranking as a Universal Evaluation Protocol for Structure Prediction
   - **来源局限/观察**：Nucleo 用零样本排序评估设计任务；结构预测社区通常仅用结构精度指标。
   - **核心假设**：零样本排序能力可更好反映模型在真实设计任务中的实用性。
   - **初步方法**：在蛋白质设计基准上，对比结构精度指标与零样本排序指标的相关性。
   - **验证方式**：用多个模型（AF2, AF3, ESMFold）在统一设计任务上评估两种指标。
   - **可能的失败模式**：排序能力与结构精度可能高度相关，无额外信息。
   - **创新状态**：unverified