## Review setup
- **Input scope** Full manuscript text (abstract, introduction, methods, results, discussion, conclusion) as provided
- **Assessment boundary** Scientific content, methodological rigor, validity of claims relative to presented evidence, and suitability for a broad interdisciplinary audience
- **Shared manuscript claim summary** The authors benchmark molecular docking methods and AlphaFold3 for predicting influenza A virus hemagglutinin- and neuraminidase-antibody complex structures, and evaluate whether AF3 confidence metrics can discriminate binding versus nonbinding antibody-antigen pairs
- **Visible evidence base** Text descriptions of results, figures referenced (Fig 2-7, S1-S8), tables referenced (S1-S9), equations (1)-(7), methodological descriptions
- **Missing materials affecting confidence** Actual figures and supplementary tables not provided; numerical data underlying reported statistics not available; docking pose coordinates not inspectable; AF3 input/output JSON files not available; ELISA raw data not available

## Reviewer

- **Overall assessment** This manuscript addresses a timely and practically important question: how well do current computational methods perform for antibody-antigen complex prediction specifically for influenza A virus targets, and can AF3 confidence metrics serve as proxies for binding. The study design is reasonable, with a clear distinction between bound-bound redocking, model-bound docking, and sequence-based end-to-end prediction. The inclusion of experimental ELISA data for 8 antibodies across HA subtypes adds practical relevance. However, several concerns limit the strength of the conclusions as currently presented. The reported AF3 success rate of 49.06% on the 53-complex dataset is presented without sufficient context regarding how this compares to expectations for this system, and the claim that AF3 confidence metrics "could help discriminate" binding versus nonbinding pairs is based on a very small dataset (8 antibodies) with wide confidence intervals. The CHIKV case study is explicitly acknowledged as illustrative but its inclusion in the abstract-adjacent framing may overstate generalizability. The analysis of why model-bound docking fails, attributed to CDR conformational deviations, is plausible but the quantitative link between specific structural deviations and docking failure is not rigorously established. The manuscript would benefit from clearer reporting of the distribution of outcomes, not just aggregate statistics, and from a more careful discussion of what "success" means in practical antibody discovery contexts.

- **Who would be interested in the results, and why** Computational structural biologists developing and benchmarking protein-protein interaction prediction methods; antibody engineers and therapeutic antibody developers targeting influenza A virus; researchers using AlphaFold3 for complex prediction who need guidance on expected performance and limitations; bioinformaticians working on virtual screening of antibodies. The practical benchmarking against a disease-relevant antigen system with experimental validation makes the results directly actionable for these groups.

- **Major strengths** 
  1. The study addresses a specific, practically important gap: systematic evaluation of docking and AF3 for IAV antibody-antigen complexes, rather than generic benchmarks
  2. The three-tiered evaluation design (bound-bound, model-bound, sequence-based) cleanly isolates sources of error
  3. Inclusion of experimental ELISA binding data provides a real-world validation dimension beyond structural metrics
  4. The analysis of AF3 confidence metrics (ipTM, pTM, PAE) as potential binding discriminators is novel and practically relevant
  5. The temporal holdout design for the 53-complex dataset (structures released after AF3 launch) addresses concerns about training data leakage

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Statistical rigor and uncertainty quantification
- **Claim pointer** "AF3 achieved a prediction success rate of 49.06%, with a 95% Wilson CI of [36.12%–62.12%]" and "ipTM, pTM, and rPAE were unable to accurately predict the experimental binding activity" for several antibodies
- **Evidence pointer** Results section "AF3 yields higher-quality poses compared to model docking"; Figure 3A and B; Figure 6B to D
- **Concern** The reported success rates and AUROC values are presented as point estimates with confidence intervals, but the manuscript does not report the full distribution of outcomes across the 53 targets. For the binding discrimination analysis, only 8 antibodies are used, and the AUROC confidence intervals are extremely wide (e.g., 0.476 to 0.893 for ipTM at 1.0 μg/ml). The claim that confidence metrics "could help discriminate" binding versus nonbinding pairs is based on a very small sample with substantial uncertainty. The manuscript does not report whether the observed AUROC values are statistically significantly different from 0.5.
- **Why it matters** The practical utility of AF3 confidence metrics for antibody screening depends on whether the discrimination is robust, not just present in a small sample. Wide confidence intervals and small sample sizes mean the effect size is poorly constrained, and the manuscript's framing overstates the reliability of this finding.
- **Resolution test** Report per-antibody and per-antigen results in full, including the number of binding and nonbinding pairs. Provide statistical tests comparing AUROC to 0.5, and report the sensitivity and specificity at clinically relevant thresholds. If possible, expand the experimental dataset or clearly state the limitations of drawing conclusions from 8 antibodies.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** No
- **Axis** Methodological completeness and reproducibility
- **Claim pointer** "We evaluated the optimal performance of docking methods in reconstructing complex structures through a global redocking task involving 156 antibody cases" and "model-bound docking using predicted antibody models and sequence-based complex prediction by AlphaFold3"
- **Evidence pointer** Methods section "Docking methods", "Antibody structure prediction", "Antigen-antibody complex prediction with AF3"
- **Concern** The manuscript does not report several critical methodological details needed for reproducibility: (1) the specific version and parameters of AlphaFold3 used beyond "v3.0.0" is mentioned but the full model configuration is not described; (2) for HDOCK, the specific scoring function version and whether any post-processing was applied is unclear; (3) the criteria for defining "success" beyond DockQ > 0.23 are not fully specified for the model-bound docking scenario; (4) the manuscript states that "no binding-site residues were specified" for HDOCK, but it is unclear whether this was also true for the AF3 runs, where the input JSON structure could influence results; (5) the computational resources and runtime for AF3 predictions are not reported, which is relevant for practical applicability.
- **Why it matters** Reproducibility is a core requirement for benchmarking studies. Without complete methodological detail, other researchers cannot replicate the results or apply the same protocol to their own targets. The practical guidance the authors aim to provide depends on the specific configurations tested.
- **Resolution test** Provide a complete description of all software versions, parameters, and computational resources in the supplementary materials. Include the exact AF3 input JSON format used. Report runtimes and resource requirements. Specify all post-processing steps applied to raw predictions.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Interpretation and generalizability of findings
- **Claim pointer** "This study delineates the performance boundaries and applicable scenarios of existing molecular docking and AlphaFold3, providing a reference for the structural predictions involved in the development and rational design of therapeutic antibodies against IAV"
- **Evidence pointer** Discussion section; Conclusion section
- **Concern** The manuscript's central conclusion about "performance boundaries" is drawn from a dataset that is heavily skewed toward certain influenza subtypes and antibody types. The 156-complex dataset composition is not fully characterized (e.g., how many unique antibodies, how many unique HA/NA subtypes, how many clades). The 53-complex temporal holdout is small, and the manuscript does not report how representative it is of the broader IAV antibody space. The claim that findings provide a "reference" for therapeutic antibody development implies broader applicability than the data can support, particularly given the acknowledged limitations with model-bound docking.
- **Why it matters** Overgeneralization from a limited benchmark could mislead researchers working on subtypes or antibody formats not well represented in the dataset. The practical value of the study depends on understanding its coverage and limitations.
- **Resolution test** Provide a detailed breakdown of the dataset composition (subtypes, antibody germlines, epitope classes, year of structure determination). Discuss how the results might generalize to underrepresented categories. If the dataset is not comprehensive, state this limitation explicitly and temper the conclusions accordingly.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Experimental validation scope
- **Claim pointer** "through binding activity experimental data from 8 anti-IAV antibodies against different hemagglutinin subtypes, we found that the interface predicted template modeling score of the AlphaFold3-predicted structures was associated with, and could help discriminate, binding versus nonbinding pairs in this dataset"
- **Evidence pointer** Results section "Using antigen-antibody models to discriminate binding versus nonbinding pairs in this dataset"; Figure 6; Table S9
- **Concern** The experimental validation is limited to 8 antibodies tested against 8 HA subtypes at 2 concentrations. The manuscript does not report the dynamic range of the ELISA signal, the reproducibility of the measurements, or whether the antibodies were tested in a blinded manner relative to the computational predictions. The correlation analysis between OD values and confidence metrics is presented as descriptive, but the manuscript does not report whether these correlations are statistically significant after accounting for multiple comparisons.
- **Why it matters** The claim that AF3 confidence metrics can discriminate binding from nonbinding pairs is the most practically actionable finding, but it rests on a small experimental dataset. Without information on measurement reliability and statistical significance, the robustness of this finding is unclear.
- **Resolution test** Report ELISA raw data, including replicate measurements and variability. Provide statistical significance tests for the correlations and AUROC values. If the sample size is too small for robust inference, state this explicitly and frame the finding as preliminary.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of presentation
- **Affected element** Figure 2C description
- **Evidence pointer** Results section "Experimentally determined structure docking yields high-quality poses"
- **Issue** The text states "We redocked the complexes in 156 complexes experimentally determined structures" which is grammatically awkward and unclear. The sentence structure obscures whether the redocking was performed on all 156 complexes or a subset.
- **Required correction** Revise to "We redocked all 156 experimentally determined antibody-antigen complexes" or similar clear phrasing.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Confidence intervals for success rates
- **Evidence pointer** Results section "AF3 yields higher-quality poses compared to model docking"
- **Issue** The manuscript reports Wilson confidence intervals for the AF3 success rate but does not report confidence intervals for the HDOCK success rates or for the differences between methods. This makes it difficult to assess whether the observed differences are statistically meaningful.
- **Required correction** Report confidence intervals for all key success rates and for the differences between methods, or state why such intervals are not applicable.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Terminology consistency
- **Affected element** "model-bound docking" vs "bound-bound redocking"
- **Evidence pointer** Throughout Results and Discussion
- **Issue** The distinction between "model-bound docking" (using predicted antibody models) and "bound-bound redocking" (using experimental structures) is clear conceptually, but the terminology is used inconsistently in places, with "model docking" appearing without the "bound" qualifier.
- **Required correction** Standardize terminology throughout, defining each term at first use and using consistently thereafter.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Literature context
- **Affected element** Discussion of AF3 performance relative to prior benchmarks
- **Evidence pointer** Discussion section
- **Issue** The manuscript compares AF3 performance on the IAV dataset to the general AACBench dataset and nanobody datasets, but does not discuss how the AF3 version used here (v3.0.0) compares to other versions or to the AlphaFold3 server version, which may have different performance characteristics.
- **Required correction** Add a brief discussion of version differences and their potential impact on the reported results.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Figure accessibility
- **Affected element** Figures 2-7
- **Evidence pointer** All Results sections
- **Issue** The manuscript references many figures but the text does not always clearly explain what the reader should take away from each panel. For example, Figure 3D-F are described in terms of statistical differences but the specific visual patterns are not described.
- **Required correction** Add brief descriptions of the key visual patterns in each figure panel to guide reader interpretation.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Data availability completeness
- **Affected element** Data Availability statement
- **Evidence pointer** Data Availability section
- **Issue** The statement says data are available in a GitHub repository, but the specific contents of the repository are not described. It is unclear whether the repository contains only code, or also the input files, output files, and analysis scripts needed to reproduce all results.
- **Required correction** Describe the repository contents in detail, including directory structure and file formats.

## Risk / unsupported claims
- The claim that AF3 confidence metrics "could help discriminate" binding versus nonbinding pairs is based on only 8 antibodies with wide confidence intervals; this should be framed as preliminary
- The CHIKV case study is acknowledged as illustrative, but its presence in the manuscript may lead readers to overgeneralize the applicability of AF3 confidence metrics beyond influenza
- The statement that "AF3 better captures the global antibody conformation in the antigen-bound state" is based on TM-score comparisons, but the manuscript does not report whether the differences are statistically significant across the full dataset
- The claim that "HDOCK's limited capacity to accommodate subtle conformational differences" explains the performance collapse with modeled antibodies is plausible but not directly tested; alternative explanations (e.g., scoring function limitations, sampling inadequacy) are not excluded
- The manuscript states that the 53-complex dataset was released "after the launch of AF3" but does not rigorously demonstrate that these structures were not used in AF3 training, which is a known limitation of such temporal holdout designs
- The reported AUROC values for individual HA subtypes (e.g., H10 with 1.000) are based on very small numbers of observations and should not be interpreted as reliable estimates of discrimination performance