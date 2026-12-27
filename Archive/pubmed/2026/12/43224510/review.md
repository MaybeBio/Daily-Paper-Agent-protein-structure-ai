## Review setup
- **Input scope** Full manuscript text (abstract, introduction, methods, results, discussion, conclusion) as provided.
- **Assessment boundary** Scientific and technical evaluation of the presented method, experimental design, results, and claims. No assessment of editorial fit for the specific journal.
- **Shared manuscript claim summary** The authors present InSiteDTA, a complex-free drug–target affinity prediction model based on a Swin UNETR architecture that internally predicts ligand-specific binding sites, eliminating the need for docking and external pocket detection. The model is evaluated across four scenarios of increasing structural uncertainty and compared against six baselines, with additional analyses on external datasets, binding site detection, interpretability, and ablations.
- **Visible evidence base** Full text including methods, results, figures (described), tables (data values), and supplementary references. No supplementary files were provided.
- **Missing materials affecting confidence** Supplementary Information (file 1) not provided; code repository not inspected; detailed hyperparameter settings for baselines not fully verifiable; statistical test details partially reported; no raw data files.

## Reviewer
- **Overall assessment** The manuscript presents a well-motivated and technically sound approach to a relevant problem in computational drug discovery. The multi-scenario evaluation framework is a strength, and the results support the main claims regarding robustness under structural uncertainty. However, several technical aspects require clarification and additional analysis to fully establish the method's advantages over existing approaches, particularly regarding the internal binding site detection mechanism, the choice of baselines, and the interpretation of the external dataset results.
- **Who would be interested in the results, and why** Researchers in computational drug discovery, machine learning for structural biology, and cheminformatics. The work is relevant to those developing or using affinity prediction tools for virtual screening and lead optimization, particularly in scenarios where high-quality complex structures are unavailable.
- **Major strengths** 1) The problem formulation is practical and addresses a real limitation of existing methods. 2) The multi-scenario evaluation is comprehensive and well-designed. 3) The inclusion of bias baselines and a co-folding model strengthens the comparative analysis. 4) The interpretability analyses provide useful insights into model behavior. 5) The ablation studies are informative.
- **Major Concerns** See detailed items below.
- **Minor Comments** See detailed items below.
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3, R1-M4, R1-M5.
- **Assessment against Nature-style criteria** **Originality:** Moderate. The combination of internal binding site detection with affinity prediction in a complex-free framework is a novel contribution, though each component builds on existing work. **Scientific importance:** High for the specialized field of computational drug discovery; the problem of robustness under structural uncertainty is important. **Interdisciplinary readership:** Limited; the work is primarily of interest to computational chemists and bioinformaticians. **Technical soundness:** Generally sound, but several methodological details and analyses need clarification and strengthening (see Major Concerns). **Readability for nonspecialists:** The manuscript is clearly written and the concepts are explained well, though some technical sections may be dense for a general audience.
- **Recommendation posture** Supportive if technical concerns are resolved.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The claim that InSiteDTA's internal binding site detection is "ligand-specific" and captures "ligand-dependent spatial interaction signals" is central to the paper's contribution.
- **Evidence pointer** Section "Capturing ligand-specific interaction patterns", Figures 5 and 6.
- **Concern** The evidence for ligand-specificity is largely qualitative and based on a small number of case studies. The subtraction analysis in Figure 5A is demonstrated on a single protein (3zcw), and the attention analysis in Figure 5C on two ChEMBL complexes. While the ABL1 example (Figure 6) is interesting, it is also a single case. The quantitative claim of ligand-specificity is not systematically evaluated. For instance, how often does the model predict different binding sites for different ligands on the same protein? What is the success rate of identifying the correct site across a larger benchmark? The current evidence is suggestive but not conclusive.
- **Why it matters** The claim of ligand-specific binding site detection is a key differentiator from generic pocket detection tools. Without a more systematic evaluation, it is unclear if this is a robust property of the model or an artifact of the chosen examples.
- **Resolution test** Provide a quantitative evaluation of binding site detection specificity across a larger set of proteins with multiple known ligands, e.g., by measuring the overlap of predicted sites for different ligands and comparing to a null model. Report the fraction of cases where the predicted site differs meaningfully between ligands.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The claim that InSiteDTA "sustained a Pearson correlation of 0.780 across the crystal, redocked, and predicted-pocket scenarios" and the comparison to baselines.
- **Evidence pointer** Section "Multi-scenario benchmark on PDBbind cleansplit", Figure 2.
- **Concern** The manuscript reports mean values over three runs but does not provide confidence intervals or statistical significance tests for the main benchmark results in Figure 2. Given the small number of runs (n=3), it is impossible to assess whether the differences between InSiteDTA and the baselines, or between scenarios, are statistically meaningful. The supplementary tables (S11-S14) are referenced but not provided.
- **Why it matters** Without measures of variability, the reader cannot judge the reliability of the reported performance differences. This is particularly important for the claim that InSiteDTA is "robust" across scenarios, as this requires showing that performance does not degrade significantly.
- **Resolution test** Report confidence intervals for all metrics in Figure 2 and perform appropriate statistical tests (e.g., paired tests across runs) comparing InSiteDTA to each baseline in each scenario. Provide the supplementary tables with full statistical details.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The claim that InSiteDTA "outperformed all of these baselines across every metric" for binding site prediction (Tables 3 and 4).
- **Evidence pointer** Section "Binding site prediction performance", Tables 3 and 4.
- **Concern** The comparison to dedicated binding site prediction methods (Kalasanty, PUResNet, P2Rank, Fpocket) is a key part of the validation. However, the manuscript does not describe how these baselines were configured or whether they were used with their default settings. More importantly, the evaluation protocol for these methods is not fully clear. For example, were P2Rank and Fpocket given the same protein structure inputs? How were their outputs converted to a comparable format (e.g., top-1 pocket)? The lack of detail makes it difficult to assess the fairness of the comparison.
- **Why it matters** An unfair or unclear comparison could undermine the claim of superior binding site detection performance.
- **Resolution test** Provide a detailed description of the baseline configurations, input formats, and output post-processing for all binding site detection methods. State whether default parameters were used and if any tuning was performed on the test set.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The claim that "fine-tuning allows InSiteDTA to recover within-series ranking on a new target" based on the results in Table 2.
- **Evidence pointer** Section "Performance on external single-target datasets", Table 2.
- **Concern** The fine-tuning experiments are described briefly. The manuscript states that LoRA and full fine-tuning were used, but details on the fine-tuning procedure are missing. How many epochs? What learning rate? Was early stopping used? How was the train/validation/test split chosen (random 5-fold is mentioned, but the exact procedure is unclear)? The comparison between LoRA and full fine-tuning is also not discussed in terms of statistical significance.
- **Why it matters** The fine-tuning results are important for demonstrating the practical utility of the model. Without sufficient experimental detail, the results cannot be reproduced or fully evaluated.
- **Resolution test** Provide full details of the fine-tuning protocol, including hyperparameters, optimization settings, and the exact data splitting procedure. Report statistical significance for the differences between fine-tuning methods.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The claim that the model is "complex-free" and eliminates the need for docking, while the evaluation includes scenarios with predicted structures and pockets.
- **Evidence pointer** Section "Evaluation scenarios", Section "Discussion".
- **Concern** The "predicted-structure" scenario uses AlphaFold-predicted structures, which are then used for both binding site detection and affinity prediction. However, the manuscript does not clarify whether the model's performance in this scenario is affected by the quality of the AlphaFold structures. The authors acknowledge this limitation but do not provide an analysis of how prediction accuracy varies with structure quality (e.g., pLDDT scores). This is a significant gap, as the practical utility of the method depends on its performance with imperfect structures.
- **Why it matters** The central claim of the paper is robustness under realistic conditions. A key realistic condition is imperfect predicted structures. Without an analysis of how structure quality affects performance, the claim of robustness is incomplete.
- **Resolution test** Stratify the results in the predicted-structure scenario by AlphaFold confidence (e.g., pLDDT bins) and report performance for each bin. Discuss how the model handles low-confidence regions.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Figure 1
- **Evidence pointer** Figure 1
- **Issue** The figure is dense and the text labels are small. The flow of information from the two encoders through cross-attention to the two output heads is not immediately clear.
- **Required correction** Consider simplifying the figure or adding a more detailed caption that walks the reader through the architecture step by step.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Section "Data representation and input featurization"
- **Evidence pointer** Section "Data representation and input featurization"
- **Issue** The description of the protein voxel grid states that "each atom contributes to all voxels within a 4 Å cutoff using a truncated Gaussian kernel." It is unclear how the voxel value is computed when multiple atoms contribute to the same voxel (e.g., summation, averaging, max).
- **Required correction** Clarify the exact aggregation function used to compute voxel features from contributing atoms.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Section "Training and evaluation procedure"
- **Evidence pointer** Section "Training and evaluation procedure"
- **Issue** The manuscript states that "all baselines were retrained from scratch on the first split of PDBbind CleanSplit using the official implementations and the default hyperparameters." It is not clear if the baselines were retrained for all scenarios or only for the crystal scenario.
- **Required correction** Clarify whether the baselines were retrained separately for each scenario or if the same trained model was evaluated across all scenarios.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Tables 3 and 4
- **Evidence pointer** Tables 3 and 4
- **Issue** The significance markers (e.g., *, ***) are defined in the table footnotes, but the actual p-values are not reported. Also, it is unclear what test was used for the comparison.
- **Required correction** Report the actual p-values or confidence intervals for the comparisons in Tables 3 and 4, and specify the statistical test used.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Section "Discussion"
- **Evidence pointer** Section "Discussion"
- **Issue** The discussion of the ABL1 example is interesting but somewhat speculative. The claim that the model attends to "regulatory interfaces involved in this mechanism" is based on a single case and should be framed more cautiously.
- **Required correction** Soften the language and explicitly state that this is a hypothesis-generating observation that requires further validation.

## Risk / unsupported claims
- The claim of "ligand-specific" binding site detection is not quantitatively supported beyond a few case studies.
- The claim of robustness across scenarios is not supported by statistical tests or confidence intervals.
- The comparison to binding site detection baselines may be unfair or unclear due to missing methodological details.
- The fine-tuning results lack sufficient experimental detail for reproduction and assessment.
- The performance under predicted structures is not analyzed with respect to structure quality, leaving the robustness claim incomplete.