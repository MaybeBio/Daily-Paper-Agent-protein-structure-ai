## 01 基本信息
- **标题**：Conformational shape and oligomeric state of human pre-haptoglobin-2
- **作者与单位**：Song, Jialing; Jeffries, Cy M; Chatziefthymiou, Spyros D; Maitschke-Rajasekharan, Ronald; Lewe, Philipp; Janis, Janne; Laitaoja, Mikko; Huang, Yunfei; Gruzinov, Andrey; Glinca, Serghei; Witt, Susanne; Jin, Tengchuan; Hakanpaa, Johanna（单位未提供）
- **期刊/平台**：Protein Science
- **年份**：2026（在线日期 2026-12-16）
- **论文类型**：实验研究（湿实验 + 计算建模）
- **领域**：蛋白质结构生物学、生物物理学、构象与寡聚态分析
- **关键词**：pre-haptoglobin-2, zonulin, oligomerization, domain swapping, SAXS, AlphaFold 3, molecular dynamics
- **DOI/arXiv**：10.1002/pro.70912
- **代码**：未提供
- **数据**：SAXS 数据与模型已存入 SASBDB（SASDYA6–SASDYE6）
- **阅读日期**：2026-12-16
- **在课题方向中的位置**：本文属于「蛋白质结构相关计算研究 × AI 方法/物理模拟」中的结构预测与构象采样交叉方向，核心是利用 AlphaFold 3 预测寡聚体结构，结合 SEC-SAXS-MALS 实验验证，并辅以 MD 模拟评估结构合理性。对课题的启示在于：AlphaFold 3 可用于生成寡聚体结构假设，但需实验数据（SAXS）与 MD 模拟联合验证。

## 02 一句话总结
本文通过 SEC-SAXS-MALS、DLS、nanoDSF 等生物物理手段，结合 AlphaFold 3 预测与 MD 模拟，确定了人 pre-haptoglobin-2 在溶液中以 Sushi 结构域介导的 domain swapping 形成二聚体、三聚体和四聚体，且该寡聚化不依赖分子间二硫键。

## 03 研究问题
- **具体问题**：人 pre-haptoglobin-2（pre-Hp2）在溶液中的整体构象形状和寡聚状态是什么？寡聚化由何种分子机制驱动？
- **为什么重要**：pre-Hp2（zonulin）是乳糜泻中肠道通透性的内源性调节因子，但其高分辨率结构未知，阻碍了靶向治疗和诊断开发。了解其寡聚态和结构是功能研究的基础。
- **现有方法为何不足**：已有 Hp-Hb 复合物的晶体/冷冻电镜结构（如 4WJG、9FNM），但均不覆盖全长 Hp2 或 pre-Hp2；pre-Hp2 的 N 端 Sushi 结构域和柔性区域在结构数据库中缺失，且其寡聚化机制（是否依赖二硫键）此前未被系统研究。
- **精确研究问题**：Can the oligomeric state and domain-swapping architecture of human pre-haptoglobin-2 be determined by integrating SEC-SAXS-MALS with AlphaFold 3 predictions and MD simulations?

## 04 背景与发展脉络
（标注：以下脉络为「经外部核验」的领域发展主线，结合本文引用与公开知识）
1. **Hp 结构与功能研究（2000s–2010s）**：Hp1 和 Hp2 的序列差异（Hp2 含两个 Sushi 结构域）及其与 Hb 结合的功能已被阐明；晶体结构（如 4WJG）揭示了 Hp1 通过 Sushi 结构域 domain swapping 形成二聚体。
2. **pre-Hp2 作为 zonulin 的功能发现（2010s–2020s）**：pre-Hp2 被鉴定为肠道通透性调节因子，与乳糜泻相关，但其结构信息几乎空白。
3. **AlphaFold 系列在寡聚体预测中的应用（2021–2024）**：AlphaFold2 单体预测成熟后，AlphaFold3 支持多聚体建模，为无实验结构的寡聚体提供了结构假设来源。
4. **SAXS 与 MD 联合验证结构模型（2010s–至今）**：SAXS 提供溶液态低分辨率形状信息，MD 用于评估模型稳定性与合理性，二者结合成为验证计算结构预测的常用策略。
5. **本文位置**：首次将 AlphaFold 3 寡聚体预测与 SEC-SAXS-MALS 实验数据系统结合，解析 pre-Hp2 的寡聚态和 domain swapping 机制，填补了 pre-Hp2 结构空白。

## 05 核心痛点
| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|------|------|----------------|----------|
| 缺乏全长 pre-Hp2 高分辨率结构 | PDB 中无 pre-Hp2 全长结构，仅有 Hp-Hb 复合物部分结构 | pre-Hp2 的 N 端 Sushi 结构域和柔性区域难以结晶；糖基化异质性增加结晶难度 | Introduction 节：PDB 中无全长 Hp2 结构 |
| 寡聚化机制不明 | 不清楚 pre-Hp2 是否依赖分子间二硫键形成寡聚体 | 既往研究未系统比较二硫键突变体与野生型的寡聚行为 | Results 节：C33S/C92S 突变体仍形成寡聚体 |
| 计算预测与实验验证脱节 | AlphaFold 预测结构缺乏实验验证 | 计算模型未与溶液态实验数据（SAXS）对照 | Results 节：AlphaFold 模型与 SAXS 数据拟合验证 |
| 糖基化对结构的影响难以建模 | 糖基化位点（N184/N207/N211/N241）在结构模型中难以准确处理 | 糖基化异质性大，计算建模工具精度有限 | Methods 节：GlycoShape 建模，但 SAXS 数据无法区分糖型 |

## 05 核心痛点
| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|------|------|----------------|----------|
| 缺乏全长 pre-Hp2 高分辨率结构 | PDB 中无 pre-Hp2 全长结构，仅有 Hp-Hb 复合物部分结构 | pre-Hp2 的 N 端 Sushi 结构域和柔性区域难以结晶；糖基化异质性增加结晶难度 | Introduction 节：PDB 中无全长 Hp2 结构 |
| 寡聚化机制不明 | 不清楚 pre-Hp2 是否依赖分子间二硫键形成寡聚体 | 既往研究未系统比较二硫键突变体与野生型的寡聚行为 | Results 节：C33S/C92S 突变体仍形成寡聚体 |
| 计算预测与实验验证脱节 | AlphaFold 预测结构缺乏实验验证 | 计算模型未与溶液态实验数据（SAXS）对照 | Results 节：AlphaFold 模型与 SAXS 数据拟合验证 |
| 糖基化对结构的影响难以建模 | 糖基化位点（N184/N207/N211/N241）在结构模型中难以准确处理 | 糖基化异质性大，计算建模工具精度有限 | Methods 节：GlycoShape 建模，但 SAXS 数据无法区分糖型 |

## 06 核心思想
1. **表面方法**：表达纯化野生型 pre-Hp2 及多种突变体（C33S、C92S、C33S/C92S、Q160A/R161A、C33S/C92S/Q160A/R161A），利用 SEC-SAXS-MALS 测定寡聚态和溶液构象；用 AlphaFold 3 预测寡聚体结构；用 MD 模拟评估结构稳定性；用 ITC 测定与 Hb 的结合亲和力。
2. **核心洞察**：pre-Hp2 的寡聚化是内在属性，由 Sushi 结构域间的 domain swapping 驱动，不依赖分子间二硫键；二硫键仅影响寡聚体的稳定性或分布，而非形成必要条件。AlphaFold 3 预测的 domain-swapped 结构与 SAXS 实验数据高度一致，验证了计算模型的有效性。
3. **可能的普适教训 [Analysis]**：对于难以结晶的糖蛋白，将 AlphaFold 多聚体预测与溶液态实验（SAXS）结合，可有效解析寡聚态和 domain swapping 机制；MD 模拟虽短（0–1000 ps），但足以排除不合理的结构模型，可作为结构验证的快速筛选工具。

## 07 方法总览
- **输入**：全长人 pre-Hp2 基因（UniProt P00738-1，aa 19–406，C 端 His8 标签）及突变体基因；Hb（Sigma H7379）
- **输出**：pre-Hp2 寡聚态分布、溶液构象形状、domain-swapped 原子模型、与 Hb 的结合亲和力
- **模块**：
  1. 蛋白表达与纯化（Expi293 GnTI− / FreeStyle HEK293-F 细胞，Ni-NTA + SEC）
  2. SEC-SAXS-MALS 联用（P12 束线，DESY）
  3. AlphaFold 3 寡聚体预测（服务器版）
  4. GlycoShape 糖基化建模
  5. MD 模拟（GROMACS，OPLS-AA/L 力场，0–1000 ps）
  6. ITC 结合实验
  7. 生物信息学分析（pLDDT、PAE、结合能计算：HawkDock/Prodigy/PDBPISA）
- **文字流程**：表达纯化 WT 和突变体 → SEC-SAXS-MALS 测定寡聚态和构象 → AlphaFold 3 预测单体及寡聚体结构 → 对预测模型进行糖基化建模 → 用 SAXS 数据验证模型（χ² 评估）→ MD 模拟评估结构稳定性 → ITC 测定 Hb 结合亲和力 → 综合分析 domain swapping 机制。

## 08 核心模块拆解
| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|------|------|----------|----------|----------|------------------------|
| SEC-SAXS-MALS | 测定溶液中寡聚态分子量、Rg、Dmax 和形状 | 提供实验尺度的构象信息，验证计算模型 | 输入：纯化蛋白；输出：寡聚态分布、Rg、Dmax、P(r) | Results 图 2a–d，表 1 | 无法获得溶液态构象验证，AlphaFold 模型缺乏实验支撑 |
| AlphaFold 3 寡聚体预测 | 生成 domain-swapped 寡聚体原子模型 | 无实验高分辨率结构，需计算模型作为结构假设 | 输入：氨基酸序列；输出：二/三/四聚体 3D 模型 | Results 图 4，S14–S17 | 无结构假设，无法解释 SAXS 数据 |
| GlycoShape 糖基化建模 | 在预测模型上添加 N-聚糖 | 糖基化影响分子量和构象，需评估其对 SAXS 拟合的影响 | 输入：AF3 模型 + 糖型；输出：糖基化模型 | Methods 节，图 2e–i | 忽略糖基化可能导致 SAXS 拟合偏差 |
| MD 模拟 | 评估预测结构的稳定性和合理性 | 短时程模拟可排除不合理折叠或结构碰撞 | 输入：AF3 模型；输出：Rg 轨迹、结构稳定性 | Results 图 S18 | 无法排除不合理结构模型，降低预测可信度 |
| ITC | 测定 pre-Hp2 与 Hb 的结合亲和力 | 验证寡聚化不干扰 Hb 结合功能 | 输入：蛋白 + Hb；输出：KD 值 | Results 图 5e | 无法确认寡聚体是否保留 Hb 结合功能 |
| 结合能计算（HawkDock/Prodigy/PDBPISA） | 评估 domain swapping 界面的稳定性 | 从能量角度支持 domain swapping 的合理性 | 输入：AF3 模型；输出：ΔGbind、界面残基 | 表 S5 | 缺乏能量证据，domain swapping 机制说服力下降 |

## 09 关键公式符号
本文未提供显式数学公式。涉及的关键物理量：
- **Rg（回转半径）**：由 Guinier 分析获得，反映分子整体尺寸。
- **Dmax（最大粒子尺寸）**：由 P(r) 函数获得，反映分子最大延伸距离。
- **χ²（拟合优度）**：评估理论散射曲线与实验 SAXS 数据的吻合程度，χ² ≈ 1 表示良好拟合。
- **KD（解离常数）**：ITC 测定的 pre-Hp2 与 Hb 结合亲和力，本文报道约 233.5 nM（按单体分子量计算）。
- **ΔGbind（结合自由能）**：由 HawkDock/Prodigy/PDBPISA 计算，用于评估 domain swapping 界面稳定性。

## 10 实验设计与证据链
- **数据集/群体**：WT pre-Hp2 及 5 种突变体（C33S、C92S、C33S/C92S、Q160A/R161A、C33S/C92S/Q160A/R161A），在 Expi293 GnTI− 或 FreeStyle HEK293-F 细胞中表达
- **规模**：每种蛋白至少 3 次独立表达纯化；SEC-SAXS-MALS 每种蛋白至少 2 次重复
- **指标**：寡聚态分子量（MALS）、Rg（Guinier/P(r)）、Dmax（P(r)）、χ²（模型拟合）、Tm（nanoDSF）、KD（ITC）
- **基线**：WT pre-Hp2 作为突变体的对照；AlphaFold 3 预测模型与 SAXS 实验数据对照
- **评测协议**：SAXS 数据经 SASFLOW 处理，Guinier 分析验证数据质量，P(r) 用 GNOM 计算；AlphaFold 模型用 χ² 评估与实验数据的吻合度；MD 模拟用 Rg 轨迹评估结构稳定性
- **骨干/仪器**：EMBL P12 束线（DESY PETRA III）、Prometheus Panta（nanoDSF/DLS）、MicroCal PEAQ-ITC、RefeynOne 质光计

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|------|-------------|------------|------|-------------|-------------------|------|
| SEC-SAXS-MALS（WT vs C33S/C92S） | 二硫键是否决定寡聚态 | WT 含二硫键，C33S/C92S 无二硫键 | 两者均形成单体和二聚体，C33S/C92S 更均一 | 寡聚化不依赖二硫键 | 不能排除二硫键影响寡聚体稳定性 | Results 图 2a–d，表 1 |
| SEC-SAXS-MALS（C33S/C92S/Q160A/R161A） | 防止蛋白水解后寡聚态是否改变 | 与 C33S/C92S 对比 | 形成二、三、四聚体 | 寡聚化在无蛋白水解条件下仍发生 | 不能确定体内是否同样存在多聚体 | Results 图 2a–d，表 1 |
| AlphaFold 3 预测 vs SAXS 数据 | AF3 能否预测实验观察到的寡聚体 | 预测二/三/四聚体模型与 SAXS 数据拟合 | χ² ≈ 1，模型与实验吻合 | AF3 可生成合理的 domain-swapped 寡聚体模型 | 不能证明 AF3 模型是唯一正确结构 | Results 图 2e–i，S12–S15 |
| MD 模拟（0–1000 ps） | 预测模型是否结构稳定 | 对 AF3 模型进行短时程 MD | Rg 稳定，无结构崩溃 | 预测模型具有结构合理性 | 短时程不足以评估长期构象变化 | Results 图 S18 |
| ITC（pre-Hp2 与 Hb） | 寡聚化是否影响 Hb 结合 | C33S/C92S/Q160A/R161A 与 Hb 滴定 | KD ≈ 233.5 nM（1:1 化学计量） | pre-Hp2 寡聚体保留 Hb 结合能力 | 结合亲和力低于成熟 Hp-Hb（<1 nM） | Results 图 5e |
| nanoDSF 热稳定性 | 突变是否影响蛋白稳定性 | WT vs 突变体 Tm 比较 | Tm ≈ 55°C，突变体与 WT 相近 | 突变未显著破坏蛋白稳定性 | 未系统比较所有突变体的 Tm | Results 图 5b，表 S2 |

## 11 结论正确解读
- **任务范围**：本研究仅针对重组 pre-Hp2 及其突变体在体外的寡聚态和构象，未涉及体内功能验证。
- **oracle/真值输入**：AlphaFold 3 预测模型作为结构假设，其正确性依赖于与 SAXS 实验数据的拟合（χ² ≈ 1），但 SAXS 仅提供低分辨率形状信息，无法验证原子级细节。
- **端到端状态**：未实现从序列到功能的端到端预测；结构模型仅覆盖蛋白核心，N 端柔性区域和糖基化位点未完全解析。
- **算力成本**：MD 模拟仅 0–1000 ps，计算成本低，但不足以捕捉大尺度构象变化。
- **历史数据依赖**：AlphaFold 3 预测依赖训练数据中同源蛋白的结构信息；Hp1 的 domain swapping 结构（4WJG）为关键参考。
- **模型依赖**：结论高度依赖 AlphaFold 3 预测的准确性；若 AF3 对 domain swapping 界面的预测有偏差，则寡聚化机制的结论需重新评估。
- **最难情形**：糖基化异质性导致分子量分布宽，SAXS 数据难以精确解析；WT 样品中成熟 Hp2 的存在干扰寡聚态分析。
- **群体/领域边界**：结论基于重组蛋白在体外缓冲液中的行为，可能不完全反映体内（血浆）环境中的寡聚状态。
- **不确定性**：ITC 测定的 KD 值（233.5 nM）基于单体分子量计算，若考虑寡聚体实际分子量，KD 可能不同；作者未提供误差范围。
- **有边界的复述**：在体外条件下，pre-Hp2 通过 Sushi 结构域 domain swapping 形成寡聚体，该过程不依赖分子间二硫键；AlphaFold 3 预测的寡聚体模型与 SAXS 数据一致，但该模型仅代表溶液中的主要构象，不排除其他构象的存在。

## 12 作者自认局限
| 局限 | 具体表现 | 作者提出的未来方向 | 来源 |
|------|----------|---------------------|------|
| 缺乏全长高分辨率结构 | 无法获得 pre-Hp2 全长晶体或冷冻电镜结构 | 未明确提及 | Discussion 节 |
| SAXS 分辨率有限 | 无法区分糖基化异构体或精确定位柔性区域 | 未明确提及 | Results 节 |
| MD 模拟时程短 | 0–1000 ps 不足以捕捉大尺度构象变化 | 未明确提及 | Methods 节 |
| WT 样品部分成熟 | WT 样品含成熟 Hp2，干扰寡聚态分析 | 使用 Q160A/R161A 突变体防止蛋白水解 | Results 节 |
| 体外条件限制 | 缓冲液条件可能不同于体内血浆环境 | 未明确提及 | Discussion 节 |

**作者提及的相关约束**（非正式局限）：
- AlphaFold 3 服务器限制最多预测 10 聚体，无法预测更高阶寡聚体。
- 糖基化建模依赖 GlycoShape 数据库，可能未覆盖所有天然糖型。

## 13 批判性分析
| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|----------------|---------------------|----------|----------|------|
| AlphaFold 3 预测与 SAXS 拟合良好，但 SAXS 仅提供低分辨率信息 | AF3 模型可能不是唯一能拟合 SAXS 数据的结构；其他 domain-swapping 排列方式可能同样拟合 | 若模型不唯一，则 domain-swapping 机制的结论需弱化 | 使用多种初始模型进行 SAXS 拟合比较，或进行交叉验证（如突变体实验） | Results 图 2e–i |
| ITC 实验使用蛋白混合物（含多种寡聚体） | KD 值可能反映混合物平均结合行为，而非单一寡聚体的亲和力 | 影响对 pre-Hp2-Hb 结合机制的理解 | 分离单一寡聚体组分后进行 ITC 实验 | Results 图 5e |
| MD 模拟仅 0–1000 ps 且未报告力场验证 | 短时程模拟可能无法排除亚稳态结构；未报告模拟收敛性 | 影响结构稳定性结论的可信度 | 延长模拟时间至微秒级，并报告 RMSD/Rg 收敛曲线 | Methods 节 |
| WT 样品需加 DTT 防止聚集 | DTT 可能影响蛋白构象或寡聚态 | 实验条件可能人为改变蛋白行为 | 比较有无 DTT 条件下的 SAXS 数据 | Results 节 |
| 糖基化建模使用均匀分配的聚糖 | 实际糖基化位点占用率可能不均一 | 影响分子量计算和 SAXS 拟合 | 使用质谱定量糖基化位点占用率 | Methods 节 |

## 14 学到什么
**Agent 提炼的知识候选**：
1. **AlphaFold 3 寡聚体预测 + SAXS 验证的联合策略**：对于无高分辨率结构的蛋白，可用 AF3 生成寡聚体模型，再用 SEC-SAXS-MALS 实验数据（Rg、Dmax、P(r)）进行验证。该方法可迁移至其他难以结晶的蛋白或多蛋白复合物。
2. **Domain swapping 的识别方法**：通过比较单体与寡聚体的 SAXS 数据，结合 AF3 预测的 domain-swapped 界面，可系统识别 domain swapping 驱动的寡聚化。此思路可用于其他含 Sushi/CCP 结构域的蛋白。
3. **二硫键突变体设计**：通过 C33S/C92S 突变消除分子间二硫键，可区分二硫键依赖与非依赖的寡聚化机制。此实验设计可迁移至其他含游离半胱氨酸的蛋白。
4. **短时程 MD 作为结构筛选工具**：0–1000 ps 的 MD 模拟虽不足以捕捉大尺度构象变化，但足以排除不合理结构（如原子碰撞、链间纠缠），可作为 AF3 模型质量的快速筛选步骤。
5. **糖基化建模的注意事项**：GlycoShape 可用于添加 N-聚糖，但需注意糖型选择对 SAXS 拟合的影响；对于糖基化异质性高的蛋白，建议尝试多种糖型并比较拟合优度。
6. **ITC 结合实验的寡聚体混合物问题**：当蛋白以多种寡聚态存在时，ITC 测定的 KD 值需谨慎解读；建议先分离单一寡聚体组分再进行结合实验。

## 15 与已有知识连接
- **Hp1 domain swapping 结构（PDB: 4WJG）**：本文的 domain swapping 模型与 4WJG 中 Hp1 的 Sushi 结构域交换机制一致，但 pre-Hp2 含两个 Sushi 结构域，形成更复杂的交换模式。可对比 4WJG 与本文 AF3 模型的界面残基。
- **AlphaFold 3 多聚体预测能力（Abramson et al., 2024）**：本文验证了 AF3 在寡聚体预测中的实用性，与 AF3 原始论文中多聚体预测的 benchmark 结果一致。
- **SAXS 在结构验证中的应用（Svergun, 1992; Manalastas-Cantos et al., 2021）**：本文的 SAXS 数据处理流程（Guinier、P(r)、χ²）遵循 ATSAS 套件标准流程，可与其他 SAXS 结构验证研究对比。
- **zonulin 与乳糜泻的关联（Sturgeon & Fasano, 2016）**：本文的结构数据为理解 zonulin 在肠道通透性调节中的功能提供了结构基础，但未直接验证功能。
- **Hp 糖基化与疾病标志物（Kim et al., 2017）**：本文的糖基化建模与 Hp 糖基化作为胃癌标志物的研究相关，但未深入探讨糖型对功能的影响。
- **候选方向 [Analysis]**：本文的 domain swapping 机制可能与 Hp2 在血浆中形成高分子量复合物的现象相关（Schaer et al., 2018），未来可结合交联质谱或冷冻电镜进一步验证。

## 16 研究想法
**Agent 生成的研究候选**：

1. **候选名称**：基于 AF3 的 domain-swapping 寡聚体预测流程优化
   - **来源局限/观察**：本文 AF3 预测仅覆盖二至四聚体，且未系统评估预测置信度与实验数据的关联
   - **核心假设**：AF3 的 pLDDT/PAE 分数可预测 domain-swapping 界面的准确性
   - **初步方法**：对多种已知 domain-swapping 蛋白（如 Hp1、免疫球蛋白结构域）进行 AF3 预测，比较预测界面与实验结构的 RMSD，建立 pLDDT/PAE 与预测准确性的经验关系
   - **验证方式**：使用 PDB 中已知 domain-swapping 结构作为 benchmark
   - **可能的失败模式**：AF3 对 domain-swapping 界面的预测可能系统性偏差，pLDDT/PAE 无法区分不同交换模式

2. **候选名称**：pre-Hp2 寡聚化与 Hb 结合的结构-功能关系
   - **来源局限/观察**：本文仅测定 KD 值，未解析复合物结构；寡聚化是否影响 Hb 结合位点可及性未知
   - **核心假设**：不同寡聚态的 pre-Hp2 对 Hb 的结合亲和力不同，domain-swapped 界面可能遮蔽或暴露 Hb 结合位点
   - **初步方法**：用 AF3 预测 pre-Hp2 寡聚体与 Hb 的复合物结构，结合 MD 模拟评估结合稳定性；用 SEC-MALS 分离不同寡聚态后分别测定 KD
   - **验证方式**：突变 domain-swapping 界面残基，比较突变体与野生型的 Hb 结合亲和力
   - **可能的失败模式**：寡聚态间动态平衡导致无法分离单一组分；AF3 对复合物预测精度不足

3. **候选名称**：糖基化对 pre-Hp2 寡聚化的影响
   - **来源局限/观察**：本文糖基化建模未系统比较不同糖型对寡聚态的影响
   - **核心假设**：N-聚糖的空间位阻影响 domain-swapping 界面的形成，进而改变寡聚态分布
   - **初步方法**：用 GlycoShape 生成不同糖型模型，进行 MD 模拟比较寡聚体稳定性；用去糖基化酶处理样品后比较 SEC-MALS 寡聚态分布
   - **验证方式**：比较去糖基化前后 SAXS 数据与寡聚态分布
   - **可能的失败模式**：糖基化对寡聚化影响微弱，实验差异不显著

4. **候选名称**：MD 模拟力场对 domain-swapping 结构稳定性的影响
   - **来源局限/观察**：本文 MD 仅 0–1000 ps，未比较不同力场
   - **核心假设**：不同力场（OPLS-AA/L vs CHARMM36 vs AMBER）对 domain-swapping 界面的稳定性预测有显著差异
   - **初步方法**：用多种力场对同一 AF3 模型进行 100 ns MD 模拟，比较 Rg、界面残基接触数、结构漂移
   - **验证方式**：与 SAXS 实验数据对比，选择最匹配的力场
   - **可能的失败模式**：力场差异在短时程内不显著，需更长模拟时间

5. **候选名称**：pre-Hp2 寡聚化在乳糜泻患者血清中的状态分析
   - **来源局限/观察**：本文仅研究重组蛋白，未涉及患者样本
   - **核心假设**：乳糜泻患者血清中 pre-Hp2 的寡聚态分布与健康对照不同
   - **初步方法**：用 SEC-MALS 或质光计分析患者与对照血清中 pre-Hp2 的寡聚态分布
   - **验证方式**：结合 ELISA 定量 pre-Hp2 水平，比较寡聚态比例与疾病严重程度的相关性
   - **可能的失败模式**：血清中 pre-Hp2 浓度低，检测灵敏度不足；其他蛋白干扰检测