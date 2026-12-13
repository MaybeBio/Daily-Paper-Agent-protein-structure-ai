## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no methods, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors present LipidBoltz, a fine-tuned version of Boltz-1 for co-folding prediction of non-annular lipid–protein complexes. They claim improved lipid-pose prediction accuracy and physical plausibility over pretrained Boltz-1 and AlphaFold 3 on a held-out benchmark, while preserving protein-structure accuracy, with partial generalization to low-similarity complexes.
- **Visible evidence base** Abstract text only; no quantitative breakdowns, benchmark details, or methodological descriptions beyond those summarized in the abstract
- **Missing materials affecting confidence** Full methods, training and benchmark dataset compositions, per-complex results, statistical significance tests, baseline configuration details, and any figures or tables

## Reviewer
- **Overall assessment** The abstract presents a potentially useful contribution to lipid–protein structure prediction, addressing a real gap in co-folding methods. The reported performance gains are notable, but the evidence base is too limited to assess the robustness of the claims. Key details on dataset construction, benchmark design, and statistical significance are absent, and the generalization claim is only partially supported by the abstract text.
- **Who would be interested in the results, and why** Researchers in structural biology, computational drug discovery, and membrane biology would be interested. The method could aid in generating hypotheses about lipid binding modes, which is relevant for understanding immune recognition, signaling, and transport processes. Developers of protein–ligand co-folding tools would also find the fine-tuning approach of interest.
- **Major strengths** The problem is well-motivated and practically important. The use of a curated experimental dataset for fine-tuning is a reasonable strategy. The reported improvements over two strong baselines, if robust, would represent a meaningful advance. The emphasis on physical plausibility via PoseBusters is a useful evaluation dimension.
- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3  
  - R1-M4
- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3
- **Assessment against Nature-style criteria**  
  - Originality: Moderate. Fine-tuning an existing co-folding model for a specific lipid–protein niche is incremental, though the application domain is underexplored.  
  - Scientific importance: Potentially high if the method generalizes beyond the training distribution, but this is not established from the abstract.  
  - Interdisciplinary readership: Likely to appeal to structural biologists and computational chemists, but the abstract does not clearly articulate broader implications for non-specialists.  
  - Technical soundness: Cannot be fully assessed from the abstract; the absence of methodological detail and statistical testing is a concern.  
  - Readability for nonspecialists: The abstract is clear and accessible, though some terms (e.g., PoseBusters, LDDT) are used without definition.
- **Recommendation posture** Supportive if technical concerns are resolved. The core idea is promising, but the current evidence base is insufficient to establish the claims. Full methods and benchmark details are required for a definitive assessment.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Statistical robustness  
- **Claim pointer** "LipidBoltz achieves higher mean lipid-pose success rates than pretrained Boltz-1 and AlphaFold 3 (60% versus 44% and 50% at a 3 Å RMSD threshold, respectively)"  
- **Evidence pointer** Abstract, location not provided  
- **Concern** The reported success rates are presented as means, but no measure of variance, confidence intervals, or statistical significance is provided. With only 54 benchmark complexes, the differences between 60%, 50%, and 44% may not be statistically meaningful.  
- **Why it matters** Without significance testing, the claimed improvements could be due to chance, especially given the small benchmark size. This undermines the central performance claim.  
- **Resolution test** Provide per-complex results, confidence intervals, and a statistical test (e.g., paired bootstrap or Wilcoxon signed-rank test) comparing LipidBoltz against each baseline.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Dataset and benchmark construction  
- **Claim pointer** "fine-tuning on 1,839 curated experimental non-annular lipid–protein complexes" and "benchmark of 54 held-out lipid–protein complexes"  
- **Evidence pointer** Abstract, location not provided  
- **Concern** The abstract does not describe how the 1,839 training complexes and 54 benchmark complexes were curated, how redundancy was controlled, or how the held-out set was selected. The phrase "held-out" is ambiguous regarding whether it is non-redundant with respect to the training set at the sequence or structure level.  
- **Why it matters** If the benchmark complexes share high similarity with training data, the reported performance may reflect memorization rather than generalization. The curation and splitting strategy directly affect the validity of the generalization claims.  
- **Resolution test** Describe the curation pipeline, redundancy filtering criteria, and the exact splitting procedure. Report sequence and structural similarity distributions between training and benchmark sets.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Generalization claim  
- **Claim pointer** "These improvements extend to lipid–protein complexes with low similarity to the training data, although generalization to structurally distant complexes remains challenging"  
- **Evidence pointer** Abstract, location not provided  
- **Concern** The abstract states that improvements extend to low-similarity complexes but does not define "low similarity" or provide quantitative results for this subset. The claim is vague and cannot be evaluated without a clear definition and supporting numbers.  
- **Why it matters** The generalization claim is a key part of the contribution. Without a precise definition and data, the claim is not falsifiable and may overstate the method's utility.  
- **Resolution test** Define similarity metrics (e.g., sequence identity, structural similarity), report performance separately for similarity bins, and show that improvements are consistent across bins.

- **Concern ID** R1-M4  
- **Severity** Major  
- **Blocking** No  
- **Axis** Baseline comparability  
- **Claim pointer** "higher mean lipid-pose success rates than pretrained Boltz-1 and AlphaFold 3"  
- **Evidence pointer** Abstract, location not provided  
- **Concern** The abstract does not specify whether the baselines were run under identical conditions, such as the same number of sampling seeds, the same input features, or the same post-processing steps. Differences in inference settings could bias the comparison.  
- **Why it matters** Unfair or inconsistent baseline configurations could inflate the reported improvements. Reproducibility of the comparison is essential for the claim to be credible.  
- **Resolution test** Report the exact inference settings for all methods, including sampling parameters, and confirm that the same evaluation pipeline was applied to all.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Terminology clarity  
- **Affected element** "PoseBusters-valid success rates"  
- **Evidence pointer** Abstract, location not provided  
- **Issue** The term "PoseBusters-valid" is used without explanation. Non-specialist readers may not know what this metric measures.  
- **Required correction** Define PoseBusters validity criteria or provide a brief explanation of what physical plausibility checks are included.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Metric reporting  
- **Affected element** "LDDT 0.91, TM-score 0.96"  
- **Evidence pointer** Abstract, location not provided  
- **Issue** These values are reported without context, such as whether they are means over the benchmark set and how they compare to baselines.  
- **Required correction** Report the corresponding baseline values and specify whether these are mean or median scores.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Scope of claims  
- **Affected element** "provides a foundation for investigating lipid–protein binding modes at the atomic level"  
- **Evidence pointer** Abstract, location not provided  
- **Issue** This statement is speculative and not directly supported by the reported results.  
- **Required correction** Soften the claim or provide a specific example of a biological hypothesis that the method could generate.

## Risk / unsupported claims
- The claim that improvements extend to low-similarity complexes is unsupported without a definition of "low similarity" and quantitative results for that subset.
- The claim of "physical plausibility" improvements relies on PoseBusters, but the metric is not defined and no comparison of PoseBusters components is provided.
- The statement that LipidBoltz "provides a foundation for investigating lipid–protein binding modes" is speculative and not directly evidenced by the abstract.
- The overall performance advantage over baselines is not statistically substantiated.