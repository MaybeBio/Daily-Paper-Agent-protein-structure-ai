## Review setup
- **Input scope** Full manuscript text (abstract, methods, results, discussion, resource availability, declarations)
- **Assessment boundary** Scientific claims, methodological soundness, benchmark design, statistical interpretation, and reproducibility as presented in the provided text
- **Shared manuscript claim summary** The authors introduce FLAb2, a large public benchmark of antibody developability data, and evaluate 30 AI and biophysical models for zero-shot and few-shot prediction across seven developability properties. They report that most models fail to produce statistically significant correlations, that no model performs well across all properties, that fine-tuning with sufficient data helps for some properties, that simple one-hot encodings can match billion-parameter models with enough data, and that germline distance accounts for a substantial fraction of apparent predictive power in language models.
- **Visible evidence base** Main text figures referenced (Figures 1–9), supplementary tables and figures referenced (Tables S1–S36, Figures S1–S14), Methods S1, and GitHub/Zenodo data availability statements
- **Missing materials affecting confidence** Supplementary figures and tables not provided; Methods S1 not provided; exact dataset compositions and per-dataset statistics not fully described in main text; statistical methodology for partial correlation not detailed; fine-tuning hyperparameters and computational resources only partially described

## Reviewer

- **Overall assessment** This manuscript addresses a timely and important question: whether current protein AI models can reliably predict antibody developability properties. The scale of the curated benchmark (over 4 million antibodies, 32 studies, 7 properties) represents a substantial community resource. The central finding, that most models fail to produce statistically significant correlations and that no model excels across all properties, is sobering and likely to influence future work in the field. The analysis of germline distance as a confounder is particularly valuable. However, several methodological details are not fully visible from the provided text, and the statistical framework for comparing models across heterogeneous datasets requires clarification. The manuscript would benefit from a more explicit treatment of multiple testing, dataset quality weighting, and the practical implications of the observed performance levels.

- **Who would be interested in the results, and why** Researchers developing protein language models and antibody design tools will find the benchmark and evaluation protocol directly relevant to their work. Experimental antibody engineers seeking computational filters for developability screening will be interested in the practical performance estimates. The finding that simple one-hot encodings can match billion-parameter models with sufficient data has implications for practitioners with limited computational resources. The germline distance analysis will interest those studying what protein language models actually learn. The benchmark itself will serve as a standard evaluation resource for the antibody design community.

- **Major strengths**
  1. The scale and diversity of the curated benchmark data represent a significant community contribution.
  2. The evaluation spans a broad range of model architectures, including language models, inverse folding models, structure predictors, and physics-based baselines.
  3. The distinction between intrinsic and extrinsic developability properties provides a useful conceptual framework.
  4. The germline distance partial correlation analysis offers a mechanistic explanation for apparent predictive power.
  5. The few-shot evaluation with fine-tuning provides practical guidance for practitioners.
  6. The sensitivity analyses (threshold variation, jackknife resampling) demonstrate methodological care.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Statistical rigor
- **Claim pointer** "Most (80%) fail to produce statistically significant correlations" and "No model performs well across all properties"
- **Evidence pointer** Figure 5, Tables S1, S3
- **Concern** The manuscript reports counts of statistically significant correlations across datasets but does not describe how multiple testing is handled. With 30 models evaluated across 223 datasets, the expected number of false-positive correlations at p < 0.05 is substantial. The threshold-based filtering (e.g., requiring five significant model-dataset correlations per dataset) partially mitigates this, but the overall false discovery rate across the full matrix of model-dataset pairs is not reported. Additionally, the p-values are described as "raw" and not corrected, which is acknowledged, but the implications for the headline claim that "80% fail" are not discussed. If the significance threshold were adjusted for multiple comparisons, the failure rate could be even higher, which would strengthen the conclusion, but this analysis is not presented.
- **Why it matters** The central quantitative claim of the paper depends on the statistical significance framework. Without a clear treatment of multiple testing, readers cannot assess whether the reported failure rate is robust or an artifact of the chosen threshold.
- **Resolution test** Provide a multiple-testing correction analysis (e.g., Benjamini-Hochberg FDR) across all model-dataset pairs and report the proportion of models with at least one significant correlation after correction. Alternatively, justify why raw p-values are appropriate for this benchmark context.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Benchmark validity
- **Claim pointer** "FLAb2, the largest public benchmark for therapeutic antibody design, comprising developability data for over 4 million antibodies across 32 studies"
- **Evidence pointer** Figure 2, Table S1, Methods S1
- **Concern** The manuscript states that most datasets are small (2–20 sequences) and that no collected datasets are both large and diverse. The benchmark aggregates data from 32 studies with different assays, measurement protocols, and quality levels. The authors acknowledge this heterogeneity but do not describe how dataset quality is assessed or weighted in the analysis. The claim that FLAb2 is "the largest public benchmark" is based on total data points, but the usable data for meaningful model evaluation may be considerably smaller once quality filters and minimum size thresholds are applied. The relationship between total data volume and the effective evaluation power is not quantified.
- **Why it matters** The benchmark's value as a community resource depends on the quality and usability of the data, not just the raw count. If most datasets are too small or noisy for reliable evaluation, the headline claim of scale may overstate the practical utility.
- **Resolution test** Provide a breakdown of dataset sizes after quality filtering, report the number of datasets meeting minimum thresholds for reliable correlation estimation, and describe any quality scoring or weighting scheme applied to the data.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Interpretability of findings
- **Claim pointer** "Partial correlation analysis shows that germline distance accounts for ∼37% of language models' apparent predictive power"
- **Evidence pointer** Figure 7, Tables S14, S15, Methods S1
- **Concern** The partial correlation analysis is a key finding, but the methodology is not fully described in the main text. It is unclear how germline distance is computed (which germline reference, which distance metric, whether the distance is computed per-chain or for the full antibody), how the partial correlation is calculated (Pearson or Spearman partial correlation), and whether the analysis controls for other potential confounders beyond germline distance. The 37.4% figure is presented as an average across models and datasets, but the variance across conditions is not reported. The statement that physics-based models were "significantly less affected" (12.5%) lacks a statistical test for the difference.
- **Why it matters** This finding has important implications for interpreting what language models learn and for designing better models. If the methodology is not transparent, the result cannot be reproduced or extended by other groups.
- **Resolution test** Provide a detailed description of the germline distance calculation, the partial correlation method, and the statistical comparison between language models and physics-based models. Report the distribution of partial correlation reductions across models and datasets.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Practical relevance
- **Claim pointer** "With enough data (10^3 points), a fine-tuned one-hot encoding model matches billion-parameter models"
- **Evidence pointer** Figure 9, Tables S27–S32
- **Concern** This is a practically important finding, but the conditions under which it holds are not fully specified. The statement "with enough data" is vague: the threshold of 10^3 points is mentioned, but it is unclear whether this applies uniformly across all developability properties, whether the comparison controls for model capacity and training compute, and whether the one-hot model performance is evaluated on the same datasets as the billion-parameter models. The practical recommendation that "training an MLP on one-hot encodings may suffice" for large datasets needs qualification regarding which properties and which data regimes this applies to.
- **Why it matters** Practitioners may use this finding to choose between simple and complex models. If the conditions are not clearly specified, the recommendation could be misapplied.
- **Resolution test** Provide a more detailed breakdown of the data threshold effect by property, report the variance across datasets at each size range, and clarify whether the comparison controls for training compute and hyperparameter optimization.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Completeness of evaluation
- **Claim pointer** "Evaluating 30 AI and biophysical models"
- **Evidence pointer** Table S2, Methods S1
- **Concern** The manuscript evaluates 30 models, but the selection criteria are not described. It is unclear whether these represent all publicly available models suitable for this task, a curated subset, or a convenience sample. The absence of certain model families (e.g., recent large language models such as ESM3, or antibody-specific models released after a certain date) is not discussed. The computational feasibility of running each model is mentioned as a consideration, but the trade-off between model coverage and computational cost is not quantified.
- **Why it matters** The generalizability of the conclusions depends on the representativeness of the model set. If important model families are missing, the claim that "protein AI models cannot yet consistently predict developability properties" may be too broad.
- **Resolution test** Describe the model selection criteria, discuss any excluded model families and the reasons for exclusion, and acknowledge the temporal cutoff for model inclusion.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Terminology
- **Evidence pointer** Throughout
- **Issue** The term "developability" is used to encompass both intrinsic biophysical properties (thermostability, aggregation) and extrinsic properties (immunogenicity, pharmacokinetics). The authors acknowledge this simplification but the term is used inconsistently in places, sometimes referring to all seven properties and sometimes to a subset.
- **Required correction** Define the scope of "developability" explicitly at first use and use consistent terminology throughout, or introduce a distinction between "intrinsic" and "extrinsic" developability properties in the abstract and results.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Data availability
- **Evidence pointer** Data and code availability section
- **Issue** The manuscript states that some datasets cannot be redistributed and must be accessed directly from the providers. The instructions for accessing these datasets are brief and may not be sufficient for full reproduction.
- **Required Correction** Provide more detailed instructions for accessing the non-redistributable datasets, including any registration requirements or approval processes.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Effect sizes
- **Evidence pointer** Figures 5–8, Tables S5–S32
- **Issue** The manuscript focuses on statistical significance (p < 0.05) and reports correlation coefficients, but does not consistently report confidence intervals for the correlation estimates. Given the small size of many datasets, confidence intervals would help readers assess the precision of the reported correlations.
- **Required Correction** Report confidence intervals for key correlation estimates, particularly for the headline findings regarding best-performing models.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Interpretation
- **Affected element** Negative results
- **Evidence pointer** Results section
- **Issue** The manuscript reports that most models fail to produce significant correlations but does not discuss whether this reflects model limitations, data quality issues, or fundamental unpredictability of the properties. The discussion touches on this but could be more explicit about the alternative explanations.
- **Required Correction** Add a paragraph in the discussion that explicitly considers data quality, assay noise, and fundamental limits of predictability as alternative explanations for the observed poor performance.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Presentation
- **Affected element** Figures
- **Evidence pointer** Figures 5–9
- **Issue** The manuscript references multiple supplementary figures and tables but the main text figures do not include error bars or measures of variability for the reported correlations. This makes it difficult to assess the stability of the model rankings.
- **Required Correction** Add error bars or shaded regions to key figures where feasible, or explicitly state in the figure legends where variability is not shown.

- **Technical failings that need to be addressed before the case is established**
  1. Multiple testing correction across the model-dataset correlation matrix is not described (R1-M1).
  2. Dataset quality assessment and weighting are not described (R1-M2).
  3. Germline distance calculation and partial correlation methodology are not fully specified (R1-M3).
  4. The conditions for the one-hot encoding finding are not fully specified (R1-M4).
  5. Model selection criteria are not described (R1-M5).

- **Assessment against Nature-style criteria**
  - **Originality**: The benchmark itself is a novel contribution, and the systematic evaluation of a large model set across multiple developability properties is not available elsewhere. The germline distance analysis provides a new mechanistic insight. The finding that simple models match large models with sufficient data is an important and non-obvious result.
  - **Scientific importance**: The question of whether AI models can predict antibody developability is of direct relevance to therapeutic antibody development, a multi-billion dollar industry. The negative results reported here are important for calibrating expectations and guiding future research. The benchmark will be a lasting resource.
  - **Interdisciplinary readership**: The work bridges machine learning, protein engineering, and biopharmaceutical development. The findings are likely to be of interest to researchers in all three communities. The writing is generally accessible, though some sections assume familiarity with protein language model architectures.
  - **Technical soundness**: The evaluation protocol is generally well-designed, with appropriate use of Spearman correlations, threshold-based filtering, and sensitivity analyses. However, the statistical framework has gaps (multiple testing, dataset quality weighting) that need to be addressed. The partial correlation analysis requires more methodological detail.
  - **Readability for nonspecialists**: The abstract and introduction are accessible. The results section is dense but organized by property and model type. The discussion provides useful context. Some figures are complex and may be difficult for nonspecialists to interpret without careful study.

- **Recommendation posture** Supportive if technical concerns are resolved. The benchmark is a valuable contribution, and the main findings are likely to be robust, but the statistical framework needs to be clarified and the partial correlation methodology must be fully described before the case is fully established. The manuscript would be strengthened by addressing the multiple testing issue and providing more detail on dataset quality and model selection.