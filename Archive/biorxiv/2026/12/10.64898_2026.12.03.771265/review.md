## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no methods, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors propose a zero-parameter biophysical model (0p) based on local Cα-only backbone geometry with Smith–Waterman alignment, and claim it outperforms Foldseek's 3Di in remote fold retrieval and exact residue alignment, with faster prefiltering at comparable search speed, and improved performance on divergent CRISPR–Cas nucleases.
- **Visible evidence base** Abstract text only; no quantitative data, benchmark definitions, or methodological details beyond those stated in the abstract
- **Missing materials affecting confidence** Full manuscript, methods section, benchmark datasets, alignment accuracy definitions, runtime measurements, statistical analyses, and any figures or tables

## Reviewer
- **Overall assessment** The abstract presents an intriguing and potentially valuable claim: that a training-free, zero-parameter model can outperform a learned structural alignment tool on specific benchmarks. The idea is conceptually appealing and aligns with a broader interest in interpretable, resource-efficient alternatives to deep learning. However, the evidence provided in the abstract is insufficient to evaluate the robustness, generality, or statistical significance of the claimed advantages. Key methodological details, benchmark construction, and performance metrics are absent, making it impossible to assess whether the claims are well-supported or whether they reflect a narrow set of favorable conditions.
- **Who would be interested in the results, and why** Computational biologists, structural bioinformaticians, and researchers working on protein structure search, remote homology detection, and functional annotation. The work could also interest those developing interpretable alternatives to deep learning in structural biology, and CRISPR researchers seeking improved tools for identifying distant Cas homologs.
- **Major strengths** The proposed model is conceptually simple, training-free, and interpretable, which contrasts favorably with the opacity of learned embeddings. The claim of faster prefiltering at comparable search speed, if substantiated, would have practical value for large-scale database searches. The application to CRISPR–Cas nucleases is a concrete and biologically meaningful test case.
- **Major Concerns** The abstract lacks sufficient detail to verify the central claims. Benchmark definitions, dataset composition, alignment accuracy metrics, and statistical significance are not described. The comparison to Foldseek appears selective, and it is unclear whether the reported improvements are consistent across diverse protein families or specific to the chosen test cases. The claim of "comparable search speed" is vague without runtime measurements or hardware specifications.
- **Minor Comments** The abstract would benefit from clarifying the exact definition of "remote fold retrieval" and "exact residue alignment." The term "zero-parameter" should be explicitly distinguished from "no hyperparameters" in the alignment step. The choice of Smith–Waterman as the alignment method, while standard, may introduce computational overhead that is not fully captured by the "comparable search speed" claim.
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3, R1-M4
- **Assessment against Nature-style criteria**  
  - Originality: High. A zero-parameter biophysical model outperforming learned tools is a novel and counterintuitive claim.  
  - Scientific importance: Potentially high if the results are robust, as it could challenge the prevailing reliance on deep learning for structural search.  
  - Interdisciplinary readership: Moderate. The work is primarily of interest to structural bioinformatics and computational biology communities, with some appeal to CRISPR biology.  
  - Technical soundness: Not assessable from the abstract alone. The absence of methodological detail and statistical analysis prevents evaluation.  
  - Readability for nonspecialists: The abstract is accessible, but the lack of context on benchmark difficulty and baseline performance limits comprehension for a general audience.
- **Recommendation posture** Currently not established from the provided evidence. The claims are intriguing but require full methodological transparency, rigorous benchmarking, and statistical validation before they can be considered credible.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "0p outperforms Foldseek's 3Di in remote fold retrieval and exact residue alignment"
- **Evidence pointer** Abstract; location not provided
- **Concern** The abstract reports performance improvements without defining the benchmark datasets, the number of query-target pairs, the criteria for "remote fold retrieval," or the metric for "exact residue alignment." No statistical significance tests or confidence intervals are provided.
- **Why it matters** Without a clear and reproducible benchmark definition, the reported improvements cannot be independently verified or compared to existing literature. The absence of statistical analysis raises the possibility that the differences are within noise or driven by a small number of favorable cases.
- **Resolution test** Provide a detailed description of benchmark datasets, including sequence identity ranges, fold classifications, and database sizes. Report performance with confidence intervals or significance tests, and include a full comparison against multiple baselines beyond Foldseek.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological transparency
- **Claim pointer** "a simple, training-free, zero-parameter biophysical model (0p), built directly from local Cα-only backbone geometry"
- **Evidence pointer** Abstract; location not provided
- **Concern** The abstract does not describe how the biophysical model is constructed, what geometric features are used, how the Smith–Waterman scoring scheme is derived, or whether any parameters (e.g., gap penalties) are tuned. The term "zero-parameter" is ambiguous if alignment parameters are optimized.
- **Why it matters** Reproducibility is a core requirement for computational claims. If the model involves implicit parameter choices or dataset-specific tuning, the "zero-parameter" claim is misleading and the generalizability of the results is questionable.
- **Resolution test** Provide a complete algorithmic description, including all scoring functions, gap penalties, and any normalization steps. Clarify whether any parameters are optimized on the test sets or held-out data.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Performance claim validity
- **Claim pointer** "prefiltering faster at comparable search speed"
- **Evidence pointer** Abstract; location not provided
- **Concern** The abstract claims faster prefiltering and comparable search speed without reporting runtime measurements, hardware specifications, database sizes, or the fraction of the database that is prefiltered. The computational complexity of Smith–Waterman on full-length structures is not addressed.
- **Why it matters** Search speed is a critical practical consideration for large-scale databases. Without quantitative runtime data, the claim of "comparable search speed" is unverifiable and may not hold under realistic conditions.
- **Resolution test** Report wall-clock times for both 0p and Foldseek on identical hardware and databases, including prefiltering and alignment stages separately. Specify database size and query set.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Generalizability
- **Claim pointer** "0p extends unchanged to multi-domain proteins and complexes"
- **Evidence pointer** Abstract; location not provided
- **Concern** The abstract states that 0p extends to multi-domain proteins and complexes but provides no results or methodological details for these cases. The CRISPR–Cas example is limited to a single protein family, and it is unclear whether the performance advantage holds across diverse structural contexts.
- **Why it matters** The claim of generalizability is central to the paper's broader significance. If the model only works well on specific domain architectures or complex types, the practical utility is substantially reduced.
- **Resolution test** Provide benchmark results on multi-domain proteins and protein complexes, with clear definitions of the test sets and comparison to Foldseek on the same data.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Terminology
- **Evidence pointer** Abstract; location not provided
- **Issue** The term "zero-parameter" is used without clarifying whether it refers to the structural model only or also to the alignment step, which typically involves gap penalties.
- **Required correction** Define "zero-parameter" explicitly and state whether any alignment parameters are fixed or tuned.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Metric definition
- **Affected element** "exact residue alignment"
- **Evidence pointer** Abstract; location not provided
- **Issue** The metric for "exact residue alignment" is not defined. It is unclear whether this refers to the fraction of correctly aligned residues, the number of aligned positions, or a structural equivalence measure.
- **Required correction** Provide a precise definition of the alignment accuracy metric and how it is computed.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Context
- **Affected element** Baseline comparison
- **Evidence pointer** Abstract; location not provided
- **Issue** The comparison is limited to Foldseek. It is unclear how 0p compares to other established tools, such as TM-align, DALI, or deep learning-based embedders.
- **Required correction** Include comparisons to at least one additional structural alignment or search method to contextualize the performance claims.

## Risk / unsupported claims
- The claim that 0p "outperforms Foldseek's 3Di" is unsupported without benchmark details and statistical analysis.
- The claim of "faster prefiltering at comparable search speed" is unsupported without runtime measurements.
- The claim that 0p "extends unchanged to multi-domain proteins and complexes" is unsupported without results for these cases.
- The claim of "improves exact RuvC/HNH active-site alignment accuracy" is unsupported without a definition of the accuracy metric and the number of test cases.
- The overall assertion that 0p offers "an accurate, fast, and interpretable foundation" is not assessable from the abstract alone.