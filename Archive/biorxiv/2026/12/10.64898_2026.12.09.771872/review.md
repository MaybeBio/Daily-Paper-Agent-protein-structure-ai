## Review setup
- **Input scope** Full manuscript text, including abstract, introduction, results, discussion, methods, and supplementary figure/table references
- **Assessment boundary** Scientific validity, methodological soundness, claims versus evidence, and suitability for a high-impact general journal
- **Shared manuscript claim summary** The authors claim that AI-generated protein structures (AF3, Boltz-2) exhibit reduced local geometric variability compared to atomic-resolution X-ray structures; they introduce FoldX Pro, a tool that incorporates backbone flexibility via fragment-based repair, and show improved ΔΔG prediction accuracy and geometric realism after repair
- **Visible evidence base** Abstract, full introduction, full results narrative, full discussion, full methods, references to Figures 1-7, SuppTables 1-4, SuppFigure 1, and companion study citation
- **Missing materials affecting confidence** Figures 1-7 and all supplementary tables/figures were not provided; numerical values for key results (RMSE, MAE, correlations, p-values) are reported in text but cannot be independently verified; benchmark dataset (FSDv2) details are partially described but the dataset itself is not accessible; software code is not provided for inspection

## Reviewer
- **Overall assessment** This manuscript addresses a timely and important question: whether AI-predicted protein structures are suitable for energy-based calculations such as ΔΔG prediction. The observation that AI models produce over-idealized local geometries is potentially significant, and the development of a backbone-flexible version of FoldX is a logical and useful contribution. However, the manuscript as presented has several critical weaknesses. The central claims are supported by results that are described narratively but cannot be fully evaluated without the figures and supplementary data. The improvement in overall ΔΔG prediction accuracy is modest (RMSE 1.29 to 1.25 kcal/mol), and the statistical significance of this improvement is marginal. The authors' interpretation that the improvement is driven by a subset of mutations requiring backbone movement is plausible but the evidence for this is not fully presented. The claim that FoldX Pro "reconciles" AI and X-ray structures is overstated given the partial restoration of geometric variability and the small overall accuracy gains. The manuscript would benefit from clearer presentation of the benchmark design, more rigorous statistical comparisons, and a more cautious interpretation of the results.

- **Who would be interested in the results, and why** Computational protein engineers, structural biologists using AI-predicted models for downstream applications, and developers of protein stability prediction tools. The finding that AI models have over-idealized local geometry is relevant to anyone using these models for energy calculations, docking, or design. The FoldX Pro tool itself, if validated, would be of practical use to this community.

- **Major strengths** The manuscript addresses a relevant and underappreciated problem: the physical validity of AI-generated structures for energy calculations. The development of a fragment-based backbone relaxation method within the widely used FoldX framework is a practical and potentially valuable contribution. The use of a manually curated benchmark with experimental ΔΔG values is appropriate. The comparison across multiple AI models and selection criteria is thorough. The observation that repair improves predictions for both experimental and AI-generated structures is interesting and suggests a general benefit of backbone relaxation.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence quality
- **Claim pointer** The manuscript claims that FoldX Pro significantly improves ΔΔG prediction accuracy compared to FoldX5.1, with RMSE reduced from 1.29 to 1.25 kcal/mol.
- **Evidence pointer** Results section "FSDv2 ΔΔG predictions on X-ray and AI generated structures", Figure 6A
- **Concern** The reported improvement in overall RMSE is small (0.04 kcal/mol) and the statistical significance is marginal (bootstrap p = 0.023; paired t-test p = 0.032; Wilcoxon p = 0.041). The median paired difference is below 0.001 kcal/mol, indicating that the improvement is driven by a small subset of mutations. The authors do not report effect sizes or confidence intervals for the overall comparison, and the practical significance of this improvement is unclear.
- **Why it matters** The central claim of the manuscript is that FoldX Pro improves ΔΔG prediction. If the overall improvement is marginal and driven by a small subset, the general utility of the method is questionable. A more rigorous statistical analysis, including effect sizes and a clear demonstration of which mutations benefit and why, is needed to support the claim.
- **Resolution test** Provide a more detailed statistical analysis, including confidence intervals for the RMSE difference, a breakdown of improvement by mutation type or structural context, and a demonstration that the improvement is robust across different subsets of the data.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Claim support
- **Claim pointer** The manuscript claims that FoldX Pro "partially restores the geometric variability observed in experimental structures" and that this "increases their structural realism."
- **Evidence pointer** Results section "FoldX Pro partially restores the local geometric variability missing from AI-generated protein structures", Figure 7A-B
- **Concern** The claim of partial restoration is based on normalized standard deviations of bond lengths and angles before and after repair. However, the manuscript does not report the absolute values of these metrics, the number of residues analyzed, or the statistical significance of the changes. The WhatRes scores improve from 26-35 to 79-81, but the scale and meaning of these scores are not fully explained. It is unclear whether the remaining gap to experimental structures (score 98) is biologically or practically significant.
- **Why it matters** The claim that FoldX Pro improves geometric realism is a key part of the manuscript's narrative. Without a clear and quantitative demonstration of the improvement, and an assessment of its significance, the claim is not fully supported.
- **Resolution test** Report the actual distributions of bond lengths and angles before and after repair, with statistical comparisons. Provide a more detailed explanation of the WhatRes score and its relationship to structural quality. Discuss whether the remaining gap to experimental structures is likely to affect downstream applications.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodology
- **Claim pointer** The manuscript claims that the TorX energy function, based on tripeptide conformational preferences, is used to detect regions for backbone repair.
- **Evidence pointer** Methods section "Sequence-dependent backbone torsional energy (TorX)", Results section "TorX tracks crystallographic resolution"
- **Concern** The validation of TorX is limited. The correlation with crystallographic resolution is reported (r = 0.48 for SH3, r = 0.58 for T4 lysozyme), but the manuscript does not demonstrate that TorX is superior to simpler metrics (e.g., Ramachandran outliers, clash scores) for identifying regions that need repair. The threshold for considering a region "unfavourable" (7.0 or 9.5 kcal/mol) appears arbitrary and is not justified. The manuscript also does not show how sensitive the results are to these thresholds.
- **Why it matters** TorX is a central component of the FoldX Pro method. If its ability to identify regions for repair is not clearly demonstrated, the value of the overall approach is diminished.
- **Resolution test** Provide a more thorough validation of TorX, including comparison to existing metrics, a sensitivity analysis of the thresholds, and a demonstration that TorX-selected regions are indeed those where repair improves the structure.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Benchmark design
- **Claim pointer** The manuscript claims that the FSDv2 benchmark is suitable for evaluating ΔΔG prediction, with 2,427 mutations in 122 proteins.
- **Evidence pointer** Methods section "FoldX Stability Dataset version 2 (FSDv2)"
- **Concern** The benchmark is described as an "updated version" of a previous dataset, but the details of the update are not provided. The conversion of multimeric entries to monomers is a significant modification that could affect the results, and the manuscript does not discuss the potential impact. The overlap between the FSDv2 proteins and the training data of AF3 and Boltz-2 is not addressed, which could bias the comparison between experimental and AI-generated structures.
- **Why it matters** The validity of the benchmark is critical to the conclusions. If the dataset is not well-characterized or if there is potential for bias, the results may not be generalizable.
- **Resolution test** Provide a detailed description of how FSDv2 was constructed, including the source of the mutations and ΔΔG values, and a discussion of potential biases, including training data overlap.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Interpretation
- **Claim pointer** The manuscript claims that "repairing AI-generated structures reduced prediction errors approaching the accuracy achieved using experimental structures."
- **Evidence pointer** Results section "FSDv2 ΔΔG predictions on X-ray and AI generated structures", Figure 6D-E
- **Concern** The manuscript reports that repaired AI models achieve RMSE of 1.30-1.32 kcal/mol compared to 1.25 kcal/mol for repaired experimental structures. While the difference is small, the manuscript does not report whether this difference is statistically significant. The claim of "approaching" is subjective and should be supported by a formal statistical comparison.
- **Why it matters** The manuscript's central message is that AI models can be made nearly as good as experimental structures for ΔΔG prediction. This claim needs to be supported by a rigorous statistical demonstration that the remaining gap is not significant.
- **Resolution test** Perform a formal statistical test comparing the RMSE values for repaired AI models and repaired experimental structures, and report the result.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract
- **Evidence pointer** Abstract
- **Issue** The abstract states that AI models are "paradoxically, too perfect" but this phrasing is vague and could be misinterpreted. The term "too perfect" is not defined.
- **Required correction** Rephrase to be more precise, e.g., "exhibit reduced local geometric variability compared to experimental structures."

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Methods
- **Evidence pointer** Methods section "Sequence-dependent backbone torsional energy (TorX)"
- **Issue** The equation for ΔGTorX is mentioned but not shown. The syntax for the QualityControl command is described but the actual command is not provided.
- **Required correction** Include the equation and the full command syntax in the methods or supplementary material.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Results
- **Evidence pointer** Results section "FSDv2 ΔΔG predictions on X-ray and AI generated structures"
- **Issue** The manuscript reports p-values for some comparisons but not for others. For example, the difference in RMSE between repaired AI models and repaired experimental structures is not tested for significance.
- **Required correction** Report p-values and confidence intervals for all key comparisons.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Results
- **Evidence pointer** Results section "TorX tracks crystallographic resolution"
- **Issue** The manuscript states that the correlation between TorX energy and resolution was maintained for T4 lysozyme when restricted to ≤2.5 Å but decreased for SH3 domains. The reason for this difference is not discussed.
- **Required correction** Add a brief discussion of why the correlation differs between the two protein families.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Discussion
- **Evidence pointer** Discussion
- **Issue** The final sentence of the discussion, "The final message is simple: repair it first," is informal and not appropriate for a scientific manuscript.
- **Required correction** Replace with a more formal concluding statement.

- **Technical failings that need to be addressed before the case is established** The manuscript does not provide the actual figures or supplementary tables, which are essential for evaluating the claims. The statistical analysis is incomplete, with some comparisons lacking p-values or confidence intervals. The validation of TorX is insufficient. The benchmark construction is not fully described. These issues must be addressed before the case for FoldX Pro is established.

- **Assessment against Nature-style criteria** 
  - Originality: The observation that AI models have reduced local geometric variability is novel and potentially important. The development of a backbone-flexible FoldX is a new contribution. However, the concept of using fragment-based approaches for structure refinement is not entirely new.
  - Scientific importance: The question of whether AI models are suitable for energy calculations is of high importance to the structural biology community. The results, if validated, could have practical implications for protein engineering and design.
  - Interdisciplinary readership: The topic is of interest to computational biologists, structural biologists, and protein engineers. The manuscript is written in a way that is largely accessible to these groups, though some methods details are dense.
  - Technical soundness: The technical approach is reasonable, but the validation is incomplete. The lack of figures and supplementary data prevents a full assessment. The statistical analysis is not rigorous enough.
  - Readability for nonspecialists: The abstract and introduction are clear, but the results and methods sections are technical and may be challenging for nonspecialists. The manuscript would benefit from a more accessible summary of the key findings.

- **Recommendation posture** Supportive if technical concerns are resolved. The manuscript addresses an important problem and presents a potentially useful tool, but the current evidence is insufficient to fully support the claims. The authors must provide the missing figures and data, strengthen the statistical analysis, and provide a more thorough validation of TorX and the benchmark before the case is established.