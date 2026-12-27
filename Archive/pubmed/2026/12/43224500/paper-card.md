## 01 基本信息
- **标题**: AMIA: an automated workflow for analysing the structural and dynamic effects of protein variants
- **作者与单位**: Brown, Keaghan; Cloete, Ruben（South African National Bioinformatics Institute, University of the Western Cape, South Africa）
- **期刊/预印本平台**: Journal of Cheminformatics
- **年份**: 2026
- **论文类型**: 方法学/工具类论文（软件工作流描述）
- **领域**: 蛋白质结构生物信息学、变异效应预测、分子动力学模拟分析
- **关键词**: 蛋白质变异、自动化工作流、结构分析、分子动力学、变异优先级排序
- **DOI/arXiv 号**: 10.1186/s13321-026-01320-4
- **代码**: https://github.com/kbrown3687524/amia
- **数据**: 未提供（文中提及测试数据集随仓库分发）
- **阅读日期**: 2026-07-01（基于DOI日期推断，实际以用户阅读时间为准）
- **在课题方向中的位置**: 本文属于「蛋白质结构相关计算研究 × 物理模拟（MD）」交叉方向中的**变异效应自动化分析工具**。它不提出新的AI模型或新的物理采样方法，而是将已有的结构预测、稳定性预测（MAESTRO/DDMUT）、对接（AutoDock Vina）、MD轨迹分析（MDAnalysis）等工具整合为端到端流水线，解决变异优先级排序中的**可重复性**和**规模化**问题。其核心价值在于工作流工程化，而非算法创新。

## 02 一句话总结
本文提出一个名为AMIA的开源模块化工作流，将变异引入、极性接触变化分析、折叠自由能变化预测（MAESTRO/DDMUT）、变构位点预测（PASSer）、小分子对接（AutoDock Vina）和MD轨迹统计分析（RMSD/RMSF/Rg/PCA/氢键/离子键）整合为自动化流水线，以可重复、可扩展的方式对蛋白质变异进行结构-动力学效应的综合优先级排序。

## 03 研究问题
- **具体问题**: 如何自动化、可重复地分析蛋白质变异对结构（接触、稳定性）和动力学（MD轨迹）的影响，从而对变异进行优先级排序以指导实验验证？
- **为什么重要**: 基因组测序产生大量错义变异，实验验证成本高、通量低。需要计算工具将变异列表缩减为可管理的候选集。现有工具要么只做静态分析（如mCSM、SDM），要么需要大量手动操作（如单独运行PyMOL、GROMACS、MAESTRO），导致耗时、易错、不可重复。
- **现有方法为何不足**: 
  - 现有工具（I-mutant、MAESTRO、mCSM等）只覆盖单一分析维度（如稳定性），缺乏对接触变化、变构位点、对接和MD动力学的整合。
  - 手动执行多工具流程需要跨多个软件平台管理输入输出，耗时且易出错。
  - 3DVizSNP局限于VCF文件输入，SWISS-PO局限于人工精选基因列表。
- **精确的「Can ... ?」研究问题**: Can an automated, modular workflow integrate static structural analysis (mutation introduction, contact changes, ΔΔG) with downstream MD trajectory statistics to enable reproducible, scalable prioritization of protein variants for experimental validation?

## 04 背景与发展脉络
*（标注：以下脉络为「经外部核验」——基于文中引用及领域常识，但具体阶段划分和代表性方法选择为本文框架）*

| 阶段 | 代表性方法 | 优点 | 局限 | 本文位置 |
|------|-----------|------|------|---------|
| 序列/进化保守性预测 | SIFT, PolyPhen-2 | 快速、全基因组可扩展 | 缺乏结构/动力学信息，无法解释机制 | 本文不替代，但可互补 |
| 静态结构稳定性预测 | SDM, mCSM, MAESTRO, DDMUT | 基于结构特征预测ΔΔG，计算快 | 仅静态快照，忽略构象动态；不同工具间结果可能不一致 | 本文整合MAESTRO/DDMUT作为模块之一 |
| 手动多工具流水线 | PyMOL + GROMACS + MAESTRO 手动串联 | 灵活、可定制 | 耗时（数天）、易错、不可重复、需多领域专业知识 | 本文自动化此流程 |
| 自动化变异分析工作流 | AMIA（本文） | 端到端自动化、模块化、可扩展、含MD分析 | 依赖外部工具（MAESTRO需下载、PASSer/DDMUT需网络）；MD模拟本身仍需外部执行 | 本文位置 |

**本文主张的位置**: 在「静态结构分析」和「MD动力学分析」之间架起自动化桥梁，填补现有工具在**全流程整合**和**可重复性**上的空白。

## 05 核心痛点
| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|------|------|---------------|---------|
| 手动分析耗时 | 变异引入需160-180分钟，接触分析需360-420分钟，轨迹分析需数天 | 每个步骤需人工管理输入输出、等待软件交互 | Results 表3 |
| 可重复性差 | 手动操作易出错，不同操作者结果可能不同 | 缺乏标准化输入输出格式和自动化日志 | Introduction（"inconsistencies in reproducibility"） |
| 工具碎片化 | 稳定性、接触、动力学分析分散在不同软件中 | 现有工具各自独立，缺乏整合 | Introduction（"limited integration of various structural datasets"） |
| 规模化受限 | 大量变异无法逐一手动分析 | 手动流程无法并行处理多系统 | Discussion（"parallelizing computations"） |
| 静态分析局限 | 仅看静态结构无法捕捉构象变化 | 静态结构分析忽略时间维度 | Introduction（"dynamic effects"） |
| 外部依赖 | MAESTRO需下载二进制，DDMUT/PASSer需网络连接 | 工具本身为外部服务 | Methods（"requires network connection"） |

## 06 核心思想
1. **表面方法**: 构建一个Python工作流，将变异引入（PyMOL）、接触变化分析（PyMOL脚本）、稳定性预测（MAESTRO或DDMUT）、变构位点预测（PASSer）、小分子对接（AutoDock Vina）和MD轨迹分析（MDAnalysis）串联为两个阶段（Phase 1: 静态分析；Phase 2: 动力学分析），通过配置文件控制可选模块。

2. **核心洞察**: 
   - **模块化而非单体化**: 不重新发明算法，而是将已验证的独立工具通过标准化接口整合，降低使用门槛。
   - **静态-动态两级筛选**: 先用静态分析（接触、ΔΔG）快速筛选候选变异，再对高优先级变异进行MD模拟和轨迹分析，避免对所有变异都做昂贵的MD。
   - **自动化日志和检查点**: 通过检查点系统避免重复计算，通过标准化输出（CSV+图）保证可重复性。

3. **可能的普适教训** [Analysis]: 
   - 在蛋白质结构计算领域，**工作流工程化**与算法创新同等重要。许多实验室已有独立工具，但缺乏整合导致效率低下。
   - **两级筛选策略**（先静态后动态）是处理大规模变异列表的实用范式，可迁移到其他需要多尺度分析的任务（如先对接后MD的虚拟筛选）。
   - 对依赖外部Web服务的模块，提供本地替代方案（如MAESTRO vs DDMUT）是增强鲁棒性的好设计。

## 07 方法总览
- **输入**: (1) 野生型蛋白结构（PDB格式）；(2) 变异列表（CSV，含标准命名如C31S）；(3) 配置文件（YAML，控制可选模块开关）
- **输出**: (1) 变异后结构文件（PDB）；(2) 接触变化表（HTML+CSV）；(3) 稳定性变化表（ΔΔG值）；(4) 变构位点预测结果；(5) 对接打分及top 10构象；(6) MD轨迹统计图（RMSD/RMSF/Rg/PCA/氢键/离子键）
- **模块**:
  1. **mutintro.py**: 变异引入（PyMOL Mutagenesis Wizard + MMFF94优化）
  2. **contacts.py**: 极性接触变化（3.5Å截断，氢键/离子键）
  3. **maestroxana.py / ddmutana.py**: 稳定性预测（MAESTRO本地或DDMUT Web API）
  4. **autoallo.py**: 变构位点预测（PASSer API）
  5. **autodock.py**: 小分子对接（AutoDock Vina + Open Babel格式转换）
  6. **trajstat.py**: MD轨迹分析（MDAnalysis: RMSD/RMSF/Rg/PCA/氢键/离子键）
- **流程**: 配置文件 → Phase 1（变异引入→接触→稳定性→变构→对接）→ 外部MD模拟（GROMACS）→ Phase 2（轨迹分析）
- **训练**: 不涉及（非机器学习方法）
- **工具**: Python 3.12.9, PyMOL 3.1.4.1, Biopython 1.80, MDAnalysis 2.4.0, AutoDock Vina 1.1.2, Open Babel 3.1.1, MAESTRO 1.2.35, Pandas, NumPy, SciPy, Matplotlib, Plotly
- **假设**: (1) 用户提供高质量PDB结构；(2) MD模拟由外部工具执行（GROMACS）；(3) 变异命名遵循标准氨基酸单字母/三字母代码

## 08 核心模块拆解
| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|------|------|---------|---------|---------|---------------------|
| mutintro.py | 变异引入+结构优化 | 生成变异结构是后续所有分析的基础 | 输入: PDB+变异列表；输出: 变异PDB | Results 表3（5分钟 vs 手动160-180分钟） | 无法生成变异结构，整个流程中断 |
| contacts.py | 极性接触变化分析 | 识别变异导致的氢键/离子键得失 | 输入: WT/变异PDB；输出: 接触变化表 | Results 表3（1分钟 vs 手动360-420分钟） | 失去局部相互作用变化的定量信息 |
| maestroxana.py / ddmutana.py | 稳定性预测（ΔΔG） | 评估变异对蛋白折叠自由能的影响 | 输入: WT/变异PDB；输出: ΔΔG值 | Methods（MAESTRO v1.2.35, DDMUT API） | 失去热力学稳定性维度；两者可互为替代 |
| autoallo.py | 变构位点预测 | 识别潜在变构口袋，辅助药物设计 | 输入: PDB；输出: 候选变构位点 | Methods（PASSer API） | 失去变构调控信息；可选模块 |
| autodock.py | 小分子对接 | 评估变异对配体结合的影响 | 输入: PDB+SMILES；输出: 对接打分+构象 | Methods（AutoDock Vina 1.1.2） | 失去配体结合维度；可选模块 |
| trajstat.py | MD轨迹统计分析 | 从动力学角度评估变异效应 | 输入: 轨迹+拓扑；输出: RMSD/RMSF/Rg/PCA/氢键/离子键图 | Results 图2（应用于HIV-1 Tat-TAR案例） | 失去动力学维度，退化为纯静态分析 |

## 09 关键公式符号
- **ΔΔG = ΔG_WT − ΔG_Mutant**（稳定性变化）
  - ΔG_WT: 野生型蛋白折叠自由能
  - ΔG_Mutant: 变异体蛋白折叠自由能
  - 用途: 判断变异对蛋白稳定性的影响（正值表示去稳定化，负值表示稳定化）
  - 直觉: 变异导致的自由能变化，正值越大越可能破坏折叠
  - 来源: Methods（"stability values (ΔG) are then tabulated along the changes in Gibbs free energy (ΔΔG) between WT and variant structures calculated using ΔΔG = ΔG_WT − ΔG_Mutant"）
- **RMSD（Root Mean Square Deviation）**
  - 用途: 衡量蛋白构象相对于参考结构的偏差
  - 直觉: 值越大表示构象偏离越远
  - 来源: Methods（"RMSD analysis is executed to visualize the deviation of atoms over the course of the simulation"）
- **RMSF（Root Mean Square Fluctuation）**
  - 用途: 衡量每个残基在模拟中的平均波动
  - 直觉: 高RMSF区域表示柔性区域
  - 来源: Methods（"RMSF analysis measures the average fluctuation of particular atoms or residues"）
- **Rg（Radius of Gyration）**
  - 用途: 衡量蛋白结构的紧凑性
  - 直觉: 值增大表示结构展开，值减小表示结构更紧凑
  - 来源: Methods（"radius of gyration (Rgyr) is an indicator of structure compactness"）
- **PCA（Principal Component Analysis）**
  - 用途: 降维提取蛋白运动的主要模式
  - 直觉: 前几个主成分捕获最大方差的集体运动
  - 来源: Methods（"PCA maps a trajectory's atomic coordinates into a low-dimensional space"）

## 10 实验设计与证据链
- **数据集**: HIV-1 Tat蛋白变异体（C31S, R57S, Q63E, TatMulti三突变体），结合TAR RNA元件；PDB结构来自先前研究（Gotora et al. 2024）
- **规模**: 4个变异系统 + 1个野生型对照；MD模拟500 ns × 2次重复
- **指标**: RMSD, RMSF, Rg, PCA协方差, 氢键数, 离子相互作用数, ΔΔG
- **基线**: 手动执行相同分析流程（使用秒表计时）
- **骨干/仪器**: Dell Inspiron 15 3520（Intel i7-1255U, 10核12线程, 16GB RAM）
- **oracle输入**: 无（使用实验/文献已知的Tat-TAR相互作用作为验证背景）
- **评测协议**: 对比AMIA自动化流程与手动流程的耗时；通过HIV-1 Tat-TAR案例展示生物学可解释性

| 实验 | 检验的claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|------|-----------|-----------|------|-----------|----------------|------|
| 运行时基准测试 | AMIA显著减少分析时间 | AMIA vs 手动（7个系统，1-6个变异/系统） | 变异引入: 5min vs 160-180min（32-36×加速）；接触分析: 1min vs 360-420min（360-420×加速）；轨迹分析: 7-12h vs 数天 | AMIA大幅提升效率 | 未报告不同硬件条件下的加速比 | Results 表3 |
| HIV-1 Tat-TAR案例 | AMIA能产生生物学有意义的变异效应分析 | 4个Tat变异 vs 野生型 | 变异体显示RMSD增加、RMSF变化、氢键/离子相互作用改变；Q63E变化最显著 | AMIA能区分不同变异的影响程度 | 未与实验结合亲和力数据直接对比 | Results 图2 |
| 模块可选性 | 用户可按需启用/禁用模块 | 配置文件控制 | 变构预测和对接为可选模块 | 工作流灵活 | 未测试所有模块组合 | Methods（"optional modules"） |

## 11 结论正确解读
- **任务范围**: 本文只验证了AMIA在**HIV-1 Tat-TAR系统**上的应用，未在多种蛋白系统上系统验证泛化性。
- **oracle/真值输入**: 变异结构由PyMOL引入，未与实验解析的变异体结构对比验证准确性。
- **端到端状态**: 工作流**不是完全端到端**——MD模拟本身（GROMACS）需外部执行，AMIA只负责模拟前的结构准备和模拟后的轨迹分析。
- **算力成本**: 报告了单台笔记本上的运行时间，但未报告MD模拟本身的算力需求（因MD在外部执行）。
- **历史数据依赖**: 不依赖历史数据（非机器学习方法），但依赖用户提供的PDB结构质量。
- **模型依赖**: 依赖PyMOL的MMFF94力场（局部优化）和MAESTRO/DDMUT的预测精度。
- **最难情形**: 膜蛋白、纤维蛋白、无已知结构的蛋白（需先预测结构）不在当前版本支持范围内。
- **群体/领域边界**: 仅适用于**球状蛋白**的**点突变**分析；不适用于插入/缺失、融合蛋白等。
- **不确定性**: 作者明确承认ΔΔG预测为"indicative estimates rather than exact thermodynamic measurements"。

**有边界的复述**: AMIA是一个自动化工作流，能在约12小时内完成从变异引入到MD轨迹统计分析的流程（不含MD模拟本身），在HIV-1 Tat-TAR案例中成功区分了不同变异的结构-动力学效应差异，但其预测精度受限于底层工具（MAESTRO/DDMUT/PyMOL），且当前仅支持球状蛋白的点突变分析。

## 12 作者自认局限
| 局限 | 具体表现 | 作者提出的未来方向 | 来源 |
|------|---------|-------------------|------|
| 仅支持球状蛋白 | 无法分析膜蛋白和纤维蛋白 | 引入膜环境分析（膜密度、双层厚度、侧向扩散） | Discussion（"currently only capable of analysing globular structures"） |
| ΔΔG预测为经验性估计 | 非精确热力学测量 | 改进预测精度 | Discussion（"empirical nature of structure-based tools"） |
| PyMOL局部优化限制 | MMFF94仅解决侧链冲突，无法捕捉主链重排 | 开发更精确的结构优化方法 | Discussion（"without capturing large-scale backbone rearrangements"） |
| 外部Web服务依赖 | ddmutana.py和autoallo.py需网络连接 | 提供本地替代方案 | Methods（"will require a network connection"） |
| 配体/离子预置入 | 配体、离子、DNA需在分析前手动叠加到结构上 | 自动化配体放置 | Discussion（"superimposed into the model systems prior to...calculations"） |
| MD模拟未自动化 | 系统准备和MD执行需外部工具 | 集成MD准备模块 | Discussion（"does not automate MD system preparation or production runs"） |

## 13 批判性分析
| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|----------------|-------------------|---------|---------|------|
| 运行时基准测试仅报告单次测量 | 未报告标准差或多次重复，可能受系统负载影响 | 加速比的可信度取决于测量稳定性 | 多次重复基准测试并报告变异系数 | Results 表3（未注明重复次数） |
| 案例研究仅展示4个变异体 | 样本量小，无法评估工作流在不同蛋白系统上的泛化性 | 工具价值需在多样本上验证 | 在多个蛋白-配体系统上测试 | Results 图2（仅Tat-TAR） |
| 未与实验数据直接对比 | 变异效应（如RMSF变化）未与实验结合亲和力或功能数据关联 | 计算预测的生物学有效性需实验验证 | 与已知实验数据（如结合亲和力）对比 | 全文未提及实验验证 |
| 模块间数据传递依赖文件命名约定 | 文件名解析变异信息，可能因命名不规范出错 | 鲁棒性影响实际使用 | 测试非标准命名输入 | Methods（"mutations present within the variant file are extrapolated from the file name"） |
| 未讨论与AI预测工具（如AlphaFold）的集成 | 变异结构由PyMOL引入，未利用AI结构预测 | 现代变异分析常结合AI预测 | 测试与AlphaFold预测结构作为输入的兼容性 | 全文未提及AI工具集成 |
| 并行化仅限单机多核 | 未支持集群/云分布式计算 | 大规模变异筛选的扩展性受限 | 测试在HPC集群上的性能 | Discussion（"multiprocessing"而非MPI） |

## 14 学到什么
**Agent 提炼的知识候选**:

1. **可迁移概念——两级筛选策略**: 先做低成本静态分析（接触、ΔΔG）筛选候选，再对高优先级变异做昂贵MD分析。此策略可迁移到任何需要多尺度计算的任务（如先对接后MD的虚拟筛选、先序列预测后结构验证的变异分析）。

2. **可迁移方法——模块化工作流设计**: 不重新发明算法，而是将已验证工具通过标准化接口整合。在蛋白质结构计算研究中，可借鉴此思路将AlphaFold、MD模拟、对接等工具整合为自动化pipeline。

3. **可迁移实验设计——运行时基准测试**: 用「自动化 vs 手动」的耗时对比作为工具价值证据。此设计可迁移到任何工具类论文，但需注意报告多次重复和标准差。

4. **可迁移思路——检查点系统**: 通过检查点避免重复计算，对长流程（如MD分析）特别有用。可迁移到需要多步骤计算的任何工作流。

5. **可迁移概念——静态-动态互补**: 静态结构分析（ΔΔG、接触）和动态分析（MD轨迹）提供互补信息，整合两者比单一方法更全面。此思路可迁移到变异致病性预测、药物耐药性分析等。

6. **可迁移工具——MDAnalysis轨迹分析模块**: 文中展示的RMSD/RMSF/Rg/PCA/氢键/离子键分析流程，可直接复用于其他MD模拟项目的轨迹分析。

7. **可迁移设计——可选模块配置**: 通过配置文件控制可选模块（变构预测、对接），使用户按需启用。此设计可迁移到任何多功能的计算工具。

8. **可迁移思路——Web API集成**: 对依赖外部服务的模块（PASSer、DDMUT），提供本地替代方案（MAESTRO）以增强鲁棒性。此思路可迁移到需要集成外部服务的工具开发。

## 15 与已有知识连接
- **相似工具**: 
  - mCSM (Pires et al., 2014): 预测突变对蛋白稳定性和相互作用的影响，但仅静态分析，无MD整合。
  - SDM (Worth et al., 2011): 基于环境特异性氨基酸替换概率预测稳定性变化，无动力学分析。
  - PolyPhen-2 (Adzhubei et al., 2010): 序列/结构特征预测错义突变致病性，无MD。
  - 3DVizSNP: 可视化VCF文件中的突变，但局限于VCF输入和单一结构视图。
  - SWISS-PO: 基于精选基因列表，不适用于任意蛋白。
  - **AMIA的差异化**: 唯一整合静态分析+MD轨迹分析+变构预测+对接的自动化工作流。

- **可组合工具**:
  - AlphaFold2 (Jumper et al., 2021): 可预测无实验结构的蛋白，作为AMIA的输入来源。
  - GROMACS/CHARMM: MD模拟执行工具，AMIA依赖其输出轨迹。
  - MAESTRO/DDMUT: 稳定性预测器，AMIA整合为模块。
  - PyMOL: 变异引入和可视化，AMIA的核心依赖。

- **理论框架**:
  - 蛋白折叠自由能变化（ΔΔG）与致病性的关联（文献[29]）
  - 变构调控理论（文献[33]）
  - MD模拟采样理论（文献[14]）

- **可迁移领域**:
  - 药物耐药性突变预测（文中明确提及为下游应用）
  - 蛋白质工程（稳定性改造）
  - 精准医学中的变异解读

## 16 研究想法
**Agent 生成的研究候选**:

1. **候选名称**: AMIA-ALPHA: 将AlphaFold2结构预测整合进AMIA工作流
   - **来源局限/观察**: AMIA依赖实验PDB结构，但许多蛋白无实验结构；AlphaFold2可提供高质量预测结构。
   - **核心假设**: AlphaFold2预测结构作为AMIA输入，能产生与实验结构相似的变异效应分析结果。
   - **初步方法**: 对同一蛋白分别用实验结构和AlphaFold2预测结构运行AMIA，比较ΔΔG、接触变化和MD轨迹统计的差异。
   - **验证方式**: 在多个已知变异效应的蛋白系统上测试，与实验数据对比。
   - **创新状态**: unverified

2. **候选名称**: AMIA-ENSEMBLE: 多重复MD轨迹的统计稳健性分析
   - **来源局限/观察**: 文中提到误差线代表两次独立模拟的变异性，但未系统分析需要多少重复才能获得稳健的统计结论。
   - **核心假设**: 3-5次独立MD重复足以稳定估计RMSD/RMSF等指标的均值与方差。
   - **初步方法**: 对同一系统运行2/3/5/10次独立MD，计算各指标的收敛性。
   - **验证方式**: 用bootstrap或方差分析确定重复次数对结论稳定性的影响。
   - **创新状态**: unverified

3. **候选名称**: AMIA-DDG-BENCH: 系统评估MAESTRO vs DDMUT在AMIA工作流中的预测一致性
   - **来源局限/观察**: AMIA提供MAESTRO和DDMUT两个选项，但未系统比较两者在相同变异集上的预测差异。
   - **核心假设**: MAESTRO和DDMUT在ΔΔG预测上存在系统偏差，影响变异优先级排序。
   - **初步方法**: 在大型变异数据集（如ClinVar）上运行两个模块，比较预测ΔΔG的相关性和排序一致性。
   - **验证方式**: 与实验ΔΔG数据（如ProTherm数据库）对比。
   - **创新状态**: unverified

4. **候选名称**: AMIA-MEMBRANE: 扩展AMIA支持膜蛋白分析
   - **来源局限/观察**: 作者明确承认当前仅支持球状蛋白，膜蛋白是重要扩展方向。
   - **核心假设**: 引入膜环境参数（双层厚度、疏水匹配）能改善膜蛋白变异效应预测。
   - **初步方法**: 在AMIA中集成MARTINI粗粒化力场或PPM服务器预测膜嵌入。
   - **验证方式**: 在已知膜蛋白变异（如CFTR）上测试。
   - **创新状态**: unverified

5. **候选名称**: AMIA-ML-RANK: 基于AMIA多维度输出训练变异致病性排序模型
   - **来源局限/观察**: AMIA产生多维度特征（ΔΔG、接触变化、RMSF变化等），但未整合为单一排序分数。
   - **核心假设**: 将AMIA的多维输出作为特征，训练机器学习模型可提高变异致病性预测精度。
   - **初步方法**: 在ClinVar/gnomAD数据上提取AMIA特征，训练梯度提升或随机森林分类器。
   - **验证方式**: 与现有工具（REVEL, PrimateAI）对比AUC。
   - **创新状态**: unverified

6. **候选名称**: AMIA-LIGAND: 整合分子对接与MD的配体结合自由能变化分析
   - **来源局限/观察**: AMIA的对接模块仅输出打分，未与MD模拟结合评估配体结合稳定性。
   - **核心假设**: 结合对接打分和MD轨迹中的配体RMSD/结合自由能（MM-PBSA）可更好预测耐药突变。
   - **初步方法**: 对变异系统运行对接后，对最优构象进行短MD，计算MM-PBSA结合自由能。
   - **验证方式**: 在已知耐药突变（如HIV蛋白酶抑制剂耐药）上测试。
   - **创新状态**: unverified