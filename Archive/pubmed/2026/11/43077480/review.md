## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no methods, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors present CoEVFold, a user-friendly pipeline for identifying and visualizing protein coevolution from multiple sequence alignments, applicable to single proteins, homo- and heteromeric complexes, and protein networks. They report validation against known interactions, benchmark precision for interface contact prediction, agreement with STRING functional associations, and runtime comparisons across coupling calculation methods.
- **Visible evidence base** Abstract text only; no figures, tables, methods section, or supplementary data were supplied
- **Missing materials affecting confidence** Full methods, all figures and tables, benchmark dataset details, statistical analysis, software availability and documentation, and any supplementary results

## Reviewer
- **Overall assessment** The abstract describes a potentially useful software suite for coevolution analysis and visualization, with a reasonable set of validation experiments. However, the evidence presented is insufficient to fully assess the technical soundness, reproducibility, and generalizability of the claims. The reported performance metrics are promising but lack the contextual detail needed to evaluate their significance. The manuscript may be of interest to the protein bioinformatics community, but the current abstract alone does not establish the case for broad applicability or superiority over existing tools.
- **Who would be interested in the results, and why** Computational biologists and bioinformaticians working on protein structure prediction, protein-protein interaction prediction, and coevolution analysis would be the primary audience. Researchers studying specific protein complexes or interaction networks in model organisms such as E. coli, B. subtilis, and S. cerevisiae may also find the tool useful for generating hypotheses about interaction interfaces. The emphasis on user-friendliness and visual representation could appeal to experimental biologists with limited computational expertise.
- **Major strengths** The abstract addresses a genuine gap in accessible tools for coevolution visualization. The pipeline appears to integrate multiple established methods (GREMLIN, CCMpred, plmc) and accepts diverse input types, which enhances flexibility. The validation across multiple model systems and the inclusion of runtime benchmarks provide a practical perspective. The reported precision values and agreement with STRING associations suggest the tool has some predictive utility.
- **Major Concerns** The abstract lacks sufficient methodological detail to evaluate the direct coupling algorithms, the criteria for selecting benchmark complexes, and the statistical treatment of results. The reported precision values are presented without confidence intervals or comparison to baseline methods beyond a single chance expectation. The runtime comparison is limited to one complex and may not generalize. The claim of broad applicability is not fully supported by the evidence described.
- **Minor Comments** The abstract would benefit from clarifying the novelty of the visualization approach relative to existing tools. The relationship between CoEVFold and CoEVMapper is not clearly defined. The choice of benchmark complexes and the rationale for the 18-complex set should be stated. The abstract mentions "protein networks" but the validation appears limited to pairwise interactions and a single network.
- **Technical failings that need to be addressed before the case is established** The abstract does not provide enough information to assess the statistical robustness of the precision and ROC AUC values, the reproducibility of the pipeline across different input types, or the generalizability of the runtime benchmarks. The lack of any error analysis or comparison to state-of-the-art coevolution tools beyond runtime is a notable gap.
- **Assessment against Nature-style criteria** Originality: moderate, as the combination of existing algorithms with a user-friendly visualization pipeline is a useful contribution but not conceptually novel. Scientific importance: moderate, as improved accessibility to coevolution analysis could benefit the field, but the abstract does not demonstrate a major advance in methodology or biological insight. Interdisciplinary readership: limited, as the work is primarily of interest to computational biologists and bioinformaticians. Technical soundness: not fully assessable from the abstract; the reported metrics are plausible but lack supporting detail. Readability for nonspecialists: the abstract is generally clear but uses technical terms without sufficient explanation for a broad audience.

## Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The abstract claims that "the top-ranked inter-protein couplings identified interface contacts with a precision of 0.8 or more in 7 complexes" and that "CoEVMapper rankings agreed with STRING associations for an Escherichia coli cell-wall synthesis network (ROC AUC 0.72-0.74)."
- **Evidence pointer** Abstract text; no figures or tables provided
- **Concern** The precision and ROC AUC values are reported without any measure of uncertainty, such as confidence intervals or standard errors, and without a clear description of how these metrics were computed. The number of complexes achieving precision above 0.8 is stated, but the distribution of precision values across all 18 complexes is not given. Similarly, the ROC AUC range of 0.72-0.74 is presented without details on the number of proteins in the network, the definition of positive and negative pairs, or the statistical significance of the result.
- **Why it matters** Without uncertainty estimates and a clear description of the evaluation protocol, it is impossible to determine whether the reported performance is robust or could be due to chance or favorable dataset selection. This directly affects the credibility of the tool's predictive utility.
- **Resolution test** Provide precision values for all 18 complexes, with confidence intervals or a statistical test comparing to a null model. For the STRING agreement, report the number of protein pairs, the definition of true and false positives, and a permutation test or equivalent to establish significance.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Reproducibility
- **Claim pointer** The abstract states that "the coupling calculation for a ~ 950-residue complex took 114 s with GREMLIN, compared with 116 s for CCMpred and 2,060 s for plmc."
- **Evidence pointer** Abstract text; no methods or hardware specifications provided
- **Concern** The runtime comparison is presented as a single data point without specifying the hardware, software versions, number of sequences in the alignment, or the number of replicates. It is unclear whether this is a single run or an average, and whether the comparison is fair in terms of parameter settings and convergence criteria for each method.
- **Why it matters** Runtime claims are only meaningful if the experimental setup is fully described and if the comparison is conducted under controlled conditions. Without this information, the reported times cannot be reproduced or generalized to other systems.
- **Resolution test** Provide a detailed description of the computational environment, the input alignment characteristics, the parameter settings for each method, and the number of runs. Report mean and standard deviation across multiple runs if applicable.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Generalizability
- **Claim pointer** The abstract claims that "this suite of tools... has broad applicability and provide a useful toolkit to those interested in dissecting protein-protein interactions and networks."
- **Evidence pointer** Abstract text; validation described for specific model systems and a limited set of complexes
- **Concern** The validation is limited to a small number of well-studied prokaryotic and eukaryotic systems, plus phage proteins, and a single network. The claim of broad applicability is not supported by evidence across diverse protein families, evolutionary depths, or interaction types. The performance on the 18 benchmark complexes is variable, with only 7 achieving high precision, which suggests the tool may not perform uniformly well.
- **Why it matters** Overstating generalizability could mislead potential users into applying the tool in contexts where it may not perform adequately. A more cautious claim, or additional validation across a wider range of systems, is needed.
- **Resolution test** Either temper the claim to reflect the demonstrated scope, or add validation on a more diverse set of protein families and interaction types, with a discussion of performance variability.

## Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Terminology
- **Evidence pointer** Abstract text
- **Issue** The relationship between "CoEVFold" and "CoEVMapper" is not defined. It is unclear whether CoEVMapper is a component of the suite, a separate tool, or a visualization module.
- **Required correction** Clarify the relationship between these two names in the abstract, or use a single consistent name for the suite and its components.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Benchmark description
- **Evidence pointer** Abstract text
- **Issue** The abstract mentions "18 heteromeric complexes of known structure" but does not state how these were selected, whether they represent a diverse range of protein families, or whether any were used for parameter tuning.
- **Required correction** Briefly describe the selection criteria for the benchmark set and whether any parameters were optimized on these complexes.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Readability
- **Affected element** Technical terminology
- **Evidence pointer** Abstract text
- **Issue** Terms such as "direct coupling algorithms," "GREMLIN," "CCMpred," and "plmc" are used without explanation, which may limit accessibility for experimental biologists.
- **Required correction** Add a brief explanation of what direct coupling analysis is and what these methods do, or provide a reference in the abstract.

## Risk / unsupported claims
- The claim of "broad applicability" is not supported by the limited validation described.
- The precision and ROC AUC values are presented without uncertainty estimates or statistical significance testing.
- The runtime comparison is a single data point without sufficient experimental context.
- The abstract implies the tool is "user-friendly" but provides no evidence of usability testing or comparison with existing tools in terms of ease of use.
- The claim that the pipeline "detects coevolution between proteins known to interact" is plausible but the abstract does not specify the sensitivity or specificity of this detection beyond the reported precision values.