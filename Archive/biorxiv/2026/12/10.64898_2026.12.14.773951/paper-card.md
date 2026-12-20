## 01 基本信息

- **标题**：De novo design of high-affinity miniproteins that inhibit α-synuclein fibril formation
- **作者与单位**：Bachas S; Tran VQ; Werner S; Collins KM; Kunka A; Sangkhapreecha P; Calman I; Lawton A; Nelliat A; Benjamin D; Lakomek N; Buell AK; Hoyer W; Shaykhalishahi H（作者单位未在摘要中提供；部分作者为 Onava, Inc. 和 Immuto Scientific 员工）
- **期刊/预印本平台**：bioRxiv（预印本）
- **年份**：2026
- **论文类型**：预印本（研究论文）
- **领域**：蛋白质设计 × 蛋白质聚集调控（α-synuclein 淀粉样纤维化）
- **关键词**：de novo protein design, miniprotein, α-synuclein, amyloid inhibition, β-strand augmentation, generative design, phage display, cell-free expression
- **DOI/arXiv 号**：10.64898/2026.12.14.773951
- **代码**：未提供
- **数据**：未提供（原始数据未在摘要中说明）
- **阅读日期**：2026-12-16（预印本发布日期）
- **该文在课题方向中的位置**：本文属于「蛋白质结构相关计算研究 × AI/深度学习」中的 **de novo 蛋白设计** 子方向，具体为：以构象模板（β-hairpin）为约束、结合生成式蛋白设计与实验筛选（cell-free expression、BLI、phage display）来设计针对 ** intrinsically disordered protein (IDP)** 的高亲和力 miniprotein 抑制剂。该工作将设计靶点从有序蛋白界面拓展到无序蛋白的局部构象态，属于「构象采样/构象生成」与「序列设计」的交叉应用。

---

## 02 一句话总结

本文以 α-synuclein 的 AS69 结合 β-hairpin 核心为构象模板，采用 β-strand augmentation 设计原则，结合生成式蛋白设计、cell-free 表达、BLI 和 phage display 筛选，获得 KD 为 60.1 nM（BLI）的 miniprotein BB-6，该蛋白在亚化学计量浓度下抑制 αSyn 自发聚集、在等摩尔浓度下将种子生长降低 >90%，证明基于生物学构象模板的 de novo 设计可调控 IDP 的淀粉样组装。

---

## 03 研究问题

- **具体问题**：能否通过 de novo 蛋白设计，生成针对 intrinsically disordered protein（IDP）α-synuclein 的高亲和力、热稳定 miniprotein，并有效抑制其淀粉样纤维化？
- **为什么重要**：αSyn 的病理性聚集与帕金森病及 synucleinopathies 相关；IDP 缺乏稳定三维结构，传统基于刚性界面的设计方法难以适用，因此缺乏可编程的分子识别工具来调控其聚集。
- **现有方法为何不足**：IDP 无明确结合口袋或刚性界面，常规 docking 和结构-based 设计难以定义结合位点；已有抑制剂多为抗体或肽段，存在亲和力、特异性、热稳定性或可开发性（developability）问题。
- **精确研究问题（Can ... ?）**：Can a biologically informed conformational template (the AS69-bound β-hairpin core) combined with generative protein design and experimental screening yield high-affinity, thermally robust miniproteins that inhibit αSyn fibril formation at substoichiometric concentrations?

---

## 04 背景与发展脉络

> 注：以下脉络基于本文摘要的叙述框架，未做外部文献核验，标记为「仅本文框架」。

| 阶段 | 代表性方法 | 优点 | 局限 | 本文位置 |
|------|-----------|------|------|---------|
| 1. 抗体/肽段抑制 αSyn 聚集 | 单抗、纳米抗体、肽段 | 可识别线性或构象表位 | 亲和力/特异性有限，热稳定性差，开发成本高 | 本文用 miniprotein 替代抗体/肽段 |
| 2. 基于结构的 de novo 蛋白设计 | Rosetta、深度学习生成模型 | 可编程识别有序蛋白界面 | 对 IDP 无稳定结构，难以定义结合界面 | 本文引入 β-hairpin 构象模板 |
| 3. 构象模板设计 | 以结合态构象为模板设计 binder | 可稳定局部构象态 | 模板选择依赖生物学先验 | 本文用 AS69 结合的 β-hairpin 核心 |
| 4. 生成式设计 + 实验筛选 | generative model + cell-free + BLI + phage display | 扩大序列/结构空间，快速实验验证 | 需要多轮筛选，计算-实验闭环成本高 | 本文的核心方法组合 |

---

## 05 核心痛点

| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|------|------|----------------|---------|
| IDP 缺乏可设计的结合界面 | αSyn 无稳定三维结构，传统结构-based 设计难以定义结合位点 | IDP 在溶液中呈构象系综，缺乏刚性口袋 | Abstract: "intrinsically disordered proteins (IDPs) remain challenging targets because they lack well-defined structural interfaces" |
| 现有抑制剂可开发性差 | 抗体/肽段亲和力、热稳定性、特异性不足 | 未在摘要中详细解释 | Abstract: 本文设计目标为 "high-affinity, thermally robust miniproteins"，暗示现有工具不足 |
| 设计成功率低 | 24 个初始设计仅 1 个（BB-6）达到 nM 级亲和力 | 生成式设计初始命中率有限，需实验筛选 | Abstract: "identified BB-6 ... from an initial panel of 24 designs" |
| 验证靶向正确性困难 | 需多种正交方法确认结合区域 | 单一方法（如 BLI）不足以证明结合位点特异性 | Abstract: 使用 FIDA、NMR、chemical footprinting、CD 多重验证 |

---

## 06 核心思想

### 1) 表面方法
- 以 αSyn 的 AS69 结合 β-hairpin 核心为模板，采用 **β-strand augmentation** 设计原则
- 结合 **生成式蛋白设计**（generative protein design）生成候选 miniprotein
- 通过 **cell-free expression + BLI** 快速筛选初始 panel（24 个设计）
- 通过 **phage display** 筛选 1,000 个计算设计的 miniprotein，扩展序列与结构多样性
- 对筛选出的 binder 进行 **Fc 融合**，获得表观个位数 nM 亲和力
- 用 **NMR、chemical footprinting、CD** 验证结合区域与构象变化

### 2) 核心洞察
- **生物学信息可作为设计模板**：AS69 结合的 β-hairpin 核心代表 αSyn 的一种可靶向的局部构象态，即使全长蛋白为 IDP，其局部构象仍可被稳定化。
- **β-strand augmentation 是靶向 IDP 的有效策略**：通过补充 β-strand 来稳定目标构象，不依赖完整三维界面。
- **计算-实验闭环可弥补生成式设计的初始命中率低**：24 个设计中筛出 1 个 nM binder，phage display 进一步扩展多样性。

### 3) 可能的普适教训 [Analysis]
- 对 IDP 靶点，**构象模板 + 局部相互作用（如 β-strand augmentation）** 比全局结构匹配更可行。
- 生成式设计 + 快速实验筛选（cell-free + BLI）可显著缩短设计-验证周期。
- 多正交验证（NMR、footprinting、CD）是确认「设计确实靶向预期区域」的必要条件，尤其对 IDP 靶点。

---

## 07 方法总览

- **输入**：αSyn 的 AS69 结合 β-hairpin 核心结构（模板）；αSyn 全长序列
- **输出**：高亲和力 miniprotein（BB-6、HS-31 等），KD 达 nM 级，可抑制 αSyn 纤维化
- **模块**：
  1. 模板选择：AS69 结合的 β-hairpin 核心
  2. 设计原则：β-strand augmentation
  3. 生成式设计：生成候选 miniprotein 序列
  4. 快速筛选：cell-free expression + BLI（初始 24 个设计）
  5. 多样性扩展：phage display 筛选 1,000 个计算设计
  6. 亲和力优化：Fc 融合
  7. 验证：FIDA、NMR、chemical footprinting、CD
- **训练**：未提供（生成式模型的训练细节未在摘要中说明）
- **工具**：BLI、FIDA、phage display、NMR、CD、chemical footprinting
- **反馈回路**：计算设计 → cell-free 表达 → BLI 亲和力测定 → 命中序列进入 phage display 扩展 → 最终候选验证
- **假设**：AS69 结合的 β-hairpin 核心是 αSyn 聚集途径中的关键构象态，稳定该构象可抑制纤维化

**文字流程**：
1. 从 αSyn 的 AS69 结合复合物中提取 β-hairpin 核心作为模板
2. 基于 β-strand augmentation 原则，用生成式模型设计 miniprotein 序列
3. 通过 cell-free expression 快速合成 24 个设计，用 BLI 测定对全长 αSyn 的亲和力
4. 命中序列（如 BB-6）进入后续验证；同时用 phage display 筛选 1,000 个计算设计以扩展多样性
5. 对筛选出的 binder 进行 Fc 融合，测定表观亲和力
6. 用 FIDA 独立验证溶液中的结合；用 NMR 和 chemical footprinting 确认结合区域；用 CD 检测结合诱导的二级结构变化
7. 在自发聚集和种子生长实验中验证抑制功能

---

## 08 核心模块拆解

| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|------|------|---------|---------|---------|----------------------|
| AS69 结合 β-hairpin 模板 | 提供可靶向的构象参考 | IDP 无全局结构，需局部构象锚点 | 输入：AS69-αSyn 复合物结构；输出：β-hairpin 核心片段 | Abstract: "the AS69-bound β-hairpin core as a biologically informed template" | 预期影响：移除后设计缺乏构象导向，命中率可能显著下降 [预期效应] |
| β-strand augmentation 设计原则 | 通过补充 β-strand 稳定目标构象 | 不依赖完整三维界面，适合 IDP | 输入：模板结构；输出：设计规则 | Abstract: "we use β-strand augmentation as a design principle" | 预期影响：移除后设计策略失去物理化学基础 [预期效应] |
| 生成式蛋白设计 | 生成候选序列 | 扩大序列空间，超越手工设计 | 输入：模板+设计规则；输出：候选 miniprotein 序列 | Abstract: "Combining generative protein design with rapid cell-free expression" | 预期影响：移除后候选多样性受限 [预期效应] |
| Cell-free expression + BLI | 快速合成并测定亲和力 | 缩短设计-验证周期 | 输入：DNA 模板；输出：KD 值 | Abstract: "rapid cell-free expression and biolayer interferometry (BLI)" | 实测：24 个设计中筛出 BB-6（KD 60.1 nM） |
| Phage display 筛选 | 扩展序列与结构多样性 | 初始设计命中率有限，需更大库 | 输入：1,000 个计算设计；输出：扩展的 binder panel | Abstract: "phage-display screening of 1,000 computationally designed miniproteins" | 预期影响：移除后 binder 多样性受限 [预期效应] |
| Fc 融合 | 提高表观亲和力/可开发性 | 二价结合增强 avidity | 输入：binder 序列；输出：Fc 融合蛋白 | Abstract: "Selected fragment crystallizable (Fc) fusions exhibited apparent single-digit nanomolar binding affinities" | 实测：表观亲和力提升至个位数 nM |
| 正交验证（FIDA、NMR、footprinting、CD） | 确认结合区域与构象变化 | 单一方法不足以证明靶向正确性 | 输入：binder-αSyn 复合物；输出：结合位点、构象数据 | Abstract: "Chemical protein footprinting and residue-resolved NMR ... CD revealed binding-associated gains in ordered secondary structure" | 预期影响：移除后无法确认设计确实靶向预期区域 [预期效应] |

---

## 09 关键公式符号

不适用。摘要中未提供任何数学公式或定量模型。所有定量结果以 KD 值（60.1 nM、31 nM）和抑制百分比（>90%）形式给出，未提供拟合方程或统计模型。

---

## 10 实验设计与证据链

### 数据集/群体、规模、指标、基线、预算、骨干/仪器、oracle 输入、评测协议

- **数据集**：αSyn 全长蛋白（野生型及突变体 A53T、E46K）
- **设计规模**：初始 24 个设计（generative design）；后续 1,000 个计算设计（phage display）
- **指标**：KD（BLI、FIDA）、表观 KD（Fc 融合）、热稳定性（Tm）、抑制效率（自发聚集、种子生长）
- **基线**：未明确说明（未提供）
- **仪器**：BLI（biolayer interferometry）、FIDA（flow-induced dispersion analysis）、NMR、CD、phage display
- **oracle 输入**：AS69 结合的 β-hairpin 核心结构
- **评测协议**：自发聚集抑制实验、种子生长抑制实验、突变体交叉结合实验

### 实验列表

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|------|-------------|-----------|------|-----------|----------------|------|
| 初始 24 设计 BLI 筛选 | 生成式设计能否产生 αSyn binder | 24 个设计 vs. 无对照 | BB-6 KD = 60.1 nM | 生成式设计可产生 nM 级 binder | 未说明其他 23 个设计的亲和力范围 | Abstract |
| FIDA 独立验证 | BB-6 在溶液中结合全长 αSyn | FIDA vs. BLI | 表观 KD = 31 nM | 两种正交方法均支持结合 | 两种方法 KD 差异（60 vs 31 nM）未解释 | Abstract |
| Phage display 筛选 1,000 设计 | 扩大序列多样性能否获得更多/更好 binder | 1,000 设计 vs. 初始 24 设计 | 获得扩展 binder panel | 计算+展示筛选可扩展 binder 空间 | 未提供具体命中率 | Abstract |
| Fc 融合亲和力 | 二价融合能否提高表观亲和力 | Fc 融合 vs. 单体 | 表观个位数 nM KD | 二价融合增强 avidity | 未提供具体 KD 数值 | Abstract |
| 突变体交叉结合（A53T、E46K） | binder 是否识别疾病相关突变体 | 突变体 vs. WT | BB-6 和 HS-31 保留 nM 结合 | binder 对常见突变体有交叉反应性 | 未提供具体 KD 数值 | Abstract |
| CD 二级结构检测 | 结合是否诱导有序结构 | 结合 vs. 未结合 | 结合相关有序二级结构增加 | binder 稳定 αSyn 局部构象 | 未提供具体残基分辨率 | Abstract |
| 自发聚集抑制 | binder 能否抑制 αSyn 纤维化 | 有/无 binder，亚化学计量 | 亚化学计量浓度下抑制自发聚集 | binder 具有催化/亚化学计量抑制活性 | 未提供具体 IC50 或抑制百分比 | Abstract |
| 种子生长抑制 | binder 能否抑制 elongation | 有/无 binder，等摩尔 | 等摩尔浓度下种子生长减少 >90% | binder 有效抑制 elongation 主导的聚集 | 未提供具体实验条件 | Abstract |
| BVP ELISA 非特异性结合 | binder 是否具有低非特异性结合 | His-tagged vs. Fc 融合 | 低非特异性结合 | binder 具有良好 developability | 未提供具体数值 | Abstract |
| 热稳定性（Tm） | binder 是否热稳定 | HS-31 vs. BB-6 | HS-31 Tm = 76 °C；BB-6 在 90 °C 未完全解折叠 | 两者均具有高热稳定性 | 未提供 BB-6 精确 Tm | Abstract |

---

## 11 结论正确解读

- **任务范围**：本文仅证明 miniprotein 可结合 αSyn 并抑制其体外聚集；未涉及细胞实验、动物模型或体内疗效。
- **oracle/真值输入**：设计依赖 AS69 结合的 β-hairpin 核心结构作为模板；该结构来自 AS69 抗体结合态，可能不代表 αSyn 在无抗体条件下的天然构象系综。
- **端到端状态**：从计算设计到功能验证的完整流程已建立，但未报告晶体结构或冷冻电镜结构来原子级验证 binder-αSyn 复合物。
- **算力成本**：未提供。
- **历史数据依赖**：设计模板来自已有 AS69 结合数据；生成式模型的训练数据未说明。
- **模型依赖**：生成式蛋白设计模型的具体架构、训练集、版本未在摘要中说明。
- **最难情形**：未测试 αSyn 在脂质膜存在、细胞环境或高浓度下的抑制效果；未测试其他 synuclein 家族成员（β-、γ-synuclein）的交叉反应。
- **不确定性**：BLI 与 FIDA 的 KD 值存在约 2 倍差异（60.1 vs 31 nM），未解释；亚化学计量抑制的机制（是否催化性、是否通过构象稳定）未阐明。
- **群体/领域边界**：结论仅适用于 αSyn 的体外聚集体系；对帕金森病治疗的有效性完全未涉及。

**有边界的复述**：本文证明，以 AS69 结合的 β-hairpin 核心为模板，结合生成式设计与实验筛选，可获得在体外以亚化学计量浓度抑制 αSyn 自发聚集、以等摩尔浓度抑制种子生长的 nM 级亲和力 miniprotein；该策略对 IDP 靶点具有可行性，但体内有效性和机制细节尚未建立。

---

## 12 作者自认局限

在提供的摘要材料中，未发现作者明确承认的局限。作者未在 Abstract 中列出 Limitations 或 Future Directions。

**作者提及的相关约束**（非正式局限）：
- 初始设计 panel 仅 24 个，命中率有限（仅 BB-6 达到 nM 级），暗示生成式设计初始命中率不高。
- 需要多轮实验筛选（cell-free + BLI + phage display）才能获得足够 binder 多样性，说明计算设计本身不足以直接产出高亲和力 binder。
- 抑制实验仅在体外进行，未涉及体内验证。

---

## 13 批判性分析

| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|----------------|-------------------|---------|---------|------|
| 设计模板来自 AS69 结合态 β-hairpin | AS69 结合可能诱导 αSyn 采取非天然构象；该构象在无抗体时可能仅占系综的一小部分 | 若模板构象不代表天然聚集途径中的关键中间态，binder 的抑制机制可能并非通过稳定该构象 | 在无 AS69 条件下用 NMR 或 MD 模拟比较 αSyn 的构象系综与模板构象的相似性 | Abstract: "the AS69-bound β-hairpin core as a biologically informed template" |
| BLI 与 FIDA 的 KD 差异（60.1 vs 31 nM）未解释 | 可能反映不同方法对结合动力学/质量转移的敏感性差异，或存在非特异性结合组分 | KD 差异影响对 binder 亲和力的准确评估 | 使用表面等离子共振（SPR）或等温滴定量热（ITC）作为第三种正交方法 | Abstract: "KD of 60.1 nM ... apparent KD of 31 nM" |
| 亚化学计量抑制的机制未阐明 | 可能通过"催化"方式（如构象捕获、off-pathway 封存）或通过低聚物/纤维表面的多价结合 | 机制决定 binder 的通用性和可迁移性 | 进行时间分辨聚集实验、透射电镜（TEM）或原子力显微镜（AFM）监测聚集中间体 | Abstract: "inhibited spontaneous aggregation at substoichiometric concentrations" |
| 未报告 binder 的原子级结构 | 缺乏复合物晶体结构或冷冻电镜结构，无法确认 β-strand augmentation 的精确几何关系 | 结构信息是验证设计原则正确性的金标准 | 解析 BB-6-αSyn 复合物结构（X-ray、cryo-EM 或 NMR） | Abstract 未提及结构解析 |
| 未报告生成式模型的具体方法 | 无法评估计算方法的可复现性和可迁移性 | 对希望采用类似方法的课题组，模型细节至关重要 | 查阅全文 Methods 部分 | Abstract 未提供模型细节 |
| 未报告 binder 对 αSyn 生理功能的影响 | 即使抑制聚集，binder 可能干扰 αSyn 的正常突触囊泡功能 | 治疗安全性需要评估 | 在神经元或突触囊泡模型中测试 binder 对 αSyn 功能的影响 | Abstract 未涉及功能实验 |

---

## 14 学到什么

**Agent 提炼的知识候选**

| 知识候选 | 描述 | 可迁移方向（本课题） |
|---------|------|-------------------|
| **构象模板策略** | 对 IDP 靶点，不追求全局结构匹配，而是以「结合态局部构象」为模板进行设计 | 可迁移到其他 IDP 靶点（如 Tau、TDP-43、FUS）的 binder 设计；也可用于设计针对无序区域-有序蛋白界面的分子 |
| **β-strand augmentation 设计原则** | 通过补充 β-strand 稳定目标构象，不依赖完整三维界面 | 可迁移到设计针对 β-sheet 富集中间态（如淀粉样寡聚体）的抑制剂；也可用于设计「构象传感器」 |
| **计算-实验闭环流程** | 生成式设计 → cell-free 快速表达 → BLI 初筛 → phage display 扩展 → 正交验证 | 可迁移到任何 de novo binder 设计项目；cell-free + BLI 可显著缩短设计-验证周期 |
| **多正交验证策略** | 对 IDP 靶点，使用 FIDA、NMR、chemical footprinting、CD 多重验证结合区域 | 可迁移到所有 IDP 相关设计项目；单一亲和力数据不足以证明靶向正确性 |
| **Fc 融合增强 avidity** | 二价融合可将表观亲和力提升至个位数 nM | 可迁移到低亲和力 binder 的亲和力优化；也可用于设计二价或多价抑制剂 |
| **亚化学计量抑制** | 在亚化学计量浓度下抑制自发聚集，暗示非 1:1 化学计量机制 | 对设计高效抑制剂有参考价值；可探索「构象捕获」或「off-pathway 封存」机制 |
| **突变体交叉反应性** | binder 对 A53T、E46K 突变体保留 nM 结合 | 对设计针对疾病突变体的广谱抑制剂有参考价值；提示设计时应考虑序列保守性 |

---

## 15 与已有知识连接

- **α-synuclein 聚集机制**：αSyn 的聚集涉及单体 → 寡聚体 → 原纤维 → 成熟纤维的途径，其中 β-hairpin 富集中间态被认为是关键毒性物种。本文的 AS69 结合 β-hairpin 模板与此类中间态相关（需外部文献核验，如 Fusco et al., Nat Commun 2014 等）。
- **β-strand augmentation 在淀粉样抑制中的应用**：已有研究利用 β-sheet 互补策略设计肽段或蛋白抑制淀粉样聚集（如 β-sheet breaker peptides）；本文将这一原则扩展到 de novo miniprotein 设计。
- **生成式蛋白设计**：与 RFdiffusion、Chroma、ProteinMPNN 等生成式设计工具的工作流程一致（本文未指定具体模型，需查阅全文）。
- **IDP 靶向设计**：与针对无序蛋白的 binder 设计工作（如针对 p53 N 端、c-Myc 等）形成对比；本文强调「构象模板」而非「全局结构匹配」。
- **噬菌体展示在蛋白设计中的应用**：与 Baker 实验室等团队的 binder 设计流程（计算设计 + 酵母/噬菌体展示）一致。
- **与 AlphaFold 的关系**：本文未提及 AlphaFold；但 AlphaFold 对 IDP 的预测置信度低，本文的「构象模板 + 实验验证」策略可视为对 AlphaFold 在 IDP 靶点上局限性的补充方案 [Analysis]。

---

## 16 研究想法

**Agent 生成的研究候选**

| 候选 | 名称 | 来源局限/观察 | 核心假设 | 相对本文的增量 | 初步方法 | 验证方式 | 可能的失败模式 | 创新状态 |
|------|------|--------------|---------|--------------|---------|---------|---------------|---------|
| 1 | **构象系综感知的 IDP binder 设计** | 本文以单一 AS69 结合构象为模板，未考虑 αSyn 的构象系综 | 以 MD 模拟或 NMR 衍生的 αSyn 构象系综为模板集合，可提高 binder 对天然构象的亲和力 | 从单模板扩展到多模板/系综设计 | 用 MD 或增强采样生成 αSyn 构象系综；对每个构象聚类，分别设计 binder；用 cell-free + BLI 筛选 | 比较系综设计 vs 单模板设计的命中率和 KD | 构象系综中多数构象不可成药，设计失败率高 | unverified |
| 2 | **亚化学计量抑制机制的结构解析** | 本文未阐明亚化学计量抑制的分子机制 | 亚化学计量抑制通过「构象捕获 + off-pathway 封存」实现，而非简单 1:1 结合 | 从功能验证推进到机制解析 | 用 cryo-EM 或 NMR 解析 BB-6-αSyn 复合物；用 MD 模拟研究 binder 对 αSyn 聚集自由能面的影响 | 结构解析 + 突变实验验证关键残基 | 复合物构象异质，难以获得高分辨结构 | unverified |
| 3 | **可编程的 IDP 构象稳定器库** | 本文仅针对 αSyn 的 β-hairpin 模板 | 类似策略可推广到其他 IDP 的局部构象稳定，形成通用平台 | 从单一靶点扩展到通用方法 | 选择多个 IDP（Tau、TDP-43、FUS），提取其已知结合态构象模板，用相同流程设计 binder | 对每个靶点测试 binder 的亲和力和聚集抑制活性 | 不同 IDP 的构象模板质量差异大，部分靶点可能无合适模板 | unverified |
| 4 | **生成式模型与 β-strand augmentation 的显式耦合** | 本文未说明生成式模型如何编码 β-strand augmentation 约束 | 在生成式模型中显式编码 β-strand 配对约束，可提高设计命中率 | 从隐式学习到显式约束 | 修改生成式模型（如 RFdiffusion 或自定义扩散模型）的约束条件，加入 β-strand 配对评分项 | 比较显式约束 vs 无约束设计的命中率和亲和力 | 显式约束可能过度限制序列多样性，降低可设计性 | unverified |
| 5 | **双靶点双特异性 miniprotein** | 本文 binder 仅靶向 αSyn 单体 | 设计同时靶向 αSyn 单体和纤维末端（elongation 位点）的双特异性 miniprotein，可同时抑制起始和 elongation | 从单靶点到双靶点 | 将单体 binder 与纤维末端结合模块融合；用 BLI 和种子生长实验验证 | 比较双特异性 vs 单靶点 binder 的抑制效率 | 双特异性设计可能引入非特异性结合，降低特异性 | unverified |
| 6 | **binder 对 αSyn 生理功能的影响评估** | 本文未涉及 αSyn 的正常突触囊泡功能 | binder 结合 αSyn 单体可能干扰其膜结合或囊泡运输功能 | 从体外聚集抑制推进到功能安全性 | 在脂质体结合实验、突触囊泡模型或神经元培养中测试 binder 的影响 | 检测 binder 对 αSyn 膜结合、囊泡摄取和释放的影响 | binder 可能严重干扰 αSyn 正常功能，限制治疗应用 | unverified |
| 7 | **计算-实验闭环的自动化** | 本文流程涉及多轮人工干预（cell-free、BLI、phage display） | 将生成式设计、cell-free 表达、BLI 检测整合为自动化闭环，可显著提高设计-验证通量 | 从半自动到全自动 | 建立自动化液体处理工作站 + 集成 BLI 检测；用主动学习策略选择下一轮设计 | 比较自动化闭环 vs 人工流程的周期和命中率 | 自动化系统集成难度高，初始投入大 | unverified |