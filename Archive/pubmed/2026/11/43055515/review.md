## Review setup
- **Input scope** Full manuscript text (abstract, introduction, methods, results, discussion) without figures, tables, or supplementary materials
- **Assessment boundary** Scientific validity, methodological soundness, reproducibility, and claims as supported by the provided text
- **Shared manuscript claim summary** The authors present G4SAINT, a deep learning framework that predicts RNA G-quadruplex binding proteins (RG4BPs) from protein sequence, structure, and domain-guided features, and claim it outperforms existing methods across benchmarks while providing interpretable residue-level insights
- **Visible evidence base** Text descriptions of datasets, model architecture, training procedures, evaluation metrics, and results; references to figures and tables not directly viewable
- **Missing materials affecting confidence** All figures, tables, supplementary materials, and code; detailed numerical results for benchmark comparisons; statistical significance values beyond selected p-values

## Reviewer

- **Overall assessment** This manuscript presents a technically sophisticated deep learning framework for RG4BP prediction that integrates multiple protein representations. The methodological design is thoughtful, particularly the use of sparse autoencoders for unsupervised domain feature discovery and the multi-task learning framework. However, the manuscript as provided has several critical gaps that prevent full evaluation: the key figures and tables are not available, making it impossible to verify the claimed performance improvements; the comparison with existing methods appears incomplete; and several methodological details require clarification. The work has potential, but the current evidence base is insufficient to fully establish the claims.

- **Who would be interested in the results, and why** Researchers in RNA biology, particularly those studying G-quadruplex structures and RNA-protein interactions, would find this work relevant. Computational biologists developing deep learning methods for protein function prediction would also be interested in the architectural innovations, especially the domain-guided attention mechanism and the application of sparse autoencoders. The proteome-wide predictions could serve as a resource for experimental biologists seeking candidate RG4BPs for validation.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "G4SAINT outperforms existing approaches" and "G4SAINT outperformed all baselines in PR-AUC"
- **Evidence pointer** Tables 2 and 3, location not provided
- **Concern** The central performance claims cannot be verified because the actual numerical results in Tables 2 and 3 are not available in the provided text. The manuscript states improvements (e.g., PR-AUC from 0.267 to 0.380) but without the full comparison table, including baseline performance variability, confidence intervals, and statistical tests, the significance and robustness of these improvements cannot be assessed. Furthermore, the comparison omits G4-FUNNIES, a dedicated G4 RNA-binding protein predictor, with the justification that its prediction task differs. This exclusion weakens the claim of outperforming "existing state-of-the-art methods" since G4-FUNNIES is a relevant specialized method.
- **Why it matters** The primary contribution of this work is the claimed performance improvement over existing methods. Without verifiable comparison data and inclusion of all relevant baselines, the central claim of the manuscript is not established.
- **Resolution test** Provide the full numerical results for all baselines in Tables 2 and 3, including standard deviations or confidence intervals, and statistical significance tests. Include G4-FUNNIES in the comparison or provide a more rigorous justification for its exclusion, such as demonstrating that the methods are not comparable on any common benchmark.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological clarity
- **Claim pointer** The sparse autoencoder training and RNA-binding domain activation profiling section describes a method for identifying domain-associated features, but the description is incomplete.
- **Evidence pointer** Materials and methods, "Sparse autoencoder training and RNA-binding domain activation profiling" section
- **Concern** The description of the sparse autoencoder training is incomplete. The loss function equation is referenced but not shown, the training data for the autoencoder is not specified (which protein sequences, how many), and the contrastive feature search procedure lacks critical details. Specifically, how are the "annotated RNA-binding domain regions" defined for the contrastive analysis? What constitutes the positive and negative sets? How is the threshold for "top-k discriminative latent features" determined? The manuscript states the autoencoder was trained on ESM2 activations, but it is unclear whether this was done on the full dataset or a subset, and whether this training used the same train/validation/test split to prevent leakage.
- **Why it matters** The sparse autoencoder and the resulting RBD-OCC features are a key novel component of the method. Without a complete description, the method cannot be reproduced or fully evaluated, and the validity of the domain-guided attention mechanism rests on the quality of these features.
- **Resolution test** Provide the complete loss function, training data description, and all hyperparameters for the autoencoder. Describe the contrastive feature search in full detail, including how domain regions are defined, how the statistical comparison is performed, and how the threshold for feature selection is set. Clarify whether autoencoder training used only the training split.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Validation rigor
- **Claim pointer** "G4SAINT can prioritize experimentally supported RG4BPs beyond the current annotation space"
- **Evidence pointer** Results, "G4SAINT recovers experimentally supported and potentially hidden RG4 binding proteins" section, Figure 4
- **Concern** The validation using the G4-RaPID dataset is potentially circular. The G4-RaPID dataset was generated using specific rG4 targets, and the overlap with the test set is only 80 proteins. The claim that G4SAINT can identify "potentially hidden" RG4BPs relies on the assumption that the G4-RaPID-identified proteins are true positives. However, the G4-RaPID experiment may have its own false positives, and the manuscript does not address this. Additionally, the analysis only shows that G4SAINT scores these proteins higher than the rest of the test set, which could reflect a general bias toward RNA-binding proteins rather than specific RG4 recognition. The label-noise experiment is a useful addition, but it simulates a specific type of noise and does not fully address the concern of systematic annotation bias.
- **Why it matters** The claim of discovering novel RG4BPs is a significant one that goes beyond simple benchmark performance. If the validation approach is not rigorous, this claim is overstated.
- **Resolution test** Provide a more detailed analysis of the G4-RaPID overlap, including the distribution of scores for the 40 label-negative proteins specifically. Discuss potential false positives in the G4-RaPID dataset. Consider additional validation, such as comparing the predicted RG4BPs with independent experimental datasets or performing a more nuanced analysis that controls for general RNA-binding propensity.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Interpretability validation
- **Claim pointer** "G4SAINT provides intrinsic interpretability by capturing residue-level signals that align with structural interfaces and functional RNA-binding determinants"
- **Evidence pointer** Results, "Case studies of RG4-binding probability and binding elements" section, Figure 7
- **Concern** The interpretability analysis relies on docking simulations with only three RG4 structures. The manuscript states that interface-neighboring fragments showed higher attention percentiles for one protein, but the analysis for the second protein showed no clear pattern. This is presented as evidence of "varying" interpretability, but it raises questions about the reliability of the attention mechanism as an interpretability tool. The use of docking predictions as ground truth for interface residues is also a limitation, as docking accuracy for RNA-protein complexes is variable.
- **Why it matters** Interpretability is a stated key feature of the method. If the attention patterns do not consistently correspond to structurally plausible interaction regions, the interpretability claim is weakened.
- **Resolution test** Provide a more systematic evaluation of the attention mechanism's interpretability across a larger set of proteins with known RG4-binding interfaces. Acknowledge the limitations of docking-based validation and consider using experimentally determined structures where available.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Dataset description
- **Evidence pointer** Materials and methods, "Dataset construction" section
- **Issue** The description of the negative set is unclear. The manuscript states that 1075 RG4BPs are positive, but does not specify how many proteins are in the negative set or how they are defined. The total dataset is 20,261 proteins, so the negative set would be approximately 19,186, but this is not explicitly stated.
- **Required correction** Explicitly state the number of negative samples and describe the criteria for defining a protein as a negative RG4BP.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Baseline description
- **Evidence pointer** Results, "G4SAINT outperforms existing state-of-the-art methods" section
- **Issue** The description of the baseline methods is brief. For G4REP, it is stated that it uses ESM-2 embeddings and an LSTM architecture, but no details are given about the training procedure or hyperparameters used for the retraining. For HydRA-seq and HydRA, the description is similarly brief.
- **Required correction** Provide more details on the baseline implementations, including any hyperparameter tuning performed and the source of the implementations.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Performance metrics
- **Evidence pointer** Results, "G4SAINT outperforms existing state-of-the-art methods" section
- **Issue** The manuscript reports mean performance metrics but does not consistently report variability. For example, "PR-AUC from 0.267 to 0.380 ± 0.007" includes a standard deviation for G4SAINT but not for the baseline. It is unclear whether the reported baseline values are single runs or averages.
- **Required correction** Report performance metrics with standard deviations or confidence intervals for all methods, and state the number of independent runs.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Ablation study
- **Evidence pointer** Results, "Ablation study" section, Table 4
- **Concern** The ablation study removes components but does not report the computational cost of each configuration. Given the emphasis on efficiency in the SparseMoE design, it would be informative to report training and inference times.
- **Required correction** Add computational cost information to the ablation study.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Code availability
- **Evidence pointer** Data availability section
- **Issue** The manuscript states that code and model weights are deposited on GitHub and Zenodo, but does not specify the license or provide a version number or commit hash for reproducibility.
- **Required correction** Specify the software license and provide a versioned release or DOI with a commit hash.

## Risk / unsupported claims
- The claim that G4SAINT "outperforms existing state-of-the-art methods" is not fully supported without the complete numerical results from Tables 2 and 3, and the exclusion of G4-FUNNIES from the comparison.
- The claim that G4SAINT can identify "potentially hidden" RG4BPs is based on a limited validation with the G4-RaPID dataset and requires more rigorous analysis.
- The claim of "intrinsic interpretability" is only partially supported, as the attention patterns did not consistently correspond to docking-defined interfaces across the two case studies.
- The statement that "G4SAINT provides a robust and extensible approach" is a general claim that requires more extensive benchmarking across diverse datasets to be fully established.
- The claim that the multi-task framework "improves generalization under data imbalance" is supported by the ablation study but would benefit from a more direct comparison with single-task models under controlled imbalance conditions.