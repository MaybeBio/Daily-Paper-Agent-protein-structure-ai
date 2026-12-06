## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no full text, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors propose a method termed "Permuted Evolutionary Tuning" (PET) that applies a permutation-based training strategy to protein language models, with the aim of improving performance on variant effect prediction tasks. The abstract asserts that this approach yields gains over existing baselines and that the method is broadly applicable.
- **Visible evidence base** Abstract text only; no quantitative results, benchmark descriptions, model specifications, or comparison details are included
- **Missing materials affecting confidence** Full manuscript, all figures and tables, method details, dataset descriptions, baseline definitions, statistical significance tests, and code availability

## Reviewer

- **Overall assessment** The abstract presents a potentially interesting idea, namely the use of permuted evolutionary sequence contexts during fine-tuning of protein language models for variant effect prediction. However, the abstract as provided contains insufficient technical detail and no quantitative evidence to support the central claims. The concept is plausible and may be of interest to the protein language modeling community, but the current submission cannot be evaluated for correctness, novelty relative to prior permutation-based training schemes, or practical impact without access to the full manuscript and results.
- **Who would be interested in the results, and why** Researchers working on protein language models, computational variant effect prediction, and deep learning approaches to mutational scanning data would be the primary audience. The method, if validated, could offer a lightweight training modification applicable to existing model architectures, which would appeal to practitioners seeking improved performance without architectural changes.
- **Major strengths** The proposed idea is conceptually simple and potentially generalizable across model families. The focus on variant effect prediction addresses a practically important problem in clinical genomics and protein engineering. The framing as a training-time modification rather than a new architecture could lower the barrier for adoption.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** The abstract claims that Permuted Evolutionary Tuning improves protein language modeling for variant effect prediction.
  - **Evidence pointer** Abstract, location not provided
  - **Concern** No quantitative results are presented in the abstract. There are no performance numbers, no benchmark names, no baseline comparisons, and no statistical significance measures. The central claim of improvement is therefore unsupported by any visible evidence.
  - **Why it matters** A claim of improvement in a machine learning method requires empirical demonstration on established benchmarks with appropriate baselines. Without such evidence, the claim is not assessable and the scientific contribution cannot be verified.
  - **Resolution test** Provide in the abstract or full text the specific datasets used, the baselines compared, the metric values obtained, and the statistical significance of the reported improvements.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Methodological clarity
  - **Claim pointer** The abstract introduces "Permuted Evolutionary Tuning" as a novel training strategy.
  - **Evidence pointer** Abstract, location not provided
  - **Concern** The abstract does not describe what is permuted, how the permutation is applied, what the training objective is, or how this differs from existing permutation-based or augmentation-based training methods in protein language modeling. The term "evolutionary tuning" is not defined.
  - **Why it matters** Without a clear description of the method, readers cannot understand what was done, cannot reproduce it, and cannot assess whether the novelty claim is justified relative to prior work on sequence permutation, masked language modeling, or evolutionary score integration.
  - **Resolution test** Provide a precise description of the permutation procedure, the training objective, the model architectures tested, and a comparison with at least one prior permutation-based or augmentation-based method.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** No
  - **Axis** Novelty positioning
  - **Claim pointer** The abstract implies that the proposed approach is a novel contribution to protein language modeling.
  - **Evidence pointer** Abstract, location not provided
  - **Concern** The abstract does not situate the work relative to existing literature on permutation-based training, order-agnostic learning, or evolutionary sequence augmentation. It is unclear whether this is the first such application to variant effect prediction or an incremental extension.
  - **Why it matters** For a Nature-style audience, the novelty and conceptual advance must be clearly articulated. If similar ideas exist in other domains or in prior protein modeling work, the contribution may be incremental rather than transformative.
  - **Resolution test** Add a brief related work discussion in the abstract or full text that explicitly states what is new relative to prior permutation-based and evolutionary augmentation methods.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Reproducibility
  - **Affected element** Method description
  - **Evidence pointer** Abstract, location not provided
  - **Issue** The abstract does not mention whether code, trained models, or data will be made available.
  - **Required correction** State in the abstract or full text the availability of code and data to support reproducibility.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Scope of claims
  - **Affected element** Generalizability statement
  - **Evidence pointer** Abstract, location not provided
  - **Issue** The abstract appears to claim broad applicability of the method, but no evidence is shown for more than one model family or task type.
  - **Required correction** Either restrict the claims to the specific models and tasks tested or provide evidence of generalization across multiple architectures and benchmarks.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Readability
  - **Affected element** Terminology
  - **Evidence pointer** Abstract, location not provided
  - **Issue** The term "Permuted Evolutionary Tuning" is not self-explanatory and is not unpacked in the abstract.
  - **Required correction** Provide a one-sentence explanation of the term in the abstract, for example what is permuted and what "evolutionary" refers to in this context.
- **Technical failings that need to be addressed before the case is established** R1-M1 and R1-M2 are blocking. The absence of any quantitative evidence and the lack of methodological detail prevent the core claims from being evaluated. R1-M3, while not blocking, must be addressed to establish novelty.
- **Assessment against Nature-style criteria** Originality: not assessable from the abstract alone, as the method is not described in sufficient detail to distinguish it from prior work. Scientific importance: potentially high if the method delivers consistent gains on variant effect prediction, but this is not demonstrated. Interdisciplinary readership: the topic bridges machine learning and genomics, which is suitable, but the abstract does not explain the method in terms accessible to a broad audience. Technical soundness: not assessable without results and method details. Readability for nonspecialists: the abstract is brief but uses jargon without definition, which limits accessibility.
- **Recommendation posture** Currently not established from the provided evidence. The idea is plausible and worth considering, but the abstract alone does not provide the quantitative or methodological basis needed to support the claims. A revised submission with full results, clear method description, and explicit novelty positioning would be required for a supportive assessment.

## Risk / unsupported claims

- The claim that Permuted Evolutionary Tuning improves variant effect prediction is unsupported by any visible quantitative evidence.
- The claim of novelty for the proposed training strategy is unverifiable without a description of the method and a comparison to prior work.
- Any implied generalizability of the method across models or tasks is unsupported, as no experimental scope is described.