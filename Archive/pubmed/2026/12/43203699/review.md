## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no access to full manuscript, figures, tables, or supplementary materials
- **Shared manuscript claim summary** The authors argue that reported high accuracy in machine learning models for predicting enzyme turnover number (kcat) changes upon mutation is largely an artifact of systematic dataset biases, specifically narrow activity ranges within enzyme variant groups and shared directionality of mutation effects. They propose a bias-aware pairwise fold-change framework that isolates mutation-specific signal and demonstrate that a proof-of-principle implementation explains about one-third of variance under leakage-controlled conditions, outperforming existing models.
- **Visible evidence base** Abstract text only; no quantitative results, dataset descriptions, model architectures, or benchmark details are provided
- **Missing materials affecting confidence** Full manuscript, all figures and tables, dataset construction details, baseline definitions, model implementation specifics, statistical methods, and any supplementary information

## Reviewer
- **Overall assessment** The abstract presents a timely and potentially important critique of existing machine learning approaches for enzyme engineering, with a plausible mechanism for inflated performance metrics. The proposed bias-aware framework is conceptually sound and addresses a real methodological gap. However, the abstract alone provides insufficient evidence to evaluate the strength of the claims. Key quantitative results, benchmark comparisons, and dataset characteristics are not described, making it impossible to assess whether the proof-of-principle implementation genuinely outperforms existing models or whether the proposed framework is broadly applicable. The work is likely of interest to the protein engineering and machine learning communities, but the case is not established from the supplied material.
- **Who would be interested in the results, and why** Computational protein engineers, machine learning researchers working on biological sequence-function prediction, and experimental enzymologists who rely on predictive models for variant prioritization. The critique of evaluation practices and the proposed leakage-controlled benchmark would be of particular interest to those developing or applying kcat prediction tools, as it challenges the validity of existing performance claims and offers a more rigorous evaluation standard.
- **Major strengths** The abstract identifies a specific and plausible source of bias in existing evaluations, namely the confounding of mutation-specific effects with group-level statistical regularities. The proposed pairwise fold-change reformulation is a conceptually clean solution that directly targets the identified bias. The claim that simple baselines match or exceed existing model performance is a strong and falsifiable statement that, if supported, would have significant field-wide implications.
- **Major Concerns** The abstract provides no quantitative evidence for the central claims. The performance of the proposed framework is described only as "approximately one-third of the variance," with no comparison to baselines or existing models in terms of specific metrics. The nature of the "leakage-controlled benchmarks" is not specified, and it is unclear whether the proposed framework is evaluated on the same datasets as the existing models it claims to outperform. The generalizability of the framework beyond the proof-of-principle implementation is asserted but not supported.
- **Minor Comments** The abstract would benefit from a clearer statement of the dataset size and composition used in the proof-of-principle. The phrase "systematic reporting patterns" is vague and could be more precisely defined. The relationship between the pairwise fold-change task and practical protein engineering scenarios, where absolute kcat values are often needed, is not discussed.
- **Technical failings that need to be addressed before the case is established** The absence of any quantitative results in the abstract is a critical failing. Specific performance numbers, benchmark descriptions, and statistical significance tests are required to support the claims of outperformance and variance explanation. Without these, the central assertions are unverifiable.
- **Assessment against Nature-style criteria** Originality: The critique of evaluation bias in kcat prediction is a novel and valuable contribution, though the general concept of leakage in machine learning benchmarks is well established. Scientific importance: The work has the potential to reshape how mutation effect prediction models are evaluated, which is significant for the field. Interdisciplinary readership: The topic bridges machine learning and biochemistry, and the abstract is written in a way that is accessible to both communities. Technical soundness: The proposed framework is conceptually sound, but the lack of evidence prevents assessment of its implementation. Readability for nonspecialists: The abstract is clear and well-structured, though some terms such as "leakage-controlled benchmarks" may require elaboration for a broader audience.
- **Recommendation posture** Currently not established from the provided evidence. The conceptual contribution is promising, but the abstract does not provide sufficient quantitative support to assess the validity of the claims. A full manuscript with detailed results would be required to evaluate the case.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The authors claim that "a proof-of-principle implementation explains approximately one-third of the variance under these conditions and outperforms existing models on leakage-controlled benchmarks."
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract provides no quantitative details to support this claim. No specific variance explained values, no benchmark names, no comparison metrics, and no statistical significance tests are reported. The phrase "approximately one-third" is imprecise, and the nature of the "leakage-controlled benchmarks" is undefined.
- **Why it matters** This is the central positive result of the paper. Without specific numbers and benchmark descriptions, the reader cannot assess whether the proposed framework genuinely outperforms existing models or whether the improvement is marginal or context-dependent. The claim of outperformance is the key justification for the framework's utility.
- **Resolution test** Provide exact variance explained values with confidence intervals, describe the benchmarks used, report performance of all compared models on identical datasets, and include statistical tests demonstrating the significance of the improvement.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Claim validity
- **Claim pointer** The authors claim that "much of the reported accuracy in mutant [Formula: see text] prediction arises from two pervasive biases: variants of the same enzyme occupy a narrow activity range, and mutations within a group often share a common direction of change."
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract asserts that these biases are "pervasive" and account for "much" of the reported accuracy, but no evidence is presented to quantify the contribution of these biases to existing model performance. The claim that "simple baselines that exploit these biases match or exceed the performance of existing models" is stated without any supporting data.
- **Why it matters** This is the foundational critique of the paper. If the bias contribution is not rigorously quantified, the motivation for the proposed framework is weakened. The claim that simple baselines outperform complex models is a strong statement that requires direct comparison on the same datasets.
- **Resolution test** Provide a systematic analysis showing the performance of simple baselines versus existing models on multiple datasets, with clear quantification of how much of the reported accuracy is attributable to the identified biases.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Generalizability
- **Claim pointer** The authors claim that "this work establishes a general strategy for evaluating and modeling mutation effects in biochemical datasets, with implications for protein engineering and related fields."
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract describes a single proof-of-principle implementation and does not provide evidence that the framework generalizes beyond the specific dataset or enzyme class used. The claim of a "general strategy" is an extrapolation from limited evidence.
- **Why it matters** The broader impact of the work depends on its applicability to diverse biochemical datasets. Without demonstration on multiple enzyme families, reaction types, or data sources, the generalizability claim is unsupported.
- **Resolution test** Apply the framework to at least two or three distinct datasets covering different enzyme classes and data collection methods, and report consistent performance improvements across all cases.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Definition of "systematic reporting patterns"
- **Evidence pointer** Abstract; location not provided
- **Issue** The phrase "systematic reporting patterns" is vague and could refer to publication bias, measurement protocols, or data curation practices. The abstract does not clarify what specific patterns are meant.
- **Required correction** Define the term explicitly in the abstract or provide a specific example of such a pattern to aid reader comprehension.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Practical relevance
- **Affected element** Discussion of pairwise fold-change task
- **Evidence pointer** Abstract; location not provided
- **Issue** The abstract does not address how the pairwise fold-change formulation translates to practical protein engineering, where absolute kcat values are often required for design decisions.
- **Required correction** Add a sentence explaining how predictions from the pairwise framework can be used in real-world design workflows, or acknowledge this limitation explicitly.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Precision
- **Affected element** Performance metric description
- **Evidence pointer** Abstract; location not provided
- **Issue** The phrase "explains approximately one-third of the variance" is imprecise. It is unclear whether this refers to R-squared, explained variance in a specific model, or another metric.
- **Required correction** Specify the exact metric used and report the value with appropriate precision and confidence intervals.

## Risk / unsupported claims
- The claim that "much of the reported accuracy" in existing models arises from the identified biases is unsupported without quantitative attribution analysis.
- The claim that "simple baselines match or exceed the performance of existing models" is unsupported without specific benchmark comparisons.
- The claim that the proposed framework "outperforms existing models on leakage-controlled benchmarks" is unsupported without benchmark descriptions and performance numbers.
- The claim of establishing a "general strategy" is unsupported without demonstration on multiple datasets.
- The overall assertion that high apparent accuracy "does not imply mechanistic understanding" is a reasonable inference but is presented as a conclusion without direct evidence linking model performance to mechanistic insight.