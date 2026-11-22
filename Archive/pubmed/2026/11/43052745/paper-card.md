## 01 基本信息
- **标题**: CMAdb: a structurally annotated database of chaperone-mediated autophagy substrates
- **作者与单位**: Sahu, Devid; Kaur, Joytika; Puthin, Nihar; Kumari, Sweta; Somani, Archit; Malhotra, Nidhi（单位未提供）
- **期刊/预印本平台**: BMC bioinformatics
- **年份**: 2026-11-19
- **论文类型**: 数据库/资源型论文（Database/Resource Article）
- **领域**: 蛋白质结构生物信息学 × 自噬（Chaperone-Mediated Autophagy, CMA）
- **关键词**: Chaperone-mediated autophagy; KFERQ-like motifs; AlphaFold; Structural annotation; Database; Solvent accessibility
- **DOI/arXiv 号**: 10.1186/s12859-026-06611-z
- **代码**: 未提供
- **数据**: 数据库可通过 https://cma-substrates.co.in 访问
- **阅读日期**: 2026-11-19
- **在课题方向中的位置**: 该文属于「蛋白质结构相关计算研究 × AI 方法」方向中的**结构注释与数据库构建**子方向。其核心贡献在于将 AlphaFold 预测结构与实验结构整合，对 CMA 底物的 KFERQ-like 基序进行系统性的结构注释（溶剂可及性、二级结构偏好），并构建了首个专门的 CMA 底物结构注释数据库。对于本课题读者，该文提供了一个将 AlphaFold 结构预测应用于**基序/功能位点结构特征分析**的完整范式，其「预测结构 + 实验结构交叉验证」的方法论可迁移至其他蛋白质功能基序的结构注释任务。

## 02 一句话总结
该文通过整合 103 个经实验验证的 CMA 底物 UniProt 条目、463 个 KFERQ-like 基序及 AlphaFold/实验结构，构建了首个 CMA 底物结构注释数据库 CMAdb，并基于 154 个非冗余 canonical 基序的结构分析发现约 72% 位于 α-螺旋区域、约 81% 溶剂暴露，其中中心残基埋藏比例最高（约 36.4%）。

## 03 研究问题
- **具体问题**: CMA 底物中 KFERQ-like 靶向基序的结构特征（二级结构偏好、溶剂可及性）是什么？这些基序如何嵌入全长蛋白结构中？多基序蛋白中哪些基序可能具有功能相关性？
- **为什么重要**: CMA 是一种高度选择性的蛋白降解途径，其底物选择性由 KFERQ-like 基序决定。理解这些基序的结构特征对于阐明 CMA 的调控机制、预测新型底物以及理解疾病相关 CMA 失调至关重要。此前约 75% 的人类蛋白质组被预测含有潜在 CMA 靶向基序，但缺乏结构层面的系统注释。
- **现有方法不足**: ① CMA 底物信息分散于大量文献中，缺乏集中式资源；② 已有研究主要聚焦于序列层面的基序识别，缺乏对基序在三维结构中嵌入方式（溶剂可及性、二级结构）的系统分析；③ 未充分利用 AlphaFold 预测结构来补充实验结构的覆盖不足。
- **精确研究问题**: Can structural annotation of KFERQ-like motifs (secondary structure preference and solvent accessibility) in experimentally validated CMA substrates reveal conserved structural features that inform substrate recognition mechanisms?

## 04 背景与发展脉络
*（标注：以下脉络为「经外部核验」——基于正文引用及领域常识）*

| 阶段 | 代表性方法 | 优点 | 局限 | 本文位置 |
|------|-----------|------|------|---------|
| **基序发现期** | KFERQ 基序的原始鉴定（Dice 实验室） | 确立了 CMA 靶向的序列基础 | 仅识别线性序列基序，无结构信息 | 继承此基础，将基序概念扩展至结构层面 |
| **基序预测期** | KFERQ finder (Kirchner et al., 2019) | 系统识别 canonical 和 potential 基序 | 仅基于序列，无法区分功能性基序与非功能性基序 | 直接采用 KFERQ finder 进行基序注释 |
| **结构预测突破期** | AlphaFold (Jumper et al., 2021; Abramson et al., 2024) | 高精度预测单体蛋白结构 | 预测结构≠实验结构，动态构象缺失 | 将 AF 预测结构作为实验结构的补充 |
| **结构-功能整合期** | 本文 CMAdb | 首次将 CMA 底物、基序、结构注释整合为数据库 | 基于静态结构，无法捕捉构象动态 | 本文位置：此阶段的开创性工作 |

## 05 核心痛点

| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|------|------|---------------|---------|
| **信息分散** | CMA 底物数据散落于大量独立研究 | 缺乏系统性的文献整理与集中式资源 | "information remains scattered across the literature"（Background 节） |
| **结构信息缺失** | 已有基序分析仅停留在序列层面 | 缺乏将基序映射到三维结构的系统方法 | "structural determinants governing CMA substrate recognition are poorly understood"（Abstract） |
| **多基序功能不明** | 多基序蛋白中哪些基序实际功能未知 | 基序功能可能取决于结构暴露程度，但缺乏结构注释 | "whose functionality may depend on motif exposure, solvent accessibility, and secondary structure preferences"（Abstract） |
| **实验结构覆盖不足** | 许多底物缺乏实验解析结构 | 膜蛋白、大复合物等难以结晶 | 使用 AlphaFold 预测结构补充（Methods 节） |
| **结构比较缺乏标准** | 预测结构与实验结构的一致性评估缺乏系统框架 | 需要统一的 RMSD 计算和可视化方案 | 通过 MatchMaker 叠加并报告 RMSD（Methods 节） |

## 06 核心思想

**1) 表面方法**：
构建一个整合文献 curated 的 CMA 底物数据集、KFERQ-like 基序注释、AlphaFold 预测结构与实验结构的数据库，并提供交互式 web 服务器供用户查询任意蛋白的结构注释信息。

**2) 核心洞察**：
- **结构上下文决定基序功能**：KFERQ-like 基序的功能不仅取决于序列本身，更取决于其在三维结构中的暴露程度和二级结构环境。约 81% 的基序溶剂暴露、72% 位于 α-螺旋，提示基序的可及性是 CMA 识别的前提。
- **AlphaFold 预测结构可作为实验结构的有效补充**：通过将 AF 预测结构与实验结构叠加（RMSD < 0.5 Å 为主），验证了 AF 模型在基序结构注释中的可靠性。
- **多基序蛋白的基序选择性可能由结构可及性决定**：在多基序蛋白中，至少一个基序保持暴露的观察提示基序冗余可能是功能保障机制。

**3) 可能的普适教训** [Analysis]：
- 对于任何基于序列基序的功能注释任务（如磷酸化位点、泛素化位点、蛋白互作 motif），将基序映射到三维结构并评估其可及性，可以显著提升功能预测的特异性。
- AlphaFold 预测结构在缺乏实验结构时的「结构倾向性」（structural tendencies）解读方式，为处理低置信度区域提供了新思路——预测结构反映的是构象倾向而非刚性状态。

## 07 方法总览

**输入**：用户提交的基因名或 UniProt 登录号（web server 查询）；curated 的 CMA 底物列表（数据库构建）

**输出**：
- 蛋白的 KFERQ-like 基序位置、类型（canonical/potential）、二级结构、溶剂可及性（RSA）
- 实验结构与 AlphaFold 预测结构的叠加可视化及 RMSD 值
- 同源蛋白结构模板信息
- 保守性分析结果

**模块**：
1. **数据 curation 模块**：从文献中系统收集实验验证的 CMA 底物，使用 KFERQ finder 识别基序
2. **结构获取模块**：从 PDB 获取实验结构，从 AlphaFold Database 获取预测结构
3. **结构分析模块**：DSSP 计算二级结构，FreeSASA 计算溶剂可及性
4. **同源搜索模块**：BLASTp 序列搜索 + Foldseek 结构搜索
5. **结构叠加模块**：ChimeraX MatchMaker 进行结构叠加并计算 RMSD
6. **Web 展示模块**：前端（HTML/Bootstrap/JavaScript）+ 后端（Flask/Gunicorn/Nginx）+ 存储（SQLite/S3）

**流程**：
1. 用户输入查询 → UniProt REST API 解析为登录号
2. 检索 PDB 实验结构 + AlphaFold 预测结构
3. BLASTp 搜索同源蛋白（E-value ≤ 1×10⁻⁷）
4. Foldseek 结构搜索识别结构同源物
5. 对每个结构：DSSP 注释二级结构，FreeSASA 计算 RSA
6. ChimeraX 叠加 AF 模型与实验结构，计算 RMSD
7. 结果以 JSON 返回前端渲染

**假设**：
- AlphaFold 预测结构可作为实验结构的合理近似（通过 RMSD 验证）
- 溶剂可及性阈值 25% 可区分埋藏/暴露基序（依据文献标准）
- 分离的蛋白链结构可代表生理状态下的可及性（作者承认此局限）

## 08 核心模块拆解

| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|------|------|---------|---------|---------|----------------------|
| **文献 curation 模块** | 系统收集实验验证的 CMA 底物 | 信息分散，需集中化 | 输入：文献；输出：99 个非冗余底物、103 个 UniProt 条目 | Abstract: "103 curated UniProt entries" | 数据库失去核心数据基础 |
| **KFERQ 基序注释模块** | 使用 KFERQ finder 识别 canonical/potential 基序 | 基序是 CMA 靶向的核心信号 | 输入：蛋白序列；输出：463 个基序（含 154 个非冗余 canonical） | Abstract: "463 annotated CMA-targeting motifs" | 无法进行任何基序相关分析 |
| **结构获取与整合模块** | 获取 PDB 实验结构 + AlphaFold 预测结构 | 需要三维结构信息进行注释 | 输入：UniProt ID；输出：实验结构 + AF 模型 | Methods: "integrating experimentally determined structures...with AlphaFold" | 结构注释无法完成 |
| **二级结构注释模块** | 使用 DSSP 注释基序残基的二级结构 | 揭示基序的构象偏好 | 输入：结构文件；输出：每个基序残基的二级结构 | Results: "~72% of the motifs are located within α-helical regions" | 无法发现 α-螺旋偏好这一核心发现 |
| **溶剂可及性分析模块** | 使用 FreeSASA 计算相对溶剂可及表面积 | 评估基序是否暴露于溶剂 | 输入：结构文件；输出：每个基序残基的 RSA 值 | Results: "~81% of the motifs are solvent-exposed" | 无法区分功能性基序与非功能性基序 |
| **同源搜索模块** | BLASTp 序列搜索 + Foldseek 结构搜索 | 提供同源结构模板和进化保守性 | 输入：查询序列/结构；输出：同源蛋白列表、保守性分数 | Methods: "BLASTp...Foldseek" | 无法提供保守性分析和结构上下文 |
| **结构叠加与 RMSD 模块** | ChimeraX MatchMaker 叠加 AF 模型与实验结构 | 验证 AF 预测可靠性 | 输入：AF 模型 + 实验结构；输出：叠加结构 + RMSD | Results: "RMSD values...less than 0.5 Å" | 无法评估 AF 预测质量 |
| **Web 服务器模块** | 提供交互式查询界面 | 使数据库可被社区使用 | 输入：用户查询；输出：结构注释结果 | Methods: "Flask...Gunicorn...Nginx" | 数据库不可访问，失去实用价值 |

## 09 关键公式符号

**不适用**。该文为数据库/资源型论文，未涉及数学公式或算法推导。核心分析指标为描述性统计（百分比、RMSD 值），无需公式化表达。

## 10 实验设计与证据链

**数据集/群体**：
- 99 个非冗余实验验证 CMA 底物蛋白（103 个 UniProt 条目，含跨物种同源）
- 463 个 KFERQ-like 基序注释
- 154 个非冗余 canonical 基序用于结构分析
- 158 个 canonical 基序的结构注释（含同源）
- 约 8000 个结构叠加

**指标**：
- 相对溶剂可及表面积（RSA），阈值 25% 区分埋藏/暴露
- RMSD（结构叠加质量）
- 二级结构分类（DSSP：α-螺旋、β-折叠、loop/转角）
- 保守性分数（Shannon 熵归一化）

**基线**：无明确基线比较，为描述性分析

**评测协议**：无标准 benchmark，采用文献 curated 数据集 + 结构分析

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|------|------------|-----------|------|-----------|----------------|------|
| 基序分类统计 | 底物可按基序类型分类 | canonical vs potential vs 无基序 | 67 canonical、27 potential、5 无基序 | 大多数底物含 canonical 基序 | 不能推断基序类型与底物功能的关系 | Results 节, Fig. 3A |
| 溶剂可及性分析 | 多数基序溶剂暴露 | RSA ≥ 25% vs < 25% | 约 81%（125/154）暴露 | 基序可及性是 CMA 识别的必要条件 | 不能证明暴露基序一定被识别 | Results 节, Fig. 3B |
| 二级结构偏好分析 | 基序偏好 α-螺旋 | α-螺旋 vs β-折叠 vs loop | 约 72%（110/154）位于 α-螺旋 | 基序具有 α-螺旋构象偏好 | 不能推断 α-螺旋是功能必需 | Results 节, Fig. 3B |
| 残基位置可及性分析 | 中心残基可及性最低 | 位置 -2 至 +2 的 RSA 比较 | 中心残基（位置 0）埋藏比例最高（约 36.4%） | 中心残基的埋藏可能具有功能意义 | 不能确定中心残基埋藏的功能后果 | Results 节, Fig. 3C |
| AF 与实验结构叠加 | AF 预测与实验结构一致 | RMSD 比较 | 多数 RMSD < 0.5 Å，少数 > 1 Å | AF 模型可用于基序结构注释 | 不能保证所有 AF 预测均可靠 | Results 节, Fig. 4 |
| 保守性分析 | 基序跨物种保守 | 6 个物种的直系同源比对 | 保守性分数接近 1 | 基序在进化上保守 | 保守性不等于功能性 | Results 节, Fig. S4 |
| KEGG 富集分析 | 底物富集于特定通路 | 79 个人类底物 vs 全基因组背景 | 富集于癌症代谢、HIF-1 等通路 | 底物功能多样性 | 不能推断通路富集的因果机制 | Results 节, Fig. 2C-D |

## 11 结论正确解读

- **任务范围**: 该文仅针对 CMA 底物（实验验证的 99 个非冗余蛋白），不涵盖所有含 KFERQ-like 基序的蛋白（后者约 75% 人类蛋白质组）。结论不能外推至所有潜在底物。
- **oracle/真值输入**: 底物列表来自文献实验验证（生化/细胞实验），基序识别依赖 KFERQ finder 的规则。结构注释依赖 AlphaFold 预测（非实验结构）作为主要来源。
- **端到端状态**: 数据库为静态资源，不提供动态构象采样或结合机制预测。web server 仅提供结构注释和比较，不进行新基序预测。
- **算力成本**: 未提供具体算力需求。AlphaFold 预测和结构叠加计算在服务器端完成，用户端仅需浏览器渲染。
- **历史数据依赖**: 底物列表截至论文发表时，数据库声明会定期更新，但更新频率未明确。
- **模型依赖**: 结构注释高度依赖 AlphaFold 预测质量。作者通过 RMSD 验证了与实验结构的一致性，但未系统评估 AF 低置信度区域（pLDDT < 50）的注释可靠性。
- **最难情形**: 多基序蛋白中基序的功能选择性、膜蛋白/ intrinsically disordered regions 的结构注释、低保守性基序的跨物种推断。
- **群体/领域边界**: 底物覆盖 6 个物种（人、鼠、大鼠、牛、猪、兔），以人类为主（79/99）。其他物种的底物覆盖有限。
- **不确定性**: 结构注释基于静态结构，无法反映基序在 Hsc70 结合时的构象变化。作者明确承认"structures...may not capture conformational changes that occur during substrate recognition by Hsc70"（Results 节）。

**有边界的复述**: 在 99 个实验验证的 CMA 底物中，canonical KFERQ-like 基序主要位于 α-螺旋区域（约 72%）且多数溶剂暴露（约 81%），中心残基埋藏比例最高（约 36.4%）。这些发现基于静态结构（实验 + AlphaFold 预测），描述了 curated 数据集的结构特征，但不构成对 CMA 识别机制的因果解释。

## 12 作者自认局限

| 局限 | 具体表现 | 作者提出的未来方向 | 来源 |
|------|---------|-------------------|------|
| **静态结构局限** | 展示的结构为未结合（native/unbound）构象，无法捕捉 Hsc70 识别过程中的构象变化 | 未明确提及 | Results 节: "structures...may not capture conformational changes that occur during substrate recognition by Hsc70" |
| **溶剂可及性计算基于分离链** | 对实验结构，溶剂可及性计算在分离的蛋白链上进行，而非完整生物学组装体 | 未明确提及 | Results 节: "solvent accessibility calculations were performed on isolated protein chains rather than reconstructed biological assemblies" |
| **寡聚体界面基序可能误判** | 位于寡聚体界面的基序在分离链中可能显示为暴露，但在组装体中实际埋藏 | 未明确提及 | Results 节（同上） |
| **数据集偏差** | 数据集为实验验证底物，可能偏向易于验证的蛋白，存在 ascertainment bias | 未明确提及 | Results 节: "dataset may be enriched for solvent-exposed motifs that were more readily identified as functional" |

## 13 批判性分析

| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|----------------|-------------------|---------|---------|------|
| **α-螺旋偏好的普遍性存疑** | 72% 基序位于 α-螺旋可能反映数据集偏差（可溶性球蛋白为主），而非 CMA 识别的普遍特征。膜蛋白、 intrinsically disordered proteins 的基序构象偏好可能不同 | 若 α-螺旋偏好是数据偏差而非生物学规律，则基于此的底物预测策略可能失效 | 在独立数据集（如膜蛋白底物、液-液相分离蛋白）中检验基序的二级结构分布 | Results 节 Fig. 3B；数据集构成（99 个底物，物种和蛋白类型分布未详细报告） |
| **溶剂可及性阈值 25% 的合理性** | 25% 阈值来自文献，但不同蛋白大小、构象状态下 RSA 计算可能不稳定。中心残基埋藏比例最高（36.4%）的发现可能受阈值选择影响 | 若阈值不恰当，暴露/埋藏分类可能误导功能推断 | 进行阈值敏感性分析（如 15%、35%），检验结论是否稳健 | Results 节 Fig. 3C；Methods 节 FreeSASA 参数 |
| **AlphaFold 预测结构的验证不充分** | 仅报告 RMSD < 0.5 Å 为主，但未系统区分高/低置信度区域。低 pLDDT 区域的基序注释可能不可靠 | AF 预测在 loop 区域和 domain 边界常不可靠，这些区域恰可能是基序所在位置 | 按 pLDDT 分层报告基序注释的可靠性；对低置信度基序进行实验验证 | Results 节 Fig. 4；Methods 节 pLDDT 着色方案 |
| **多基序蛋白的功能推断不足** | 观察到多基序蛋白中至少一个基序暴露，但未检验暴露基序是否实际介导 CMA | 暴露是必要条件而非充分条件，其他因素（如邻近序列、翻译后修饰）可能调控基序功能 | 对多基序底物进行突变分析，验证暴露基序的功能贡献 | Results 节："at least one of the motifs remain exposed" |
| **web server 的验证缺失** | 未报告 web server 的基准测试、用户测试或与其他数据库的互操作性验证 | 数据库的实用性和可访问性是其核心价值，缺乏验证影响可信度 | 提供 API 文档、示例查询、与其他资源（UniProt, PDB）的交叉引用测试 | Methods 节 web server 描述 |

## 14 学到什么

**Agent 提炼的知识候选**：

1. **基序-结构映射方法论**：将线性序列基序（如 KFERQ-like）映射到三维结构并系统评估其溶剂可及性和二级结构，是提升基序功能预测特异性的通用策略。可迁移至其他功能基序（如磷酸化位点、蛋白互作 motif、信号肽）的结构注释任务。

2. **AlphaFold 预测结构的「结构倾向性」解读**：将 AF 预测结构视为「结构倾向」而非刚性状态，特别适用于低置信度区域的功能注释。这一思路可迁移至 intrinsically disordered regions 的功能预测和构象转换位点的识别。

3. **多基序蛋白的基序冗余假说**：多基序蛋白中至少一个基序保持暴露的观察，提示基序冗余可能是功能保障机制。这一假说可迁移至其他多价相互作用系统（如多泛素化位点、多 SH3 配体）的功能分析。

4. **实验结构与预测结构的互补验证框架**：通过 RMSD 叠加验证 AF 预测与实验结构的一致性，并分别报告两种来源的结构注释，为结构生物信息学数据库提供了质量控制的范例。

5. **上下文依赖性基序的识别策略**：通过整合结构注释和文献证据识别「上下文依赖性基序」（context-dependent motifs），即那些在特定构象或结合状态下才暴露的基序。这一策略可迁移至构象激活的酶活性位点、隐蔽核定位信号等研究。

6. **数据库设计的模块化架构**：前端展示 + 后端处理 + 缓存存储（SQLite + S3）的架构，以及异步任务处理（冷查询 60-180 秒），为构建交互式结构生物学数据库提供了可复用的技术方案。

## 15 与已有知识连接

- **CMA 领域基础**: 与 Dice 实验室的 KFERQ 基序原始鉴定工作直接衔接（参考文献 5-8），以及 Kirchner et al. (2019) 的 KFERQ finder 工具（参考文献 9）。CMAdb 是对这些序列层面工作的结构层面扩展。
- **AlphaFold 应用**: 与 Jumper et al. (2021) Nature 和 Abramson et al. (2024) Nature 的 AlphaFold 系列工作直接相关。该文展示了 AF 预测结构在功能注释（而非单纯结构预测）中的应用范式。
- **结构-功能关系数据库**: 与 PDBe、SCOP、CATH 等结构数据库互补，CMAdb 聚焦于特定功能基序的结构注释，类似于 ELM（Eukaryotic Linear Motif）数据库的结构扩展。
- **自噬领域**: 与宏观自噬（macroautophagy）和微自噬（microautophagy）的底物数据库形成对比，CMAdb 是首个专门针对 CMA 底物的结构注释资源。
- **[Analysis] 可迁移方向**: 该文的方法论可迁移至其他选择性蛋白降解途径（如 N-end rule pathway、ubiquitin-proteasome system 的 degron 结构注释），以及泛素化、磷酸化等 PTM 位点的结构上下文分析。其「预测结构 + 实验结构交叉验证」的框架也适用于其他 AF 预测结构的下游功能注释任务。

## 16 研究想法

**Agent 生成的研究候选**：

1. **候选名称**: 基于结构可及性的 KFERQ-like 基序功能预测器
   - **来源局限/观察**: CMAdb 发现约 19% 的 canonical 基序埋藏，但这些埋藏基序是否具有功能尚不明确。现有 KFERQ finder 仅基于序列，无法区分功能性基序。
   - **核心假设**: 结合结构可及性（RSA）、二级结构偏好和进化保守性，可以显著提升 KFERQ-like 基序功能预测的特异性。
   - **初步方法**: 以 CMAdb 的 154 个 canonical 基序为训练集，提取 RSA、二级结构、保守性、domain 位置等特征，训练分类器区分功能性/非功能性基序。使用实验验证的底物作为正例，随机蛋白中的基序作为负例。
   - **验证方式**: 留一法交叉验证 + 独立实验数据集验证；对预测的功能性基序进行突变分析。
   - **创新状态**: unverified

2. **候选名称**: CMA 底物构象动态与基序暴露的 MD 模拟研究
   - **来源局限/观察**: CMAdb 基于静态结构，作者承认无法捕捉 Hsc70 识别时的构象变化。约 19% 的埋藏基序可能在特定构象下暴露。
   - **核心假设**: 埋藏基序通过构象波动（如 domain 运动、局部展开）实现瞬时暴露，这种动态暴露是 CMA 调控的重要机制。
   - **初步方法**: 选取 CMAdb 中埋藏基序的代表性底物，进行 μs 级 MD 模拟，计算基序的瞬时 RSA 分布和暴露频率。结合 Markov state model 识别暴露态。
   - **验证方式**: 与实验数据（如 HDX-MS、交联质谱）对比；检验暴露频率与底物降解速率的相关性。
   - **创新状态**: unverified

3. **候选名称**: 基于 AF2 结构比对的新型 CMA 底物预测
   - **来源局限/观察**: CMAdb 仅包含实验验证的底物，而约 75% 人类蛋白质组含潜在基序。结构上下文可能比序列本身更具预测力。
   - **核心假设**: 含暴露 canonical 基序且基序位于 α-螺旋区域的蛋白更可能是功能性 CMA 底物。
   - **初步方法**: 对人类蛋白质组运行 AF2 预测，计算所有 KFERQ-like 基序的 RSA 和二级结构，筛选高暴露 + α-螺旋的候选底物。与已知底物特征比对，排序候选。
   - **验证方式**: 选取 top 候选进行体外 Hsc70 结合实验和细胞降解实验。
   - **创新状态**: unverified

4. **候选名称**: 上下文依赖性基序（context-dependent motifs）的系统识别与数据库扩展
   - **来源局限/观察**: CMAdb 识别了「上下文依赖性基序」的概念，但未系统化。这类基序可能在特定细胞条件（如应激、代谢变化）下通过 PTM 或构象变化激活。
   - **核心假设**: 上下文依赖性基序可通过整合结构注释、PTM 位点和蛋白互作网络信息进行系统识别。
   - **初步方法**: 扩展 CMAdb 框架，整合 PhosphoSitePlus 等 PTM 数据库，识别位于基序内或邻近的 PTM 位点。结合 AlphaFold 预测的构象变化（如 AF-cluster）识别条件性暴露基序。
   - **验证方式**: 文献验证 + 细胞实验验证特定条件下的基序激活。
   - **创新状态**: unverified

5. **候选名称**: 基于结构注释的 CMA 底物-疾病关联分析
   - **来源局限/观察**: CMAdb 的 KEGG 富集分析显示底物富集于癌症代谢、HIF-1 信号等通路，但未深入分析结构特征与疾病关联。
   - **核心假设**: 底物基序的结构特征（暴露程度、二级结构）与疾病相关突变存在关联，结构破坏可能导致 CMA 底物异常积累。
   - **初步方法**: 将 CMAdb 底物与 ClinVar、COSMIC 等疾病突变数据库交叉比对，分析位于基序区域或影响基序可及性的突变。使用 AF2 预测突变体的结构变化。
   - **验证方式**: 统计富集分析 + 代表性突变体的功能实验。
   - **创新状态**: unverified