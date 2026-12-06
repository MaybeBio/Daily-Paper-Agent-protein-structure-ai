## Review setup
- **Input scope** Full manuscript text (abstract, introduction, methods, results, discussion, conclusions) as provided
- **Assessment boundary** Scientific content, methodological soundness, claims vs. evidence, and presentation quality of the described virtual screening framework
- **Shared manuscript claim summary** The authors present G-screen, a scalable protein-aware virtual screening method that uses flexible ligand alignment (G-align) to generate pose hypotheses, followed by protein-aware pharmacophore scoring. They claim practical screening performance comparable to established methods across DUD-E, LIT-PCBA, and MUV benchmarks, with millisecond-scale per-molecule runtimes under multi-threaded execution, positioning G-screen as a prefilter between ligand-based and docking-based approaches.
- **Visible evidence base** Benchmark results on DUD-E, LIT-PCBA, and MUV datasets; alignment accuracy and runtime comparisons (Table 2); screening performance metrics (Table 3); computational efficiency analyses (Figure 6); hierarchical workflow results (Figure 7); robustness analyses (Tables S1, S4, S5; Figures S1, S3, S4); case studies (Figures 9, 10); alignment quality analyses (Figure 11)
- **Missing materials affecting confidence** Full supplementary information (Method S1–S5, Tables S1–S5, Figures S1–S7) not provided; exact software versions and parameters for baseline methods not fully specified; statistical significance testing details for main benchmark comparisons not described; details on the AlphaFold3 prediction protocol not provided

## Reviewer

### Overall assessment
This manuscript describes a practical and timely contribution to the virtual screening methodology landscape. The core idea of combining fast flexible ligand alignment with protein-aware pharmacophore scoring is sensible and addresses a genuine gap between purely ligand-based methods and computationally expensive docking. The benchmark results are presented with appropriate caveats, and the computational efficiency claims are well-supported by the data shown. However, several technical aspects require clarification and additional analysis before the case is fully established, particularly regarding the statistical robustness of performance comparisons, the handling of dataset-specific biases, and the generalizability of the method beyond the tested conditions.

### Who would be interested in the results, and why
Computational chemists and drug discovery researchers working on ultra-large library screening would be the primary audience. The method offers a practical middle ground between fast ligand-based similarity searches and slow docking-based approaches. Researchers developing virtual screening pipelines for industrial applications would find the scalability and free availability particularly attractive. The methodological community interested in alignment algorithms and pharmacophore modeling would also benefit from the detailed description of G-align.

### Major strengths
1. The method addresses a real and timely problem: the need for protein-aware screening at ultra-large scale.
2. The algorithmic improvements to G-align over CSAlign are clearly described and well-motivated.
3. The benchmark design includes datasets with varying levels of difficulty and bias, which strengthens the evaluation.
4. The computational efficiency analysis is thorough, including memory scaling behavior and parallel performance.
5. The hierarchical workflow demonstration provides practical guidance for real-world deployment.
6. The robustness analyses (cross-template, AF3-predicted structures) add valuable context for applicability.
7. The method is freely available, supporting reproducibility and adoption.

### Who would be interested in the results, and why
Computational chemists and drug discovery researchers working on ultra-large library screening would be the primary audience. The method offers a practical middle ground between fast ligand-based similarity searches and slow docking-based approaches. Researchers developing virtual screening pipelines for industrial applications would find the scalability and free availability particularly attractive. The methodological community interested in alignment algorithms and pharmacophore modeling would also benefit from the detailed description of G-align.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Statistical rigor of performance comparisons
- **Claim pointer** The manuscript claims that G-screen provides "practical protein-aware screening performance" and "useful early enrichment" compared with established methods across the three benchmark datasets.
- **Evidence pointer** Table 3; Section "Screening performance across DUD-E, LIT-PCBA, and MUV"
- **Concern** The performance comparisons in Table 3 are presented as point estimates without any measure of variability or statistical significance. For example, on DUD-E, GS-SP achieves EF1% of 14.38 versus 20.87 for Flexi-LS-align, but it is unclear whether this difference is meaningful given potential variance across targets. Similarly, on LIT-PCBA, the AUROC differences between methods (0.53–0.59) are small, and without confidence intervals or per-target breakdowns, the reader cannot assess whether these differences are robust or within noise. The manuscript mentions paired Wilcoxon tests only for the cross-template subset analysis, not for the main benchmark comparisons.
- **Why it matters** Virtual screening benchmarks are known to be sensitive to dataset composition and target-specific effects. Without statistical assessment, the reader cannot determine whether the reported performance differences reflect genuine methodological advantages or target-specific artifacts. This is particularly important for a method positioned as a practical alternative to existing approaches.
- **Resolution test** Provide per-target performance distributions (e.g., box plots or scatter plots) for each method and dataset, and report paired statistical tests (e.g., Wilcoxon signed-rank) with multiple-testing correction for the main benchmark comparisons. Alternatively, provide bootstrap confidence intervals for the aggregate metrics.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Baseline method configuration and fairness
- **Claim pointer** The manuscript compares G-screen against Flexi-LS-align, PharmaGist, and AutoDock Vina, implying these are representative baselines for ligand-based and docking-based approaches.
- **Evidence pointer** Table 3; Section "Screening performance across DUD-E, LIT-PCBA, and MUV"
- **Concern** The configuration of baseline methods is not described in sufficient detail. For AutoDock Vina, the manuscript does not specify the exhaustiveness setting, scoring function version, or whether protein flexibility was considered. For PharmaGist, the parameter settings and the number of pharmacophore features used are not stated. For Flexi-LS-align, the "default" versus "modified" options are mentioned in Table 2 but not clearly defined in the context of the screening benchmark. These details matter because baseline performance can vary substantially with configuration, and the comparison may be perceived as unfair if baselines are not optimally configured.
- **Why it matters** The positioning of G-screen as a practical alternative to docking and ligand-based methods depends on a fair comparison. If baselines are not optimally configured, the performance claims may overstate the advantages of G-screen. Conversely, if baselines are well-configured, the claims are strengthened. The current level of detail does not allow the reader to make this assessment.
- **Resolution test** Provide complete configuration details for all baseline methods, including software versions, parameter settings, and any preprocessing steps. If default parameters were used, state this explicitly and justify why defaults are appropriate for the comparison.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Generalizability of the dynamic weighting scheme
- **Claim pointer** The combined score uses a dynamic weighting scheme (Equation 3) where the weight w is determined by the ECFP4 Tanimoto similarity between the query and reference ligand, with w = 0.9 for similarity ≥ 0.25, w = 6(similarity − 0.1) for 0.1 ≤ similarity < 0.25, and w = 0 otherwise.
- **Evidence pointer** Equation 3; Section "Screening performance across DUD-E, LIT-PCBA, and MUV"
- **Concern** The dynamic weighting scheme introduces a threshold at similarity = 0.25 where the weight drops discontinuously from 0.9 to 6(similarity − 0.1). At similarity = 0.25, the weight is 0.9, but just below this threshold, the weight drops to 0.84, creating a discontinuity in the scoring function. This could lead to ranking instabilities for molecules near the threshold. Additionally, the choice of 0.25 as the threshold and the linear interpolation function appear arbitrary and are not justified or validated. The manuscript does not report sensitivity analysis for these parameters.
- **Why it matters** The dynamic weighting is a key component of the method's claimed advantage in balancing shape and pharmacophore information. If the weighting scheme is not robust to small changes in similarity values, the method's rankings could be unstable for molecules near the threshold, potentially affecting screening performance in practice. The lack of sensitivity analysis makes it difficult to assess whether the specific functional form is essential or incidental.
- **Resolution test** Provide a sensitivity analysis showing how screening performance varies with the threshold value and the functional form of the weighting scheme. Alternatively, demonstrate that the discontinuity does not affect rankings in practice by analyzing the distribution of similarity values near the threshold in the benchmark datasets.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Comparison with modern deep learning approaches
- **Claim pointer** The manuscript positions G-screen as a scalable protein-aware prefilter and compares it with classical methods (Flexi-LS-align, PharmaGist, AutoDock Vina), but does not compare with recent deep learning-based virtual screening approaches.
- **Evidence pointer** Section "Screening performance across DUD-E, LIT-PCBA, and MUV"; Table 3
- **Concern** The introduction mentions recent AI-based methods including AlphaFold3 and deep learning-based pose prediction, and the manuscript includes a contextual comparison with AlphaFold3-like methods (Table S3). However, the main benchmark comparison does not include any deep learning-based screening methods. Given the rapid progress in this area, the reader may wonder how G-screen compares with modern learned approaches in terms of both accuracy and speed. The contextual comparison in Table S3 is limited to five LIT-PCBA targets and is described as not a controlled comparison, which limits its informativeness.
- **Why it matters** The virtual screening field is rapidly evolving, and the practical value of a new method depends on its performance relative to the current state of the art, which increasingly includes deep learning approaches. Without a more systematic comparison, the positioning of G-screen as a practical alternative may be incomplete.
- **Resolution test** Include a more systematic comparison with at least one or two representative deep learning-based screening methods on the same benchmark datasets, even if only as a supplementary analysis. If computational constraints prevent full benchmarking, provide a more extensive contextual comparison with clearly stated limitations.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Practical utility of the hierarchical workflow analysis
- **Claim pointer** The hierarchical workflow analysis (Figure 7) claims that GS-SP pre-filtering followed by baseline tie-breaking "generally preserved or improved EF1%" relative to applying baselines to the full library, with substantial computational speedups.
- **Evidence pointer** Figure 7; Section "Hierarchical screening workflow for ultra-large virtual screening"
- **Concern** The hierarchical workflow analysis uses a tie-breaking approach where the baseline method is applied only to molecules with identical GS-SP scores within the top 1% region. This is an unusual design choice. In practice, a hierarchical workflow would typically apply the downstream method to the top N% of molecules ranked by the primary method, not just to those with tied scores. The tie-breaking design may underestimate the potential of the hierarchical approach (since only tied molecules are re-ranked) or overestimate it (since the downstream method is applied to a very small subset). The manuscript does not justify this design choice or compare it with alternative hierarchical strategies.
- **Why it matters** The practical value of G-screen as a prefilter depends on how well it integrates with downstream methods in realistic workflows. The tie-breaking design is a specific implementation choice that may not reflect how practitioners would actually use the method. A more realistic evaluation would apply the downstream method to the top 1% of GS-SP-ranked molecules and compare the resulting enrichment with the full-library baseline.
- **Resolution test** Re-run the hierarchical workflow analysis using a more realistic design where the downstream method is applied to the top 1% of molecules ranked by GS-SP, and compare the resulting EF1% with the full-library baseline. Report both the tie-breaking and top-N% designs to show the sensitivity of the conclusions to the workflow design.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of method description
- **Affected element** G-align algorithm description
- **Evidence pointer** Section "G-align: flexible structure alignment by global optimization"
- **Issue** The description of the genetic algorithm parameters (population size, mutation rate, crossover probability, convergence criteria) is incomplete. The manuscript states that 10 structures are evolved and 30 new trial structures are generated per generation, but other parameters are not specified.
- **Required correction** Provide a complete list of genetic algorithm parameters, either in the main text or in a supplementary table, to support reproducibility.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Table 3
- **Evidence pointer** Table 3
- **Issue** The table reports aggregate metrics (AUROC, EF values) without any measure of spread or per-target variability. Given the known heterogeneity across targets in these benchmarks, this limits the interpretability of the results.
- **Required correction** Add per-target standard deviations or interquartile ranges to the aggregate metrics, or provide a supplementary figure showing per-target performance distributions.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Contextual comparison interpretation
- **Affected element** Table S3 comparison with AlphaFold3-like methods
- **Evidence pointer** Section "Screening performance across DUD-E, LIT-PCBA, and MUV"; Table S3
- **Issue** The contextual comparison with AlphaFold3-like methods is described as not a controlled comparison, but the text does not clearly state the specific limitations (e.g., different data splits, different evaluation protocols, potential differences in the molecule sets used).
- **Required correction** Clearly enumerate the specific limitations of the contextual comparison in the main text, including any differences in evaluation protocols, data processing, or metric definitions.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Figure readability
- **Affected element** Figure 6
- **Evidence pointer** Figure 6
- **Issue** The log-scale runtime plot is informative but would benefit from clear annotation of the key comparisons (e.g., GS-SP vs. AutoDock Vina) to guide the reader's interpretation.
- **Required correction** Add annotations or labels to Figure 6 highlighting the key comparisons discussed in the text.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Terminology consistency
- **Affected element** "Protein-aware" terminology
- **Evidence pointer** Throughout the manuscript
- **Issue** The term "protein-aware" is used throughout but is not formally defined. It appears to mean that the method uses protein structure information, but the distinction from "structure-based" is not made explicit.
- **Required correction** Provide a brief definition of "protein-aware" in the introduction or methods section, and clarify how it differs from related terms such as "structure-based" or "target-based."

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Software availability details
- **Affected element** GitHub repository
- **Evidence pointer** Abstract; Conclusions
- **Issue** The manuscript states that G-screen and G-align are freely available at GitHub URLs, but does not specify the license type, supported platforms, or input/output formats.
- **Required correction** Add a "Data and code availability" section specifying the license, supported platforms, and basic usage instructions.

- **Concern ID** R1-m7
- **Severity** Minor
- **Axis** Discussion of limitations
- **Affected element** Conclusions
- **Evidence pointer** Conclusions section
- **Issue** The conclusions do not explicitly discuss the limitations of the method, such as the dependence on reference complex quality, the lack of protein flexibility, and the potential limitations of the pharmacophore interaction definitions.
- **Required correction** Add a brief limitations paragraph to the conclusions, acknowledging the key constraints of the method and suggesting directions for future improvement.

### Technical failings that need to be addressed before the case is established
1. Statistical significance testing for main benchmark comparisons (R1-M1)
2. Complete baseline method configuration details (R1-M2)
3. Sensitivity analysis for the dynamic weighting scheme parameters (R1-M3)
4. More systematic comparison with modern deep learning approaches (R1-M4)
5. Realistic hierarchical workflow evaluation (R1-M5)

### Assessment against Nature-style criteria
- **Originality**: The combination of flexible ligand alignment with protein-aware pharmacophore scoring is a sensible and practical contribution, though not conceptually groundbreaking. The dynamic weighting scheme and the specific algorithmic optimizations in G-align provide some novelty. The work is more incremental than transformative.
- **Scientific importance**: The method addresses a genuine need in the field: scalable protein-aware screening for ultra-large libraries. The practical implications for drug discovery are significant, and the free availability of the software enhances its potential impact. However, the performance gains over existing methods are modest, and the method does not fundamentally change the screening paradigm.
- **Interdisciplinary readership**: The work is primarily of interest to computational chemists and cheminformaticians. The methods and benchmarks are standard for the field, and the presentation is accessible to this audience. The broader drug discovery community may find the practical implications interesting, but the technical depth may limit wider readership.
- **Technical soundness**: The algorithmic description is generally clear, and the benchmark design is reasonable. However, the lack of statistical rigor in the main performance comparisons and the incomplete configuration details for baselines are significant weaknesses. The robustness analyses are a positive feature but are limited in scope.
- **Readability for nonspecialists**: The manuscript is well-structured and the main concepts are explained clearly. The figures are informative, though some (e.g., Figure 6) could benefit from clearer annotation. The abstract effectively summarizes the key contributions. The level of technical detail is appropriate for the target audience.

### Recommendation posture
Supportive if technical concerns are resolved. The method is practical, well-motivated, and the computational efficiency claims are well-supported. However, the statistical rigor of the performance comparisons needs to be strengthened, and the baseline configurations need to be fully specified. The dynamic weighting scheme requires sensitivity analysis to demonstrate robustness. Once these issues are addressed, the manuscript would make a solid contribution to the virtual screening methodology literature.