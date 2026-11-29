## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no full text, figures, tables, or supplementary materials were provided for review
- **Shared manuscript claim summary** The authors propose ARCADE, a machine learning framework that uses activation engineering on pretrained genomic language models to enable controllable multi-objective codon design. The method derives semantic steering vectors in activation space to modulate continuous biological properties, including Codon Adaptation Index, minimum free energy, and GC content, individually or in combination, without retraining model parameters.
- **Visible evidence base** Abstract text only; no quantitative results, benchmark comparisons, or methodological details are available
- **Missing materials affecting confidence** Full manuscript, all figures and tables, supplementary data, benchmark definitions, baseline comparisons, hyperparameter settings, and code repository contents were not accessible for verification

## Reviewer
- **Overall assessment** The abstract presents a conceptually interesting extension of activation engineering, a technique developed for discrete attribute control in language models, to continuous biological metrics in codon design. The motivation is clear and addresses a genuine gap in existing codon optimization tools. However, the abstract provides no quantitative evidence, no comparison to existing methods, and no details on how steering vectors are derived or validated. The core claims of robust single- and multi-objective steering cannot be assessed from the supplied material. The work may be of interest to the computational biology and synthetic biology communities, but the current evidence base is insufficient to establish the case.
- **Who would be interested in the results, and why** Researchers in computational codon optimization, synthetic biology, and gene design would be interested, as the method promises explicit control over multiple sequence properties simultaneously. Additionally, the machine learning community working on controllable generation and activation engineering may find the extension to continuous biological metrics of methodological interest.
- **Major strengths** The conceptual framing is clear and addresses a real limitation of existing codon design tools. The extension of activation engineering from discrete to continuous attributes is a novel and potentially impactful idea. The promise of multi-objective control without retraining is practically attractive.
- **Major Concerns** The abstract lacks any quantitative results, baseline comparisons, or validation metrics. The method description is too high-level to assess technical soundness. The claim of "robust" steering is unsupported without error bars or statistical tests. The generalizability to diverse gene sequences and organisms is not addressed.
- **Minor Comments** The abstract would benefit from stating the number of models tested, the range of steering strengths evaluated, and the biological relevance of the chosen properties. The relationship between steering vector magnitude and property change is not described. The availability statement is clear and appropriate.
- **Technical failings that need to be addressed before the case is established** No quantitative evidence is provided for any of the central claims. The method's performance relative to existing codon optimization tools is not stated. The biological validity of the steered sequences is not demonstrated.
- **Assessment against Nature-style criteria** Originality: the idea of applying activation engineering to continuous biological metrics appears novel. Scientific importance: potentially high for synthetic biology, but not established without evidence. Interdisciplinary readership: the abstract is accessible to computational biologists but may be opaque to experimental biologists without more context. Technical soundness: cannot be evaluated from the abstract alone. Readability for nonspecialists: the abstract is reasonably clear but uses jargon without definition.

## Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "Comprehensive evaluations demonstrate that ARCADE supports robust single- and multi-objective steering, enabling simultaneous modulation of multiple properties without retraining model parameters."
- **Evidence pointer** Abstract only; no figures, tables, or quantitative results provided
- **Concern** The central claim of robust performance is made without any supporting data. No metrics, error bars, statistical tests, or comparisons to existing methods are presented.
- **Why it matters** Without quantitative evidence, the reader cannot judge whether the method works, how well it works, or whether it outperforms existing codon design tools. The claim of "robust" is unfalsifiable from the abstract.
- **Resolution test** Provide quantitative results in the full manuscript, including performance metrics for single- and multi-objective steering, comparison to at least one existing codon optimization method, and statistical significance testing.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "By deriving biologically meaningful semantic steering vectors in the model's activation space, ARCADE enables direct control over properties such as Codon Adaptation Index, minimum free energy, GC content, as well as their combinations."
- **Evidence pointer** Abstract only; methodological details not provided
- **Concern** The method for deriving steering vectors is described only at a conceptual level. No details are given on how the vectors are computed, how the direction and magnitude are calibrated, or how the method handles trade-offs between conflicting objectives.
- **Why it matters** The technical feasibility of the approach depends entirely on these details. Without them, the method cannot be reproduced or evaluated for correctness.
- **Resolution test** Provide a detailed methods section describing the steering vector derivation, calibration procedure, and handling of multi-objective trade-offs, with supporting figures.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Biological validity
- **Claim pointer** "ARCADE leverages pretrained genomic language models and extends activation engineering from discrete attribute control to continuous-valued biological metrics."
- **Evidence pointer** Abstract only; no biological validation described
- **Concern** The abstract does not demonstrate that the steered sequences are biologically functional or that the controlled properties translate to meaningful biological outcomes. Codon optimization affects translation efficiency, but no experimental or computational validation of protein expression is mentioned.
- **Why it matters** For a codon design tool, biological relevance is paramount. Controlling a metric in silico does not guarantee functional utility in vivo.
- **Resolution test** Include validation experiments or computational benchmarks showing that steered sequences maintain biological functionality, such as predicted translation efficiency or experimental expression data.

## Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract terminology
- **Evidence pointer** Abstract, "MOTIVATION" section
- **Issue** The term "activation engineering" is used without definition or citation, which may confuse readers unfamiliar with the concept.
- **Required correction** Provide a brief definition or citation for activation engineering in the abstract or introduction.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Scope
- **Affected element** Generalizability
- **Evidence pointer** Abstract, "RESULTS" section
- **Issue** The abstract does not specify the range of organisms, gene types, or sequence lengths for which the method is applicable.
- **Required correction** State the scope of evaluation, including the diversity of sequences tested and any limitations on applicability.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Availability statement
- **Evidence pointer** Abstract, "AVAILABILITY" section
- **Issue** The code repository and Zenodo archive are mentioned, but no version or access date is provided.
- **Required correction** Include a version identifier or access date for the code and archived data.

## Risk / unsupported claims
- The claim of "robust" single- and multi-objective steering is unsupported by any quantitative data in the abstract.
- The claim that steering vectors are "biologically meaningful" is not substantiated with biological validation.
- The generalizability of the method across organisms and sequence types is not addressed.
- The performance of ARCADE relative to existing codon design methods is not stated.
- The computational cost and scalability of the method are not mentioned.
- The abstract does not specify the number of genomic language models tested or the criteria for model selection.