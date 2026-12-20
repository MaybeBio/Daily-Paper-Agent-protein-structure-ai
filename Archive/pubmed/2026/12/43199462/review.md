## Review setup
- **Input scope** Full manuscript text (abstract, introduction, results, discussion, methods) and figure legends as provided.
- **Assessment boundary** Scientific soundness, technical validity, clarity of claims, and alignment with stated evidence. Editorial or stylistic preferences are noted only where they affect comprehension.
- **Shared manuscript claim summary** The authors propose i-Fold, an AlphaFold2-based architecture that integrates residue importance scores derived from the ESM-2 protein language model into the training loss function. They report improved prediction accuracy over a retrained AlphaFold2 baseline on a benchmark set of 3599 structures and an independent set of 167 structures, with particular gains for challenging targets such as ribosomal, membrane, and orphan proteins.
- **Visible evidence base** Main text figures (Fig. 1A–D, Fig. 2A–E, Fig. 3A–C, Fig. 4A–E, Fig. 5A–C), supplementary figures and tables referenced (Supplementary Figs. 1–8, Supplementary Tables 1–8), and methods section describing training, baselines, loss function, and evaluation metrics.
- **Missing materials affecting confidence** Supplementary figures and tables are referenced but not provided. The exact grid search procedure for hyperparameter K is not described. Details on the composition and curation of the independent test set are incomplete. No information is given on statistical variability across training runs, as only a single model was trained.

## Reviewer
- **Overall assessment** The manuscript presents a conceptually interesting and potentially useful idea: weighting the training loss of a structure prediction model by residue-level importance derived from a protein language model. The reported improvements, while modest in absolute terms, are consistent across two test sets and are supported by several complementary metrics. However, the study has notable limitations in experimental design, particularly the lack of multiple training replicates, the absence of a comparison against other weighting schemes, and the incomplete reporting of the independent test set. The mechanistic claims are plausible but not fully established by the data presented. The manuscript is clearly written and accessible, but several technical details require clarification before the case is fully convincing.
- **Who would be interested in the results, and why** Researchers in computational structural biology, particularly those working on protein structure prediction, deep learning architectures, and the application of protein language models. The work may also interest developers of training strategies for geometric deep learning models, as the weighting approach is generalizable beyond AlphaFold2. The analysis of failure cases and the proposed "anomalous residue ratio" metric could be of interest to those studying model robustness and interpretability.
- **Major strengths**
  - The core idea is simple, well-motivated, and potentially generalizable. Integrating residue importance into the loss function is a clean and plausible mechanism for improving accuracy.
  - The evaluation is reasonably thorough, using multiple metrics (r.m.s.d., TM-score, lDDT) and two test sets, including a set of recently released structures.
  - The analysis of failure cases (Fig. 5, Supplementary Fig. 8) is a valuable addition. It provides a mechanistic explanation for when and why the weighting can hurt, and it offers a diagnostic metric (ARR) that could be useful for future work.
  - The manuscript is generally well-written and the figures are clear.
- **Major Concerns**

  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** The claim that i-Fold "significantly enhances prediction accuracy" is based on a comparison against a single retrained AlphaFold2 baseline.
  - **Evidence pointer** Results section, Fig. 2A–E; Methods, "Baseline methods"
  - **Concern** The comparison is made against a single model trained from scratch with the same limited training budget (10 epochs). The authors acknowledge this in the Discussion, but the claim of "state-of-the-art" advancement is not supported without a comparison against the original AlphaFold2 weights, or against other open-source models trained to convergence. The reported improvement of 0.3 Å may simply reflect that the baseline is undertrained. The authors' estimate that i-Fold would improve by "at least 10%" with more compute is speculative and not a substitute for a direct comparison.
  - **Why it matters** The central claim of the paper is that the weighting scheme improves accuracy. If the baseline is not representative of AlphaFold2's true performance, the improvement may be an artifact of the training setup rather than a genuine benefit of the weighting.
  - **Resolution test** Retrain the baseline and i-Fold with the same compute budget to convergence, or compare i-Fold against the official AlphaFold2 weights on the same test sets. Report the performance gap under these conditions.

  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** The claim that the improvement is attributable to the residue importance weighting mechanism.
  - **Evidence pointer** Results, Fig. 1D; Methods, "Residue importance-weighted loss function"
  - **Concern** The only ablation shown is a "Shuffle" condition where the RIS weights are randomly permuted (Fig. 1D). This is a weak control. It does not rule out the possibility that any position-specific weighting, even one not based on evolutionary information, would produce a similar effect. A more informative control would be to use a different importance metric, such as MSA-based conservation scores, or random but fixed weights.
  - **Why it matters** The paper's mechanistic claim is that ESM-derived importance is uniquely beneficial. Without a stronger ablation, the observed improvement could be due to any form of position-specific weighting, or even to a regularization effect.
  - **Resolution test** Compare i-Fold against a model trained with MSA-derived conservation scores as weights, and against a model trained with random but fixed position-specific weights. If the ESM-based weights outperform these controls, the claim is strengthened.

  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** No
  - **Axis** Reproducibility
  - **Claim pointer** The claim that i-Fold is a reproducible and robust method.
  - **Evidence pointer** Methods, "Model training" and "Statistics and reproducibility"
  - **Concern** Only a single model was trained per condition. No information is provided on the variance of the training process. The statistical tests reported (e.g., Wilcoxon tests) are on the per-target predictions, not on the training runs. This means the reported improvements could be within the noise of a single training run.
  - **Why it matters** Deep learning training is stochastic. Without multiple replicates, it is impossible to know if the reported improvement is stable or a lucky draw.
  - **Resolution test** Train at least three models per condition and report the mean and standard deviation of the performance metrics. If this is computationally prohibitive, the authors should state this limitation explicitly and temper their claims accordingly.

  - **Concern ID** R1-M4
  - **Severity** Major
  - **Blocking** No
  - **Axis** Evidence quality
  - **Claim pointer** The claim that i-Fold shows "particular improvements for targets that are typically challenging for AlphaFold2, including ribosomal proteins, membrane proteins, and orphan proteins."
  - **Evidence pointer** Results, Fig. 3A–C; Supplementary Tables 7 and 8
  - **Concern** The GO enrichment analysis is presented as evidence for this claim, but the analysis is performed on the set of proteins where i-Fold improved by at least 2 Å. This is a selected subset, and the enrichment may reflect the composition of the test set rather than a general property of the model. The number of proteins in this subset is not stated. The analysis would be more convincing if it were performed on all proteins, or if the authors showed that the improvement is correlated with these categories in a regression framework.
  - **Why it matters** The claim of specific improvement for challenging targets is a key selling point of the method. If it is based on a biased subset, it may not hold in general.
  - **Resolution test** Report the number of proteins in the "i-Fold-genes" set. Perform the enrichment analysis on the full test set, or show a continuous relationship between improvement and protein category.

  - **Concern ID** R1-M5
  - **Severity** Major
  - **Blocking** No
  - **Axis** Technical soundness
  - **Claim pointer** The claim that the improvement is "without substantially increasing computational cost."
  - **Evidence pointer** Results, Fig. 1B; Methods, "Model training"
  - **Concern** The comparison of training time per epoch (Fig. 1B) shows no significant difference, which is expected since the weighting only affects the loss calculation. However, the total training time is not reported, and the inference time is not discussed. More importantly, the claim of "no substantial increase" is only about training. The method requires an additional ESM-2 forward pass to compute the weights, which is a non-trivial computational cost. The authors do not report the time or resources needed for this step.
  - **Why it matters** The practical utility of the method depends on its total computational footprint, not just the training time per epoch.
  - **Resolution test** Report the total wall-clock time for the full pipeline (ESM-2 scoring plus training) and compare it to the baseline. Also report inference time.

- **Minor Comments**

  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity
  - **Affected element** Methods, "Residue importance-weighted loss function"
  - **Evidence pointer** Equation (2)
  - **Issue** The definition of Em as "the maximum value of the information entropy E" is ambiguous. Is this the theoretical maximum (log2(20) ≈ 4.32) or the maximum observed in the training set? This affects the interpretation of the weights.
  - **Required correction** Clarify the definition of Em and justify the choice.

  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Clarity
  - **Affected element** Results, "i-Fold significantly enhances prediction accuracy"
  - **Evidence pointer** Fig. 2C–E
  - **Issue** The comparison with Chai-1 and Boltz-1 is stated as "comparable accuracy," but the p-values reported (p = 0.83 and 0.95 for r.m.s.d.) are from a test of equivalence, not a test of superiority. The authors should state what test was used and what "comparable" means statistically.
  - **Required correction** Specify the statistical test used for the comparison with Chai-1 and Boltz-1, and state the equivalence margin if applicable.

  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Completeness
  - **Affected element** Methods, "Data preparation and preprocessing"
  - **Evidence pointer** Methods section
  - **Issue** The description of the independent test set is incomplete. The authors state it comprises 167 structures "published after June 1, 2024," but do not specify how these were selected, whether they were filtered for redundancy, or how the MSAs were generated.
  - **Required correction** Provide details on the selection criteria and redundancy filtering for the independent test set.

  - **Concern ID** R1-m4
  - **Severity** Minor
  - **Axis** Clarity
  - **Affected element** Discussion
  - **Evidence pointer** Discussion section
  - **Issue** The sentence "the current i-Fold training budget covers only a small fraction of this broad trajectory" is vague. The authors should state the total number of training steps and the equivalent number of samples seen.
  - **Required correction** Quantify the training budget in terms of steps and samples.

  - **Concern ID** R1-m5
  - **Severity** Minor
  - **Axis** Technical soundness
  - **Affected element** Methods, "Model training"
  - **Evidence pointer** Table 1
  - **Issue** The table lists "seq_len" as 256, which is a truncation length. This means the model is trained on truncated sequences. The authors do not discuss how this truncation affects the evaluation on full-length proteins.
  - **Required correction** Discuss the potential impact of sequence truncation during training on the evaluation of full-length targets.

- **Technical failings that need to be addressed before the case is established**
  - R1-M1: Lack of comparison against a converged baseline or official AlphaFold2 weights.
  - R1-M2: Insufficient ablation to isolate the effect of the ESM-derived weights.
  - R1-M3: Single training run per condition, no variance estimate.

- **Assessment against Nature-style criteria**
  - **Originality** The idea of using residue importance as a loss weighting is a novel contribution. While the concept of weighting is not new in machine learning, its specific application to protein structure prediction using language model-derived importance scores is original.
  - **Scientific importance** The problem of improving structure prediction accuracy is of high importance. However, the reported improvement is modest, and the lack of a strong baseline comparison tempers the significance of the finding. The potential for the method to be "hot-pluggable" into other architectures is an important aspect.
  - **Interdisciplinary readership** The work is primarily of interest to computational biologists and machine learning researchers. The biological implications are limited to the GO enrichment analysis, which is not deeply explored. The manuscript is unlikely to attract a broad readership beyond these fields.
  - **Technical soundness** The technical approach is sound in principle, but the experimental design has significant gaps, as detailed in the major concerns. The lack of multiple replicates and the weak baseline are the most serious issues.
  - **Readability for nonspecialists** The manuscript is clearly written and the concepts are explained well. The figures are helpful. A nonspecialist could follow the main argument, though the technical details of the loss function and training procedure may be challenging.

- **Recommendation posture** Supportive if technical concerns are resolved. The core idea is promising and the results are suggestive, but the current evidence does not fully establish the claimed advantage. The authors must address the baseline comparison, the ablation, and the reproducibility issues before the case is convincing.