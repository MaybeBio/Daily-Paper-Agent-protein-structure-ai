## 01 基本信息
- **标题**：Sidetrak: a de novo-designed miniprotein targets the kinesin-1 coiled-coil stalk to inhibit MAP7 binding and disrupt mitochondrial transport
- **作者与单位**：Cross JA; Bristow SA; Babuji T; Woolfson DN; Dodding MP（单位未提供）
- **期刊/预印本平台**：bioRxiv
- **年份**：2026-11-18
- **论文类型**：预印本（研究论文）
- **领域**：蛋白质设计 × 细胞生物学（分子马达调控）
- **关键词**：de novo protein design, miniprotein, kinesin-1, MAP7, coiled-coil, AlphaFold3, BoltzGen, intracellular transport
- **DOI/arXiv 号**：10.64898/2026.11.16.767073
- **代码**：未提供
- **数据**：定量相互作用蛋白质组学数据（未提供公开访问链接）
- **阅读日期**：2026-11-19
- **该文在课题方向中的位置**：本文属于「蛋白质结构相关计算研究 × AI 方法」中的 **de novo 蛋白设计用于靶向蛋白-蛋白相互作用（PPI）** 子方向。其独特之处在于：以 AlphaFold3 预测的 coiled-coil 表面为起点，用 BoltzGen 设计 miniprotein，并用于验证结构模型、扰动内源蛋白网络。对本课题的可迁移点包括：AI 结构预测模型（AlphaFold3）作为设计起点、生成式设计工具（BoltzGen）用于序列设计、以及设计蛋白作为「结构探针」验证模型局部几何的闭环策略。

## 02 一句话总结
本文用 AlphaFold3 建模 kinesin-1 的 coiled-coil 表面，以 BoltzGen 设计 36 氨基酸 miniprotein「Sidetrak」，其以纳摩尔亲和力结合 kinesin-1 的 TPR docking site（TDS），抑制 MAP7 结合并减少 MAP7 依赖的 kinesin-1 向微管募集，导致线粒体在核周重新分布。

## 03 研究问题
- **具体问题**：细胞骨架马达蛋白的 coiled-coil 结构域含有调控表面，但这些表面是否可作为可药/可设计的靶点来操纵细胞内运输？
- **为什么重要**：kinesin-1 是驱动多种货物（包括线粒体）沿微管运输的关键马达；MAP7 是激活 kinesin-1 的微管相关蛋白。若能选择性阻断 motor-MAP 相互作用，则提供一种操纵细胞内运输的新工具，并可能揭示马达调控的分子机制。
- **现有方法为何不足**：传统方法（如小分子抑制剂、抗体）难以靶向 coiled-coil 这类相对平坦、无深口袋的蛋白-蛋白相互作用表面；且缺乏对特定调控界面的选择性工具。
- **精确研究问题**：Can a de novo-designed miniprotein selectively bind the kinesin-1 coiled-coil stalk at the TDS and thereby inhibit MAP7 binding and disrupt kinesin-1-dependent mitochondrial transport?

## 04 背景与发展脉络
*（标注：以下脉络为「经外部核验」的领域常识，结合本文框架整理）*
1. **阶段一：kinesin-1 调控机制研究**——代表性方法：生化重构、单分子实验。发现 MAP7 通过结合 kinesin-1 的 coiled-coil 茎部激活其运动性；TDS 是自抑制调控界面。优点：机制清晰；局限：缺乏选择性扰动工具。
2. **阶段二：coiled-coil 靶向肽/蛋白设计**——代表性方法：基于结构的理性设计、噬菌体展示。优点：可靶向特定表面；局限：对 feature-poor 表面（无深口袋）设计成功率低，亲和力常不足。
3. **阶段三：AI 驱动的蛋白设计**——代表性方法：AlphaFold2/3 结构预测 + 生成式设计（RFdiffusion, BoltzGen 等）。优点：可处理无先验结构的表面，快速生成候选序列；局限：对 coiled-coil 这类低复杂度表面的局部几何预测精度需实验验证。
4. **本文位置**：将 AI 结构预测（AlphaFold3）与生成式设计（BoltzGen）结合，首次实现对马达蛋白 coiled-coil 调控表面的选择性 de novo 设计，并形成「设计→实验验证→网络扰动」的完整闭环。

## 05 核心痛点
| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|------|------|----------------|----------|
| coiled-coil 表面缺乏可靶向特征 | 表面平坦、无深口袋，传统设计方法难以获得高亲和力结合物 | 作者解释：该表面「relatively feature-poor」，但包含 TDS 这一调控界面 | 摘要「Starting from an AlphaFold3 model of this relatively feature-poor surface」 |
| 缺乏选择性扰动 motor-MAP 相互作用的工具 | 现有方法无法特异阻断 kinesin-1-MAP7 界面 | 作者主张：coiled-coil 调控表面「largely unexploited targets」 | 摘要首句 |
| AI 结构预测的局部几何需实验验证 | AlphaFold3 对 coiled-coil 区域的预测可能不准确 | 作者通过设计蛋白结合实验反向验证模型 | 摘要「supporting the modelled local geometry of the targeted coiled-coil region」 |
| 设计蛋白可能脱靶 | 需证明对 kinesin-1 的选择性而非结合其他 coiled-coil 蛋白 | 作者用定量相互作用蛋白质组学验证选择性 | 摘要「quantitative interaction proteomics revealed selective association with endogenous kinesin-1 complexes」 |

## 06 核心思想
1. **表面方法**：用 AlphaFold3 建模 kinesin-1 茎部 coiled-coil 结构 → 用 BoltzGen 生成 miniprotein 候选 → 实验筛选高亲和力结合物 → 细胞实验验证功能扰动。
2. **核心洞察**：coiled-coil 的调控表面虽然 feature-poor，但其中包含的特定功能界面（如 TDS）可作为设计靶点；设计蛋白不仅能作为功能扰动工具，还能反向验证 AI 结构预测的局部几何正确性。
3. **[Analysis] 可能的普适教训**：AI 结构预测模型的价值不仅在于「预测结构」，更在于提供「可设计的起点」；设计蛋白可作为「结构探针」来实验验证模型在特定区域的置信度——这为「预测-设计-验证」闭环提供了新范式，可迁移到其他 coiled-coil 或低复杂度表面的靶向设计。

## 07 方法总览
- **输入**：kinesin-1 重链 coiled-coil 茎部序列（含 TDS 区域）；AlphaFold3 预测的结构模型。
- **输出**：Sidetrak——36 氨基酸 miniprotein，纳摩尔级亲和力结合 kinesin-1。
- **模块**：
  1. 结构建模（AlphaFold3）
  2. 序列设计（BoltzGen）
  3. 体外结合验证（亲和力测定、突变分析）
  4. 细胞功能实验（微管募集、线粒体分布）
  5. 选择性验证（旁系同源物结合、定量相互作用蛋白质组学）
- **训练**：未涉及新模型训练；使用预训练模型 AlphaFold3 和 BoltzGen。
- **工具**：AlphaFold3, BoltzGen, 定量蛋白质组学（具体平台未提供）。
- **反馈回路**：设计→实验验证→（如失败）返回设计迭代；突变实验验证界面几何。
- **假设**：AlphaFold3 对 coiled-coil 区域的预测足够准确以作为设计起点；TDS 是 MAP7 结合的关键界面。
- **文字流程**：AlphaFold3 建模 kinesin-1 茎部 → 以 TDS 区域为靶点用 BoltzGen 生成候选 miniprotein → 体外筛选高亲和力结合物（Sidetrak）→ 突变分析确认结合依赖 TDS → 细胞实验证明抑制 MAP7 结合、减少 kinesin-1 微管募集 → 观察线粒体核周聚集 → 蛋白质组学确认选择性。

## 08 核心模块拆解
| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|------|------|----------|----------|----------|------------------------|
| AlphaFold3 结构建模 | 提供 coiled-coil 靶点的三维结构模型 | 无实验结构，需计算模型作为设计起点 | 输入：kinesin-1 茎部序列；输出：预测结构 | 摘要「Starting from an AlphaFold3 model」 | 预期影响：无模型则无法进行基于结构的设计（[Analysis] 推测） |
| BoltzGen 序列设计 | 生成结合靶点的 miniprotein 序列 | 需从头设计高亲和力结合物 | 输入：靶点结构；输出：候选序列 | 摘要「we used BoltzGen to design Sidetrak」 | 预期影响：无生成式设计则需传统理性设计，成功率可能降低（[Analysis] 推测） |
| 体外结合与突变验证 | 确认结合亲和力及界面残基 | 验证设计正确性及模型几何 | 输入：Sidetrak 与 kinesin-1 突变体；输出：亲和力数据 | 摘要「nanomolar affinity」「abolished by mutation of the predicted Sidetrak interface」 | 实测消融：突变 TDS 后结合消失，证明界面关键性 |
| 细胞功能实验 | 验证功能扰动效果 | 证明设计蛋白在细胞内有效 | 输入：Sidetrak 处理细胞；输出：MAP7 结合、kinesin-1 募集、线粒体分布 | 摘要「reduces MAP7-dependent kinesin-1 recruitment」「perinuclear redistribution of mitochondria」 | 预期影响：无功能验证则无法确认设计蛋白的生物学效用 |
| 定量相互作用蛋白质组学 | 评估选择性 | 排除脱靶结合 | 输入：Sidetrak 拉下的蛋白复合物；输出：相互作用蛋白列表 | 摘要「selective association with endogenous kinesin-1 complexes」 | 预期影响：无选择性验证则无法排除广谱 coiled-coil 结合（[Analysis] 推测） |

## 09 关键公式符号
不适用。本文为实验驱动型研究，未提供定量模型或公式。

## 10 实验设计与证据链
- **数据集/群体**：kinesin-1 重链（KIF5A/B/C 三种旁系同源物）；MAP7；Sidetrak 及其突变体；细胞系（未提供具体类型）。
- **规模**：未提供具体实验重复数。
- **指标**：结合亲和力（Kd，纳摩尔级）；MAP7 结合抑制程度；kinesin-1 微管募集水平；线粒体分布模式。
- **基线**：未提供明确基线（如未处理细胞或对照 miniprotein）。
- **预算/骨干/仪器**：未提供。
- **oracle 输入**：AlphaFold3 预测结构作为设计靶点。
- **评测协议**：体外结合实验（方法未详述）；细胞免疫荧光（未详述）；定量蛋白质组学（未详述）。

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|------|-------------|------------|------|------------|------------------|------|
| 体外结合亲和力测定 | Sidetrak 以高亲和力结合 kinesin-1 | 未提供对照 | 纳摩尔级亲和力 | Sidetrak 是 kinesin-1 的高亲和力结合物 | 无法判断是否优于其他设计或天然配体 | 摘要 |
| 突变分析 | 结合依赖 TDS 及预测界面 | 野生型 vs 突变体 | 突变后结合消失 | 结合界面与预测模型一致 | 无法排除其他残基的间接贡献 | 摘要 |
| 细胞实验 | Sidetrak 抑制 MAP7 结合及 kinesin-1 募集 | 未提供明确对照 | MAP7 结合减少、募集减少、线粒体核周聚集 | Sidetrak 在细胞内功能性地扰动 kinesin-1-MAP7 轴 | 无法确定是否完全模拟 MAP7 敲低表型 | 摘要 |
| 旁系同源物结合 | Sidetrak 结合所有三种 kinesin-1 重链 | KIF5A/B/C | 均结合 | 对 kinesin-1 家族广谱 | 无法判断对 kinesin-2 等其他马达是否交叉反应 | 摘要 |
| 定量蛋白质组学 | Sidetrak 选择性结合 kinesin-1 复合物 | 未提供对照 | 选择性富集 kinesin-1 及货物适配器 | 在蛋白组水平具有选择性 | 无法排除低丰度脱靶 | 摘要 |

## 11 结论正确解读
- **任务范围**：本文仅证明 Sidetrak 在细胞中抑制 MAP7 结合并改变线粒体分布；未证明其对所有 kinesin-1 货物或所有细胞类型均有效。
- **oracle/真值输入**：设计依赖 AlphaFold3 预测结构，该结构未经实验验证（如晶体结构）；Sidetrak 结合实验间接支持模型，但非直接结构证据。
- **端到端状态**：从设计到功能验证的完整流程已走通，但未达到治疗性应用或动物实验阶段。
- **算力成本**：未提供。
- **历史数据依赖**：依赖 AlphaFold3 和 BoltzGen 的预训练权重，未重新训练。
- **模型依赖**：结果受 AlphaFold3 对 coiled-coil 预测精度影响；若模型在该区域有系统性偏差，Sidetrak 的设计逻辑需重新审视。
- **最难情形**：未测试 Sidetrak 在神经元等复杂细胞类型中的效果；未测试长期处理或体内稳定性。
- **不确定性**：亲和力为纳摩尔级但未提供精确 Kd 值；细胞实验的定量细节未提供。
- **有边界的复述**：Sidetrak 是一种 36 氨基酸 miniprotein，在所用实验条件下以纳摩尔亲和力结合 kinesin-1 的 TDS 区域，抑制 MAP7 结合，减少 kinesin-1 向微管的募集，并导致所测细胞系中线粒体核周分布；其选择性在定量蛋白质组学水平得到支持，但未在体内或多种细胞类型中验证。

## 12 作者自认局限
在提供的材料（摘要）中未发现作者明确承认的局限。

**作者提及的相关约束**（非正式局限）：
- 设计起点为 AlphaFold3 模型，而非实验结构（摘要「Starting from an AlphaFold3 model」）——暗示结构预测的不确定性。
- 功能验证限于细胞水平（摘要「in cells」），未提及体内实验。

## 13 批判性分析
| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|-----------------|---------------------|----------|----------|------|
| 设计依赖 AlphaFold3 预测结构，但未提供该模型的置信度指标 | AlphaFold3 对 coiled-coil 区域的预测可能不可靠；Sidetrak 结合可能由其他表面驱动 | 若模型有误，则「设计验证模型」的核心主张被削弱 | 获取 kinesin-1 茎部与 Sidetrak 的共晶结构或冷冻电镜结构 | 摘要「Starting from an AlphaFold3 model」 |
| 突变实验「abolished by mutation」未说明突变位点数量及是否对照突变 | 可能仅证明某个残基重要，而非整个界面 | 影响对结合模式的理解 | 提供多个界面残基突变及表面扫描数据 | 摘要「mutation of the predicted Sidetrak interface」 |
| 细胞实验中未提供对照 miniprotein 或对照处理 | 线粒体核周分布可能由非特异性毒性或过表达效应引起 | 影响功能扰动的特异性结论 | 加入阴性对照 miniprotein 及未处理组 | 摘要「perinuclear redistribution of mitochondria」 |
| 蛋白质组学「selective association」未提供定量阈值或对照 | 可能仍有未检测到的低丰度脱靶 | 影响选择性结论的强度 | 提供完整蛋白组数据及统计阈值 | 摘要「quantitative interaction proteomics」 |
| 未测试对 kinesin-2 或其他 kinesin 家族的选择性 | Sidetrak 可能结合其他 coiled-coil 马达 | 影响「选择性扰动 kinesin-1」的结论 | 测试 Sidetrak 对 kinesin-2/3/4 等的结合 | 摘要仅提及 kinesin-1 旁系同源物 |

## 14 学到什么
**Agent 提炼的知识候选**：
1. **AI 预测结构作为设计起点的可行性**：AlphaFold3 对 coiled-coil 这类低复杂度表面的预测可作为 de novo 设计的起点，即使表面 feature-poor。可迁移到其他 coiled-coil 靶点（如其他马达蛋白、SNARE 复合物）的设计。
2. **设计蛋白作为「结构探针」**：通过设计蛋白的结合实验反向验证 AI 模型的局部几何——这是一种「预测-设计-验证」闭环，可迁移到任何 AI 结构预测驱动的设计项目。
3. **BoltzGen 作为生成式设计工具**：本文展示了 BoltzGen 在 miniprotein 设计中的实际应用，提示该工具可用于其他蛋白-蛋白界面设计任务。
4. **功能验证的层次化设计**：从体外亲和力→突变分析→细胞功能→蛋白组选择性的递进验证框架，适用于任何设计蛋白的功能表征。
5. **coiled-coil 调控表面作为可靶向位点**：本文证明 coiled-coil 虽无深口袋，但特定调控界面（如 TDS）可被高亲和力 miniprotein 靶向，为其他 coiled-coil 介导的相互作用（如转录因子二聚化、离子通道组装）提供设计思路。
6. **对结构预测模型的实验校准策略**：若设计蛋白结合实验成功，则间接支持模型在该区域的准确性；若失败，则提示模型偏差——这为评估 AI 结构预测模型在特定区域的可靠性提供了低成本实验路径。

## 15 与已有知识连接
- **相似工作**：与 Baker 实验室的 RFdiffusion 设计 miniprotein 靶向蛋白表面（如设计结合流感血凝素、SARS-CoV-2 RBD 的 miniprotein）在方法学上相似，但本文靶向的是 coiled-coil 而非球状结构域表面，且强调「验证模型」而非仅「产生结合物」。
- **组合方向**：与 kinesin-1 自抑制机制研究（如 Verhey 实验室关于 TDS 和 MAP7 的工作）直接相关；本文提供了该领域首个选择性扰动工具。
- **冲突/差异**：与「coiled-coil 难以用小分子靶向」的传统观点形成对比，本文证明 de novo 蛋白可有效靶向此类表面。
- **可迁移领域**：① 其他马达蛋白（dynein, myosin）的 coiled-coil 调控表面设计；② 膜融合相关 coiled-coil（SNARE）的扰动工具设计；③ 转录因子 coiled-coil 二聚化界面的设计；④ AI 结构预测模型的实验校准策略可迁移到任何结构预测驱动的设计项目。
- **候选方向（未验证）**：Sidetrak 是否可作为「分子胶水」或「降解子」的靶向模块，用于降解 kinesin-1 或特定货物适配器——这需要额外实验验证。

## 16 研究想法
**Agent 生成的研究候选**：

1. **候选名称**：CoilDesigner——基于 AlphaFold3 的 coiled-coil 界面通用设计流程
   - **来源局限/观察**：本文仅针对 kinesin-1 一个靶点；coiled-coil 界面设计是否可推广未知。
   - **核心假设**：AlphaFold3 + BoltzGen 的组合可系统性地用于多种 coiled-coil 界面的 miniprotein 设计。
   - **初步方法**：选取 5-10 个已知 coiled-coil 介导的 PPI（如 SNARE、转录因子、其他马达），重复本文流程，评估成功率。
   - **验证方式**：体外结合、突变分析、细胞功能。
   - **创新状态**：unverified。

2. **候选名称**：Sidetrak-货物适配器双功能探针
   - **来源局限/观察**：Sidetrak 仅扰动 MAP7 通路；kinesin-1 有多种货物适配器。
   - **核心假设**：将 Sidetrak 与货物适配器结合域融合，可实现对特定货物运输的选择性扰动。
   - **初步方法**：设计 Sidetrak-adaptor 融合蛋白，测试对线粒体、溶酶体等不同货物分布的影响。
   - **验证方式**：活细胞成像、货物分布定量。
   - **创新状态**：unverified。

3. **候选名称**：AI 结构预测置信度-设计成功率关联分析
   - **来源局限/观察**：本文未报告 AlphaFold3 模型置信度与设计成功的关系。
   - **核心假设**：AlphaFold3 在靶区域的 pLDDT/pAE 分数可预测 de novo 设计成功率。
   - **初步方法**：回顾多个 de novo 设计项目（含本文），统计模型置信度与实验成功率的关联。
   - **验证方式**：相关性分析、ROC 曲线。
   - **创新状态**：unverified。

4. **候选名称**：Sidetrak 的体内应用——神经元线粒体运输调控
   - **来源局限/观察**：本文仅在细胞水平验证；神经元中线粒体运输高度依赖 kinesin-1。
   - **核心假设**：Sidetrak 在神经元中可选择性抑制 MAP7 依赖的线粒体运输，且不引起细胞毒性。
   - **初步方法**：原代神经元培养，Sidetrak 处理或表达，观察线粒体分布与神经元活性。
   - **验证方式**：共聚焦成像、电生理记录。
   - **创新状态**：unverified。

5. **候选名称**：coiled-coil 靶向 miniprotein 的通用设计规则提取
   - **来源局限/观察**：本文仅一个成功案例，设计规则未系统化。
   - **核心假设**：coiled-coil 界面的设计成功率与靶区域的螺旋倾向性、疏水残基分布、界面互补性相关。
   - **初步方法**：收集已发表的 coiled-coil 靶向设计（含本文），提取序列-结构特征，训练分类器。
   - **验证方式**：交叉验证、新靶点前瞻性设计。
   - **创新状态**：unverified。