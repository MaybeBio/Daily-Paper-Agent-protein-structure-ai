## Review setup
- **Input scope** Full manuscript text, including abstract, main text, figures (captions only), tables, and methods. Supplementary materials were referenced but not provided.
- **Assessment boundary** Scientific validity, methodological soundness, interpretability of results, and alignment with the stated claims. Editorial and stylistic issues are noted only where they affect scientific clarity.
- **Shared manuscript claim summary** The authors present Foldinsight, a structure-derived modeling workflow that converts AlphaFold2-predicted structures of channelrhodopsin (ChR) variants into fixed-length molecular-field descriptors (van der Waals and electrostatic potentials on a common 3D grid), uses these descriptors in partial least-squares (PLS) regression to predict three photocurrent properties (max peak, green norm, off-kinetics), and maps regression coefficients back onto the structure to identify candidate spatial regions associated with each property. The authors report that the structure-based models capture predictive signal but do not outperform a sequence-based Gaussian process (GP) baseline, and they position the approach as an interpretable spatial alternative rather than a replacement.
- **Visible evidence base** Main text, Tables 1–3, Figures 1–5 (captions), Methods section. Supplementary Figures S1–S4 and Tables S1–S8 are referenced but not provided.
- **Missing materials affecting confidence** Supplementary materials (S1–S4, Tables S1–S8) are referenced for key validation results, including sequence-grouped cross-validation, stability analyses, and landmark proximity calculations. Without these, the robustness of the findings and the spatial interpretation claims cannot be fully assessed. Additionally, the original dataset from Bedbrook et al. was not independently accessible in this review.

## Reviewer
- **Overall assessment** The manuscript presents a conceptually reasonable and clearly described workflow that combines AlphaFold2 structure prediction with molecular-field descriptors for quantitative modeling of channelrhodopsin variant properties. The writing is clear, the methods are described in sufficient detail for reproduction, and the authors are appropriately cautious in their claims, explicitly acknowledging that the structure-based approach does not outperform a sequence-based baseline. However, the scientific contribution is incremental: the core finding is that a structure-derived representation captures predictive signal but is inferior to a simpler sequence-based model. The claimed advantage lies in spatial interpretability, but the evidence for this is limited and depends heavily on supplementary materials that were not provided. The comparison with the sequence-based baseline is not fully matched in terms of model class and hyperparameter optimization, which weakens the strength of the comparative conclusion. The spatial interpretation, while visually appealing, lacks quantitative validation that the highlighted regions are functionally meaningful beyond proximity to known landmarks. Overall, the work is technically sound but does not yet establish a compelling case for its central value proposition.
- **Who would be interested in the results, and why** Researchers in optogenetics and channelrhodopsin engineering may find the spatial visualization aspect useful for generating hypotheses about mutation targets. Computational biologists working on structure-based protein property prediction may be interested in the methodological pipeline, particularly the use of AlphaFold2-derived structures for variant property modeling. The work may also be of interest to method developers exploring interpretable machine learning approaches for protein engineering, as the molecular-field coefficient mapping provides a template for spatial interpretation.
- **Major strengths**
  1. The manuscript is clearly written and the workflow is described in sufficient detail to be reproduced.
  2. The authors are appropriately cautious in their claims, explicitly acknowledging that the structure-based model does not outperform the sequence-based baseline.
  3. The use of identical cross-validation folds for all model comparisons is a methodological strength that reduces evaluation bias.
  4. The spatial visualization of PLS coefficients is a useful and potentially generalizable interpretability tool.
  5. The authors address a relevant question: whether structure-derived representations add value beyond sequence-based features for protein variant property modeling.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness of the comparative evaluation
  - **Claim pointer** The manuscript claims that the sequence-based GP baseline outperforms the structure-based PLS models, and this comparison is used to position Foldinsight as an interpretable alternative rather than a predictive improvement.
  - **Evidence pointer** Tables 1–3, Figure 5a, b; Methods section "Machine learning model" and "Sequence-based Gaussian-process baseline"
  - **Concern** The comparison between the structure-based PLS model and the sequence-based GP baseline is not matched in model class or complexity. PLS is a linear model, while the GP baseline is a nonlinear kernel method. The observed performance difference could be due to model class rather than the feature representation. A fairer comparison would include a nonlinear structure-based model (e.g., kernel-based method applied to molecular-field descriptors) or a linear sequence-based model. Without this, the conclusion that "sequence-based features are more predictive than structure-derived features" is not established.
  - **Why it matters** The central positioning of the paper depends on this comparison. If the performance gap is due to model class rather than feature representation, the conclusion that structure-derived features are less predictive would be misleading. This affects the interpretation of the entire study.
  - **Resolution test** The authors should either (a) implement a nonlinear model (e.g., GP or kernel ridge regression) on the molecular-field descriptors and compare it with the sequence-based GP, or (b) implement a linear sequence-based model (e.g., linear regression on one-hot encoded sequences) and compare it with the PLS model. If the performance gap persists across matched model classes, the conclusion would be strengthened. If not, the claims should be revised accordingly.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence for spatial interpretability claims
  - **Claim pointer** The manuscript claims that Foldinsight enables visualization of candidate spatial regions associated with each property and that these regions relate to established functional and structural features.
  - **Evidence pointer** Figure 5e, Supplementary Table S8, Methods section "Molecular-field importance maps"
  - **Concern** The spatial interpretation is presented as a key advantage of the method, but the evidence is limited. The proximity analysis to 13 known landmarks is only reported in supplementary materials (Table S8), which were not provided. The threshold of 5 Å for "proximity" is not justified, and no statistical test is presented to show that the highlighted regions are more enriched for known functional sites than would be expected by chance. The visual inspection of Figure 5e is suggestive but not quantitative.
  - **Why it matters** The claimed advantage of the structure-based approach over sequence-based methods is spatial interpretability. If this interpretability is not rigorously validated, the main value proposition of the method is weakened. Without a statistical framework for assessing enrichment of known functional sites, the spatial maps remain anecdotal.
  - **Resolution test** The authors should provide a statistical analysis showing that the highlighted regions are significantly enriched for known functional landmarks compared to random regions of the protein, or compared to regions highlighted by a null model. A permutation-based test would be appropriate. The 5 Å threshold should be justified, and sensitivity to this threshold should be reported.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** No
  - **Axis** Generalizability and external validity
  - **Claim pointer** The manuscript suggests that Foldinsight may help generate hypotheses for future mutational experiments and positions the approach as applicable to other protein families.
  - **Evidence pointer** Discussion section, Conclusions
  - **Concern** The study is limited to a single dataset of 154 ChR variants, and the analysis set is further reduced to 100–124 variants depending on the endpoint. No external validation on an independent dataset is provided. The claim that the approach may generalize to other protein families is speculative and not supported by evidence. Additionally, the dataset is relatively small for a machine learning study, and the risk of overfitting, despite cross-validation, is not fully addressed.
  - **Why it matters** The broader relevance of the method depends on its generalizability. Without external validation or at least a discussion of the limitations of the dataset size and diversity, the claims of broader applicability are not supported.
  - **Resolution test** The authors should either (a) validate the approach on an independent ChR dataset or a related protein family, or (b) temper the claims of generalizability and explicitly discuss the limitations of the single-dataset analysis. If external validation is not feasible, the authors should provide a power analysis or a discussion of the minimum dataset size needed to draw reliable conclusions.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity of reporting
  - **Affected element** Table 1–3 sample sizes
  - **Evidence pointer** Tables 1–3
  - **Issue** The sample sizes differ across endpoints (124 for max peak, 100 for green norm and off-kinetics). The reasons for these differences are not explained in the main text. It is unclear whether this is due to missing data or other exclusion criteria.
  - **Required correction** Please clarify in the text why the sample sizes differ across endpoints and whether this affects the comparability of the models.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Methodological detail
  - **Affected element** Energy minimization protocol
  - **Evidence pointer** Methods section "PDB standardization and energy minimization"
  - **Issue** The energy minimization protocol is described briefly. The authors state that Chimera's default settings were retained, but the specific parameters (e.g., step size, convergence criteria, nonbonded cutoff) are not reported. This limits reproducibility.
  - **Required correction** Please provide the specific parameters used for energy minimization, or cite a protocol paper that describes the default settings in detail.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Statistical reporting
  - **Affected element** Bootstrap confidence intervals
  - **Evidence pointer** Tables 1–3
  - **Issue** The bootstrap confidence intervals are reported for Pearson and Spearman correlations, R², MAE, and RMSE, but the method for constructing these intervals (e.g., percentile, BCa) is only described as "percentile" in the table footnote. The number of resamples (10,000) is reported, but the resampling unit (variant-level pairs) is only described in the Methods.
  - **Required correction** Please ensure the Methods section clearly states the resampling unit and the type of bootstrap interval used, and that this is consistent with the table footnotes.
  - **Concern ID** R1-m4
  - **Severity** Minor
  - **Axis** Figure quality
  - **Affected element** Figure 5e
  - **Evidence pointer** Figure 5e
  - **Issue** The contour maps in Figure 5e are described in the caption, but the figure itself was not available for review. The caption mentions orange and blue contours, colored markers for landmarks, and pale tan surfaces for membrane boundaries, but the visual clarity and interpretability cannot be assessed.
  - **Required correction** Please ensure the figure is legible in print and online, with clear labels for the highlighted regions and landmarks. Consider providing a zoomed-in view of key regions.
  - **Concern ID** R1-m5
  - **Severity** Minor
  - **Axis** Literature context
  - **Affected element** Discussion section
  - **Evidence pointer** Discussion section
  - **Issue** The discussion of previous structure-based modeling approaches for protein properties is brief. A more thorough comparison with existing structure-based feature representations (e.g., 3D convolutional neural networks, graph neural networks, or other molecular-field methods) would help position the contribution.
  - **Required correction** Please expand the discussion to include a more detailed comparison with existing structure-based approaches, highlighting the specific advantages and disadvantages of the molecular-field representation.
- **Technical failings that need to be addressed before the case is established**
  - R1-M1: The model class mismatch between the structure-based PLS and sequence-based GP comparisons must be addressed. The central comparative claim is not established without a matched model-class comparison.
  - R1-M2: The spatial interpretability claim requires quantitative validation. The proximity analysis to known landmarks needs a statistical framework to demonstrate significance beyond chance.
- **Assessment against Nature-style criteria**
  - **Originality** Moderate. The combination of AlphaFold2-derived structures with molecular-field descriptors for ChR variant modeling is somewhat novel, but the individual components (AlphaFold2, molecular fields, PLS regression) are well established. The application to ChR variants is new but does not represent a fundamental methodological advance.
  - **Scientific importance** Limited. The finding that structure-based models do not outperform sequence-based models is useful but not surprising, given the known challenges of using predicted structures for mutant property prediction. The spatial interpretability aspect has potential value for hypothesis generation, but this is not rigorously demonstrated.
  - **Interdisciplinary readership** Moderate. The work bridges structural biology, machine learning, and optogenetics, which may appeal to a cross-disciplinary audience. However, the incremental nature of the contribution and the lack of a clear practical advantage over existing methods may limit broad interest.
  - **Technical soundness** Generally sound, with the caveat of the model class mismatch in the comparative evaluation (R1-M1). The methods are described in sufficient detail for reproduction, and the use of identical cross-validation folds is a strength. The statistical validation of the spatial interpretation is insufficient (R1-M2).
  - **Readability for nonspecialists** Good. The manuscript is clearly written, with a logical structure and helpful figures. The methods are described at an appropriate level of detail. The use of domain-specific terms (e.g., pLDDT, PLS) is explained adequately for a general scientific audience.
- **Recommendation posture** Supportive if technical concerns are resolved. The manuscript presents a clearly described and potentially useful workflow, but the central comparative claim and the spatial interpretability claim require additional analysis. The model class mismatch in the comparison with the sequence-based baseline must be addressed, and the spatial interpretation needs quantitative validation. If these concerns are resolved, the manuscript could make a modest but useful contribution to the field of structure-based protein property prediction.

## Risk / unsupported claims
- The claim that the structure-based approach provides a useful spatial interpretation is not fully supported without the supplementary materials and a statistical framework for assessing enrichment of known functional sites.
- The claim that the approach may generalize to other protein families is speculative and not supported by evidence from this single-dataset study.
- The comparative conclusion that sequence-based models outperform structure-based models is not established due to the model class mismatch between PLS and GP.
- The statement that energy minimization "produced modest differences in predictive performance but was not demonstrated to improve the molecular-field representation" is supported by the reported results, but the paired bootstrap comparison is not described in sufficient detail to fully assess its validity.
- The claim that "important coefficient locations were spatially consistent across folds" (referenced in the Results section) is not verifiable without the supplementary materials.