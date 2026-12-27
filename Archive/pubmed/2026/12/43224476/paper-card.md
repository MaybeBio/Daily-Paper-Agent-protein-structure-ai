## 01 基本信息
- **标题**: Mitochondrial Complex III and IV deficiencies in Leigh Syndrome: Genetic spectrum and Molecular Dynamics simulation study in a pediatric Indian cohort
- **作者**: Saha, Debolina; Shekhar, Bipin Raj; Kothari, Sonam; Kulkarni, Shilpa Duttaprasanna; Menon, Shyla Ravindran; Das, Dhanjit Kumar
- **单位**: ICMR-NIRWoH（印度医学研究理事会-国家妇女健康研究所）及 Bai Jerbai Wadia Hospital for Children（印度孟买）等（具体单位列表未提供）
- **期刊/平台**: Italian Journal of Pediatrics
- **年份**: 2026（在线日期 2026-12-22）
- **论文类型**: 临床队列研究 + 分子动力学模拟（观察性研究）
- **领域**: 线粒体疾病 / Leigh综合征 / 呼吸链酶缺陷 / 分子动力学模拟
- **关键词**: Leigh syndrome, mitochondrial complex III, complex IV, TTC19, SURF1, ECHS1, TPK1, MT-ND6, MT-ATP6, molecular dynamics simulation, pediatric Indian cohort
- **DOI/arXiv**: 10.1186/s13052-026-02355-x
- **代码**: 未提供
- **数据**: 未提供（临床数据及模拟数据未公开）
- **阅读日期**: 2026-05-13（按当前日期）
- **在课题方向中的位置**: 本文属于「蛋白质结构相关计算研究 × 物理模拟（MD）」在罕见遗传病（Leigh综合征）中的应用型研究。其核心价值在于将 MD 模拟（RMSD/RMSF/Rg/SASA）作为变异致病性评估的辅助工具，与临床表型、生化酶活、影像学及遗传学证据整合。对本课题的可迁移点在于：MD 模拟用于评估点突变对蛋白结构稳定性的影响，可作为变异注释（VUS）功能验证的计算辅助手段。

## 02 一句话总结
本文通过整合临床表型、MRI、buccal swab 呼吸链酶活分析、全外显子测序及分子动力学模拟，对 7 例印度 Leigh 综合征患儿进行系统表征，发现 Complex III 和 IV 缺陷占主导（各 4/7），鉴定出 TTC19 新发无义变异及多个已知/新发错义变异，并通过 MD 模拟（100 ns）评估了 4 个错义变异对蛋白结构稳定性的影响。

## 03 研究问题
- **具体问题**: 印度儿科 Leigh 综合征队列中，呼吸链复合物缺陷的分布模式如何？其遗传病因谱系是什么？鉴定的错义变异是否通过破坏蛋白结构稳定性而具有致病潜能？
- **为什么重要**: Leigh 综合征是罕见的进行性神经退行性线粒体疾病，遗传异质性极高（>114 个相关基因），不同人群的突变谱和生化缺陷模式存在差异。印度人群的遗传背景和突变谱数据有限，且 buccal swab 作为非侵入性样本用于呼吸链酶活检测的可行性需要验证。
- **现有方法不足**: 传统诊断依赖肌肉活检（侵入性、成本高、患者依从性差）；buccal swab 虽为非侵入性，但其线粒体含量低，可能降低检测灵敏度；单纯遗传学变异注释（如 PolyPhen-2、CADD）不足以确定 VUS 的致病性，需要结构层面的功能验证。
- **精确研究问题**: 在印度儿科 Leigh 综合征队列中，buccal swab 呼吸链酶活分析能否有效识别 Complex III/IV 缺陷？鉴定的错义变异（MT-ND6, MT-ATP6, ECHS1, TPK1）是否通过改变蛋白结构稳定性（RMSD/RMSF/Rg/SASA）而具有致病潜能？

## 04 背景与发展脉络
*（标注：以下脉络为「仅本文框架」——基于本文引言及讨论的叙述，未经外部系统核验）*

| 阶段 | 代表性方法/发现 | 优点 | 局限 | 本文位置 |
|---|---|---|---|---|
| 1951年首次描述 | Leigh 基于尸检定义疾病 | 确立疾病实体 | 无分子机制 | 历史起点 |
| 分子时代 | 发现 mtDNA 及核基因突变（Complex I/IV 为主） | 明确遗传病因 | 主要聚焦 Complex I/IV，Complex III 报道少 | 本文挑战 Complex III 罕见这一假设 |
| 生化诊断 | 肌肉活检呼吸链酶活检测 | 金标准 | 侵入性、成本高 | 本文采用 buccal swab 替代 |
| 计算结构生物学 | I-TASSER 同源建模 + GROMACS MD 模拟 | 可评估变异对结构的影响 | 模拟参数不足以单独确定致病性 | 本文用 MD 作为变异解释的辅助证据 |

## 05 核心痛点

| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|---|---|---|---|
| 诊断侵入性 | 金标准肌肉活检难以获得 | 侵入性、风险、成本、患者拒绝 | Limitations 节："gold-standard muscle biopsy samples could not be obtained because of their highly invasive nature, risks associated with it, cost of the operating procedure and denial of consent" |
| buccal swab 灵敏度不足 | ECHS1 变异患者未检出复合物缺陷 | buccal swab 线粒体含量低于肌肉组织，可能漏检组织特异性缺陷 | Discussion 节："biochemical findings of both these patients (S13 and S50) were discordant with the exact complex deficiencies, possibly because of the low content of mitochondria in non-invasive samples" |
| VUS 致病性判定困难 | MT-ND6、MT-ATP6 变异被预测为良性/可能良性，但临床表型明确 | 序列保守性及统计工具不足以捕捉结构层面的功能影响 | Results 节：APOGEE-2 评分 0.063（MT-ATP6）和 0.278（MT-ND6），均倾向良性；但 MD 显示结构改变 |
| Complex III 在 LS 中被低估 | 传统文献认为 Complex I/IV 缺陷为主 | 可能因检测方法或队列选择偏差 | Discussion 节："This pattern diverges from previous reports, where complex I and IV deficiencies were considered the hallmark biochemical defects" |

## 06 核心思想
1. **表面方法**: 对 7 例临床确诊 LS 患儿进行 buccal swab 呼吸链酶活检测 + WES/WMS 遗传分析 + I-TASSER 建模 + GROMACS 100 ns MD 模拟（RMSD/RMSF/Rg/SASA 四指标评估）。
2. **核心洞察**: 
   - buccal swab 虽非金标准，但可有效识别 Complex III/IV 缺陷，且与遗传结果部分吻合；
   - 印度队列中 Complex III 缺陷频率异常高（4/7），提示人群特异性突变谱或环境因素；
   - MD 模拟可作为 VUS 致病性评估的辅助工具，尤其当统计预测工具（PolyPhen-2, APOGEE-2）与临床表型不一致时。
3. **可能的普适教训** [Analysis]: 
   - 非侵入性采样（buccal swab）与计算结构分析（MD）的组合，为资源有限环境下的线粒体疾病诊断提供了可行路径；
   - MD 模拟的「结构稳定性」指标（RMSD/RMSF/Rg/SASA）可作为变异致病性评估的补充证据层，但需与功能实验结合；
   - 队列特异性生化缺陷模式提示，诊断流程应避免对「经典」缺陷类型的过度依赖。

## 07 方法总览
- **输入**: 7 例临床疑似 LS 患儿的 buccal swab 样本（酶活分析）、外周血 DNA（WES/WMS）、临床及 MRI 数据；UniProt 蛋白序列（P00846, P03923, P30084, Q9H3S4）
- **输出**: 呼吸链复合物 I-IV 酶活水平、遗传变异列表及致病性注释、MD 模拟轨迹及稳定性指标（RMSD/RMSF/Rg/SASA）
- **模块**:
  1. 临床评估与影像学（MRI/MRS）
  2. buccal swab 采集与呼吸链酶活检测（分光光度法，参照 Saha et al. 2024）
  3. WES/WMS + Sanger 验证 + 家系共分离分析
  4. 生物信息学致病性预测（PolyPhen-2, CADD, APOGEE-2, MAF）
  5. 蛋白结构建模（I-TASSER）与 MD 模拟（GROMACS 2023.2, 100 ns）
  6. 轨迹分析（RMSD, RMSF, Rg, SASA）
- **训练**: 不适用（无机器学习模型训练）
- **工具**: I-TASSER, GROMACS 2023.2, PyMol, PolyPhen-2, CADD, APOGEE-2
- **反馈回路**: 无（观察性研究，无迭代优化）
- **假设**: 
  - buccal swab 酶活可反映全身线粒体功能状态；
  - I-TASSER 同源模型可近似天然构象用于 MD；
  - MD 稳定性指标（RMSD/RMSF/Rg/SASA）与蛋白功能/致病性相关。

## 08 核心模块拆解

| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|---|---|---|---|---|---|
| buccal swab 呼吸链酶活检测 | 定量复合物 I-IV 活性 | 非侵入性生化表型评估 | 输入：buccal swab 蛋白提取物；输出：各复合物活性（% 残余活性） | Table 1：7 例患者中 6 例检出复合物缺陷 | 预期影响：无法识别生化缺陷，诊断依据减弱（作者承认 buccal swab 灵敏度有限） |
| WES/WMS 遗传分析 | 鉴定致病/可能致病变异 | 明确遗传病因 | 输入：外周血 DNA；输出：变异列表及注释 | Results 节：鉴定 TTC19 新发无义变异、SURF1 移码、ECHS1/TPK1/MT-ND6/MT-ATP6 错义变异 | 预期影响：无法建立基因型-表型关联 |
| I-TASSER 同源建模 | 生成蛋白三维结构 | 缺乏实验结构（如 MT-ATP6 冷冻电镜结构有缺失残基） | 输入：UniProt 序列；输出：全原子模型 | Methods 节："cryo-EM structure...multiple missing residues...made the coordinates unusable" | 预期影响：无法进行 MD 模拟；模型质量依赖模板 |
| GROMACS MD 模拟（100 ns） | 评估变异对结构稳定性的影响 | 提供结构层面的致病性证据 | 输入：WT/突变体模型；输出：RMSD/RMSF/Rg/SASA 轨迹 | Results 节：MT-ATP6 突变体 RMSD 降低但 RMSF/Rg/SASA 显示不稳定；ECHS1 突变体 RMSD 显著改变 | 预期影响：失去结构证据层，VUS 致病性判定更困难 |
| 多序列比对保守性分析 | 评估变异位点保守性 | 支持致病性判断 | 输入：同源序列；输出：保守性评分 | Results 节：TTC19 新发变异位点跨物种保守 | 预期影响：减弱进化保守性证据 |

## 09 关键公式符号
不适用。本文未使用数学公式或统计模型；MD 模拟采用标准力场参数（GROMACS 默认），但未提供具体方程。核心分析指标为 RMSD、RMSF、Rg、SASA，均为 MD 轨迹分析的标准几何量，未在文中给出公式。

## 10 实验设计与证据链
- **数据集**: 50 例疑似线粒体疾病儿科患者（2021-2025 年招募），其中 7 例临床确诊 LS；37 例年龄匹配对照（buccal swab 酶活参考范围）
- **规模**: 7 例 LS 患者（2 女 5 男），年龄 8 个月至 7 岁
- **指标**: 呼吸链复合物 I-IV 残余活性（%）、变异致病性注释（PolyPhen-2, CADD, APOGEE-2）、MD 稳定性指标（RMSD/RMSF/Rg/SASA）
- **基线**: 37 例年龄匹配对照的酶活参考范围（中位数）
- **骨干/仪器**: 分光光度计（酶活）、I-TASSER（建模）、GROMACS 2023.2（MD）、PyMol（可视化）
- **oracle 输入**: 临床诊断（Bernier 标准）+ MRI 特征 + 乳酸水平
- **评测协议**: 酶活 <40% 判定为缺陷（参照文献 [20]）；变异致病性按 ACMG/AMP 框架（部分应用）；MD 结果作为辅助证据

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|---|---|---|---|---|---|---|
| buccal swab 酶活检测 | LS 患者存在呼吸链缺陷 | 7 例患者 vs 37 例对照 | 6/7 例检出缺陷；Complex III 4/7、IV 4/7、II 1/7 | Complex III/IV 缺陷在印度 LS 队列中常见 | 不能确定缺陷的组织特异性或因果关系 | Table 1 |
| WES/WMS 遗传分析 | 鉴定致病基因 | 7 例患者 | TTC19 新发无义（S31）、SURF1 移码（S20/S24）、ECHS1 错义（S18）、TPK1 错义（S47）、MT-ND6/MT-ATP6 错义（S13/S50） | 遗传异质性高，核基因和 mtDNA 均涉及 | 未进行功能验证，部分变异为 VUS | Results 节 |
| MD 模拟（MT-ATP6 p.Met57Thr） | 变异影响蛋白稳定性 | WT vs 突变体，100 ns | RMSD 降低；RMSF 在残基 140 处波动；Rg 波动增加；SASA 暴露增加 | 变异可能增加结构不稳定性 | 不能确定功能后果或致病性 | Results 图 2c-f |
| MD 模拟（MT-ND6 p.Thr156Ile） | 变异影响蛋白稳定性 | WT vs 突变体，100 ns | RMSD 显著改变；RMSF 残基波动；Rg 前 40 ns 波动后稳定；SASA 无显著差异 | 变异可能引起构象改变 | 不能确定致病性（预测为良性） | Results 图 2i-l |
| MD 模拟（ECHS1 p.Arg54Cys） | 变异影响蛋白稳定性 | WT vs 突变体，100 ns | RMSD 显著构象改变；RMSF 在突变位点附近波动；Rg 持续波动；SASA 无显著变化 | 变异可能破坏结构稳定性 | 不能确定与生化表型（无酶活缺陷）的关联 | Results 图 4c-f |
| MD 模拟（TPK1 p.Asp207Val） | 变异影响蛋白稳定性 | WT vs 突变体，100 ns | RMSD 结构改变；RMSF/Rg/SASA 无显著变化 | 变异可能引起轻微结构改变 | 不能确定致病性（预测为良性） | Results 图 4i-l |

## 11 结论正确解读
- **任务范围**: 本文仅覆盖 7 例印度 LS 患儿，结论限于该小队列，不能推广至所有 LS 或印度人群。
- **oracle/真值输入**: 临床诊断基于 Bernier 标准 + MRI + 乳酸，非尸检或功能实验确认；buccal swab 酶活未与肌肉活检对照验证。
- **端到端状态**: 非端到端；MD 模拟仅作为变异解释的辅助工具，未与功能实验（如酶活测定、细胞呼吸实验）直接关联。
- **算力成本**: 未提供 MD 模拟的计算资源、耗时或力场参数细节。
- **历史数据依赖**: 依赖 2021-2025 年单中心数据，无外部验证队列。
- **模型依赖**: I-TASSER 同源模型质量未评估（无 TM-score/RMSD 与实验结构对比）；MD 模拟未提供力场、水模型、温度/压力耦合等参数。
- **最难情形**: ECHS1 变异患者（S18）无酶活缺陷，但 MD 显示结构不稳定，提示 buccal swab 可能漏检组织特异性缺陷；MT-ND6/MT-ATP6 变异预测为良性但 MD 显示结构改变，提示统计工具局限性。
- **群体/领域边界**: 仅限印度儿科人群，遗传背景可能与其他人群不同；结论不适用于成人 LS 或其他线粒体疾病。
- **不确定性**: 作者明确表示 MD 参数不足以单独确定致病性，需功能验证；buccal swab 结果应视为筛查而非确诊依据。
- **有边界的复述**: 在 7 例印度 LS 患儿中，buccal swab 酶活检测显示 Complex III/IV 缺陷为主；遗传分析鉴定出 TTC19 新发无义变异及多个错义变异；MD 模拟提示这些错义变异可能影响蛋白结构稳定性，但该结论限于计算层面，未经功能实验验证，且不能作为独立致病性证据。

## 12 作者自认局限
| 局限 | 具体表现 | 作者提出的未来方向 | 来源 |
|---|---|---|---|
| 样本量小 | 仅 7 例 LS 患者 | 需更大规模、多中心队列验证 | Limitations 节 |
| buccal swab 非金标准 | 未与肌肉活检对照；线粒体含量低可能漏检 | 建议在可行时使用肌肉活检验证 | Limitations 节 |
| 缺乏功能验证 | MD 模拟和 in-silico 预测不足以确定致病性 | 需功能实验（如酶活、细胞模型）验证变异效应 | Limitations 节 |
| 未验证 TTC19 新发变异功能 | 仅通过序列保守性和无义突变推断致病性 | 需进一步功能研究 | Results 节（TTC19 部分） |
| 患者失访 | 部分患者（S50、S13）失访，无法进行后续评估 | 未明确提及 | Results 节（S50 部分） |
| 无法确定基因型-表型关联 | 生化与遗传结果存在不一致（如 ECHS1 无酶活缺陷） | 需更大样本和标准化检测流程 | Discussion 节 |

## 13 批判性分析
| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|---|---|---|---|---|
| buccal swab 酶活检测未与肌肉活检对照 | 可能高估或低估缺陷率；组织特异性缺陷可能漏检 | 诊断准确性直接影响结论 | 在同一患者中同时检测 buccal swab 和肌肉活检酶活，比较一致性 | Limitations 节 |
| MD 模拟未提供力场、水模型、模拟参数 | 结果可重复性存疑；不同参数可能改变结论 | 计算结论的可靠性依赖参数选择 | 提供完整模拟参数；使用不同力场进行敏感性分析 | Methods 节（未提供细节） |
| I-TASSER 模型质量未评估 | 同源模型可能偏离天然构象，影响 MD 结果 | 结构结论的可靠性依赖模型质量 | 与实验结构（如 PDB）比对 TM-score/RMSD；使用 AlphaFold2 交叉验证 | Methods 节 |
| 仅用 RMSD/RMSF/Rg/SASA 评估稳定性 | 这些指标不足以捕捉功能影响（如配体结合、催化活性） | 结构稳定性 ≠ 功能丧失 | 结合分子对接、自由能计算（MM/PBSA）或功能实验 | Results 节 |
| MT-ND6/MT-ATP6 变异预测为良性但 MD 显示结构改变 | MD 可能过度解读；统计工具与结构分析结论矛盾 | 变异解释需多证据整合 | 使用 ClinVar/gnomAD 等数据库交叉验证；进行细胞功能实验 | Results 节（APOGEE-2 评分） |
| 未进行家系共分离分析（除 TPK1 外） | 无法确认变异的致病性 | 遗传诊断需家系证据 | 对父母及兄弟姐妹进行 Sanger 验证 | Results 节（仅 TPK1 提及父母分析） |
| 队列中 Complex III 缺陷频率异常高（4/7） | 可能反映选择偏倚（单中心、小样本）或印度人群特有突变谱 | 若为真实，将改变 LS 诊断流程 | 多中心、更大样本验证 | Discussion 节 |

## 14 学到什么
**Agent 提炼的知识候选**（面向蛋白质结构相关计算研究 × AI/物理模拟）：
1. **MD 模拟作为 VUS 注释的辅助层**: 本文展示了当统计预测工具（PolyPhen-2, APOGEE-2）与临床表型不一致时，MD 模拟（RMSD/RMSF/Rg/SASA）可提供结构层面的补充证据。可迁移至本课题：在变异致病性评估流程中，将 MD 稳定性指标作为 ACMG/AMP 框架中「功能证据」的计算替代。
2. **非侵入性采样与计算分析的整合**: buccal swab + WES + MD 的组合为资源有限环境提供了可行诊断路径。可迁移至本课题：探索其他非侵入性样本（如唾液、尿液外泌体）与计算结构分析的整合。
3. **多指标联合解读**: 本文同时使用 RMSD（整体稳定性）、RMSF（局部柔性）、Rg（紧密度）、SASA（溶剂暴露）四个指标，而非单一指标。可迁移至本课题：在评估突变对蛋白结构影响时，应联合多个几何指标，避免单一指标误导。
4. **模型质量评估的必要性**: 本文因缺乏实验结构而使用 I-TASSER 建模，但未评估模型质量。可迁移至本课题：在使用同源模型进行 MD 前，应使用 AlphaFold2 或实验结构交叉验证，并报告 TM-score/RMSD。
5. **生化表型与结构预测的关联**: ECHS1 变异患者无酶活缺陷但 MD 显示结构不稳定，提示组织特异性或代偿机制。可迁移至本课题：结构预测结果需与生化/临床表型对照，避免过度解读。

## 15 与已有知识连接
- **Leigh 综合征遗传学**: 本文引用的 >114 个相关基因、Complex I/IV 为主的经典观点（Introduction 节），与 OMIM #256000 及权威综述一致。本文的 Complex III 高频率发现与既往文献（Complex III 罕见）形成对比，提示人群差异。
- **buccal swab 酶活检测**: 本文方法参照 Saha et al. (2024) [17]，与既往研究（如 Mitochondrion 期刊相关方法学论文）一致，但需注意 buccal swab 与肌肉活检的一致性尚未充分验证。
- **MD 模拟在变异致病性评估中的应用**: 本文方法与近年文献（如 *Nature Reviews Genetics* 关于 VUS 功能预测的综述）中「计算功能预测」趋势一致，但本文未使用更先进的自由能计算（如 FoldX, Rosetta）或增强采样方法。
- **I-TASSER 与 GROMACS**: 均为成熟工具（I-TASSER: *Nature Methods* 2008; GROMACS: *Bioinformatics* 2013），本文使用方式为标准流程。
- **可迁移领域**: 本文的「MD 作为 VUS 辅助证据」思路可迁移至其他线粒体疾病（如 MELAS, NARP）或任何遗传性疾病的变异注释流程；「buccal swab 非侵入性酶活检测」思路可迁移至新生儿筛查或资源有限地区诊断。

## 16 研究想法
**Agent 生成的研究候选**：

1. **候选名称**: AlphaFold2-MD 联合管线用于线粒体蛋白错义变异致病性重分类
   - **来源局限/观察**: 本文使用 I-TASSER 建模但未评估模型质量；MD 结果与统计预测工具（PolyPhen-2, APOGEE-2）存在矛盾。
   - **核心假设**: AlphaFold2 预测结构（pLDDT > 70）作为 MD 起点，结合自由能计算（MM/PBSA 或 FoldX），可提高错义变异致病性分类的准确性。
   - **初步方法**: 选取本文 4 个错义变异（MT-ND6, MT-ATP6, ECHS1, TPK1），用 AlphaFold2 获取结构，GROMACS 100 ns MD，计算 ΔΔG 与 RMSD/RMSF/Rg/SASA，与 ClinVar/gnomAD 及功能实验数据对比。
   - **验证方式**: 与本文 MD 结果对比；使用已知致病/良性变异集（如 ClinVar）评估分类 AUC。
   - **可能的失败模式**: AlphaFold2 对膜蛋白（MT-ND6, MT-ATP6）预测质量可能不足；ΔΔG 计算对构象变化大的变异不敏感。

2. **候选名称**: buccal swab 转录组-蛋白结构整合模型用于线粒体疾病诊断
   - **来源局限/观察**: 本文 buccal swab 酶活检测在 ECHS1 患者中漏检缺陷，提示组织特异性表达或检测灵敏度不足。
   - **核心假设**: buccal swab 转录组数据可反映组织特异性线粒体基因表达，与蛋白结构预测（AlphaFold2）整合可提高诊断灵敏度。
   - **初步方法**: 收集 buccal swab RNA-seq 数据，分析线粒体相关基因表达；对变异基因进行 AlphaFold2 结构预测；建立「表达异常 + 结构不稳定」联合评分。
   - **验证方式**: 在独立队列中验证诊断灵敏度/特异性；与肌肉活检结果对比。
   - **可能的失败模式**: buccal swab 转录组与靶组织（脑、肌肉）表达谱差异大；样本量不足。

3. **候选名称**: 增强采样 MD（GaMD/REMD）用于评估线粒体蛋白错义变异的构象动力学
   - **来源局限/观察**: 本文使用常规 100 ns MD，可能无法采样稀有构象；RMSD/RMSF 对功能影响不敏感。
   - **核心假设**: 增强采样方法（如 GaMD）可捕获变异引起的构象重排（如底物通道开闭、蛋白-蛋白界面变化），比常规 MD 更敏感。
   - **初步方法**: 选取本文 ECHS1（酶活性中心）和 TPK1（底物结合域）变异，使用 GaMD 或 REMD 模拟，分析自由能景观（PCA, tICA）。
   - **验证方式**: 与酶活实验（如有）对比；比较增强采样与常规 MD 的区分度。
   - **可能的失败模式**: 计算成本高；力场误差在增强采样中被放大。

4. **候选名称**: 线粒体复合物 III/IV 组装缺陷的蛋白-蛋白对接模拟
   - **来源局限/观察**: 本文 TTC19 和 SURF1 均为组装因子，其变异导致复合物组装失败，但本文未模拟组装过程。
   - **核心假设**: 组装因子变异通过破坏蛋白-蛋白相互作用（PPI）导致复合物组装缺陷，分子对接可预测 PPI 破坏程度。
   - **初步方法**: 使用 AlphaFold2-Multimer 或 HADDOCK 模拟 TTC19/SURF1 与复合物亚基的相互作用；引入变异后计算结合自由能变化。
   - **验证方式**: 与已知致病变异对比；使用表面等离子共振（SPR）或免疫共沉淀验证。
   - **可能的失败模式**: 组装因子结构未知；PPI 预测精度有限。

4. **候选名称**: 线粒体蛋白变异的「结构-表型」关联数据库构建
   - **来源局限/观察**: 本文 7 例患者表型高度异质，但未系统关联基因型-结构-表型。
   - **核心假设**: 线粒体蛋白变异的「结构影响类型」（如稳定性、折叠、PPI、催化）与临床表型（如发病年龄、器官受累）存在可预测关联。
   - **初步方法**: 整合本文及文献中 LS 变异，用 AlphaFold2 + MD 分类结构影响类型，用机器学习（如随机森林）关联表型。
   - **验证方式**: 交叉验证；在独立队列中预测表型。
   - **可能的失败模式**: 表型数据标准化困难；样本量不足。