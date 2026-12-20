## Review setup
- **Input scope** Full manuscript text (abstract, introduction, methods, results, discussion, availability statement)
- **Assessment boundary** Scientific and technical evaluation of the proposed method, experimental design, reported results, and claims as presented in the provided text. No external data or code verification performed.
- **Shared manuscript claim summary** The authors propose DCAP-PROTAC, a multimodal deep learning framework for predicting PROTAC-induced protein degradation. The framework integrates fragment-level equivariant graph neural networks, a multi-resolution protein sequence encoder (PRISM), linker conformational landscape profiling (LCLP), and pre-trained molecular/protein language model embeddings, fused via dual-stream bidirectional cross-attention. The authors claim state-of-the-art performance on two benchmark datasets (ET-PROTACs and PROTAC-STAN), with ablation studies and matched molecular pair case studies supporting the contribution of LCLP in reducing false-positive predictions.
- **Visible evidence base** Main text tables (Table 1, Table 2), figures referenced (Fig. 1–9), benchmark descriptions, ablation results, case study descriptions. Supplementary sections referenced but not provided.
- **Missing materials affecting confidence** Supplementary sections (S1, S2.1), full figure contents, hyperparameter details, baseline implementation specifics, statistical significance tests, code repository contents, and full dataset details were not available for review.

## Reviewer
- **Overall assessment** The manuscript presents a technically ambitious and well-motivated framework for PROTAC degradation prediction, addressing a genuine gap in the field by incorporating linker conformational ensembles and multi-scale protein semantics. The architecture is thoughtfully designed, and the reported performance improvements over existing baselines are promising. However, several methodological details, evaluation rigor issues, and interpretability concerns need to be addressed before the claims can be fully substantiated. The case study is compelling but limited in scope, and the lack of statistical significance testing and external validation tempers the strength of the conclusions.
- **Who would be interested in the results, and why** Researchers in computational drug discovery, targeted protein degradation, and cheminformatics would find this work relevant. The LCLP module and PRISM encoder offer reusable components for modeling conformational flexibility and protein context, which could extend to other ternary complex prediction tasks or PROTAC design pipelines. The benchmarking results also provide a useful reference point for future method development in this area.
- **Major strengths** 1) The problem is well-motivated, with clear articulation of limitations in existing static or single-scale representations. 2) The LCLP module is a novel contribution that explicitly addresses linker conformational flexibility, a known but under-modeled factor in PROTAC activity. 3) The multi-resolution protein encoder (PRISM) is a sensible design that captures complementary sequence features. 4) The evaluation includes multiple baselines, two benchmarks, ablation studies, and case studies, providing a reasonably comprehensive assessment. 5) The matched molecular pair case study is a valuable addition that demonstrates practical utility beyond aggregate metrics.
- **Major Concerns** 
- **Minor Comments** 
- **Technical failings that need to be addressed before the case is established** R1-M1 (statistical significance), R1-M2 (dataset leakage and generalization), R1-M3 (case study scope and interpretation)
- **Assessment against Nature-style criteria** **Originality**: The LCLP module and the specific integration of conformational ensembles with multi-scale protein semantics are novel contributions, though the overall multimodal architecture follows established trends in the field. **Scientific importance**: The work addresses a relevant problem in targeted protein degradation, and the methodological advances could have practical implications for PROTAC design. However, the demonstrated improvements are incremental and the generalizability remains uncertain. **Interdisciplinary readership**: The work bridges computational chemistry, machine learning, and chemical biology, and would appeal to a broad audience in bioinformatics and drug discovery. **Technical soundness**: The architecture is technically sound, but the evaluation lacks statistical rigor and the case study interpretation is overstated. **Readability for nonspecialists**: The manuscript is generally well-written and accessible, though some methodological details (e.g., LCLP equations) may be dense for a general readership.
- **Recommendation posture** Supportive if technical concerns are resolved, particularly regarding statistical significance testing, dataset leakage analysis, and a more measured interpretation of the case study results.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Statistical rigor
- **Claim pointer** "DCAP-PROTAC achieved the best performance on all six metrics on PROTAC-STAN and on five of the six metrics on ET-PROTACs" (Section 3.1)
- **Evidence pointer** Table 1, Section 3.1
- **Concern** The reported performance improvements are presented as mean values over four random seeds, but no measures of variance (e.g., standard deviation, confidence intervals) or statistical significance tests (e.g., paired t-test, Wilcoxon signed-rank test) are provided. Without this information, it is impossible to determine whether the observed differences between DCAP-PROTAC and the baselines are statistically meaningful or could arise from random variation.
- **Why it matters** In a field where performance differences between methods are often small, statistical rigor is essential to establish that a proposed method genuinely outperforms existing approaches. The absence of significance testing weakens the central claim of the paper and limits its persuasiveness.
- **Resolution test** Provide standard deviations or confidence intervals for all metrics across the four seeds, and perform appropriate statistical tests (e.g., paired tests across the four repetitions) comparing DCAP-PROTAC against each baseline. Report p-values or effect sizes, and discuss whether the improvements are consistent across all repetitions.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Generalization and data leakage
- **Claim pointer** "On both the ET-PROTACs and the larger PROTAC-STAN benchmarks, DCAP-PROTAC outperforms traditional machine-learning and deep-learning baselines" (Abstract and Section 3.1)
- **Evidence pointer** Section 2.1, Section 3.1
- **Concern** The manuscript does not describe how the train/validation/test splits were constructed, particularly whether the splits were performed at the level of individual PROTACs or at the level of POI–PROTAC–E3 triplets. If the same PROTAC or POI appears in both training and test sets, this could lead to data leakage and inflated performance estimates. Additionally, the authors do not report any external validation on independent datasets, which limits confidence in the model's generalizability to new chemical space.
- **Why it matters** Data leakage is a common pitfall in cheminformatics and can lead to overly optimistic results that do not translate to real-world applications. The lack of external validation is particularly concerning given the limited size of the benchmark datasets and the risk of overfitting to dataset-specific patterns.
- **Resolution test** Clarify the splitting strategy, explicitly stating whether any scaffold-based or sequence-similarity-based splitting was used to prevent leakage. If not, perform additional experiments with a more stringent splitting scheme (e.g., split by POI or by PROTAC scaffold) and report the results. Ideally, validate the model on an independent external dataset to demonstrate generalizability.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Case study interpretation
- **Claim pointer** "the integration of the LCLP module successfully identifies unfavorable linker conformations and substantially lowers the scores of the inactive analogs" (Section 3.4)
- **Evidence pointer** Section 3.4, Figures 6–9
- **Concern** The matched molecular pair case study is based on only three pairs (C1, C2, C3) from three target systems. While the results are illustrative, the sample size is too small to draw general conclusions about LCLP's ability to correct false-positive predictions. Furthermore, the correlation analysis in Figure 9 is described as showing "no simple monotonic relationship," which is acknowledged, but the interpretation that LCLP provides "pair-specific conformational information" is speculative given the limited data.
- **Why it matters** The case study is presented as a key supporting evidence for the biological plausibility of the model. However, with only three examples, the findings may not be representative, and the interpretation risks overgeneralization. A more rigorous analysis with a larger set of matched pairs would strengthen the claim.
- **Resolution test** Expand the case study to include a larger number of matched molecular pairs across diverse target systems. If this is not feasible, temper the language in the discussion to clearly acknowledge the exploratory nature of the analysis and avoid overstating the conclusions.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Model training details
- **Evidence pointer** Section 2.5, Section 3.1
- **Issue** The manuscript does not specify key hyperparameters (e.g., learning rate, batch size, number of epochs, optimizer, early stopping criteria) for the model and baselines. This information is essential for reproducibility and for fair comparison across methods.
- **Required correction** Provide a table or supplementary section listing all hyperparameters for DCAP-PROTAC and each baseline, along with the hardware and software environment used for training.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Clarity of methodology
- **Affected element** LCLP module description
- **Evidence pointer** Section 2.4.1
- **Issue** The description of the LCLP module is dense and some steps are unclear, particularly the "latent-space projection" phase and how the zero-padding to 64 dimensions interacts with the feedforward encoder. The relationship between the LCLP descriptor vector and the downstream attention mechanism could be explained more explicitly.
- **Required correction** Expand the description of the LCLP pipeline, possibly with a small schematic or pseudocode, to clarify the data flow from raw conformer ensembles to the final embedding vector.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Baseline selection
- **Affected element** Comparison set
- **Evidence pointer** Section 3.1, Table 1
- **Issue** The baseline set includes traditional machine learning and deep learning models, but it is unclear whether more recent PROTAC-specific predictors (e.g., those incorporating ternary complex structural information) are included. The choice of baselines may not fully represent the current state of the art.
- **Required correction** Clarify the rationale for baseline selection and, if applicable, include more recent PROTAC-specific methods in the comparison. If such methods are excluded for practical reasons, state this explicitly.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Figure quality
- **Affected element** Figures 4 and 5
- **Evidence pointer** Section 3.3
- **Issue** The text describes distributions and feature-space visualizations, but the figures themselves are not available for review. It is unclear whether the visualizations are informative and whether the claims about "reshaping" the feature space are visually supported.
- **Required correction** Ensure that Figures 4 and 5 are clear, well-labeled, and directly support the claims made in the text. Consider adding quantitative measures (e.g., silhouette score) to complement the visual analysis.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Availability statement
- **Affected element** Code and data links
- **Evidence pointer** Availability section
- **Issue** The availability statement provides links to Code Ocean and GitHub, but it is not stated whether the code is versioned, documented, or accompanied by usage instructions. Additionally, the dataset links are not described in detail.
- **Required correction** Provide a brief description of the repository contents, including any dependencies, usage examples, and a license. Ensure that the datasets are accessible and clearly described.

## Risk / unsupported claims
- The claim that LCLP "captures activity boundaries consistent with experimental changes in degradation" (Section 3.4) is based on only three matched pairs and is not statistically supported.
- The statement that "DCAP-PROTAC provides a conformationally informed bioinformatics framework for more reliable prediction of PROTACs activity" (Abstract) is a general claim that is not fully substantiated without external validation.
- The assertion that "the heterogeneous components in the framework provide complementary information" (Section 3.2) is supported by ablation results, but the magnitude of the contributions varies by metric and dataset, and the practical significance of these differences is not discussed.
- The claim that "no test information influenced training or hyperparameter tuning" (Section 3.1) is stated but not verifiable from the provided text; the exact procedure for model selection and early stopping is not described in sufficient detail.