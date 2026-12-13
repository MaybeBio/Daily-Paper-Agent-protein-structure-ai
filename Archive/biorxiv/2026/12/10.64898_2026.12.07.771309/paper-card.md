## 01 基本信息

- **标题**：Partial and modular design of protein binders with PartialCraft
- **作者**：Benjamin Silke; Dylan Silke; Isabelle S. Lucet; John Silke; Simon J. Williams; Joshua M. Hardy
- **单位**：未提供（bioRxiv 预印本未列出完整单位信息）
- **期刊/平台**：bioRxiv（预印本）
- **年份**：2026-12-09
- **论文类型**：方法学论文（方法开发 + 基准测试）
- **领域**：蛋白质设计 × AI 方法（AlphaFold2 反向传播幻觉 + 部分扩散 + 模块化设计）
- **关键词**：protein binder design, hallucination, AlphaFold2 backpropagation, partial diffusion, motif scaffolding, ProteinMPNN, BindCraft
- **DOI/arXiv**：10.64898/2026.12.07.771309
- **代码**：PartialCraft（扩展自 BindCraft）；NudgeMPNN（独立包，修改自 ProteinMPNN）——具体仓库地址未提供
- **数据**：未提供（基准测试数据集细节未在摘要中给出）
- **阅读日期**：2026-12-10
- **在该方向中的位置**：本文位于「蛋白质结构相关计算研究 × AI 方法」中「基于 AlphaFold2 反向传播的 binder 幻觉设计」这一支线，是 BindCraft（2025 年末发布）的直接扩展，同时整合了部分扩散（partial diffusion）与 scaffold-based 思路，并新增了可引导的序列设计工具 NudgeMPNN。该文在方法谱系上介于「纯幻觉」（BindCraft）与「纯扩散」（RFdiffusion）之间，试图取两者之长。

---

## 02 一句话总结

本文提出 PartialCraft——一个基于 AlphaFold2 反向传播幻觉的模块化蛋白 binder 设计工具，支持 motif scaffolding、binder 重设计和已知生物界面重设计三种模式，在多个靶标上达到或超过现有 SOTA 工具，并附带分析了随机过滤器偏差及开发了可引导设计的 NudgeMPNN 序列设计工具。

---

## 03 研究问题

- **具体问题**：如何在一个统一的框架内，同时支持蛋白 binder 的从头设计（de novo hallucination）、基于已知 binder 的部分重设计（partial redesign）、以及围绕特定肽段/表位的 motif scaffolding，并保证设计成功率不低于现有专用工具？
- **为什么重要**：蛋白-蛋白相互作用（PPI）的调控具有治疗、诊断和生物技术价值。现有工具各有所长但彼此割裂：BindCraft 擅长从头幻觉但计算成本高；RFdiffusion 等扩散模型计算效率高但需要大量训练数据；scaffold-based 方法依赖已有 binder 结构。一个统一的模块化工具可以降低使用门槛并提高设计灵活性。
- **现有方法为何不足**：
  - 幻觉方法（BindCraft）计算成本高，且难以在已有 binder 基础上做局部优化；
  - 扩散方法（RFdiffusion, BoltzGen）虽然高效，但在小样本或特定表位上的成功率不稳定；
  - 部分扩散方法虽已展示可改善亲和力，但缺乏系统化的模块化框架；
  - 现有 pipeline 中的随机过滤器（stochastic filters）可能引入不可控偏差。
- **精确研究问题**：Can a single modular framework based on AlphaFold2 backpropagation achieve comparable or better binder design performance than state-of-the-art dedicated tools across de novo design, partial redesign, and motif scaffolding tasks?

---

## 04 背景与发展脉络

> 注：以下脉络基于本文摘要及作者引用的方法谱系构建，标注为「仅本文框架」——即作者在摘要中呈现的叙事结构，未经外部文献核验。

| 阶段 | 代表性方法 | 优点 | 局限 | 本文位置 |
|------|-----------|------|------|----------|
| 第一阶段：物理模拟与对接 | Rosetta, MD-based design | 物理可解释、可精细优化 | 计算昂贵、搜索空间有限 | 本文不直接使用物理模拟，但 scaffold 思路与之相关 |
| 第二阶段：深度学习结构预测 | AlphaFold2, AlphaFold2-Multimer | 高精度结构预测、可反向传播 | 非设计工具，需改造 | 本文核心引擎 |
| 第三阶段：幻觉设计 | BindCraft（2025） | 从头设计成功率高、无需训练 | 计算成本高、难以局部优化 | 本文直接扩展 |
| 第四阶段：扩散模型 | RFdiffusion, BoltzGen | 计算高效、生成质量高 | 需要训练数据、特定表位成功率不稳定 | 本文对比基准 |
| 第五阶段：部分扩散/支架 | Partial diffusion, scaffold-based | 可改善亲和力、提高下游成功率 | 缺乏统一框架 | 本文整合此思路 |
| 第六阶段（本文） | **PartialCraft** | 统一幻觉+部分重设计+motif scaffolding；模块化；附带可引导序列设计 | 依赖 AlphaFold2 反向传播的计算成本 | — |

---

## 05 核心痛点

| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|------|------|----------------|----------|
| 幻觉方法计算成本高 | BindCraft 等需要大量 AlphaFold2 前向-反向传播迭代 | 幻觉方法需要对每个残基位置进行梯度优化，计算开销大 | 摘要：「Diffusion models are less computationally taxing than hallucination models」 |
| 现有工具功能割裂 | 从头设计、重设计、scaffolding 需要不同工具 | 各方法基于不同原理（幻觉 vs 扩散 vs 物理），缺乏统一框架 | 摘要：「Current AI protein design methods can be categorised into hallucination, diffusion or protein language models」 |
| 随机过滤器引入偏差 | 非确定性过滤器可能随机接受或丢弃 binder | 过滤器本身具有随机性，未经过系统性偏差分析 | 摘要：「non-deterministic filters can erroneously accept or discard binders at random」 |
| 设计缺乏可引导性 | 序列设计工具（如 ProteinMPNN）无法按生化/生物物理性质引导 | 标准 ProteinMPNN 为无条件生成，缺乏偏置机制 | 摘要：「created the standalone package NudgeMPNN... to enable steering of designs」 |
| 部分扩散缺乏系统评估 | 部分扩散虽被证明有效，但未在统一框架下与幻觉方法对比 | 缺乏统一的基准测试平台 | 摘要：「We benchmarked PartialCraft against different targets」 |

---

## 06 核心思想

### 1) 表面方法

PartialCraft 是 BindCraft 的扩展，核心引擎为 AlphaFold2-Multimer 的反向传播（backpropagation）幻觉。它提供三种设计模式：
- **Motif scaffolding**：围绕一个已知肽段/表位构建支架；
- **Binder 重设计**：对已知 binder 进行部分序列/结构重设计；
- **已知生物界面重设计**：对天然 PPI 界面进行改造。

此外，作者开发了 NudgeMPNN（ProteinMPNN 的修改版），允许在序列设计时引入生化/生物物理偏置（bias）。

### 2) 核心洞察

[Analysis] 本文的核心洞察在于：**幻觉与扩散并非互斥，而是可以在一个框架内按需切换**。PartialCraft 的「partial」体现在两个层面：(a) 可以对 binder 的部分区域进行固定（scaffold），仅对可变区域进行幻觉优化；(b) 可以部分扩散已知 binder 的局部区域。这种「部分固定 + 部分生成」的策略，既保留了幻觉方法的高成功率，又引入了扩散/支架方法的局部可控性。另一个洞察是：**pipeline 中的随机过滤器可能引入系统性偏差**，这提示设计流程中的每个环节都需要确定性审计。

### 3) 可能的普适教训 [Analysis]

- 模块化设计（modular design）是工具整合的关键：将「结构生成」「序列设计」「过滤」解耦，各自可独立替换和优化。
- 对 pipeline 中看似无关的随机组件（如过滤器）进行偏差分析，可能发现影响最终成功率的隐藏因素。
- 在 AI 设计工具中引入「偏置/引导」（steering）机制，可以显著提升设计结果的可控性，而无需重新训练模型。

---

## 07 方法总览

- **输入**：
  - 目标蛋白结构（或序列）；
  - 设计模式选择（motif scaffolding / binder redesign / interface redesign）；
  - 固定区域定义（scaffold 区域或保留区域）；
  - 可选：生化/生物物理偏置参数（用于 NudgeMPNN）。
- **输出**：
  - 设计的 binder 序列；
  - 预测的 binder-靶标复合物结构（AlphaFold2-Multimer 输出）；
  - 设计置信度/指标（如 pLDDT、PAE 等，具体指标未在摘要中列出）。
- **模块**：
  1. **AlphaFold2-Multimer 反向传播引擎**：对 binder 序列进行梯度优化，最大化与靶标的结合置信度；
  2. **部分固定/部分生成模块**：允许指定固定残基区域，仅优化可变区域；
  3. **NudgeMPNN 序列设计模块**：在给定结构骨架下生成序列，支持偏置引导；
  4. **过滤模块**：对设计结果进行筛选（作者分析了随机过滤器的偏差）。
- **训练**：未提供（PartialCraft 为推理时优化方法，不涉及额外训练；NudgeMPNN 为 ProteinMPNN 的修改版，是否重新训练未说明）。
- **工具**：AlphaFold2-Multimer（核心引擎）、ProteinMPNN（基础，被修改为 NudgeMPNN）、BindCraft（基础框架）。
- **假设**：
  - AlphaFold2-Multimer 的预测置信度可作为设计成功率的代理指标；
  - 部分固定已知 binder 区域可提高设计成功率（scaffold 假设）；
  - 通过偏置引导序列设计可改善生化/生物物理性质而不显著降低结合能力。
- **流程**（文字描述）：
  1. 用户选择设计模式并输入靶标结构；
  2. 若为 motif scaffolding，则输入肽段/表位序列并定义固定区域；
  3. 若为 binder 重设计，则输入已知 binder 结构并定义保留/可变区域；
  4. 运行 AlphaFold2-Multimer 反向传播，对可变区域进行幻觉优化；
  5. 对优化后的结构使用 NudgeMPNN 进行序列设计（可带偏置）；
  6. 通过过滤模块筛选候选设计；
  7. 输出最终 binder 序列及预测复合物结构。

---

## 08 核心模块拆解

| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|------|------|----------|----------|----------|------------------------|
| AlphaFold2-Multimer 反向传播引擎 | 对 binder 序列进行梯度优化，最大化结合置信度 | 核心幻觉机制，无需训练数据即可从头设计 | 输入：靶标结构+初始 binder 序列；输出：优化后序列+预测复合物 | 摘要：「leverages AlphaFold2 backpropagation to perform hallucination」 | [预期] 移除后 PartialCraft 退化为纯序列设计工具，失去从头设计能力 |
| 部分固定/部分生成模块 | 允许指定固定残基区域，仅优化可变区域 | 实现「partial」设计，支持 scaffold 和重设计模式 | 输入：固定区域定义；输出：仅可变区域被优化 | 摘要：「can perform motif scaffolding around a peptide, binder re-design, and redesign of a known biological interface」 | [预期] 移除后无法进行局部优化，只能全序列从头设计 |
| NudgeMPNN 序列设计模块 | 在给定结构骨架下生成序列，支持生化/生物物理偏置 | 标准 ProteinMPNN 无法引导设计方向，需要可控序列生成 | 输入：结构骨架+偏置参数；输出：候选序列 | 摘要：「created the standalone package NudgeMPNN, a modification of ProteinMPNN, to enable steering of designs」 | [预期] 移除后失去设计引导能力，序列多样性不可控 |
| 过滤模块 | 筛选候选设计 | 需要从大量候选中选择高置信度设计 | 输入：候选设计集合；输出：筛选后子集 | 摘要：「analysed the impact of commonly used stochastic filters」 | [实测] 作者发现非确定性过滤器会随机接受/丢弃 binder，移除或替换为确定性过滤器可能提高可重复性 |
| 基准测试模块 | 对比不同靶标上的设计成功率 | 验证方法有效性 | 输入：多靶标测试集；输出：成功率对比 | 摘要：「benchmarked PartialCraft against different targets and demonstrated it performed comparably or better than state of the art design tools」 | [预期] 移除后无法验证方法有效性 |

---

## 09 关键公式符号

**不适用**。本文摘要中未提供任何数学公式或符号定义。方法细节（如 AlphaFold2 反向传播的损失函数、NudgeMPNN 的偏置机制）在摘要中未展开，需查阅全文。

---

## 10 实验设计与证据链

- **数据集/群体**：未提供（摘要未说明测试靶标数量、类型或来源）。
- **规模**：未提供。
- **指标**：未提供（推测为设计成功率、结合亲和力预测等，但摘要未明确）。
- **基线**：state-of-the-art design tools（具体名称未在摘要中列出，推测包括 RFdiffusion、BindCraft 等）。
- **预算**：未提供。
- **骨干/仪器**：未提供。
- **Oracle 输入**：AlphaFold2-Multimer 预测置信度作为 oracle 信号（推测，摘要未明确）。
- **评测协议**：未提供。

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|------|-------------|-----------|------|------------|----------------|------|
| PartialCraft vs SOTA 工具（多靶标） | PartialCraft 达到或超过现有工具 | 不同靶标，对比 SOTA 设计工具 | 「performed comparably or better than state of the art design tools」 | PartialCraft 在测试靶标上不劣于 SOTA | 无法推断在所有靶标上均优于 SOTA；未提供具体数值 | 摘要 |
| 随机过滤器影响分析 | 非确定性过滤器引入随机偏差 | 分析常用随机过滤器行为 | 「non-deterministic filters can erroneously accept or discard binders at random」 | 随机过滤器可能引入不可控偏差 | 未量化偏差大小或对最终成功率的影响程度 | 摘要 |
| NudgeMPNN 偏置引导 | 偏置可引导设计方向 | 对比标准 ProteinMPNN | 「enable steering of designs」 | NudgeMPNN 支持设计引导 | 未提供偏置对结合亲和力影响的定量证据 | 摘要 |

---

## 11 结论正确解读

- **任务范围**：本文结论仅适用于蛋白 binder 设计，具体包括从头设计、部分重设计和 motif scaffolding 三种模式。不涉及酶设计、抗体设计（除非作为 binder 特例）或其他蛋白功能设计。
- **Oracle/真值输入**：设计过程依赖 AlphaFold2-Multimer 的预测置信度作为优化目标，这意味着设计质量受限于 AlphaFold2 的预测准确性。实验验证（如表面等离子共振、ITC 等）未在摘要中提及。
- **端到端状态**：摘要未说明是否包含湿实验验证。若仅基于计算预测，则结论应限定为「计算层面的设计成功率」，而非「实验验证的结合亲和力」。
- **算力成本**：摘要提到幻觉方法计算成本高，但未给出 PartialCraft 的具体算力需求。
- **历史数据依赖**：AlphaFold2-Multimer 的训练数据影响其预测能力，因此 PartialCraft 的设计能力间接依赖 AlphaFold2 的训练数据分布。
- **模型依赖**：PartialCraft 强依赖 AlphaFold2-Multimer 和 ProteinMPNN（NudgeMPNN 的基础）。若这些基础模型更新或替换，PartialCraft 的性能可能变化。
- **最难情形**：摘要未讨论 PartialCraft 在哪些靶标类型上表现不佳（如高度柔性表位、非蛋白靶标等）。
- **不确定性**：摘要未提供置信区间、统计显著性检验或多次运行的标准差。
- **群体/领域边界**：结论适用于蛋白-蛋白相互作用界面的 binder 设计，不适用于蛋白-核酸、蛋白-小分子相互作用。
- **有边界的复述**：PartialCraft 在摘要所报告的测试条件下，对蛋白 binder 的从头设计、部分重设计和 motif scaffolding 任务，其计算设计成功率不低于现有 SOTA 工具；同时，作者发现 pipeline 中非确定性过滤器可能引入随机偏差，并开发了 NudgeMPNN 以支持带偏置的序列设计。这些结论未经湿实验验证，且具体数值未在摘要中披露。

---

## 12 作者自认局限

在提供的材料（摘要）中，作者未明确列出局限性。摘要中未出现「limitation」「caveat」「future work」等表述。

**作者提及的相关约束**（非正式局限）：
- 摘要提到「Diffusion models are less computationally taxing than hallucination models」，暗示 PartialCraft（基于幻觉）的计算成本高于扩散方法，这可能是实际使用中的一个约束。
- 摘要对随机过滤器的分析暗示当前 pipeline 中的过滤环节存在不可靠性，作者通过分析指出了这一问题，但未说明是否已在 PartialCraft 中修复。

---

## 13 批判性分析

| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|----------------|---------------------|----------|----------|------|
| 摘要未提供具体数值 | 「comparably or better」缺乏量化支撑 | 无法评估效果大小或进行 meta 分析 | 查阅全文获取具体成功率、样本量、置信区间 | 摘要仅定性描述 |
| 未提及湿实验验证 | 计算设计成功率 ≠ 实验结合亲和力 | 蛋白设计领域的核心问题是从计算到实验的转化率 | 检查全文是否有 SPR/ITC/流式等实验数据 | 摘要未提及实验验证 |
| 随机过滤器分析未给出修复方案 | 作者指出了问题但未说明是否已解决 | 若未修复，用户可能继续受随机偏差影响 | 检查全文是否提出替代过滤器或确定性过滤方案 | 摘要仅「analysed the impact」 |
| NudgeMPNN 的「偏置」机制未详细说明 | 偏置如何定义？是序列层面的氨基酸偏好还是结构层面的几何约束？ | 影响方法的可复现性和可迁移性 | 查阅全文 NudgeMPNN 部分 | 摘要仅一句描述 |
| 基准测试的靶标选择可能存在选择偏差 | 未说明靶标选择标准 | 若靶标偏向简单体系，结论可能过度乐观 | 检查全文靶标列表及选择标准 | 摘要未提供靶标细节 |
| 与扩散方法的对比可能不公平 | 摘要仅说「comparably or better than SOTA」，但未说明对比条件是否一致（计算预算、时间等） | 计算成本差异可能影响公平性 | 检查全文对比实验的设置 | 摘要未提供对比细节 |

---

## 14 学到什么

**Agent 提炼的知识候选**

1. **部分固定 + 部分优化的「partial」策略**：在 binder 设计中，不必总是从头生成全部序列。固定已知有利的 scaffold 区域，仅对可变区域进行优化，可以显著降低搜索空间并提高成功率。这一思路可迁移到其他蛋白质设计任务（如酶活性位点改造、抗体 CDR 移植），也可迁移到构象采样任务——固定蛋白核心区域，仅对 loop 或 domain 进行构象搜索。

2. **AlphaFold2 反向传播作为通用设计引擎**：本文再次验证了 AlphaFold2-Multimer 的反向传播不仅可用于从头幻觉，还可用于局部重设计和 scaffolding。这提示我们：AlphaFold2 的梯度信息是一种「免费」的设计信号，无需额外训练即可用于多种设计任务。可迁移到分子对接——利用 AlphaFold2 梯度优化配体结合构象。

3. **pipeline 中随机组件的偏差审计**：作者对随机过滤器进行了系统分析，发现非确定性过滤器可能随机接受/丢弃 binder。这提示：在 AI 设计 pipeline 中，每个看似无关的随机组件都可能引入隐藏偏差。可迁移到 MD 模拟中的随机种子选择、随机初始化对结果的影响分析。

4. **模块化工具设计**：PartialCraft 将「结构生成」「序列设计」「过滤」解耦为独立模块，并允许用户按需组合。这种模块化设计理念可迁移到其他计算工具开发中，提高工具的灵活性和可扩展性。

5. **NudgeMPNN 的偏置引导思路**：在序列设计时引入可调的生化/生物物理偏置（如疏水性、电荷、芳香性偏好），可以在不重新训练模型的情况下引导设计方向。这一思路可迁移到蛋白质序列设计任务中，用于控制设计产物的可溶性、稳定性或表达量。

6. **多模式统一框架**：将从头设计、重设计和 scaffolding 统一到一个框架中，避免了用户在不同工具间切换的成本。这种「一个工具多种模式」的设计理念对计算生物学工具开发有普遍借鉴意义。

---

## 15 与已有知识连接

- **BindCraft（2025）**：本文是 BindCraft 的直接扩展，继承了其 AlphaFold2 反向传播幻觉的核心机制。BindCraft 是当前 de novo binder 设计的 SOTA 工具之一，本文在此基础上增加了 partial 设计模式。
- **RFdiffusion（2023）**：本文摘要中提到的扩散模型代表。RFdiffusion 基于 RoseTTAFold 扩散框架，计算效率高于幻觉方法。本文的「partial diffusion」思路与 RFdiffusion 的 motif scaffolding 功能有概念上的重叠，但实现机制不同（扩散 vs 反向传播）。
- **AlphaFold2-Multimer（2021/2022）**：本文的核心引擎。AlphaFold2-Multimer 的复合物结构预测能力是 binder 设计的基础。
- **ProteinMPNN（2022）**：NudgeMPNN 的基础。ProteinMPNN 是广泛使用的序列设计工具，本文通过修改其解码机制引入偏置控制。
- **Protein hallucination 早期工作（2021-2022）**：如 Anishchenko et al. 的 trRosetta 幻觉、Wang et al. 的 AF2 幻觉等，本文属于这一谱系的延续。
- **BoltzGen（2025）**：摘要中提到的另一扩散模型工具，与 RFdiffusion 同属扩散类方法。
- **[Analysis] 候选连接**：本文的「partial」策略与蛋白质工程中的「consensus design」和「scaffold-based design」有概念上的相似性，但本文将其系统化到 AI 框架中。此外，NudgeMPNN 的偏置机制与「conditional generation」和「controlled generation」在 NLP 中的思路有类比性。

---

## 16 研究想法

**Agent 生成的研究候选**

### 候选 1：PartialCraft 在抗体 CDR 设计中的应用
- **来源局限/观察**：本文展示了 PartialCraft 在通用蛋白 binder 上的能力，但未专门针对抗体 CDR（互补决定区）设计进行优化。抗体 CDR 设计是治疗性抗体开发的核心环节。
- **核心假设**：PartialCraft 的「partial」策略（固定框架区，优化 CDR 区）可以比现有抗体设计工具（如 ABlooper、IgDesign）产生更高成功率的 CDR 设计。
- **初步方法**：将 PartialCraft 应用于多个已知抗体-抗原复合物，固定框架区，对 CDR-H3 等可变区域进行幻觉优化；对比现有抗体设计工具的成功率。
- **验证方式**：计算层面比较设计成功率、预测结合置信度；如有条件，进行表面等离子共振（SPR）实验验证。
- **可能的失败模式**：CDR 环的构象灵活性可能超出 AlphaFold2 的预测能力；框架区与 CDR 的协同效应可能被「partial」策略忽略。
- **创新状态**：unverified

### 候选 2：NudgePMNN 偏置机制的系统性评估
- **来源局限/观察**：摘要仅提及 NudgeMPNN 支持偏置引导，但未提供偏置类型、强度与设计结果之间的定量关系。
- **核心假设**：不同类型的偏置（疏水性、电荷、芳香性、氢键倾向）对设计产物的可溶性、稳定性和结合亲和力有不同的影响，且存在最优偏置强度。
- **初步方法**：在固定 scaffold 上，系统扫描不同偏置类型和强度，测量设计产物的预测稳定性（如 AlphaFold2 pLDDT）、可溶性（如预测疏水性）和结合亲和力（如预测结合能）。
- **验证方式**：计算指标 + 少量实验验证（如表达量、热稳定性测定）。
- **可能的失败模式**：偏置可能过度限制序列多样性，导致设计空间坍缩；不同靶标可能需要不同的最优偏置。
- **创新状态**：unverified

### 候选 3：随机过滤器对设计 pipeline 可重复性的影响
- **来源局限/观察**：作者发现非确定性过滤器会随机接受/丢弃 binder，但未提出替代方案。
- **核心假设**：将随机过滤器替换为确定性过滤器（如基于固定阈值的排序选择）可以提高设计 pipeline 的可重复性，而不显著降低设计质量。
- **初步方法**：在相同输入下多次运行 PartialCraft pipeline，分别使用随机过滤器和确定性过滤器，比较输出集合的变异系数和平均设计质量。
- **验证方式**：计算层面比较多次运行的输出一致性。
- **可能的失败模式**：确定性过滤器可能过于保守，丢失随机过滤器偶然发现的优秀设计。
- **创新状态**：unverified

### 候选 4：PartialCraft 与 MD 模拟的级联设计
- **来源局限/观察**：PartialCraft 基于 AlphaFold2 静态结构预测，未考虑 binder-靶标复合物的动态构象。MD 模拟可以补充动态信息。
- **核心假设**：将 PartialCraft 设计的候选 binder 进行 MD 模拟筛选，可以显著提高实验验证成功率。
- **初步方法**：对 PartialCraft 输出的 top-N 候选进行短时 MD 模拟（如 100 ns），基于结合自由能（MM-PBSA）或复合物稳定性（RMSD、接触面积）进行二次筛选。
- **验证方式**：计算层面比较 MD 筛选前后的设计成功率；如有条件，进行实验验证。
- **可能的失败模式**：MD 模拟计算成本高，可能抵消 PartialCraft 的效率优势；AlphaFold2 预测结构可能不适合直接作为 MD 起始构象。
- **创新状态**：unverified

### 候选 5：PartialCraft 在蛋白-肽相互作用设计中的扩展
- **来源局限/观察**：摘要提到 PartialCraft 支持「motif scaffolding around a peptide」，但未详细说明肽段长度、修饰（如磷酸化）等场景的适用性。
- **核心假设**：PartialCraft 可以设计针对线性表位肽的蛋白 binder，且对肽段修饰（如磷酸化、甲基化）具有鲁棒性。
- **初步方法**：选择多个已知蛋白-肽相互作用体系，使用 PartialCraft 设计新的 binder，评估设计成功率与肽段长度、修饰状态的关系。
- **验证方式**：计算层面 + 少量实验验证（如 pull-down、荧光偏振）。
- **可能的失败模式**：短肽段的构象熵高，AlphaFold2 可能难以准确预测结合构象；修饰基团可能超出 AlphaFold2 的训练分布。
- **创新状态**：unverified