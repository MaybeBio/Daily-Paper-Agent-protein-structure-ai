## 01 基本信息
- **标题**: Molecular basis for ligand recognition of MYC BOX II within the c-MYC transactivation domain
- **作者与单位**: Vosselman, Thibault; Pawlyta, Max; Sahin, Cagla; Freudenberger, Jakob; Lane, David P; Henriksson, Marie Arsenian; Teilum, Kaare; Landreh, Michael; Lama, Dilraj（单位未提供，推测为瑞典卡罗林斯卡学院等，依据致谢中的瑞典研究基金）
- **期刊/预印本平台**: Protein Science (Protein Society 官方期刊)
- **年份**: 2026-12-21（在线发表日期）
- **论文类型**: 研究论文（Research Article）
- **领域**: 蛋白质结构计算研究 × 物理模拟（MD）与生物物理实验（NMR、nMS）结合，聚焦 intrinsically disordered protein (IDP) 的配体识别
- **关键词**: c-MYC, MYC Box II, intrinsically disordered protein, molecular dynamics, NMR spectroscopy, native mass spectrometry, ligand recognition, conformational ensemble
- **DOI/arXiv 号**: 10.1002/pro.70895
- **代码**: 未提供
- **数据**: 化学位移归属已存入 BMRB，编号 52063
- **阅读日期**: 2026-12-21
- **在课题方向中的位置**: 该文属于「IDP 构象采样与配体识别」方向，核心方法为 MD 模拟 + NMR/nMS 实验验证，聚焦 c-MYC 转录因子 TAD 区域中 MBII 基序的结构动态与配体结合机制。对课题的启示在于：展示了如何将 MD 模拟与多种生物物理实验结合，研究无序蛋白中局部结构基序的配体识别机制，以及如何通过探针模拟定位相互作用热点。

## 02 一句话总结
该研究通过 MD 模拟、NMR 和 native mass spectrometry 实验，证明 c-MYC 的 MBII 基序（含 W135 关键残基）在无序的 coreMYC 区域中形成瞬态螺旋结构，小分子配体（如 cariporide）通过与 W135 的 π-π/π-cation 相互作用实现局部识别并稳定周围螺旋结构。

## 03 研究问题
- **具体问题**: c-MYC 的 MBII 基序（残基 128-143）作为关键蛋白-蛋白相互作用位点，其配体识别的结构基础是什么？哪些残基和化学特征决定配体结合？
- **为什么重要**: c-MYC 是重要的癌症药物靶点，但其 N 端 TAD 区域为 intrinsically disordered，缺乏稳定三维结构，传统结构导向药物设计难以应用。理解 MBII 的局部结构特征和配体识别机制，可为靶向 IDP 的药物设计提供新策略。
- **现有方法不足**: 传统结构生物学方法（X-ray、cryo-EM）难以解析无序蛋白结构；已有的 c-MYC 靶向策略主要针对 C 端 bHLHLZip 结构域（如 OMOMYC），对 TAD 区域的结构信息有限。
- **精确研究问题**: Can the intrinsically disordered MBII motif within c-MYC's transactivation domain support localized, sequence-specific ligand recognition through transient structural elements?

## 04 背景与发展脉络
*（标注：此脉络基于本文框架，部分经外部核验）*

| 阶段 | 代表性方法 | 优点 | 局限 |
|------|-----------|------|------|
| 结构生物学时代 | X-ray 晶体学、NMR 结构解析 | 高分辨率结构信息 | 不适用于 IDP，难以捕获动态构象 |
| IDP 生物物理表征 | NMR 化学位移分析、SAXS、单分子 FRET | 可研究无序蛋白构象 ensemble | 缺乏原子级分辨率，难以定位配体结合位点 |
| IDP 计算模拟 | MD 模拟、增强采样 | 可采样构象 ensemble，原子级分辨率 | 力场准确性、采样充分性、计算成本 |
| IDP 靶向药物设计 | 小分子筛选、PROTAC、分子胶 | 扩展可成药靶点 | 缺乏结构基础，命中率低 |
| 本工作位置 | 探针 MD + NMR + nMS 组合策略 | 结合计算与实验，定位 IDP 中局部识别热点 | 配体亲和力弱，需进一步优化 |

## 05 核心痛点

| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|------|------|---------------|---------|
| IDP 缺乏稳定结构 | c-MYC TAD 区域无法用传统结构生物学方法解析 | 无序蛋白在生理条件下呈现动态构象 ensemble，无单一稳定折叠 | Introduction 节：IDPs lack a stable tertiary structure |
| 配体识别机制不明 | MBII 基序如何被蛋白/小分子配体识别不清楚 | 缺乏原子级结构信息，瞬态结构难以捕获 | Introduction 节：structural features governing ligand recognition remain poorly understood |
| 靶向 IDP 困难 | 传统结构导向药物设计不适用于无序蛋白 | 缺乏稳定结合口袋，配体结合亲和力通常较弱 | Discussion 节：cariporide is not a lead compound |
| 计算与实验脱节 | MD 模拟预测与实验验证难以直接对应 | 模拟体系与实验条件差异，ensemble 平均性质与单分子观测不一致 | Discussion 节：interpret MD-derived features through ensemble average properties |

## 06 核心思想

### 1) 表面方法
- 对 coreMYC（c-MYC 残基 101-150）进行多副本（triplicate）微秒级全原子 MD 模拟
- 使用多种化学探针（苯、丙烷、甲醇、乙醛、DMSO、甲基铵、乙酸）进行探针 MD 模拟
- NMR 化学位移分析（化学位移归属 + cheSPI 二级结构倾向计算）
- Native mass spectrometry 验证配体结合
- 点突变（W135A）验证关键残基功能

### 2) 核心洞察
- **无序蛋白中存在局部结构倾向**：尽管 coreMYC 整体无序，但 MBII 两侧存在瞬态螺旋结构，形成可被配体识别的局部构象特征
- **芳香族残基（尤其色氨酸）是 IDP 配体识别的热点**：W135 通过 π-π 和 π-cation 相互作用介导配体结合，这种相互作用模式在无序转录因子中可能具有普遍性
- **配体结合通过构象选择/稳定化机制**：小分子配体不诱导全新结构，而是稳定预先存在的瞬态螺旋构象，将构象 ensemble 向更紧凑状态偏移

### 3) 可能的普适教训 [Analysis]
- 对 IDP 靶向药物设计：应关注序列中芳香族残基富集的局部基序，这些位点可能形成瞬态结合口袋
- 对计算模拟方法：探针 MD 模拟可作为 IDP 配体识别位点预测的低成本筛选工具
- 对实验设计：NMR 化学位移 + nMS 的组合可有效验证计算预测的弱相互作用

## 07 方法总览

**输入**：
- coreMYC 肽段序列（c-MYC 残基 101-150，UniProt P01106-1）
- W135A 突变体序列
- 小分子配体结构（EGCG、cariporide）及化学探针（7种）

**输出**：
- coreMYC 构象 ensemble 的二级结构倾向图谱
- 配体结合位点及关键残基（W135）
- 配体结合对构象 ensemble 的影响

**模块**：
1. **MD 模拟模块**：AMBER 18 + ff19SB 力场，OPC 水模型，triplicate 5 μs 全原子模拟
2. **探针 MD 模块**：7种化学探针（0.4 M 或 0.2 M 浓度）与 coreMYC 共模拟
3. **NMR 分析模块**：化学位移归属、cheSPI 二级结构倾向计算
4. **nMS 验证模块**：native mass spectrometry 检测配体结合
5. **突变验证模块**：W135A 突变体的模拟与实验

**工具**：
- AMBER 18（TLEAP、PMEMD、CPPTRAJ、MMPSA.py）
- packmol（初始构象生成）
- cheSPI（化学位移分析）
- CCPNMR（NMR 谱图分析）

**反馈回路**：
- MD 模拟预测 → NMR 实验验证 → 突变体模拟/实验 → 修正模型

**假设**：
- ff19SB 力场能准确描述 IDP 构象 ensemble
- 探针 MD 模拟能反映真实配体的结合倾向
- 化学位移变化与配体结合位点相关

**文字流程**：
1. 构建 coreMYC 初始延伸构象 → 能量最小化 → 加热平衡 → 5 μs 生产模拟（triplicate）
2. 对模拟轨迹进行 DSSP 二级结构分析，识别瞬态螺旋区域
3. 分别加入 7 种化学探针进行 MD 模拟，计算接触分数
4. 表达纯化 ¹³C,¹⁵N 标记 coreMYC → NMR 化学位移归属 → cheSPI 分析
5. 表达纯化未标记 coreMYC → nMS 检测 cariporide 结合
6. 构建 W135A 突变体 → 重复 MD 模拟和 nMS 实验

## 08 核心模块拆解

| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|------|------|---------|---------|---------|---------------------|
| MD 模拟（coreMYC） | 采样构象 ensemble，识别瞬态结构 | IDP 无法用实验方法获得单一结构 | 输入：氨基酸序列；输出：5 μs 轨迹 | Results 图 1c-d：DSSP 显示瞬态螺旋 | 无法获得原子级构象信息 |
| 探针 MD 模拟 | 定位配体结合热点 | 预测小分子结合位点 | 输入：coreMYC+探针；输出：接触分数图谱 | Results 图 3：不同探针的接触模式 | 无法预测配体结合位点 |
| NMR 化学位移分析 | 实验验证瞬态结构 | 验证 MD 预测的二级结构倾向 | 输入：化学位移；输出：cheSPI 螺旋倾向 | Results 图 1e：与 MD 定性一致 | 缺乏实验验证 |
| nMS 配体结合检测 | 验证配体结合及化学计量 | 确认 cariporide 与 coreMYC 的相互作用 | 输入：coreMYC+cariporide；输出：质谱峰 | Results 图 4b：1:1 复合物峰 | 无法确认配体结合 |
| W135A 突变验证 | 验证 W135 的关键作用 | 证明 W135 是配体识别的关键残基 | 输入：突变体序列；输出：结合消失 | Results 图 5c：突变后无结合 | 无法确认 W135 功能 |
| 离子迁移质谱 | 检测构象变化 | 验证配体结合诱导的构象变化 | 输入：coreMYC±配体；输出：漂移时间分布 | Results 图 S10a：紧凑构象富集 | 无法检测构象变化 |

## 09 关键公式符号

**不适用**（本文为实验与模拟结合研究，未使用数学公式或统计模型）

## 10 实验设计与证据链

**数据集/群体**：
- coreMYC 肽段（残基 101-150），野生型及 W135A 突变体
- 7 种化学探针（苯、丙烷、甲醇、乙醛、DMSO、甲基铵、乙酸）
- 2 种小分子配体（EGCG、cariporide）

**规模**：
- MD 模拟：每个系统 triplicate，每副本 5 μs
- NMR：85 μM ¹³C,¹⁵N-coreMYC
- nMS：50-150 μM cariporide

**指标**：
- 二级结构倾向（DSSP）
- 化学位移扰动（CSP）
- 接触分数（contact score）
- 结合化学计量（nMS）
- 扩散系数（NMR）

**基线**：
- 自由 coreMYC（无配体）
- W135A 突变体

**评测协议**：
- MD 模拟与 NMR 化学位移分析交叉验证
- 突变体作为阴性对照

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|------|------------|-----------|------|-----------|----------------|------|
| MD 模拟（coreMYC） | coreMYC 存在瞬态螺旋结构 | triplicate 5 μs 模拟 | 残基 122-130 和 139-149 有螺旋倾向 | 无序区域存在局部结构倾向 | 不能证明螺旋是配体结合所必需 | Results 图 1c-d |
| NMR 化学位移分析 | 实验验证瞬态螺旋 | 85 μM 样品，7°C | cheSPI 显示类似螺旋倾向 | MD 预测与实验一致 | 螺旋倾向较低，需更多验证 | Results 图 1e |
| 探针 MD 模拟 | 芳香族残基是结合热点 | 7 种探针，0.4 M | 苯和甲基铵在 W135 处富集 | W135 是潜在结合位点 | 探针不能完全代表真实配体 | Results 图 3 |
| nMS 配体结合 | cariporide 与 coreMYC 结合 | 50/150 μM cariporide | 检测到 1:1 复合物 | cariporide 弱结合 coreMYC | 结合亲和力未定量 | Results 图 4b |
| W135A 突变 + nMS | W135 是结合关键残基 | W135A 突变体 + cariporide | 无复合物峰 | W135 是配体识别的关键残基 | 其他残基也可能参与 | Results 图 5c |
| MD 模拟（W135A） | 突变消除结合 | W135A + cariporide 模拟 | 接触显著减少 | 计算与实验一致 | 模拟不能完全反映实验条件 | Results 图 5a |
| 离子迁移质谱 | 配体诱导构象变化 | coreMYC±cariporide | 紧凑构象比例增加 | 配体稳定紧凑构象 | 构象变化幅度小 | Results 图 S10a |

## 11 结论正确解读

**任务范围**：
- 仅研究 c-MYC TAD 中 coreMYC（残基 101-150）区域，不涉及全长 c-MYC
- 仅测试了 EGCG 和 cariporide 两种配体
- 结合亲和力弱，未达到药物候选级别

**oracle/真值输入**：
- 无外部结构模板，MD 模拟从延伸构象开始
- NMR 化学位移归属为实验真值

**端到端状态**：
- 非端到端：计算预测与实验验证分步进行，未形成闭环优化

**算力成本**：
- 每个系统 triplicate 5 μs 全原子 MD，计算量较大但未提供具体 GPU 小时数

**历史数据依赖**：
- 依赖 c-MYC 序列保守性分析（图 S1）
- 依赖已有 IDP 研究文献（如 EGCG 与 Aβ、α-synuclein 的相互作用）

**模型依赖**：
- 依赖 ff19SB 力场准确性
- 依赖 GAFF2 力场描述小分子

**最难情形**：
- IDP 构象 ensemble 的充分采样
- 弱相互作用的实验检测

**群体/领域边界**：
- 结论仅适用于 c-MYC 的 MBII 区域，不能推广到其他 MYC box 或其他 IDP
- cariporide 是弱结合剂，不代表可成药性

**有边界的复述**：
该研究表明，在 c-MYC 的 coreMYC 区域中，MBII 基序（特别是 W135 残基）能够通过瞬态螺旋结构和芳香族相互作用介导小分子配体的弱结合，但这种结合是低亲和力的、动态的，且仅代表 IDP 配体识别的初步机制，尚需进一步优化和验证才能用于药物开发。

## 12 作者自认局限

| 局限 | 具体表现 | 作者提出的未来方向 | 来源 |
|------|---------|-------------------|------|
| MD 采样未完全收敛 | 作者承认尽管进行了微秒级模拟，但 IDP 构象 ensemble 的完全收敛仍是挑战 | 未明确提及 | Discussion 节：complete convergence of the sampled conformational ensemble was not achieved |
| 配体亲和力弱 | cariporide 与 coreMYC 的结合是弱相互作用，非高亲和力配体 | 建议基于 W135 相互作用特征优化配体 | Discussion 节：cariporide is not a lead compound but suggests chemical features |
| 缺乏细胞水平验证 | 研究仅停留在体外生物物理层面 | 建议在细胞模型中评估靶点参与和功能后果 | Discussion 节：should be further assessed in cellular models |
| 单一位点研究 | 仅聚焦 W135，未系统研究其他残基的贡献 | 未明确提及 | Results 图 5：W135A 突变实验 |

## 13 批判性分析

| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|----------------|-------------------|---------|---------|------|
| MD 模拟的螺旋倾向与 NMR 结果仅定性一致 | 定量一致性未评估，可能高估或低估螺旋倾向 | 影响对瞬态结构稳定性的判断 | 计算螺旋倾向与 cheSPI 的定量相关性 | Results 图 1c-e |
| 探针 MD 使用的探针浓度（0.4 M）远高于生理条件 | 高浓度可能产生非特异性相互作用 | 影响结合位点预测的可靠性 | 在不同浓度下重复探针模拟 | Methods 节：0.4 M concentration |
| W135A 突变消除结合，但未检测其他芳香族残基（F115, F124, F138）的单独贡献 | 可能多个芳香族残基协同作用 | 影响对结合机制的理解 | 构建多点突变体逐一验证 | Results 图 5a-b |
| nMS 检测到的结合可能受气相效应影响 | 气相中弱相互作用可能被增强或减弱 | 影响对溶液中结合亲和力的判断 | 使用 ITC 或 SPR 进行溶液相验证 | Results 图 4b |
| EGCG 和 cariporide 均为已知的"多酚类/杂泛"化合物 | 可能通过非特异性疏水/芳香相互作用结合，而非序列特异性识别 | 影响对 MBII 作为特异性药物靶点的信心 | 测试结构类似但电荷分布不同的化合物 | Results 图 2-4 |
| 未进行增强采样（如 replica exchange） | 标准 MD 可能无法充分采样 IDP 的慢构象转变 | 影响对构象 ensemble 的全面理解 | 使用增强采样方法重复模拟 | Methods 节：标准 MD 协议 |

## 14 学到什么

**Agent 提炼的知识候选**：

1. **IDP 局部结构基序的识别策略**：即使整体无序，IDP 中保守的短基序（如 MBII）可能具有瞬态结构倾向，可作为药物结合的"热点"。可迁移到其他 IDP 靶点（如 p53 TAD、雄激素受体 TAD）的配体识别研究。

2. **探针 MD 模拟方法**：使用多种化学性质不同的探针（芳香、脂肪、带电、极性）进行 MD 模拟，通过接触分数图谱定位配体结合热点。可迁移到其他无序蛋白的配体位点预测，作为虚拟筛选前的预筛选工具。

3. **多技术交叉验证框架**：MD 模拟 → NMR 化学位移 → nMS 结合检测 → 突变验证的完整流程，适用于 IDP-配体相互作用研究。可迁移到其他 IDP 靶点的配体发现项目。

4. **色氨酸作为 IDP 配体识别热点**：W135 通过 π-π 和 π-cation 相互作用介导配体结合，提示在 IDP 药物设计中应关注芳香族残基富集区域。可迁移到其他转录因子 TAD 的靶向策略。

5. **构象选择机制**：配体通过稳定预先存在的瞬态构象（而非诱导全新结构）发挥作用，提示 IDP 药物设计应关注 ensemble 中预先存在的"类结合"构象。可迁移到基于 ensemble 的药物设计方法。

6. **弱结合剂的验证策略**：对于弱亲和力配体，nMS 是有效的检测手段，但需结合多种方法确认。可迁移到其他弱相互作用体系的验证。

## 15 与已有知识连接

- **c-MYC 靶向策略**: 与 OMOMYC/OMO-103（靶向 bHLHLZip 结构域）互补，本研究聚焦 TAD 区域，两者可结合形成多结构域靶向策略。可参考 Garralda et al. (2024) 和 Massó-Vallés & Soucek (2020)。
- **IDP 药物设计**: 与 Aβ、α-synuclein、p53 等 IDP 靶点的研究类似，EGCG 对多种 IDP 均有结合（Fusco et al., 2018; Zhao et al., 2021），提示多酚类化合物对 IDP 的广谱弱结合特性。
- **MD 模拟方法**: 使用 ff19SB 力场和 GAFF2 小分子参数，与 AMBER 生态系统的标准流程一致。可参考 Case et al. (2018) AMBER 18 文档。
- **NMR 化学位移分析**: cheSPI 方法（Nielsen & Mulder, 2021）用于 IDP 二级结构倾向计算，与传统的 SSP、δ2D 等方法互补。
- **native mass spectrometry**: 用于检测弱蛋白-配体相互作用，与离子迁移质谱结合可提供构象信息。可参考近期 IDP-配体相互作用研究。
- **构象选择机制**: 与 IDP 领域"ensemble 调节"概念一致（Heller et al., 2015, 2017, 2020），配体通过稳定特定构象子状态发挥作用。
- **色氨酸热点**: 与蛋白质-蛋白质相互作用中芳香族残基热点研究一致，可参考 Bogan & Thorn (1998) 的热点概念。

## 16 研究想法

**Agent 生成的研究候选**：

1. **候选名称**: 基于 MBII 结构特征的 c-MYC 选择性抑制剂虚拟筛选
   - **来源局限/观察**: 本研究仅验证了弱结合配体，未进行高亲和力配体的发现
   - **核心假设**: 针对 W135 芳香族相互作用和 MBII 瞬态螺旋构象设计的化合物可获得更高亲和力和选择性
   - **初步方法**: 基于 MD 采样的 MBII 构象 ensemble 进行虚拟筛选，结合药效团模型和分子对接，优先选择含芳香环和阳离子基团的化合物
   - **验证方式**: 表面等离子体共振（SPR）或 ITC 测定亲和力，NMR 化学位移验证结合位点
   - **创新状态**: unverified

2. **候选名称**: 深度学习预测 IDP 中配体识别热点
   - **来源局限/观察**: 探针 MD 模拟计算成本高，难以大规模应用
   - **核心假设**: 基于序列和预测的结构特征，深度学习模型可预测 IDP 中类似 MBII 的配体识别基序
   - **初步方法**: 以本研究及类似 IDP-配体研究数据为训练集，使用图神经网络或 transformer 架构，输入序列特征和预测的 ensemble 性质，输出配体结合热点概率
   - **验证方式**: 在 c-MYC 其他区域及其他 IDP 靶点（p53、雄激素受体）上验证预测准确性
   - **创新状态**: unverified

3. **候选名称**: 增强采样 MD 研究 MBII 构象转变路径
   - **来源局限/观察**: 标准 MD 未完全收敛，可能遗漏稀有构象
   - **核心假设**: 增强采样方法可揭示 MBII 从无序到螺旋构象的转变路径和自由能景观
   - **初步方法**: 使用 replica exchange MD 或 metadynamics 对 coreMYC 进行增强采样，构建自由能景观，识别配体结合的关键构象状态
   - **验证方式**: 与 NMR relaxation dispersion 实验对比
   - **创新状态**: unverified

4. **候选名称**: 基于 MBII 序列特征的 IDP 靶向肽设计
   - **来源局限/观察**: 小分子配体亲和力弱，肽类配体可能提供更强相互作用
   - **核心假设**: 模拟 MBII 螺旋构象的稳定肽可竞争性抑制 c-MYC 与 TRRAP 的相互作用
   - **初步方法**: 基于 MBII 序列设计螺旋稳定肽（如 stapled peptide），通过 MD 模拟优化，实验验证与 c-MYC 的结合及对 TRRAP 相互作用的抑制
   - **验证方式**: 荧光偏振竞争实验、细胞增殖抑制实验
   - **创新状态**: unverified

5. **候选名称**: 多酚类化合物与 IDP 相互作用的通用机制研究
   - **来源局限/观察**: EGCG 对多种 IDP 均有弱结合，机制可能具有通用性
   - **核心假设**: 多酚类化合物通过芳香族堆积和氢键网络与 IDP 中芳香族残基富集区域发生通用性弱结合
   - **初步方法**: 对多种 IDP（c-MYC、p53、Aβ、α-synuclein）进行 EGCG 结合的比较 MD 模拟和 NMR 实验，提取通用结合模式
   - **验证方式**: 系统比较各 IDP 的结合位点和亲和力
   - **创新状态**: unverified