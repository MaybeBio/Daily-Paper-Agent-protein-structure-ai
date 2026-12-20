## 01 基本信息
- **标题**: An ensemble docking protocol for modeling TCR-pMHC-II complexes
- **作者与单位**: Bock, Alexander W; Kavraki, Lydia E（莱斯大学，Kavraki Lab，美国）
- **期刊/预印本平台**: Frontiers in Immunology
- **年份**: 2026-12-17
- **论文类型**: 方法学（protocol）研究
- **领域**: 蛋白质结构计算研究 × 物理模拟（分子对接、构象采样）
- **关键词**: TCR-pMHC-II、ensemble docking、HADDOCK3、flanking region flexibility、构象采样、DockQ
- **DOI/arXiv 号**: 10.3389/fimmu.2026.1965061
- **代码**: https://github.com/KavrakiLab/tcrpmhcii-ensemble-docking
- **数据**: 49 个 TCR-pMHC-II 复合物（来自 STCRDab/PDB）
- **阅读日期**: 2026-12-17
- **该文在课题方向中的位置**: 本文属于「蛋白质结构计算研究 × 物理模拟」方向，聚焦 TCR-pMHC-II 复合物的分子对接建模。与 AlphaFold-3、tFold 等深度学习方法形成对照，强调物理模拟（HADDOCK3 刚性对接 + PyRosetta 模拟退火采样）在显式建模肽段 flanking region 柔性方面的优势。该文是首个显式考虑 MHC-II 结合肽 flanking region 构象柔性的 TCR-pMHC-II 对接协议，填补了该领域方法空白。

## 02 一句话总结
本文提出一个三阶段 TCR-pMHC-II 对接协议：先用 PANDORA 2.0 生成 pMHC-II 同源模型，再用 PyRosetta 模拟退火对肽段 flanking region 进行构象采样生成 100 个 ensemble，最后用 HADDOCK3 刚性对接将 TCR 对接到这些构象上，在 49 个实验结构上多数情况下达到 CAPRI 可接受及以上质量，并优于 tFold。

## 03 研究问题
- **具体问题**: 如何对 TCR-pMHC-II 复合物进行结构建模，显式考虑 MHC-II 结合肽 flanking region 的构象柔性？
- **为什么重要**: TCR-pMHC-II 识别是适应性免疫的核心事件，结构模型对理解抗原识别机制、指导免疫治疗开发至关重要。MHC-II 结合肽的 flanking region 具有显著构象柔性，且已被证明参与 TCR 识别（13-17），但现有方法未显式建模这一柔性。
- **现有方法为何不足**: (1) 深度学习方法（AlphaFold-3、tFold）预测静态结构，不保证构象采样的合理性；(2) TCRFlexDock 虽支持柔性对接，但仅演示了 3 个 TCR-pMHC-II 结构；(3) TCRmodel2 和 TCRdock 仅建模肽段 binding core，忽略 flanking region；(4) 现有 docking 方法多针对 TCR-pMHC-I，对 MHC-II 的适用性未验证。
- **精确研究问题**: Can an ensemble docking protocol that explicitly samples flanking region conformations of MHC-II-bound peptides improve TCR-pMHC-II complex structure prediction compared to static docking?

## 04 背景与发展脉络
> 注：此脉络基于本文引言及参考文献，经外部核验（参考文献可查证）。

| 阶段 | 代表性方法 | 优点 | 局限 |
|------|-----------|------|------|
| 同源建模时代 | MODELLER、Rosetta | 物理合理、可解释 | 精度有限、依赖模板 |
| 序列到结构预测 | APE-Gen、PANDORA | 自动化、针对 pMHC 优化 | 主要针对 pMHC-I，pMHC-II 支持有限 |
| 深度学习方法 | AlphaFold-3、tFold、TCRmodel2、TCRdock | 精度高、端到端 | 静态结构、不建模柔性、训练数据偏差 |
| 物理对接方法 | HADDOCK、ClusPro、Z-Dock | 可建模柔性、无需训练 | 计算成本高、精度受限于打分函数 |
| 本文方法 | PANDORA 2.0 + PyRosetta 采样 + HADDOCK3 ensemble docking | 显式建模 flanking region 柔性、无训练数据依赖 | 依赖输入结构质量、计算成本中等 |

本文主张的位置：在深度学习方法主导的背景下，提出一个物理模拟驱动的、显式建模 flanking region 柔性的对接协议，作为深度学习方法在构象采样和柔性建模方面的补充。

## 05 核心痛点

| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|------|------|---------------|----------|
| TCR-pMHC-II 结构数据稀缺 | STCRDab 仅 56 个 TCR-pMHC-II 结构，远少于 pMHC-I | 实验难度大、MHC-II 多态性复杂 | Introduction 节 |
| 现有方法忽略 flanking region 柔性 | TCRmodel2、TCRdock 仅建模 binding core | 简化问题、计算成本考虑 | Introduction 节 |
| 深度学习方法不保证构象采样 | AlphaFold-3、tFold 输出单一静态结构 | 训练目标为最小化结构误差，非采样多样性 | Introduction 节 |
| 深度学习方法泛化性不确定 | 仅 6 个 TCR-pMHC-II 结构可用于公平评估 | 训练数据可能包含测试结构 | Introduction 节 |
| 同源建模引入误差 | native-model 对接显著差于 native-native | 同源模型与真实结构存在偏差 | Results 图 4 |
| 异常 TCR 结合方向难以建模 | 4Y1A、4Y19 反向极性结构所有方法均失败 | 训练数据中缺乏此类构象 | Results 节 3.2 |

## 06 核心思想

### 1) 表面方法
三阶段协议：PANDORA 2.0 同源建模 → PyRosetta 模拟退火采样 flanking region 构象（100 个）→ HADDOCK3 刚性对接 TCR 到每个构象，生成 100 个 docked models。

### 2) 核心洞察
MHC-II 结合肽的 flanking region 柔性是 TCR-pMHC-II 对接误差的主要来源。与其试图在对接过程中同时优化肽构象和 TCR 位置（计算昂贵且易陷入局部最优），不如预先采样一组物理合理的 flanking region 构象，再对每个构象进行刚性对接。这种「先采样、后对接」的解耦策略将柔性建模与对接分离，既控制了计算复杂度，又显式覆盖了肽段构象空间。

### 3) 可能的普适教训 [Analysis]
- **解耦策略的普适性**: 对于任何「配体柔性 + 受体-配体对接」问题，预先采样配体构象 ensemble 再逐一对接，可能比在对接过程中同时优化构象更高效、更鲁棒。这一思路可迁移到其他柔性配体对接场景（如肽-MHC-I、抗体-抗原）。
- **物理模拟与深度学习的互补性**: 本文表明物理模拟方法在显式建模柔性方面优于深度学习方法，但精度上不如 AlphaFold-3。这提示两种范式各有优势，未来方向可能是将物理采样的构象 ensemble 作为深度学习的训练数据或约束条件。
- **无训练数据方法的价值**: 在数据稀缺的领域（如 TCR-pMHC-II），无需训练数据的物理方法具有天然优势，可作为深度学习方法在低数据场景下的替代或补充。

## 07 方法总览

**输入**: TCR 结构（native 或模型）、pMHC-II 结构（native 或 PANDORA 2.0 同源模型）、肽段序列及 MHC-II 等位基因信息

**输出**: 100 个 docked TCR-pMHC-II 复合物模型，每个模型有对应的 DockQ 分数（相对于 native 结构）

**模块**:
1. **pMHC-II 建模模块**: PANDORA 2.0 调用 MODELLER 生成 pMHC-II 同源模型
2. **构象采样模块**: PyRosetta 模拟退火，对 flanking region 的 φ/ψ 主链二面角和 χ 侧链角进行扰动，1,000 轮退火，重复 100 次
3. **对接模块**: HADDOCK3 刚性对接，使用 ambiguous interaction restraints (AIRs) 约束 CDR3 环与肽段 binding core 的相互作用
4. **模型选择模块**: 随机森林回归，基于 crossing angle、incident angle、binding core SASA 三个几何特征预测 DockQ 分数

**流程**:
1. 输入 TCR 和 pMHC-II 结构
2. 若 pMHC-II 为序列，先用 PANDORA 2.0 生成同源模型
3. 对同源模型进行 100 次模拟退火采样，生成 100 个 flanking region 构象
4. 对每个构象，用 HADDOCK3 进行 TCR 刚性对接
5. 输出 100 个 docked models，用随机森林启发式方法排序

**假设**:
- TCR 结构在对接中保持刚性（忽略 CDR 环柔性）
- AIRs 约束（CDR3-binding core 距离 < 3Å）能正确引导对接
- 模拟退火采样的构象空间能覆盖 native 构象附近的能量盆地

## 08 核心模块拆解

| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|------|------|----------|----------|----------|------------------------|
| PANDORA 2.0 同源建模 | 从序列生成 pMHC-II 结构 | 实际应用中 pMHC-II 结构未知 | 输入: 肽序列+MHC-II 等位基因；输出: 同源模型 | Results 图 4 显示 native-model 对接仍可达可接受质量 | 移除后无法处理无实验结构的场景（预期影响） |
| PyRosetta 模拟退火采样 | 生成 flanking region 构象 ensemble | 显式建模肽段柔性 | 输入: 同源模型；输出: 100 个构象 | Results 图 3 显示采样构象与 MD 构象空间重叠 | 移除后退化为静态对接，39/49 案例性能下降（实测消融效应，图 4） |
| HADDOCK3 刚性对接 | 将 TCR 对接到 pMHC-II 构象 | 生成 docked complex | 输入: TCR + 100 个 pMHC-II 构象 + AIRs；输出: 100 个 docked models | Results 图 4 显示多数案例达可接受质量 | 移除后无法生成复合物模型（预期影响） |
| AIRs 约束定义 | 引导 CDR3-binding core 相互作用 | 减少搜索空间、提高对接精度 | 输入: CDR3 残基 + binding core 残基；输出: 约束文件 | Methods 节 2.3，3Å 距离阈值 | 移除后对接精度显著下降（预期影响，基于 docking 文献） |
| 随机森林启发式 | 无参考结构时选择近 native 模型 | 实际应用中无 native 结构可比较 | 输入: crossing angle, incident angle, binding core SASA；输出: 预测 DockQ 分数 | Results 图 5 显示 top-10 命中率 31/49 | 移除后无法从 ensemble 中选择最优模型（预期影响） |

## 09 关键公式符号

**DockQ 分数**（引自 DockQ 文献，本文用于评估）:
DockQ = (F_nat + F_lig + F_IR)/3

其中:
- F_nat = 正确 native 接触残基对比例（native contacts 中正确预测的比例）
- F_lig = 配体残基中正确预测的比例（ligand RMSD 相关的覆盖率）
- F_IR = 界面残基中正确预测的比例（interface residues 的 F1 分数）

**Chamfer 距离**（用于比较构象 ensemble 相似性，Supplementary Section S.2）:
d(A, B) = (1/|A|) Σ_{a∈A} min_{b∈B} ||a - b||² + (1/|B|) Σ_{b∈B} min_{a∈A} ||a - b||²

其中 A、B 为两组构象向量（肽段 φ/ψ 二面角），||·|| 为欧氏距离。

**搜索空间维度**:
n 为肽段长度，flanking region 残基数为 n-9，搜索空间维度 = 3(n-9) - 2（φ/ψ 主链 + χ 侧链，减去 N/C 端缺失的 φ/ψ）

**Hodges-Lehmann 估计量**（用于配对差异的中位数估计）:
θ̂ = median{(x_i - y_j) : 1 ≤ i ≤ j ≤ n}

其中 x_i、y_j 为配对样本。

## 10 实验设计与证据链

**数据集**: 49 个 TCR-pMHC-II 复合物（STCRDab 截至 2026 年 4 月，排除 7 个含翻译后修饰的结构）

**评估指标**: DockQ 分数（CAPRI 标准：≥0.80 高质量，≥0.49 中等质量，≥0.23 可接受质量）

**基线**: native-native 对接（上限参考）、native-model 对接（评估同源建模影响）、AlphaFold-3、tFold

**评测协议**: 对每个复合物，生成 100 个 docked models，取最高 DockQ 分数作为该复合物的代表分数

**oracle 输入**: 对接使用 native TCR 结构（非预测结构）

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|------|-------------|-----------|------|------------|-----------------|------|
| 构象采样 vs MD 比较 | 采样能生成物理合理的构象 ensemble | 6 个复合物，采样 ensemble vs 200ns MD 轨迹 | 采样构象与 MD 构象在低维空间重叠 | 采样方法能覆盖 MD 探索的构象空间 | 采样不能替代 MD 的动力学信息 | Results 图 3 |
| native-native 对接 | HADDOCK3 能对接 TCR-pMHC-II | 49 个复合物，native 结构对接 | 多数达可接受及以上质量 | HADDOCK3 适用于 TCR-pMHC-II 对接 | 不能保证所有案例成功 | Results 图 4 |
| native-model vs native-ensemble | 构象采样提升对接精度 | 49 个复合物，同源模型 vs 采样 ensemble | ensemble 在 39/49 案例优于单构象 | 显式建模 flanking region 柔性提升精度 | 提升幅度因复合物而异 | Results 图 4 |
| 与 AlphaFold-3 比较 | 对接方法 vs 深度学习方法 | 49 个复合物，最高 DockQ vs 最高置信度模型 | AlphaFold-3 在多数案例优于对接 | 深度学习方法精度更高 | 对接方法显式建模柔性 | Results 节 3.4 |
| 与 tFold 比较 | 对接方法 vs 领域特定深度学习方法 | 49 个复合物 | native-ensemble 在 43/49 案例优于 tFold | 对接方法优于 tFold | tFold 可能在其他指标上更优 | Results 节 3.4 |
| 启发式模型选择 | 无参考结构时能识别近 native 模型 | 49 个复合物，随机森林预测 DockQ | top-10 命中 31/49 | 几何特征能部分预测模型质量 | 不能保证 top-1 命中 | Results 图 5 |

## 11 结论正确解读

- **任务范围**: 本文解决的是「给定 TCR 和 pMHC-II 结构，预测复合物结构」的对接问题，而非从序列直接预测结构。输入需要已有 TCR 和 pMHC-II 结构（可为同源模型）。
- **oracle 输入**: 对接使用 native TCR 结构，未测试 TCR 结构预测误差的影响。实际应用中 TCR 结构可能来自预测，性能可能下降。
- **端到端状态**: 非端到端。需要分步执行：pMHC-II 建模 → 构象采样 → 对接 → 模型选择。每步都有独立工具和参数。
- **算力成本**: 采样约 5 分钟（100 构象），对接约 10 分钟（16 CPUs）。远低于 MD 模拟（200ns × 6 复合物），但高于单次深度学习推理。
- **历史数据依赖**: 无训练数据依赖，但随机森林启发式需要训练数据（本文用 49 个复合物的交叉验证）。
- **模型依赖**: 依赖 PANDORA 2.0 的同源建模质量、HADDOCK3 的打分函数、PyRosetta 的能量函数（ref2015）。
- **最难情形**: 异常 TCR 结合方向（4Y1A、4Y19 反向极性）所有方法均失败；同源建模误差显著降低对接精度。
- **不确定性**: 49 个复合物的数据集规模有限，可能不代表全部 TCR-pMHC-II 构象空间；随机森林启发式的泛化性未在独立数据集上验证。
- **有边界的复述**: 本文提出的 ensemble docking 协议在 49 个 TCR-pMHC-II 实验结构上，多数情况下优于静态同源模型对接，达到 CAPRI 可接受及以上质量，但精度低于 AlphaFold-3，且无法处理异常结合方向。

## 12 作者自认局限

| 局限 | 具体表现 | 作者提出的未来方向 | 来源 |
|------|----------|-------------------|------|
| 未考虑 TCR CDR 环柔性 | 对接中 TCR 保持刚性，忽略 CDR 环构象变化 | 考虑 CDR 环柔性对 docking 的影响 | Discussion 节 |
| 数据集规模有限 | 仅 49 个 TCR-pMHC-II 复合物 | 在更大数据集上验证 | Discussion 节 |
| 异常结合方向无法建模 | 4Y1A、4Y19 反向极性结构所有方法均失败 | 需要开发专门处理异常结合模式的方法 | Results 节 3.2 |
| 启发式选择能力有限 | top-10 命中率 31/49，不能保证 top-1 命中 | 开发更精确的模型选择方法 | Results 节 3.3 |
| 与深度学习方法比较不全面 | 未与所有最新深度学习方法比较 | 在更多方法上进行基准测试 | Discussion 节 |
| 同源建模误差影响 | native-model 对接显著差于 native-native | 结合更精确的 pMHC-II 建模方法 | Results 节 3.2 |

## 13 批判性分析

| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|----------------|-------------------|----------|----------|------|
| 随机森林启发式在训练集上评估 | 交叉验证可能高估泛化性能，因为 49 个复合物可能共享序列/结构特征 | 实际应用中可能无法达到报告的选择精度 | 在独立收集的 TCR-pMHC-II 结构上测试 | Results 节 3.3 |
| 与 AlphaFold-3 比较使用最高置信度模型而非最优模型 | AlphaFold-3 的置信度分数可能不完美，选择策略可能不公平 | 可能低估或高估 AlphaFold-3 的性能 | 使用多种选择策略（如 pLDDT、PAE）比较 | Results 节 3.4 |
| 采样 ensemble 大小固定为 100 | 不同复合物可能需要不同数量的构象才能覆盖 native 盆地 | 可能过度采样或欠采样 | 测试不同 ensemble 大小对性能的影响 | Methods 节 2.2 |
| AIRs 约束依赖 CDR3-binding core 先验知识 | 实际应用中可能不知道哪些残基参与结合 | 限制了方法的适用性 | 测试无 AIRs 或自动预测 AIRs 的性能 | Methods 节 2.3 |
| 仅用 DockQ 评估，未报告结合亲和力预测 | DockQ 衡量几何相似性，不直接反映功能相关性 | 高 DockQ 不一定意味着功能相关 | 结合实验结合亲和力数据验证 | Results 节 2.4 |
| 未与 MD 引导的 docking 方法比较 | MD 模拟可能提供更准确的构象采样 | 无法判断采样方法是否优于 MD 引导方法 | 与 MD 引导的 ensemble docking 比较 | Discussion 节 |

## 14 学到什么

**Agent 提炼的知识候选**:

1. **解耦采样-对接策略**: 将柔性配体的构象采样与受体-配体对接解耦，先采样构象 ensemble 再逐一对接，可有效处理配体柔性。这一策略可迁移到其他柔性配体对接问题（如肽-MHC-I、抗体-抗原、小分子-蛋白）。

2. **物理模拟与深度学习互补**: 物理模拟方法（HADDOCK、PyRosetta）在显式建模柔性方面有独特优势，而深度学习方法（AlphaFold-3）在静态结构预测精度上更优。未来方向可能是将物理采样的构象 ensemble 作为深度学习训练数据，或结合两者优势。

3. **几何特征用于无参考选择**: 使用 crossing angle、incident angle、binding site SASA 等几何特征训练回归模型，可在无参考结构时选择近 native 模型。这一思路可迁移到其他 docking 场景的 model selection。

4. **同源建模误差的量化**: 通过 native-native vs native-model 对比，量化了 pMHC-II 同源建模误差对 docking 性能的影响。这种误差分析框架可迁移到其他结构预测任务。

5. **构象采样验证方法**: 用 MD 模拟作为 ground truth 验证采样方法的有效性，通过 Chamfer 距离在低维空间比较 ensemble 相似性。这一验证框架可迁移到其他构象采样方法评估。

6. **异常案例分析**: 对失败案例（4Y1A、4Y19 反向极性）的深入分析揭示了方法的边界条件，这种失败分析思路对方法改进至关重要。

## 15 与已有知识连接

- **HADDOCK 系列**: 本文使用 HADDOCK3，与 HADDOCK2 相比模块化程度更高。HADDOCK 在蛋白-蛋白 docking 领域有广泛应用，本文将其扩展到 TCR-pMHC-II 场景。
- **PANDORA 2.0**: 本文依赖 PANDORA 2.0 进行 pMHC-II 同源建模，该工具专门针对 pMHC 建模优化，是 pMHC-II 结构预测的重要工具。
- **AlphaFold-3 / tFold**: 本文与这两种深度学习方法进行对比。AlphaFold-3 是通用蛋白复合物结构预测器，tFold 是领域特定的 TCR-pMHC 预测器。本文的对比结果与已有文献一致：深度学习方法在静态结构精度上更优，但物理方法在柔性建模上有优势。
- **TCR-pMHC docking 文献**: 本文引用了 TCRFlexDock、TCRmodel2、TCRdock 等方法，这些方法主要针对 TCR-pMHC-I，本文填补了 TCR-pMHC-II 的空白。
- **MD 模拟研究**: 本文用 MD 模拟验证采样方法，与已有 pMHC-II 动态研究（10, 11）一致，flanking region 柔性是 pMHC-II 的重要特征。
- **CAPRI 评估标准**: 本文使用 DockQ 分数和 CAPRI 标准评估模型质量，这是 docking 领域的标准评估框架。
- **[Analysis] 候选连接**: 本文的 ensemble docking 思路与「conformational selection」模型一致，即受体-配体识别通过预存在的构象选择而非诱导拟合。这一理论框架可连接到分子识别的基础研究。

## 16 研究想法

**Agent 生成的研究候选**:

1. **候选名称**: 深度学习引导的 TCR-pMHC-II ensemble docking 加速
   - **来源局限/观察**: 本文的采样-对接策略需要约 15 分钟/复合物，且随机森林启发式选择精度有限（top-10 命中 31/49）
   - **核心假设**: 用图神经网络（GNN）学习 docking 能量地形，可加速 ensemble docking 并提高 model selection 精度
   - **初步方法**: 用本文生成的 49×100 个 docked models 作为训练数据，训练 GNN 预测 DockQ 分数；将 GNN 预测作为 HADDOCK3 的 scoring function 或用于预筛选构象
   - **验证方式**: 在独立 TCR-pMHC-II 复合物上测试，比较 GNN 引导 vs 随机森林引导的 docking 性能
   - **创新状态**: unverified

2. **候选名称**: 肽段 flanking region 构象空间的可迁移采样器
   - **来源局限/观察**: 本文的模拟退火采样依赖 PyRosetta 能量函数，可能不适用于非标准氨基酸或修饰肽段
   - **核心假设**: 基于扩散模型的构象生成器可学习 flanking region 的构象分布，生成更多样且物理合理的构象
   - **初步方法**: 用 MD 模拟数据训练条件扩散模型，以肽段序列和 MHC-II 等位基因为条件生成 flanking region 构象；将生成构象用于 HADDOCK3 docking
   - **验证方式**: 在含修饰肽段的 TCR-pMHC-II 复合物上测试，比较扩散模型 vs 模拟退火的 docking 精度
   - **创新状态**: unverified

3. **候选名称**: TCR-pMHC-II 结合模式的几何分类与预测
   - **来源局限/观察**: 本文发现异常结合方向（4Y1A、4Y19 反向极性）所有方法均失败，且 crossing/incident angle 分布存在离群值
   - **核心假设**: TCR-pMHC-II 结合模式可分为有限类别，可用几何特征（crossing angle, incident angle, 接触残基模式）进行无监督分类
   - **初步方法**: 对 49 个复合物进行聚类分析，识别结合模式类别；训练分类器预测新 TCR-pMHC-II 对的结合模式；针对不同类别优化 docking 策略
   - **验证方式**: 在留一法交叉验证中测试分类器精度；对每个类别分别评估 docking 性能
   - **创新状态**: unverified

4. **候选名称**: 物理-深度学习混合的 TCR-pMHC-II 构象 ensemble 生成
   - **来源局限/观察**: 本文的采样方法生成 100 个构象，但无法保证覆盖所有功能相关构象；AlphaFold-3 预测静态结构但精度高
   - **核心假设**: 将 AlphaFold-3 的静态预测作为先验，引导 PyRosetta 采样朝向功能相关构象空间，可提高 ensemble 质量
   - **初步方法**: 用 AlphaFold-3 预测的 pMHC-II 结构作为采样起点，在 flanking region 施加 harmonic restraints 引导采样；比较混合方法 vs 纯采样方法的 docking 性能
   - **验证方式**: 在 49 个复合物上测试，比较 ensemble 的 DockQ 分布和构象多样性
   - **创新状态**: unverified

5. **候选名称**: TCR-pMHC-II docking 的通用 model selection 基准
   - **来源局限/观察**: 本文的随机森林启发式在 49 个复合物上训练，泛化性未验证；不同 docking 方法使用不同的选择策略
   - **核心假设**: 基于物理能量项和几何特征的通用 scoring function 可跨方法选择近 native 模型
   - **初步方法**: 收集多个 docking 方法（HADDOCK3、AlphaFold-3、tFold、ClusPro）的输出，训练统一的 model selection 模型；在独立测试集上比较
   - **验证方式**: 在本文 49 个复合物 + 外部数据集上测试，比较统一选择器 vs 各方法自带选择器的性能
   - **创新状态**: unverified