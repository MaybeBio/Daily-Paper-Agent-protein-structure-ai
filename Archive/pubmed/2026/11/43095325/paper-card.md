## 01 基本信息
- **标题**：A reproducibility-audited, gate-based framework for early translational pharmacology: native-scale evidence, identifiability, and a 12-domain reporting checklist
- **作者与单位**：Troisi, Marco（单位未提供）
- **期刊/预印本平台**：Frontiers in Pharmacology
- **年份**：2026-11-26
- **论文类型**：方法学/框架论文（以 erinacine A 为 worked example 的审计研究）
- **领域**：早期转化药理学中的计算证据治理；涉及分子对接、机器学习结构预测、PBPK 模拟
- **关键词**：reproducibility audit, gate-based framework, translational pharmacology, docking, PBPK, native-scale evidence, identifiability, reporting checklist
- **DOI/arXiv 号**：10.3389/fphar.2026.1934514
- **代码**：未提供（文中提及 deposited repository，但未给出具体链接）
- **数据**：deposited erinacine A package（Vina 输入/配置/日志/poses、PK-Sim 项目文件、Boltz-2 输出等），具体仓库地址未提供
- **阅读日期**：2026-12-01（按当前日期推断）
- **在课题方向中的位置**：本文不提出新的蛋白质结构预测或构象采样算法，而是对现有工具（Vina、DiffDock-L、Boltz-2、PK-Sim）的输出进行**跨工具 native-scale 审计**，提出一个**门控式（gate-based）决策架构**（G0–G8），用于约束"计算证据→生物学/临床主张"的推理链条。对本课题（蛋白质结构相关计算 × AI/物理模拟）的核心价值在于：**如何在不同计算工具的输出之间建立可审计的、不越界的证据层级**，以及如何将 docking、ML 结构预测、MD、QM/MM 等方法的输出保留在其 native scale 上而不做非法数值融合。

---

## 02 一句话总结
本文通过四类 provenance 分类和 G0–G8 门控决策架构，对 erinacine A 的 deposited 计算包（Vina docking、DiffDock-L、Boltz-2、PK-Sim PBPK）进行重新执行与 native-scale 审计，发现存档的 8TKL 得分（−3.221）无法唯一归因于单一 scoring/receptor footing、所有完整 Vina 重跑均未通过 5 Å 几何充分性规则、PK-Sim 文件编码的是人体而非猪生理学，从而证明该计算包支持优先级排序和证伪检验，但不支持亲和力、靶点结合、猪/人暴露或临床疗效主张。

---

## 03 研究问题
- **具体问题**：早期转化药理学工作流中，docking scores、ML 结构预测置信度、PBPK 模拟输出常被当作同一证据尺度上的连续推理链，导致"看起来精确但未校准"的生物学和临床主张。如何建立一个可审计的框架，使每种计算输出保留在其 native scale 上，并明确哪些主张被支持、哪些必须撤回？
- **为什么重要**：自然产物药理学（如 erinacine A）尤其容易将粗提物、纯化合物、细胞表型、动物暴露、靶点预测和 docking 叙述为连续证据链。计算工具输出之间的类别错误（category errors）会导致资源错配和无效实验决策。
- **现有方法为何不足**：现有工作流缺乏对 provenance 的系统分类（数值再生 ≠ 程序重跑 ≠ native-scale 审计）；缺乏对 docking 搜索盒几何充分性、受体准备、PBPK 模型身份（organism、calibration）的预指定检查；缺乏将"计算一致性"与"外部效度"分离的机制。
- **精确研究问题**：Can a gate-based, provenance-classified audit framework prevent computational outputs from different tools (docking, ML co-folding, PBPK) from being illegitimately combined into uncalibrated translational claims, while preserving their prioritization and falsification value?

---

## 04 背景与发展脉络
> 注：此脉络主要基于本文框架构建，标注为「仅本文框架」；部分外部引用（DUD/DUD-E、SPR/BLI、CETSA、BRET）为可核验文献。

| 阶段 | 代表性方法 | 优点 | 局限 | 本文位置 |
|---|---|---|---|---|
| 早期 docking 工作流 | AutoDock Vina 等 | 快速、可批量 | 得分是经验性排序函数，非亲和力；搜索盒/受体准备影响大 | 本文要求 docking 输出保留为排序分数，不转换为 Ki 或亲和力 |
| ML 结构预测 | AlphaFold2、Boltz-2 等 | 高精度结构预测 | 置信度指标（pLDDT、ipTM）是 learned metrics，非自由能 | 本文要求 Boltz-2 输出保留为 learned metrics，不参与数值融合 |
| 扩散模型对接 | DiffDock-L | 盲对接、无需搜索盒 | 置信度是 ranking logits；受体准备影响大；可能产生 steric clash | 本文将其作为 native-scale 控制，不视为 pocket validation |
| PBPK 模拟 | PK-Sim / OSP | 机制性暴露预测 | 依赖模型身份（organism、calibration）、参数 identifiability | 本文要求 executable project ≠ qualified model；organism 编码错误即 disqualify |
| 证据治理框架 | 本文 G0–G8 | 将 provenance、native scale、identifiability、资源分配耦合为可审计序列 | 前瞻性；尚未在多个化合物上验证 | 本文核心贡献 |

---

## 05 核心痛点

| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|---|---|---|---|
| 跨工具数值融合 | docking score、DiffDock confidence、Boltz-2 metric 被当作同一尺度比较或平均 | 各工具输出定义不同（经验得分 vs. ranking logit vs. learned confidence），不支持同一推理 | Methods "Provenance classification"；Results 图 9 显示 Vina 与 Boltz-2 无全局序一致（ρ=0.00） |
| 存档得分无法唯一归因 | 8TKL 存档值 −3.221 与多个 scoring/receptor footing 兼容 | 同一数值可由不同 footing 产生，provenance 不唯一 | Results 图 3；Table 3：−3.221 接近 Vinardo pose 2（−3.214）和 DNA-free Vina pose 8（−3.240） |
| 搜索盒几何不充分 | 所有完整 Vina 重跑均未通过 5 Å 墙距规则 | 搜索盒定义未覆盖配体全部重原子 | Results 图 4；Table 4：最小 clearance 为 −0.125 Å（2DYL）、3.384 Å（8TKL） |
| 结构预测的受体准备效应 | DiffDock 输出在 cleaned vs as-submitted 受体状态下 clash 情况不同 | 删除的基团可能释放空间，使 pose 落入被删基团占据的区域 | Results "DiffDock 输出包含 steric clash"；Table 5 |
| PBPK 模型身份错误 | PK-Sim 文件编码 Human 而非猪 | deposited 文件未按声明物种配置 | Results 图 8；Table 7：XML 序列化显示 adult 73-kg human |
| 校准数据缺失 | 无 observed concentration–time data、无 parameter estimation history | 未 deposited | Results 2：无法验证 single-pig calibration |
| 参数 identifiability 不足 | 联合条件筛查在固定不同 anchor 时结果从 0% 到 100% 变化 | fu 和 Kp,uu,brain 未在包内测量，仅作敏感性筛查 | Results 图 6；Table 6：lower-bound attainment 0–100%，within-band 0–80.2% |
| 计算一致性 ≠ 外部效度 | 数值可再生但模型无效 | 再生只证明内部一致性，不证明生物学有效性 | Discussion：区分 internal reproducibility 与 external validity |

---

## 06 核心思想
1. **表面方法**：对 deposited erinacine A 计算包执行四类 provenance 分类（数值再生、程序重跑、native-scale 审计、前瞻性实验协议），并对 Vina docking、DiffDock-L、Boltz-2、PK-Sim PBPK 输出分别在其 native scale 上审计；提出 G0–G8 门控决策架构，每个门要求独立的预指定证据类型。
2. **核心洞察**：计算工具输出之间的"看起来相似"不等于"支持同一推理"。每个工具的输出有其 native scale（Vina score 是经验排序、DiffDock confidence 是 ranking logit、Boltz-2 是 learned metric、PBPK 是条件于模型身份的模拟），跨尺度数值融合是类别错误。**可再生性（reproducibility）不等于有效性（validity）**——一个 executable project file 可以数值再生，但若 organism 编码错误、calibration 数据缺失，就不是 qualified model。
3. **可能的普适教训 [Analysis]**：在蛋白质结构相关计算研究中，任何"多工具联合"工作流都应先定义每个工具输出的 native scale 和推理边界，再设计门控顺序。特别是：docking 排序不能直接升级为亲和力；ML 结构预测的置信度不能直接升级为自由能；MD 稳定性不能直接升级为结合；PBPK 输出不能脱离模型身份和 calibration 证据。**门控架构的本质是将"计算证据的升级"从隐式默认改为显式门槛**。

---

## 07 方法总览
- **输入**：deposited erinacine A 计算包（Vina 1.2.7 输入/配置/日志/poses，覆盖 8TKL、3ELJ、2DYL；8TKL 存档 ensemble；DiffDock-L 输出；Boltz-2 输出；5 个 PK-Sim 12.3 项目文件及导出）
- **输出**：provenance 分类结果、native-scale 审计报告、G0–G8 门控决策建议、12-domain reporting checklist
- **模块**：
  1. **Provenance 分类**：四类（exact/numerical regeneration、procedural re-execution、native-scale/geometry audit、prospective experimental protocol）
  2. **Docking 搜索盒审计**：预指定 5.0 Å 墙距规则；重跑 Vina 1.2.7；多 footing rescoring（full-assembly、DNA-free、single-chain）
  3. **Pose 比较**：31 个对应重原子直接受体框架 RMSD；Kabsch 拟合 RMSD 仅作形状诊断
  4. **DiffDock-L 审计**：as-submitted vs cleaned 受体状态；clash 计数
  5. **Boltz-2 审计**：learned metrics（binding confidence、complex pLDDT、ligand ipTM）保留为 native scale；不转换为自由能
  6. **PBPK 项目资格审计**：XML 序列化检查 organism、compound-reaction block、calibration 数据存在性；数值导出内部一致性检查
  7. **条件 free-CNS 敏感性筛查**：Cfree,CNS = 60.19 × fu × Kp,uu,brain，在 fu 和 Kp,uu,brain 的版本化 anchor 上扫描
  8. **G0–G8 门控架构**：每个门定义输入证据类型、通过标准和资源分配决策
- **工具**：Vina 1.2.7、Vinardo、DiffDock-L、Boltz-2、PK-Sim 12.3（OSP）、RDKit（decoy 生成）、GROMACS（前瞻性 MD 协议）
- **文字流程**：deposited 包 → provenance 分类 → 各工具 native-scale 重跑/审计 → 交叉工具一致性检查（不数值融合）→ 条件敏感性筛查 → G0–G8 门控映射 → 输出哪些主张可保留、哪些必须撤回 → 12-domain checklist 报告

---

## 08 核心模块拆解

| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|---|---|---|---|---|---|
| **Provenance 四类分类** | 区分数值再生、程序重跑、native-scale 审计、前瞻性协议 | 防止"数值匹配"被误认为"程序可重跑"或"模型有效" | 输入：deposited 记录；输出：每项输出的 provenance 类别 | Methods "Provenance classification"；Table 1 | 移除后无法区分"可再生"与"有效"，类别错误风险回归 |
| **5 Å 搜索盒几何规则** | 预指定配体重原子到搜索盒壁的最小距离 | 搜索盒定义直接影响 docking 结果有效性 | 输入：Vina 配置；输出：pass/fail 判定 | Results 图 4；Table 4：最小 clearance −0.125 至 4.814 Å | 移除后 docking 结果可能在几何无效的搜索盒中产生 |
| **多 footing rescoring** | 对 8TKL 存档 pose 用 full-assembly、DNA-free、single-chain 受体 rescore | 检验存档得分是否唯一归因于特定 footing | 输入：存档 pose + 3 种受体 footing；输出：得分分布 | Results 图 3；Table 3：−3.221 与多个 footing 兼容 | 移除后无法识别 provenance 非唯一性 |
| **受体框架 RMSD** | 31 重原子直接受体框架 RMSD（3.974 Å） | 区分真实 pose 偏差与配体形状相似 | 输入：存档 vs 重跑 pose；输出：RMSD 值 | Results "直接受体框架 RMSD 3.974 Å" | 移除后可能误用 Kabsch 拟合值（1.578 Å）作为 pose 质量指标 |
| **DiffDock-L clash 审计** | 计数配体-受体 clash | 识别受体清理导致的假阳性 pose | 输入：DiffDock top poses + 两种受体状态；输出：clash 计数 | Results "所有 audited DiffDock top poses 含 clash"；Table 5 | 移除后 DiffDock 输出可能被误读为 pocket validation |
| **Boltz-2 native-scale 保留** | binding confidence、pLDDT、ipTM 保留为 learned metrics | 防止 learned confidence 被误作自由能 | 输入：Boltz-2 输出；输出：native-scale 报告 | Methods "Boltz-2 metrics retained as learned metrics" | 移除后 learned metrics 可能被非法数值融合 |
| **PBPK 项目资格审计** | XML 检查 organism、reaction block、calibration 数据 | executable project ≠ qualified model | 输入：PK-Sim 项目文件；输出：资格判定 | Results 2：编码为 human 非猪；无 calibration 数据 | 移除后可能将 human 模型误作猪模型使用 |
| **条件 free-CNS 敏感性筛查** | Cfree,CNS = 60.19 × fu × Kp,uu,brain 在版本化 anchor 上扫描 | 识别 identifiability 边界 | 输入：fu、Kp,uu,brain 的 anchor 值；输出：attainment 范围 0–100% | Results 图 6；Table 6 | 移除后无法识别参数 identifiability 不足 |
| **G0–G8 门控架构** | 将证据升级转为显式门槛 | 防止计算一致性被误作外部效度 | 输入：各门证据；输出：pass/stop/redesign 决策 | Methods "Prospective decision architecture"；图 2；Table 2 | 移除后无资源分配规则，计算证据可被隐式升级 |

---

## 09 关键公式符号
- **Cfree,CNS = 60.19 × fu × Kp,uu,brain**
  - Cfree,CNS：条件性游离脑内峰浓度（conditional free CNS peak concentration），单位 μmol/L
  - 60.19：存档导出的未限定总峰浓度（unqualified archived export），单位 μmol/L
  - fu：血浆游离分数（fraction unbound in plasma），未在包内测量
  - Kp,uu,brain：脑-血浆未结合浓度比（unbound brain-to-plasma partition coefficient），未在包内测量
  - 用途：仅作为算术敏感性筛查（arithmetic sensitivity screen），不构成治疗或毒理窗口
- **REA = #Sd > SEA / N**
  - REA：经验排序超越分数（empirical outranking fraction）
  - Sd：decoy 得分；SEA：erinacine A 得分；N：decoy 数量
  - 用途：描述性统计，非物理结合量
- **zEA = (SEA − μd) / σd**
  - zEA：描述性标准分数（descriptive standard score）
  - μd、σd：decoy 得分均值和标准差
  - 用途：描述性排序指标，非显著性检验
- **KD = koff / kon**（G4 门中提及）
  - 仅适用于合格 1:1 结合模型；无通用 1 μM 阈值
- **rH = rQM + λ(rMM − rQM)**（G5* 门中提及）
  - rH：QM/MM 连接原子位置（H-link 饱和）
  - λ：缩放因子；rQM、rMM：QM 和 MM 区域坐标
  - 用途：共价边界处理；非自由能计算
- **ΔEQM = Ecomplex − Ereceptor − Eligand**（G5* 门中提及）
  - 电子能量差，非 ΔGbind；需额外热力学循环、溶剂化、熵、标准态校正

---

## 10 实验设计与证据链
- **数据集/群体**：单个化合物（erinacine A）的 deposited 计算包；5 个对接靶标（iNOS 3E7G、NF-κB p50/DNA 8TKL、NF-κB p50/p65/DNA 1LE9、JNK1 3ELJ、MKK7 2DYL）；其中仅 3 个靶标（8TKL、3ELJ、2DYL）有完整 Vina 重跑记录
- **规模**：Vina 重跑 3 个靶标；DiffDock-L 覆盖 3 个靶标（8TKL、3E7G、1CX2）；Boltz-2 覆盖 5 个靶标 × 5 samples；PK-Sim 5 个项目文件
- **指标**：5 Å 墙距 clearance；受体框架 RMSD（31 重原子）；Kabsch 拟合 RMSD；clash 计数；Spearman ρ；attainment 百分比（0–100%）
- **基线**：存档值（8TKL −3.221；历史 PK 参数 0.0058/1240/6.12）
- **预算**：未提供
- **骨干/仪器**：未提供（软件版本：Vina 1.2.7、PK-Sim 12.3、RDKit、GROMACS 前瞻性）
- **oracle 输入**：无实验 oracle；所有结论基于 deposited 包内部一致性和预指定规则
- **评测协议**：预指定 5 Å 规则；provenance 分类；native-scale 保留；版本化敏感性 anchor（S1–S5）

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|---|---|---|---|---|---|---|
| 8TKL 存档值 rescoring | 存档 −3.221 可唯一归因 | 3 种 footing（full-assembly、DNA-free、single-chain） | −3.221 接近 Vinardo pose 2（−3.214）和 DNA-free Vina pose 8（−3.240） | 存档值 provenance 不唯一 | 不能确定原始 footing | Results 图 3；Table 3 |
| Vina 重跑 5 Å 规则 | 搜索盒几何充分 | 3 个完整重跑靶标 | 全部失败（最小 clearance −0.125 至 4.814 Å） | 搜索盒定义不充分 | 不能将 docking 结果视为几何有效 | Results 图 4；Table 4 |
| Pose 直接 RMSD | 存档 pose 可复现 | 31 重原子受体框架 | 3.974 Å（中位位移 2.993 Å，最大 9.202 Å） | 不支持亚 Å 级 pose 复现 | 不能声称高精度 pose 一致性 | Results "直接受体框架 RMSD" |
| DiffK 输出 clash 审计 | DiffDock 输出可作 pocket validation | as-submitted vs cleaned 受体 | 所有 top poses 含 clash | 输出为阴性对照，非验证 | 不能用于 pocket 或结合位点验证 | Results "DiffDock 输出"；Table 5 |
| Vina vs Boltz-2 排序 | 跨工具序一致 | 5 靶标 | ρ = 0.00，精确 p = 1.00 | 无全局序一致 | 不能跨工具合并排序 | Results 图 9；Table 8 |
| 排除 1LE9 后 Vina vs Boltz-2 | 排除异常值后序一致 | n = 4 | ρ = 1.00，p = 0.0833 | 仅描述性，非显著 | 不能作为跨工具一致性证据 | Results 图 9；Table 8 |
| PK-Sim 文件 organism 检查 | 文件支持猪 PBPK | XML 序列化 | 编码 Human（adult 73-kg） | 文件不支持猪模型声明 | 不能用于猪暴露预测 | Results 2 |
| PK-Sim compound-reaction block | 文件包含代谢/消除机制 | XML 检查 | 无反应定义 | 模型机制不完整 | 不能用于消除/代谢预测 | Results 2 |
| 条件 free-CNS 筛查 | 脑暴露可达性 | 版本化 anchor（S1–S5） | lower-bound 0–100%，within-band 0–80.2% | 结果对 anchor 高度敏感 | 不能作为固定脑暴露估计 | Results 图 6；Table 6 |
| 数值再生 vs 模型资格 | 可再生 = 有效 | 内部一致性检查 | 数值可再生 | 仅支持内部一致性 | 不支持外部效度 | Discussion |

---

## 11 结论正确解读
- **任务范围**：本文是对**单个化合物（erinacine A）的 deposited 计算包**的审计，不是对 erinacine A 本身药理学活性的研究，也不是对 Vina/DiffDock/Boltz-2/PK-Sim 算法性能的基准测试。
- **oracle/真值输入**：无实验 oracle。所有结论基于 deposited 包内部一致性、预指定规则（5 Å）和 provenance 分类。因此，本文不能证明 erinacine A 是否结合任何靶标，只能证明 deposited 计算包**不支持**哪些主张。
- **端到端状态**：G0–G8 是**前瞻性协议**，未在本文中执行。本文只完成了审计部分（相当于 G0–G2 的部分内容），G3（MD）、G4（SPR/BLI）、G5*（QM/MM）、G6–G8（暴露/PD）均未产生新数据。
- **算力成本**：未提供。重跑 Vina 的算力成本未报告。
- **历史数据依赖**：PK-Sim 文件依赖未 deposited 的 calibration 数据；Boltz-2 依赖未固定的软件版本（仅 "pip install boltz"）。
- **模型依赖**：所有 docking 结果依赖 Vina 1.2.7 和 Vinardo 的特定版本；DiffDock-L 和 Boltz-2 的置信度指标是 learned metrics，不构成物理量。
- **最难情形**：8TKL 存档值 −3.221 的 provenance 非唯一性；PK-Sim 文件 organism 编码错误；所有 Vina 重跑未通过 5 Å 规则。
- **群体/领域边界**：结论仅适用于 erinacine A 的 deposited 包；框架本身（G0–G8）是普适的，但未在多个化合物上验证。
- **不确定性**：fu 和 Kp,uu,brain 未测量，Cfree,CNS 仅为算术敏感性筛查；S1–S5 是版本化 anchor，不是测量分布。
- **有边界的复述**：本文证明，erinacine A 的 deposited 计算包支持"该化合物值得进一步实验优先级排序"和"某些主张应被撤回"的结论，但不支持亲和力、靶点结合、猪/人暴露、制剂可行性或临床疗效的任何主张。G0–G8 框架提供了一种可审计的方式，将计算证据的升级从隐式默认改为显式门槛。

---

## 12 作者自认局限
| 局限 | 具体表现 | 作者提出的未来方向 | 来源 |
|---|---|---|---|
| 单化合物 worked example | 仅 erinacine A 一个案例 | 未明确说明（框架需多化合物验证） | Limitations |
| 无新湿实验数据 | 未执行 G3–G8 任何实验 | G0–G8 为前瞻性协议，需后续执行 | Limitations |
| 完整 Vina 重跑记录仅 3/5 靶标 | 3E7G、1LE9 无完整记录 | 未明确说明 | Results 1 |
| Boltz-2 执行元数据不完整 | 无固定版本、无 commit、无随机种子 | 未明确说明 | Methods "Boltz-2 记录不完整" |
| PK-Sim 文件 organism 编码错误 | 编码 Human 而非猪 | 未明确说明 | Results 2 |
| 校准数据未 deposited | 无 observed concentration–time data、无参数估计历史 | 未明确说明 | Results 2 |
| fu 和 Kp,uu,brain 未测量 | Cfree,CNS 仅为算术筛查 | 需 G7 同时采样约束 | Results 2；G7 门 |
| 100-decoy 集规模不足 | top 1% 仅 1 个分子，无法支持稳定 enrichment/ROC | 需更大 panel 和真实活性物 | Methods G1 |
| 框架前瞻性，未执行 | G0–G8 未在本文中运行 | 需后续实施 | Limitations |

---

## 13 批判性分析
| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|---|---|---|---|---|
| 5 Å 墙距规则是作者预指定的，非社区标准 | 不同 docking 协议对搜索盒的定义不同；5 Å 可能过严或过松 | 该规则是 G2 门的关键通过标准，若标准本身有争议，则"全部失败"的结论强度受影响 | 在多个 docking 协议和多个化合物上测试 5 Å 规则的判别力；与社区常用搜索盒定义比较 | Methods "prespecified 5.0 Å rule" |
| 8TKL 存档值 −3.221 的 rescoring 只覆盖 3 种 footing | 可能还有其他 footing 能产生 −3.221，或原始 footing 不在测试范围内 | "provenance 非唯一"结论依赖于 footing 覆盖的完备性 | 扩展 footing 空间（不同 protonation、不同柔性、不同打分函数） | Results 图 3；Table 3 |
| Vina 与 Boltz-2 的 Spearman ρ = 0.00 基于 n = 5 | n = 5 时 ρ = 0.00 的置信区间极宽；排除 1LE9 后 ρ = 1.00 但 p = 0.0833 | "无全局序一致"结论在 n = 5 下统计功效极低 | 在更大靶标集上重复跨工具序一致性检验 | Results 图 9；Table 8 |
| DiffDock 输出 clash 计数未报告 clash 严重程度 | 轻微 clash 与严重 clash 的决策含义不同 | "所有 top poses 含 clash"可能高估或低估问题 | 按 clash 距离/能量阈值分层报告 | Results "DiffDock 输出"；Table 5 |
| PK-Sim organism 编码错误被作为 disqualify 条件 | 可能只是模板配置错误，而非模型实质错误 | 若仅配置错误，则 disqualify 可能过严 | 检查是否可用正确 organism 配置重建模型并重新校准 | Results 2 |
| Cfree,CNS 公式中 60.19 是"unqualified"导出值 | 该值本身可能来自未经验证的模型 | 整个敏感性筛查建立在一个未限定来源的数值上 | 追溯 60.19 的生成条件并验证其模型身份 | Results 2 |
| G0–G8 门控架构是前瞻性的，未在本文中执行 | 框架的可行性和判别力未经验证 | 框架是本文的主要贡献，但缺乏端到端验证 | 在多个化合物上完整执行 G0–G8，报告通过率和资源消耗 | Methods "Prospective decision architecture" |
| 作者未提供 deposited 仓库的具体访问路径 | 无法独立验证 deposited 包内容 | 可复现性是本文核心主张，但审计材料不可访问 | 提供仓库 URL 和版本快照 | Data availability statement |

---

## 14 学到什么
> 标题：Agent 提炼的知识候选

1. **Native-scale 保留原则**：不同计算工具的输出（docking score、DiffDock logit、Boltz-2 confidence、PBPK 模拟值）各有其 native scale 和推理边界。**可迁移到本课题**：在蛋白质结构预测/构象生成/分子对接的联合工作流中，应明确每个工具输出的"合法推理范围"——例如，AlphaFold2 的 pLDDT 是结构置信度，不是结合自由能；DiffDock 的 confidence 是 ranking logit，不是亲和力。任何跨工具数值融合（如加权平均）都需先证明两个输出在同一测量尺度上。
2. **Provenance 四类分类**：数值再生（numerical regeneration）≠ 程序重跑（procedural re-execution）≠ native-scale 审计 ≠ 前瞻性实验协议。**可迁移到本课题**：在报告 docking/MD/ML 结构预测结果时，应明确每项输出属于哪类 provenance，避免将"数值匹配"误报为"程序可复现"或"模型有效"。
3. **搜索盒几何充分性预检**：在 docking 前预指定配体重原子到搜索盒壁的最小距离规则，并将失败结果保留为诊断信息而非调参对象。**可迁移到本课题**：在分子对接或构象采样中，搜索空间边界定义应作为预注册的通过/失败标准，而非事后调整。
4. **Pose 比较的度量选择**：直接受体框架 RMSD 与 Kabsch 拟合 RMSD 回答不同问题——前者是绝对位置偏差，后者是形状相似性。**可迁移到本课题**：在评估构象生成或 docking pose 质量时，应同时报告两种度量，并明确哪个度量支持哪个 claim。
5. **Identifiability 筛查**：当关键参数（如 fu、Kp,uu,brain）未在包内测量时，联合条件筛查的结果应报告为敏感性范围而非点估计。**可迁移到本课题**：在 MD 模拟或结构预测中，当力场参数或系统准备条件未经验证时，应报告参数敏感性范围而非单一值。
6. **门控决策架构**：将"计算证据升级"从隐式默认改为显式门槛——每个门要求独立的、预指定的证据类型，且失败结果被保留为 stopping rule 而非调参对象。**可迁移到本课题**：在蛋白质结构相关计算研究中，可设计类似的 gate 序列：docking 排序 → 复制 MD → 直接结合实验 → 可选 QM/MM，每个门有独立的通过标准和资源分配规则。
7. **负面结果作为输出**：本文明确将"哪些 claim 必须撤回"作为主要输出之一。**可迁移到本课题**：在结构预测或对接研究中，报告失败条件（如搜索盒不充分、clash 未解决、跨工具不一致）与报告成功结果同等重要。

---

## 15 与已有知识连接
- **DUD/DUD-E 匹配属性逻辑**：本文 G1 门的 decoy 设计（MW、logP、HBD、HBA、TPSA、可旋转键匹配）直接继承自 Huang et al. (2006) 和 Mysinger et al. (2012) 的 matched property decoy 方法。**可迁移**：在结构预测或对接的负对照设计中，decoy 的匹配属性应显式记录并审计。
- **Corso et al. (2023) DiffDock**：本文对 DiffDock-L 的 native-scale 处理（confidence 为 ranking logit，不转换为自由能）与 DiffDock 原始论文的定位一致。**可迁移**：在使用扩散模型对接时，confidence 分数应保留为排序信号，不参与跨工具数值融合。
- **Passaro et al. (2025) Boltz-2**：本文对 Boltz-2 的 learned metrics（binding confidence、complex pLDDT、ligand ipTM）处理方式与 Boltz-2 论文一致——这些是结构置信度，不是热力学量。**可迁移**：在 ML 共折叠输出中，pLDDT/ipTM 应保留为结构置信度，不转换为结合亲和力。
- **Eberhardt et al. (2021) AutoDock Vina 1.2**：本文对 Vina score 的处理（经验打分函数，不转换为 Ki）与 Vina 原始论文一致。**可迁移**：Vina score 的排序用途和绝对数值用途应严格区分。
- **Open Systems Pharmacology Suite (2026)**：PK-Sim 的模型身份（organism、calibration）决定其输出合法性。**可迁移**：在 PBPK 或任何机制模型中，模型身份验证应先于数值使用。
- **Loryan et al. (2022)**：本文的 free CNS 计算（Cfree,CNS = 60.19 × fu × Kp,uu,brain）基于该文献的游离药物假设框架。**可迁移**：在靶点暴露评估中，游离浓度计算需明确每个参数的测量状态。
- **Martinez Molina et al. (2013) CETSA 和 Robers et al. (2015) BRET**：本文 G4 门将 CETSA/BRET 列为细胞/组织靶点参与的合格方法。**可迁移**：在结构预测驱动的靶点验证中，细胞层面的靶点参与需要正交实验方法。
- **Senn and Thiel (2009) QM/MM**：本文 G5* 门对 QM/MM 的边界处理（H-link 饱和、电荷守恒、力投影）遵循该综述的标准协议。**可迁移**：在酶促反应或共价机制的 QM/MM 研究中，边界方案和电荷守恒应作为通过/失败标准。
- **Suh et al. (2024)**：本文 G5* 门对量子计算（VQE/UCCSD）的定位（可选、不替代经典方法）与近期量子化学基准研究一致。**可迁移**：在量子计算辅助的结构研究中，量子硬件结果应视为探索性输出，不进入决策门槛。

---

## 16 研究想法
> 标题：Agent 生成的研究候选

1. **名称**：跨工具 native-scale 对齐协议（Cross-Tool Native-Scale Alignment Protocol, CTNSAP）
   - **来源局限/观察**：本文证明 Vina、DiffDock-L、Boltz-2 输出不可数值融合，但未提供系统化的对齐方法。
   - **核心假设**：通过定义每个工具的"合法推理范围"和"升级条件"，可以在不融合数值的情况下组合多工具证据。
   - **初步方法**：为每个工具输出定义 native scale、推理边界、升级条件（如 docking 排序 → MD 复制 → SPR/BLI）；设计一个形式化的 claim 追踪系统，记录每个 claim 依赖的工具输出和 provenance 类别。
   - **验证方式**：在多个化合物-靶点对上测试 CTNSAP，比较其决策质量与"隐式融合"工作流。
   - **可能的失败模式**：工具输出之间的边界定义本身可能因靶点类型而异，导致协议过于僵化或过于宽松。
   - **创新状态**：unverified

2. **名称**：搜索盒几何充分性的预注册基准（Pre-registered Search-Box Adequacy Benchmark, PSAB）
   - **来源局限/观察**：本文的 5 Å 墙距规则是预指定的，但未在多个 docking 协议上验证其判别力。
   - **核心假设**：搜索盒几何充分性规则可以标准化为 docking 质量报告的一部分。
   - **初步方法**：在多个 docking 协议（Vina、GNINA、DiffDock 等）和多个靶点上系统测试不同墙距阈值，建立判别力曲线。
   - **验证方式**：与实验结合数据（如 PDBbind）对比，检验 PSAB 规则是否能筛选出更可能成功的 docking 结果。
   - **可能的失败模式**：不同靶点结合位点的几何差异可能使统一阈值失效。
   - **创新状态**：unverified

3. **名称**：结构预测置信度到实验决策的门控映射（Confidence-to-Experiment Gating, CTEG）
   - **来源局限/观察**：本文的 G0–G8 架构将 Boltz-2 的 learned metrics 保留为 native scale，但未定义这些指标如何具体指导实验选择。
   - **核心假设**：Boltz-2 的 binding confidence、complex pLDDT、ligand ipTM 可以映射到具体的实验优先级规则。
   - **初步方法**：收集多个化合物-靶点对的 Boltz-2 输出和后续实验数据，训练一个映射函数，将 learned metrics 转换为实验优先级分数。
   - **验证方式**：在 held-out 化合物-靶点对上测试 CTEG 的优先级排序是否优于单一指标。
   - **可能的失败模式**：learned metrics 与实验成功率之间的关系可能因靶点家族而异。
   - **创新状态**：unverified

4. **名称**：PBPK 模型身份验证的自动化审计工具（Automated PBPK Model Identity Audit, APMIA）
   - **来源局限/观察**：本文发现 PK-Sim 文件编码 Human 而非猪，但未提供自动化检测工具。
   - **核心假设**：PBPK 项目文件的 organism、calibration、compound-reaction block 状态可以自动审计。
   - **初步方法**：开发一个 XML 解析器，自动检查 PBPK 项目文件的 organism 身份、反应块填充状态、calibration 数据存在性，并生成资格报告。
   - **验证方式**：在多个 PBPK 项目文件上测试 APMIA 的检测准确率。
   - **可能的失败模式**：不同 PBPK 工具的 XML 格式差异可能限制工具的通用性。
   - **创新状态**：unverified

5. **名称**：多工具排序不一致性的统计检验框架（Statistical Framework for Cross-Tool Ranking Discordance, SFCD）
   - **来源局限/观察**：本文报告 Vina 与 Boltz-2 无全局序一致（ρ = 0.00），但 n = 5 的统计功效极低。
   - **核心假设**：在足够大的靶标集上，跨工具排序不一致性可以用精确的统计检验量化。
   - **初步方法**：在 50+ 化合物-靶点对上运行 Vina、DiffDock-L、Boltz-2，计算成对 Spearman ρ 及其置信区间，并检验不一致性是否与靶点类型或配体性质相关。
   - **验证方式**：与实验结合数据对比，检验不一致性是否预测实验失败。
   - **可能的失败模式**：计算成本可能限制靶标集规模。
   - **创新状态**：unverified

6. **名称**：12-domain 报告清单的跨领域适配（Cross-Domain Adaptation of the 12-Domain Checklist）
   - **来源局限/观察**：本文的 12-domain checklist 是主要可迁移贡献，但仅在 erinacine A 上演示。
   - **核心假设**：该清单可适配到蛋白质结构预测、构象采样、MD 模拟等其他计算结构生物学领域。
   - **初步方法**：将 12 个 domain 映射到结构预测/构象采样/MD 的具体输出类型，设计领域特定的检查项。
   - **验证方式**：在多个计算结构生物学工作流上测试适配后清单的可用性和判别力。
   - **可能的失败模式**：不同领域的输出类型差异可能使清单过于抽象或过于具体。
   - **创新状态**：unverified