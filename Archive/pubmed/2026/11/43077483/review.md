## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no methods, figures, tables, or supplementary material were provided
- **Shared manuscript claim summary** The authors introduce TREAD, a supervised framework using protein language model embeddings for residue-level repeat annotation, and claim it matches or outperforms HMMER on RepeatsDB and Pfam benchmarks, shows robustness to thresholding, generalizes to independent test sets, and enables a census of beta-propeller proteins in the AlphaFold Database and representative proteomes.
- **Visible evidence base** Abstract text only; no quantitative results, benchmark details, or methodological descriptions are available
- **Missing materials affecting confidence** Full manuscript, methods section, benchmark definitions, performance metrics, statistical analyses, model architecture details, training data descriptions, and all figures and tables

## Reviewer
- **Overall assessment** The abstract presents a conceptually appealing approach that addresses a genuine limitation in repeat detection, namely the reliance on explicit profiles that may fail under high sequence divergence. The use of protein language model embeddings for supervised repeat annotation is timely and potentially impactful. However, the abstract alone provides insufficient evidence to evaluate the technical soundness of the method, the validity of the benchmark comparisons, or the robustness of the biological findings. The claims are plausible but currently not verifiable from the supplied material.
- **Who would be interested in the results, and why** Computational biologists and bioinformaticians working on protein repeat detection, protein structure prediction, and functional annotation would be the primary audience. Researchers studying repeat-containing protein families, particularly beta-propellers, would also find the census results valuable. The methodological framework may interest those developing supervised approaches for other sequence annotation tasks using protein language models.
- **Major strengths** The problem addressed is well-recognized and important. The proposed shift from profile-based to embedding-based supervised annotation is a logical and potentially powerful evolution. The application to a large-scale beta-propeller census demonstrates practical utility and broadens the impact beyond method development. The claim of robustness to thresholding and better generalization to remote families addresses key practical concerns in repeat annotation.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
  - R1-M4
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3, R1-M4
- **Assessment against Nature-style criteria** Originality is high, as the supervised embedding-based approach represents a clear conceptual departure from profile-based methods. Scientific importance is potentially substantial given the prevalence of repeat proteins and the limitations of current tools. Interdisciplinary readership is plausible, spanning computational biology, structural biology, and evolutionary genomics. Technical soundness cannot be assessed from the abstract alone, as no methodological details or quantitative results are provided. Readability for nonspecialists is adequate, with clear motivation and plain-language descriptions, though some terms such as "residue-level annotation" and "transfer learning" may require elaboration for a broader audience.
- **Recommendation posture** Currently not established from the provided evidence. The abstract is promising, but the absence of any quantitative data, methodological detail, or validation information prevents a supportive recommendation. A full manuscript with detailed benchmarks, statistical analyses, and method descriptions would be required to assess whether the claims hold.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "TREAD consistently matches or outperforms the widely used profile-based tool HMMER, particularly in low-data and high-divergence settings."
- **Evidence pointer** Abstract only; no benchmark results, metrics, or statistical tests provided
- **Concern** The central performance claim is presented without any quantitative support. No metrics such as sensitivity, specificity, precision, recall, or F1 scores are reported. The comparison to HMMER is stated as "consistent" but no effect sizes, confidence intervals, or significance tests are mentioned.
- **Why it matters** The claim of superiority or equivalence to an established tool is the core scientific contribution. Without quantitative evidence, the reader cannot judge whether the difference is meaningful, marginal, or possibly unfavorable in specific settings. The phrase "particularly in low-data and high-divergence settings" implies a nuanced result that requires detailed breakdowns to evaluate.
- **Resolution test** Provide benchmark tables with performance metrics for TREAD and HMMER across all tested datasets, including per-family or per-dataset breakdowns, with appropriate statistical tests (e.g., paired tests, confidence intervals) to support the claimed consistency.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "The model exhibits robustness to score thresholding and demonstrates better generalization to independent test sets, including those containing remotely related families."
- **Evidence pointer** Abstract only; no threshold analysis or generalization experiments described
- **Concern** Robustness to thresholding and generalization to independent test sets are critical practical properties, but no details are given on how these were assessed. What thresholds were tested, what constitutes "robust," and how were independent test sets constructed to avoid leakage from training data?
- **Why it matters** Repeat annotation tools are used in high-throughput pipelines where threshold selection is often arbitrary. A claim of robustness is only meaningful if the range of thresholds and the performance variation across that range are quantified. Similarly, generalization claims require clear descriptions of training and test set separation to rule out trivial overlap.
- **Resolution test** Include a threshold sweep analysis showing performance stability across a defined range, and describe the construction of independent test sets, including sequence identity cutoffs used to prevent training-test contamination.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Reproducibility
- **Claim pointer** "TREAD learns repeat-specific features implicitly" and "operates directly on embeddings from protein language models."
- **Evidence pointer** Abstract only; no model architecture, training procedure, or embedding details provided
- **Concern** The methodological description is insufficient to understand or reproduce the approach. Which protein language model was used, what architecture was employed for the supervised head, how were training labels derived, and what was the training data composition? None of these essential details are present.
- **Why it matters** Reproducibility is a fundamental requirement for computational methods. Without architectural and training details, the method cannot be reimplemented, compared fairly, or extended by other researchers. The novelty claim depends on the specific design choices, which are currently opaque.
- **Resolution test** Provide a complete methods section describing the model architecture, embedding source, training data, label construction, hyperparameters, and code availability.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Scientific importance
- **Claim pointer** "We applied it to survey beta-propeller proteins across the AlphaFold Database and representative proteomes to generate a comprehensive census of this fold. This analysis highlights extensive propeller diversity, identifies lineage-specific expansion patterns across the tree of life, and suggests previously unrecognized relationships between propellers and other repeat folds."
- **Evidence pointer** Abstract only; no census results, diversity metrics, or phylogenetic analyses provided
- **Concern** The biological application is presented as a major outcome, but no results are shown. The claims of "extensive diversity," "lineage-specific expansion patterns," and "previously unrecognized relationships" are entirely unsupported. No numbers, examples, or comparisons to existing knowledge are given.
- **Why it matters** The census is positioned as demonstrating practical utility, but without results, the reader cannot assess whether the findings are novel, correct, or even interesting. The claim of "previously unrecognized relationships" is particularly strong and requires explicit evidence of novelty relative to existing literature.
- **Resolution test** Present census statistics, diversity measures, phylogenetic or clustering analyses, and specific examples of novel relationships with supporting evidence and comparison to prior knowledge.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Terminology
- **Evidence pointer** Abstract, first sentence
- **Issue** The phrase "sequence-based detection is often challenging because individual repeat units can diverge substantially in sequence while retaining similar structures" conflates sequence detection with structural similarity. The motivation would be clearer if the structural aspect were explicitly tied to the limitation of sequence-only methods.
- **Required correction** Clarify whether the challenge is purely sequence-based or whether structural information is used as a benchmark for evaluation, and adjust the framing accordingly.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Benchmark description
- **Evidence pointer** Abstract, "complementary benchmarks based on RepeatsDB and Pfam"
- **Issue** The term "complementary" is vague. It is unclear whether these benchmarks test different aspects of repeat annotation, such as different repeat types, different divergence levels, or different annotation granularity.
- **Required correction** Briefly describe what makes the benchmarks complementary, such as the nature of the repeat families included or the annotation tasks required.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Method description
- **Evidence pointer** Abstract, "residue-resolved scoring and flexible repeat segment extraction"
- **Issue** The distinction between "residue-resolved scoring" and standard profile-based scoring is not explained. It is unclear what advantage this provides or how it differs from position-specific scoring in profiles.
- **Required correction** Provide a brief explanation of what residue-resolved scoring means in this context and why it is advantageous over profile-based approaches.

## Risk / unsupported claims
- The claim that TREAD "consistently matches or outperforms" HMMER is unsupported without quantitative benchmark data.
- The claim of "robustness to score thresholding" is unsupported without threshold analysis.
- The claim of "better generalization to independent test sets" is unsupported without test set descriptions and results.
- The claim of "extensive propeller diversity" and "lineage-specific expansion patterns" is unsupported without census results.
- The claim of "previously unrecognized relationships between propellers and other repeat folds" is unsupported and requires explicit evidence of novelty.
- The overall framing of TREAD as a "general motif-centric framework" is plausible but not substantiated beyond the repeat annotation use case.