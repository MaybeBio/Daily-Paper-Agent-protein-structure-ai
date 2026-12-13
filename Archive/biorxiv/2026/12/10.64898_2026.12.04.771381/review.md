## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no figures, tables, methods, or supplementary materials were provided
- **Shared manuscript claim summary** The authors report an AI-controlled laboratory system that synthesizes and profiles large numbers of designed antibody sequences via single-cell sequencing, generating in-distribution training data. Applied to TCR-mimicking antibodies, a transformer trained on these data predicts unseen scFv-pHLA interactions with performance that improves according to a scaling law, and reveals rough but navigable sequence-activity landscapes.
- **Visible evidence base** Abstract text only; no quantitative results, model details, experimental protocols, or validation data are available
- **Missing materials affecting confidence** Full manuscript, all figures and tables, methods section, model architecture and training details, scaling law parameters, experimental validation data, and any statistical analyses

## Reviewer
- **Overall assessment** The abstract presents an ambitious and potentially impactful vision for closing the loop between generative design and experimental measurement in therapeutic protein engineering. The core concept, using machine learning to control laboratory experimentation for producing information-rich training data, is timely and aligns with current trends in self-driving laboratories. However, the abstract provides almost no quantitative evidence to support the central claims. The scaling law is mentioned but not characterized, the predictive performance of the transformer is not quantified, and the "rough, navigable" landscape claim is qualitative. As presented, the case is not established from the supplied material.
- **Who would be interested in the results, and why** Researchers in therapeutic antibody engineering, computational protein design, and machine learning for biology would find this work relevant. The potential to systematically generate large-scale functional data for training predictive models addresses a recognized bottleneck in the field. Those working on TCR-based therapies and neoantigen targeting would also be interested in the specific application to TCR-mimicking antibodies.
- **Major strengths** The concept of AI-steered experimentation is well articulated and addresses a genuine bottleneck in therapeutic protein design. The choice of TCRm antibodies as a testbed is appropriate given their therapeutic relevance and the complexity of the recognition problem. The claim of a scaling law relating data volume to predictive performance is scientifically interesting if substantiated.
- **Major Concerns** The abstract lacks all quantitative detail needed to evaluate the central claims. No performance metrics, no scaling law parameters, no comparison to baselines, and no experimental validation are provided. The claim that the model "predicted interactions between unseen scFvs and pHLAs" is unverifiable without specificity about the test set and evaluation protocol. The "rough, navigable" landscape claim is entirely qualitative and cannot be assessed.
- **Minor Comments** The abstract would benefit from stating the scale of the dataset generated. The phrase "massive scale" is used twice but never quantified. The relationship between the generative model and the transformer is unclear; it is not stated whether the generative model and the predictive model are the same or different architectures. The term "foundation models" is used in the final sentence but the abstract does not describe any foundation-model-scale training.
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3
- **Assessment against Nature-style criteria** Originality: the concept of AI-controlled experimentation for generating training data is not entirely new but the specific application to TCRm antibodies and the scaling law claim are potentially original. Scientific importance: high if the claims are substantiated, as this could accelerate therapeutic protein design. Interdisciplinary readership: the work bridges immunology, protein engineering, and machine learning, which would appeal to a broad audience. Technical soundness: cannot be assessed from the abstract alone. Readability for nonspecialists: the abstract is generally clear but uses field-specific terms such as scFv-CARs and pHLA without definition, which may limit accessibility.
- **Recommendation posture** Currently not established from the provided evidence. The concept is promising and the direction is of interest, but the abstract provides insufficient quantitative support for the central claims. A full manuscript with detailed methods and results would be required to assess whether the case can be made.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The transformer "predicted interactions between unseen scFvs and pHLAs, and its performance improved reliably according to a scaling law with increasing data."
- **Evidence pointer** Abstract only; location not provided
- **Concern** No quantitative performance metrics are reported. The abstract does not state the accuracy, AUC, precision-recall, or any other measure of predictive performance. The scaling law is mentioned but its parameters, the range of data volumes tested, and the statistical significance of the improvement are not given.
- **Why it matters** The central claim of the paper is that predictive performance scales with data volume. Without quantitative evidence, this claim cannot be evaluated, and the reader cannot judge whether the effect is meaningful or trivial.
- **Resolution test** Provide performance metrics for the transformer on held-out test sets at multiple data volumes, with confidence intervals and a fitted scaling law with stated parameters.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Experimental validation
- **Claim pointer** The system "synthesize[s] sequences from a defined distribution at massive scale and then profile[s] their activity using single cell sequencing."
- **Evidence pointer** Abstract only; location not provided
- **Concern** No details are given about the experimental system. The scale of synthesis, the number of cells profiled, the error rates of the measurements, and the reproducibility of the assays are all absent. Without these, the reliability of the training data cannot be assessed.
- **Why it matters** The entire approach depends on the quality and scale of the experimental data. If the measurements are noisy or the synthesis is error-prone, the training data may be misleading and the scaling law may reflect experimental artifacts rather than biological signal.
- **Resolution test** Describe the experimental platform in detail, including throughput, error rates, and validation of the single-cell profiling approach, with representative quality-control data.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Claim support
- **Claim pointer** "The model revealed rough, navigable TCRm sequence-activity landscapes."
- **Evidence pointer** Abstract only; location not provided
- **Concern** This claim is entirely qualitative. No definition of "rough" or "navigable" is provided, and no analysis supporting this characterization is described.
- **Why it matters** The landscape characterization is presented as a key finding, but without quantitative analysis such as roughness metrics, navigability measures, or visualization, the claim is unfalsifiable.
- **Resolution test** Provide quantitative landscape analyses, such as autocorrelation measures, fitness landscape roughness metrics, or successful navigation trajectories, with appropriate statistical tests.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Dataset scale
- **Evidence pointer** Abstract; location not provided
- **Issue** The abstract twice uses the phrase "massive scale" without any quantification.
- **Required correction** State the number of sequences synthesized, cells profiled, and interactions measured.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Terminology
- **Affected element** "Foundation models"
- **Evidence pointer** Abstract; location not provided
- **Issue** The final sentence refers to "foundation models" but the abstract describes only a single transformer trained on the generated data.
- **Required correction** Clarify whether a foundation-model-scale training was performed or whether this is aspirational language.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Accessibility
- **Affected element** Terminology
- **Evidence pointer** Abstract; location not provided
- **Issue** Terms such as scFv-CARs, pHLA, and TCRm are used without definition.
- **Required correction** Provide brief definitions or expand the terms at first use to improve accessibility for nonspecialist readers.

## Risk / unsupported claims
- The scaling law claim is unsupported; no parameters, data ranges, or statistical measures are provided.
- The predictive performance of the transformer is unquantified and therefore unassessable.
- The "rough, navigable" landscape characterization is qualitative and not supported by any described analysis.
- The claim of "programmable construction of massive laboratory training datasets" is plausible but unverifiable without experimental details.
- The relevance to "foundation models for therapeutics design" is asserted but not demonstrated.