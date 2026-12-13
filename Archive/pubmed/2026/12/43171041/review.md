## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as stated in the abstract, without access to full methods, figures, tables, or supplementary data
- **Shared manuscript claim summary** The authors evaluate a standardized AutoDock Vina cognate redocking protocol on 20 crystallographic human MAO-B complexes with FAD retained. They report 70% Top-1 success (RMSD ≤ 2 A) under dry-receptor conditions, 100% pose availability within 2 A, a median pose-selection penalty of 0.32 A, weak overall correlation between Vina affinity and RMSD, and complex-specific but not statistically significant systematic effects from including rigid first-shell crystallographic waters.
- **Visible evidence base** Abstract text only. No methods, figures, tables, or supplementary materials were provided.
- **Missing materials affecting confidence** Full methods (docking parameters, grid box definitions, protonation states, scoring function version), per-complex results, RMSD calculation details, water placement criteria, statistical analysis code, and any validation of the 20-complex benchmark set.

## Reviewer
- **Overall assessment** The abstract addresses a relevant and underappreciated distinction in docking validation, namely the separation of pose generation from pose selection. The reported effect sizes and statistical results are plausible and internally consistent. However, the abstract alone does not provide sufficient detail to verify the methodology, assess the quality of the benchmark set, or confirm the robustness of the conclusions. The work is potentially valuable to the computational drug discovery community, but the evidence base as presented is too limited to fully establish the claims.
- **Who would be interested in the results, and why** Computational chemists and structural biologists who use docking in enzyme inhibitor discovery, particularly those working with flavoenzymes or membrane-associated oxidases. The distinction between pose availability and pose selection is broadly relevant to anyone validating docking protocols, and the explicit quantification of a selection penalty provides a useful metric for protocol benchmarking.
- **Major strengths** The study addresses a conceptually important gap in docking validation practice. The use of a controlled crystallographic benchmark with a consistent receptor preparation is appropriate. The introduction of a quantitative pose-selection penalty is a clear and useful contribution. The paired water-sensitivity analysis is a thoughtful design that acknowledges the complexity of hydration effects.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
  - R1-m4
- **Technical failings that need to be addressed before the case is established** The abstract does not provide enough methodological detail to assess whether the docking protocol was standardized appropriately, whether the RMSD calculation was symmetry-aware as claimed, or whether the statistical tests were applied correctly. The identity and structural diversity of the 20 complexes are not described, and the criteria for selecting them are not stated.
- **Assessment against Nature-style criteria** Originality is moderate to high, as the pose-selection penalty concept is a useful framing. Scientific importance is moderate, as the findings are specific to one target and one docking program. Interdisciplinary readership is limited, as the work is primarily of interest to computational chemists. Technical soundness cannot be fully assessed from the abstract alone. Readability for nonspecialists is adequate, though the abstract assumes familiarity with docking terminology and RMSD conventions.
- **Recommendation posture** Supportive if technical concerns are resolved. The core idea is sound and the results are potentially informative, but the abstract alone does not provide sufficient evidence to fully establish the claims. Full methodological transparency and per-complex data are required.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The claim that 14 of 20 complexes achieved Top-1 RMSD ≤ 2 A under the dry-receptor condition, and that all 20 contained at least one pose within 2 A.
- **Evidence pointer** Abstract text, location not provided
- **Concern** The abstract reports success rates but does not describe how the 20 complexes were selected, how the docking protocol was standardized, or how the RMSD was calculated beyond stating it was symmetry-aware. Without these details, the reader cannot assess whether the benchmark is representative, whether the protocol is reproducible, or whether the RMSD calculation is appropriate for MAO-B ligands, which may have internal symmetry or multiple binding modes.
- **Why it matters** The validity of the reported success rates depends entirely on the quality and representativeness of the benchmark set and the correctness of the RMSD calculation. If the complexes were selected to be easy or if the RMSD calculation was not truly symmetry-aware, the reported numbers would be misleading.
- **Resolution test** Provide a full description of the benchmark set selection criteria, the docking protocol parameters, and the RMSD calculation method, including how symmetry was handled. Show per-complex RMSD values and confirm that the 2 A threshold is applied consistently.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Statistical validity
- **Claim pointer** The claim that Vina affinity was only weakly associated with crystallographic RMSD across 319 dry-receptor poses (Spearman rho = 0.209, p = 1.73 x 10(-4)).
- **Evidence pointer** Abstract text, location not provided
- **Concern** The abstract reports a Spearman correlation across 319 poses, but it is not clear whether these poses are independent or clustered by complex. If multiple poses from the same complex are included, the effective sample size is smaller than 319, and the correlation could be inflated by between-complex differences rather than within-complex pose ranking. The p-value is reported to high precision, which suggests a specific statistical test, but the details are not given.
- **Why it matters** The weak correlation between affinity and RMSD is a central finding that supports the pose-selection penalty concept. If the correlation analysis is not statistically valid, the conclusion that score-based prioritization is unreliable would be weakened.
- **Resolution test** Clarify whether the 319 poses are independent or clustered, and if clustered, use a mixed-effects model or cluster-robust standard errors. Report the correlation separately within and between complexes, and provide the full distribution of RMSD and affinity values.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Interpretation of null result
- **Claim pointer** The claim that including rigid first-shell crystallographic waters produced strong complex-specific effects but no statistically significant systematic improvement, with Top-1 success decreasing to 60% and median Top-1 RMSD increasing from 1.386 to 1.597 A (Wilcoxon p = 0.2273).
- **Evidence pointer** Abstract text, location not provided
- **Concern** The abstract reports a non-significant paired difference but does not provide the distribution of per-complex changes. A non-significant p-value could reflect a true null effect, but it could also reflect low statistical power with only 20 complexes, or a mixture of large positive and negative effects that cancel out. The phrase "strong complex-specific effects" suggests heterogeneity, but the abstract does not quantify this heterogeneity or explore its causes.
- **Why it matters** The conclusion that water representation has no systematic benefit is only meaningful if the analysis is adequately powered and if the heterogeneity is understood. Without this, the reader cannot distinguish between "no effect" and "effect too variable to detect."
- **Resolution test** Provide per-complex changes in Top-1 RMSD and success status, report the range and distribution of these changes, and consider a stratified analysis by water count or ligand properties. Discuss the statistical power of the Wilcoxon test with 20 pairs.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Definition of pose-selection penalty
- **Evidence pointer** Abstract text, location not provided
- **Issue** The definition of DeltaRMSD_selection = RMSD_Top1 - RMSD_Best is clear, but the abstract does not state whether RMSD_Best is the minimum RMSD among all generated poses or among poses ranked above a certain threshold. This distinction matters for interpretation.
- **Required correction** Clarify the definition of RMSD_Best, including whether it is the global minimum across all poses and how many poses were generated per complex.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Docking protocol description
- **Evidence pointer** Abstract text, location not provided
- **Issue** The abstract states a "standardized AutoDock Vina protocol" but does not specify the Vina version, exhaustiveness, number of poses generated, or grid box dimensions. These parameters are critical for reproducibility.
- **Required correction** Provide the full protocol in the methods section, including software version, search parameters, and receptor and ligand preparation steps.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Generalizability
- **Affected element** Benchmark scope
- **Evidence pointer** Abstract text, location not provided
- **Issue** The study is limited to one target (MAO-B) and one docking program (AutoDock Vina). The abstract does not discuss how the findings might generalize to other targets or docking tools.
- **Required correction** Add a brief statement in the discussion about the generalizability of the pose-selection penalty concept and the limitations of a single-target benchmark.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Reporting
- **Affected element** Statistical details
- **Evidence pointer** Abstract text, location not provided
- **Issue** The p-value for the Spearman correlation is reported as 1.73 x 10(-4), which implies a specific test, but the abstract does not state whether this is a two-sided test or whether multiple testing corrections were applied.
- **Required correction** State the test type and whether any corrections for multiple comparisons were applied.

## Risk / unsupported claims
- The claim that the pose-selection penalty has a median value of 0.32 A is reported without a measure of dispersion or the distribution across complexes, making it difficult to assess the severity of the "pronounced failures" in specific complexes.
- The claim that water inclusion produced "strong complex-specific effects" is not supported by quantitative evidence in the abstract, as no effect sizes or per-complex values are provided.
- The overall conclusion that "near-native pose availability, score-based prioritization, and local hydration representation can diverge substantially" is a reasonable interpretation of the reported results, but the abstract does not provide enough data to fully evaluate the magnitude or consistency of this divergence.
- The representativeness of the 20-complex benchmark set cannot be assessed, as the selection criteria and structural diversity of the complexes are not described.