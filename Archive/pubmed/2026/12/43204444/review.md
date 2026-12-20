## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no full text, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors propose that pretraining protein language models on domain segments rather than full-length sequences improves representation quality for remote-homology detection, contact prediction, and zero-shot molecular function prediction. They introduce TEDlm (masked-language pretraining on domains) and TEDlm3D (adding a Calpha distance-guided contact loss from AlphaFold models), reporting performance gains over ESM2 and Foldseek on specific benchmarks.
- **Visible evidence base** Abstract text only; specific numerical results cited for CATH S40 remote-homology detection (AUROC1 values for TEDlm, TEDlm3D, ESM2, Foldseek), attention-map and categorical Jacobian probe statements, and a claim of improved zero-shot function prediction over ESM2
- **Missing materials affecting confidence** Full manuscript, all figures and tables, benchmark definitions, model architecture details, training data composition, hyperparameters, statistical significance tests, and supplementary information

## Reviewer
- **Overall assessment** The abstract presents a potentially interesting idea, namely domain-centric pretraining for protein language models, with results that appear competitive against larger models. However, the evidence base is too limited to assess the validity of the core claims. Key metrics are reported without context on variance, statistical significance, or benchmark protocol details. The claim that TEDlm3D exceeds Foldseek using sequence alone is notable but requires careful scrutiny of the comparison setup. The mechanistic probes (attention maps, Jacobians) are mentioned but not described in sufficient detail to evaluate their rigor. Overall, the work is promising but not yet established from the supplied material.
- **Who would be interested in the results, and why** Computational biologists and bioinformaticians working on protein structure and function prediction, particularly those developing or applying protein language models. The results could also interest researchers studying domain-level evolutionary relationships and those seeking more parameter-efficient alternatives to large-scale models like ESM2.
- **Major strengths** The core idea of domain-centric pretraining is conceptually well motivated, as domains are indeed the functional and evolutionary units of proteins. The reported performance of a 650M parameter model exceeding a 3B model on remote-homology detection is striking and, if reproducible, would be of practical value. The inclusion of a 3D-aware variant (TEDlm3D) and the use of multiple evaluation angles (homology, contact, function) suggest a comprehensive study design.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
  - R1-M4
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1 (benchmark protocol and statistical rigor), R1-M2 (comparison fairness with Foldseek), R1-M3 (mechanistic probe validity), R1-M4 (function prediction evidence)
- **Assessment against Nature-style criteria** Originality is moderate to high, as domain-centric pretraining is a relatively underexplored direction compared to full-sequence pretraining. Scientific importance is potentially high if the results hold, given the practical implications for compact models. Interdisciplinary readership is plausible, spanning machine learning and structural biology. Technical soundness cannot be fully assessed from the abstract alone, but the reported metrics raise questions about protocol and significance. Readability for nonspecialists is adequate, though the abstract assumes familiarity with protein language model benchmarks and metrics like AUROC1.
- **Recommendation posture** Currently not established from the provided evidence. The abstract is intriguing, but the lack of methodological detail and statistical context prevents a supportive recommendation. A full review of the manuscript would be needed to determine whether the technical concerns are resolvable.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The abstract claims that TEDlm reaches AUROC1 0.28 on CATH S40 remote-homology detection, exceeding ESM2 3B, and that TEDlm3D reaches 0.50 at the final layer and 0.61 after cross-validated layer selection, exceeding Foldseek (0.52).
- **Evidence pointer** Abstract, Results section (location not provided)
- **Concern** The abstract reports single-point AUROC1 values without any indication of variance, number of runs, or statistical significance testing. It is unclear whether the reported differences between models are meaningful or within noise. Additionally, the metric AUROC1 is not standard in the field, and its definition and interpretation are not provided.
- **Why it matters** Without statistical rigor, the central performance claims cannot be trusted. A difference of 0.09 between TEDlm3D and Foldseek could be substantial or negligible depending on the benchmark's difficulty and variance. The use of a nonstandard metric further complicates external validation.
- **Resolution test** Provide confidence intervals or standard deviations for all reported metrics, specify the number of independent runs, and perform appropriate statistical tests (e.g., paired bootstrap or Wilcoxon) for model comparisons. Define AUROC1 clearly and justify its use over standard AUROC or other metrics.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The abstract claims that TEDlm3D exceeds Foldseek (0.61 vs 0.52) using sequence alone on CATH S40 remote-homology detection.
- **Evidence pointer** Abstract, Results section (location not provided)
- **Concern** Foldseek is a structural search tool that typically uses predicted or experimental structures, not sequence alone. The claim that TEDlm3D exceeds Foldseek "using sequence alone" is ambiguous. It is unclear whether Foldseek was run in a sequence-only mode, which would be unusual, or whether the comparison is apples-to-oranges. The abstract does not specify the input type for Foldseek or the exact protocol.
- **Why it matters** If the comparison is not fair, the headline result is misleading. The claim of exceeding a structural search tool with sequence-only input is surprising and requires explicit clarification of the Foldseek setup.
- **Resolution test** Specify the exact input and mode used for Foldseek (e.g., sequence search vs. structure search). If Foldseek was used in a nonstandard way, justify this choice. Provide a detailed comparison protocol in the methods.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Technical soundness
- **Claim pointer** The abstract claims that attention-map and categorical Jacobian probes confirm that contacts are encoded in the representations themselves.
- **Evidence pointer** Abstract, Results section (location not provided)
- **Concern** The abstract mentions these probes but provides no details on how they were implemented, what thresholds were used, or how "confirmation" was established. Without specifics, it is impossible to assess whether the probes are rigorous or whether the conclusions are overinterpreted.
- **Why it matters** The mechanistic claim that contacts are encoded in representations is a key part of the paper's contribution. If the probes are not well designed, the claim may be unsupported.
- **Resolution test** Describe the probe methodology in detail, including how attention maps were aggregated and how Jacobians were computed. Provide quantitative results (e.g., correlation with ground-truth contacts) and compare against appropriate baselines.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Technical soundness
- **Claim pointer** The abstract claims that TEDlm improves zero-shot molecular function prediction over ESM2.
- **Evidence pointer** Abstract, Results section (location not provided)
- **Concern** No details are given on the function prediction benchmark, the evaluation metric, or the magnitude of improvement. The claim is too vague to evaluate.
- **Why it matters** Function prediction is a broad and challenging task. Without specifics, the claim could be based on a narrow or unrepresentative benchmark.
- **Resolution test** Specify the benchmark (e.g., Gene Ontology terms, EC numbers), the metric (e.g., Fmax, AUPR), and the exact improvement over ESM2. Provide statistical significance.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Readability
- **Affected element** Abstract, Results section
- **Evidence pointer** Abstract (location not provided)
- **Issue** The abstract uses the term "AUROC1" without defining it. This is not a standard metric in the field and may confuse readers.
- **Required correction** Define AUROC1 in the abstract or use a standard metric like AUROC or F1.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Availability section
- **Evidence pointer** Abstract, Availability section
- **Issue** The abstract states that code and weights are available, but it does not specify the exact versions of dependencies or the hardware requirements for running the models.
- **Required correction** Provide a detailed environment specification in the full manuscript or supplementary materials.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract, Results section
- **Evidence pointer** Abstract (location not provided)
- **Issue** The phrase "cross-validated layer selection" is ambiguous. It is unclear how the layer was selected and whether this introduces selection bias.
- **Required correction** Clarify the layer selection procedure and whether it was performed on a held-out set to avoid overfitting.

## Risk / unsupported claims
- The claim that TEDlm3D exceeds Foldseek using sequence alone is unsupported without a clear description of the Foldseek protocol.
- The claim that attention-map and Jacobian probes confirm contact encoding is unsupported without methodological details.
- The claim of improved zero-shot function prediction over ESM2 is unsupported without benchmark specifics.
- The reported AUROC1 values are unsupported without variance or significance testing.
- The general claim that "domain-centric pretraining as a route to compact protein language models" is a reasonable hypothesis but is not fully established from the abstract alone.