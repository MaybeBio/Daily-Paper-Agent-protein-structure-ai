## Review setup
- **Input scope** Full manuscript text, including abstract, introduction, methods, results, discussion, and supplementary material references
- **Assessment boundary** Scientific validity, methodological soundness, reproducibility, and claims as supported by the provided evidence
- **Shared manuscript claim summary** The authors present PRIZM, a two-phase workflow that uses low-N experimental datasets (~20 variants) to select the most suitable zero-shot model for a target protein property, then applies that model to rank in silico variant libraries. They validate the approach on 10 ProteinGym benchmark datasets and demonstrate it in two enzyme engineering case studies, reporting gains of ~3°C in apparent melting temperature and ~20% higher relative activity.
- **Visible evidence base** Main text figures (Fig 1-4), tables (Table 1), supplementary figures and tables referenced but not fully provided
- **Missing materials affecting confidence** Supplementary figures (S1-S26), supplementary tables (S1-S3), supplementary methods, and full experimental protocols are referenced but not included in the provided material

## Reviewer

- **Overall assessment** The manuscript presents a conceptually simple but potentially useful workflow for protein engineering. The core idea, using a small labelled dataset to select among pre-trained zero-shot models, is sensible and addresses a real practical need. However, the evidence provided is insufficient to fully evaluate the robustness of the claims. The benchmark validation is described at a high level, and the case studies report modest improvements that may not convincingly demonstrate practical utility. The manuscript would benefit from clearer reporting of effect sizes, statistical significance, and comparison against simpler baselines.

- **Who would be interested in the results, and why** Researchers in protein engineering and directed evolution, particularly those with limited computational expertise or small experimental budgets. The workflow offers a low-barrier entry point for leveraging foundation models. Practitioners in industrial biotechnology and enzyme engineering may find the case studies relevant, though the modest gains reported may limit enthusiasm.

- **Major strengths**
  1. The workflow addresses a genuine practical problem: how to select among many available zero-shot models for a specific protein engineering task.
  2. The two-phase design is conceptually clear and accessible, with a low barrier to adoption for non-experts.
  3. The use of existing experimental datasets from prior engineering campaigns is a pragmatic and resource-efficient approach.
  4. The authors are transparent about limitations, including the challenge of epistasis and the need for expert curation in low-N settings.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "Across diverse benchmark datasets spanning multiple protein properties, PRIZM reliably separated low- from high-performing models using datasets of ~20 labelled variants."
- **Evidence pointer** Section 3.1, Figure 2, Figures S2-S16
- **Concern** The claim of reliable separation at ~20 variants is based on Cohen's d > 0.5, but the manuscript does not report the variability of this metric across the 100 subsampling iterations, nor does it provide confidence intervals or statistical tests. The statement "for seven out of the ten datasets, our workflow successfully identified the model with the highest overall performance" suggests that in three datasets, the best model was not identified even with up to 200 variants. This is a substantial failure rate that is not adequately discussed. The manuscript should report per-dataset results more transparently, including cases where the approach fails.
- **Why it matters** The central claim of the paper is that ~20 variants are sufficient for reliable model selection. If this holds for only 7/10 datasets, the generalizability of the approach is questionable. Readers need to understand when and why the approach fails to make informed decisions about its applicability.
- **Resolution test** Provide per-dataset results showing the success rate of identifying the true best model as a function of low-N dataset size, with confidence intervals. Discuss the characteristics of datasets where the approach fails and provide guidance on how users can detect such cases.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "PRIZM-guided selection identified improved variants, including gains of ~3°C in apparent melting temperature and ~20% higher relative activity."
- **Evidence pointer** Sections 3.2 and 3.3, Figure 3, Figure 4, Tables S2 and S3
- **Concern** The case study results are presented without statistical context. For the SuSy study, only two new variants were tested (L731E and F468I), and the manuscript does not report the experimental error of the Tm measurements. For the GT1 study, the hit rate of ~43% is based on only seven nominated variants, of which two could not be expressed. The improvements reported (0.3°C, 3.0°C, 10.5%, 19.9%, 14.1%) are modest, and it is unclear whether these are within experimental noise. The manuscript should report replicate measurements, standard deviations, and statistical significance.
- **Why it matters** The case studies are the primary demonstration of real-world utility. Without statistical rigor, the improvements could be attributed to experimental noise, and the practical value of the workflow remains unproven.
- **Resolution test** Provide replicate measurements with standard deviations for all reported Tm and activity values. Report p-values or confidence intervals for the improvements relative to WT. If replicates are not available, state this limitation explicitly and temper the claims accordingly.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Methodological clarity
- **Claim pointer** "The performance metrics are added together, resulting in a single performance metric for each zero-shot model."
- **Evidence pointer** Section 2.1.3
- **Concern** The combined metric (Spearman correlation + min-max normalized average precision) is described but not justified. The two components measure different aspects of model performance, and the equal weighting is arbitrary. The manuscript does not explore whether alternative weighting schemes or alternative metrics would lead to different model selections. Additionally, the min-max normalization of average precision depends on the positive-class prevalence, which varies across datasets and thresholds, potentially making the combined metric difficult to interpret.
- **Why it matters** The model selection step is the core of the workflow. If the combined metric is not robust or well-justified, the entire approach is on shaky ground. Users need to understand the properties of the metric to trust the selection.
- **Resolution test** Provide a sensitivity analysis showing how model rankings change with different weighting schemes or alternative metrics. Justify the equal weighting or provide evidence that the selection is robust to this choice.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Comparison to baselines
- **Claim pointer** "PRIZM outperformed the approach of Hie et al. across six of the 10 benchmark datasets."
- **Evidence pointer** Section 3.1, Figure S20
- **Concern** The comparison to the Hie et al. approach is described only in a supplementary figure, and the details of the comparison are not provided in the main text. It is unclear whether the comparison is fair: what parameters were used for the Hie et al. approach? Were the same low-N datasets used? What was the metric for "outperformed"? Additionally, the manuscript does not compare PRIZM to simpler baselines, such as using a single default model (e.g., ESM-1v) without any selection, or using a consensus of all models. Such comparisons are essential to demonstrate that the model selection step adds value.
- **Why it matters** The claim of outperformance is central to the paper's contribution. Without a clear and fair comparison, readers cannot assess whether PRIZM is genuinely better than existing approaches or whether the improvement is marginal.
- **Resolution test** Provide a detailed description of the comparison methodology, including parameters and evaluation metrics. Add comparisons to simpler baselines, such as using a fixed default model or a simple average of all model scores.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Section 2.2, equation for Cohen's d
- **Evidence pointer** Section 2.2
- **Issue** The equation for Cohen's d is presented without a number or proper formatting, and the text refers to "where B¯, σB, W¯, and σW are the means and standard deviations" but the equation itself is not visible in the provided text.
- **Required correction** Ensure the equation is properly formatted and numbered. Clarify whether the standard deviations are pooled or unpooled.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Section 2.6, computational setup
- **Evidence pointer** Section 2.6
- **Issue** The manuscript states that PRIZM is available via Zenodo and GitHub, but does not specify the exact versions of the pre-trained models used, the random seeds for any stochastic processes, or the exact commands to reproduce the results.
- **Required correction** Provide a detailed reproducibility guide, including model versions, random seeds, and example commands. Consider adding a configuration file or script that reproduces all results.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Interpretation
- **Affected element** Section 3.1, model scaling analysis
- **Evidence pointer** Section 3.1, Figure 2C
- **Issue** The statement "increasing the number of model parameters did not necessarily lead to improved performance" is vague. The manuscript should report the actual correlation between model size and performance, and discuss whether any pattern exists.
- **Required correction** Provide a quantitative analysis of the relationship between model size and performance, and discuss implications for model selection.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Section 3.3, GT1 case study
- **Evidence pointer** Section 3.3, Figure 4
- **Issue** The manuscript states that two variants could not be expressed but does not discuss why or whether this is a common issue with the expression system. This information is relevant for assessing the practical utility of the workflow.
- **Required correction** Provide a brief discussion of the expression failure and its implications for the workflow.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Presentation
- **Affected element** Table 1
- **Evidence pointer** Table 1
- **Issue** The table lists 25 models but does not provide a clear description of the model categories or the rationale for including each model. Some models may be redundant or highly correlated.
- **Required correction** Add a brief description of the model categories and the selection criteria. Consider reporting correlations between model scores to justify the diversity of the model set.

## Risk / unsupported claims

1. The claim that "~20 variants are sufficient for PRIZM to reliably distinguish between high- and low-performing models" is not fully supported, as the success rate is 7/10 datasets and the manuscript does not report confidence intervals or failure analysis.
2. The claim that PRIZM "outperformed the approach of Hie et al." is not adequately documented in the main text, and the comparison methodology is not described in sufficient detail.
3. The case study improvements (~3°C, ~20%) are reported without statistical significance testing or experimental error, making the practical significance uncertain.
4. The claim that PRIZM "provides an accessible, data-efficient route" is plausible but not quantitatively supported by comparisons to alternative approaches in terms of user effort or computational cost.
5. The manuscript states that "PRIZM can also be incorporated in such workflows" (i.e., supervised learning pipelines), but no evidence is provided to support this claim.
6. The discussion of model scaling effects is qualitative and not supported by quantitative analysis.
7. The claim that "the best-performing variants, G401F and G401I, perform comparably to the best variants from the original engineering campaign" is based on a single measurement without error bars, making this comparison unreliable.

## Assessment against Nature-style criteria

- **Originality** Moderate. The idea of using low-N data to select among zero-shot models is not entirely new, but the specific two-phase workflow and its systematic evaluation are a useful contribution. The approach is more of a practical engineering solution than a fundamental scientific advance.
- **Scientific importance** Moderate. The work addresses a real bottleneck in applying foundation models to protein engineering, but the demonstrated improvements are modest and the benchmark results are not fully convincing. The approach could be valuable to practitioners, but its impact is likely to be incremental.
- **Interdisciplinary readership** Limited. The manuscript is primarily of interest to computational biologists and protein engineers. The methods and results are unlikely to attract readers from outside these fields.
- **Technical soundness** The core methodology is sound in principle, but the evidence provided is insufficient to fully assess robustness. The lack of statistical rigor in the case studies and the incomplete reporting of benchmark results are significant weaknesses.
- **Readability for nonspecialists** The manuscript is generally well-written and accessible. The workflow is described clearly, and the figures are likely to be helpful. However, some technical details, such as the combined metric, could be explained more clearly.

## Recommendation posture

Currently not established from the provided evidence. The manuscript presents a promising workflow, but the evidence provided is insufficient to support the central claims. The benchmark validation needs more transparent reporting, the case studies need statistical rigor, and the comparison to baselines needs to be more thorough. The authors should address the major concerns before the manuscript can be considered for publication.