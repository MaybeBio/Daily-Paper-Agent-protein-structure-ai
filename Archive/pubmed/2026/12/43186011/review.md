## Review setup
- **Input scope** Full manuscript text (abstract, introduction, methods, results, discussion, conclusion, supporting information references)
- **Assessment boundary** Methodological validity of the replica-aware validation framework; interpretation of molecular dynamics simulation data for the Cav3.1 channel; statistical and machine-learning practices
- **Shared manuscript claim summary** The authors propose a replica-aware validation framework for machine-learning-assisted analysis of MD trajectories, using Cav3.1 channel simulations (apo, Z944-bound, mZ944-bound) as a case study. They report that global classification does not generalize across separate simulation runs, candidate structural clusters do not recur across replicas, and only a subset of local Cα–Cα distance features show pairing-invariant directional changes with partial uncertainty support. The broader mZ944-associated structural response is described as provisional.
- **Visible evidence base** Full text including methods, results, figures (referenced as Fig 2–9), tables (Table 1, S1–S6), and supporting information references
- **Missing materials affecting confidence** Actual figure images, supplementary tables (S1–S6), supplementary figures (S1–S5), code/analysis scripts, raw trajectory data, and detailed parameter files were not provided. The manuscript references these materials but they are not accessible for independent verification.

## Reviewer
- **Overall assessment** This manuscript addresses an important and timely methodological issue: the risk of overinterpreting machine-learning results from molecular dynamics simulations when trajectory-specific sampling is not properly accounted for. The authors propose a hierarchical validation framework and apply it to a biologically relevant system (Cav3.1 calcium channel with two ligands). The writing is clear and the conceptual framing is sound. However, the study is primarily negative in its findings (classification does not generalize, clusters do not recur), and the positive findings (pairing-invariant features) are presented as exploratory without strong statistical support. The limited number of replicas (three per condition) and the inability to verify independent initialization substantially weaken the strength of the conclusions. The manuscript would benefit from additional validation, more rigorous statistical treatment, and clearer guidance on how the framework should be applied in practice.
- **Who would be interested in the results, and why** Researchers using machine learning and dimensionality reduction for MD trajectory analysis, particularly those studying membrane proteins and ligand binding. The methodological cautionary message is relevant to the broader computational biophysics and cheminformatics communities. The specific Cav3.1 findings may interest ion-channel researchers, though the provisional nature of the structural conclusions limits their immediate utility.
- **Major strengths** 1) The manuscript addresses a genuine and underappreciated problem in MD analysis: the conflation of trajectory-specific patterns with system-level properties. 2) The hierarchical validation framework is well-structured and clearly described. 3) The use of whole-replica holdout is methodologically appropriate and more rigorous than random frame splitting. 4) The authors are appropriately cautious in their interpretations and explicitly acknowledge limitations. 5) The pairing-invariant analysis is a useful contribution to the methodological toolkit.
- **Major Concerns** See detailed items below.
- **Minor Comments** See detailed items below.
- **Technical failings that need to be addressed before the case is established** R1-M1 (replica independence), R1-M2 (statistical power), R1-M3 (feature selection bias), R1-M4 (negative results as primary evidence)
- **Assessment against Nature-style criteria** **Originality**: Moderate. The concept of replica-aware validation is not entirely new, but the specific hierarchical framework and its application to a ligand-binding system are original contributions. **Scientific importance**: Moderate. The cautionary message is valuable, but the study does not establish new biological findings or a definitive methodological advance. **Interdisciplinary readership**: Limited. The manuscript is primarily of interest to computational biophysicists and method developers. **Technical soundness**: Adequate but with significant limitations. The statistical treatment is incomplete, and the inability to verify replica independence is a major weakness. **Readability for nonspecialists**: Good. The writing is clear and the conceptual issues are explained well, though some technical details may be challenging for non-experts.
- **Recommendation posture** Supportive if technical concerns are resolved. The manuscript addresses an important issue and the framework has merit, but the current evidence base is insufficient to establish the conclusions with confidence. Major revisions are required.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Experimental design / data provenance
- **Claim pointer** The authors state that "three separate historical MD simulation runs per condition" were analyzed and that the framework assesses "reproducibility across demonstrably independently initialized simulations."
- **Evidence pointer** Section 2.1, Section 4, Discussion
- **Concern** The authors explicitly acknowledge that "the original random seeds, initial velocity assignments, complete restart-file provenance, and run-specific equilibration histories were not available for retrospective verification of independent initialization." This is a critical limitation. If the three runs per condition were not independently initialized, then the entire premise of the replica-aware analysis is undermined. The manuscript cannot claim to assess reproducibility across independent simulations if independence cannot be verified. This affects all downstream conclusions, including the classification failure, cluster non-recurrence, and pairing-invariant feature identification.
- **Why it matters** The central methodological contribution of this work is the demonstration that trajectory-specific patterns do not generalize. If the runs are not independent, the observed variability could be underestimated, and the failure to generalize could be an artifact of correlated sampling rather than a genuine property of the system. Conversely, if the runs are independent, the conclusions are strengthened. Without this information, the primary claim is unverifiable.
- **Resolution test** The authors must provide evidence of independent initialization, such as documentation of distinct random seeds, velocity assignments, and equilibration protocols for each run. If this information cannot be recovered, the manuscript should be reframed as a demonstration of the framework's application to available data, with explicit acknowledgment that the independence assumption is untested. The conclusions should be correspondingly weakened.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Statistical power / inference
- **Claim pointer** The authors report that "Unpaired Welch confidence intervals excluded zero for 14, 8, and 10 of the 25 leading features in the Z944–apo, mZ944–apo, and mZ944–Z944 contrasts, respectively" and that "all 12 cluster-specific recurrence ratios exceeded 1."
- **Evidence pointer** Section 3.3, Section 3.8, Table 1, S2 Table
- **Concern** With only three replicas per condition, the statistical power to detect genuine differences is extremely limited. The Welch confidence intervals are based on three trajectory-level means per system, which provides very few degrees of freedom. The authors acknowledge that "the pairing-invariance criterion alone cannot establish statistical significance at conventional levels," but the manuscript does not provide a clear assessment of what the observed confidence intervals actually mean given the sample size. Additionally, the feature selection process (ranking by weakest standardized effect) is performed on the same data used for uncertainty estimation, creating a circularity that is acknowledged but not addressed. The reported "support" for features is therefore difficult to interpret.
- **Why it matters** The manuscript's positive findings (the pairing-invariant features) are the basis for the proposed structural interpretations. If the statistical support for these features is weak or biased, the biological conclusions are not justified. The reader cannot distinguish between features that are genuinely robust and those that pass the filtering criteria by chance.
- **Resolution test** The authors should provide a more rigorous statistical treatment, including: (1) a power analysis showing what effect sizes could be detected with three replicas per condition; (2) a permutation-based approach that accounts for the feature selection process; (3) a clear statement of the false discovery rate associated with the filtering criteria. If the statistical support is insufficient, the structural interpretations should be explicitly labeled as hypotheses requiring independent validation.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodology / feature selection
- **Claim pointer** The authors state that "the investigated classification pipelines did not generalize across the available runs, and candidate structural clusters did not demonstrate cross-run recurrence."
- **Evidence pointer** Section 3.1, Section 3.2, Section 2.3
- **Concern** The manuscript does not provide sufficient detail on the classification pipeline and feature selection process. The PCA is performed on 2,016 Cα–Cα distance features, but the number of principal components retained for classification is not clearly specified (only "100 components" is mentioned for the tICA preprocessing). The hyperparameters for SVM and random forest are fixed, but no justification is provided for these choices. More importantly, the manuscript does not report the classification performance on the training data, which would help the reader understand whether the poor generalization is due to overfitting or to genuine lack of separable structure. The cluster analysis is similarly under-specified: the k-means algorithm is mentioned, but the initialization procedure, convergence criteria, and number of replicates are not described.
- **Why it matters** The negative results (poor classification generalization, cluster non-recurrence) are central to the manuscript's message. If the classification pipeline is poorly designed or the clustering is unstable, the negative results could be methodological artifacts rather than genuine properties of the system. The reader needs sufficient detail to assess whether the negative results are meaningful.
- **Resolution test** The authors should provide: (1) a complete description of the classification pipeline, including the number of principal components retained, the rationale for this choice, and the training performance; (2) details on the k-means clustering procedure, including initialization and convergence criteria; (3) a sensitivity analysis showing that the negative results are robust to reasonable variations in the pipeline parameters.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Interpretation / framing
- **Claim pointer** The authors conclude that "the identified structural features are therefore exploratory, and the broader mZ944-associated response remains provisional."
- **Evidence pointer** Section 4, Section 5
- **Concern** The manuscript's primary positive finding is the identification of pairing-invariant structural features, particularly for the mZ944-versus-apo and mZ944-versus-Z144 contrasts. However, the biological interpretation of these features is limited. The authors note that "residues associated with the selected structural candidates only partly overlapped with residues contributing directly to ligand interactions," but the discussion does not explore the potential functional significance of the identified network in sufficient depth. The manuscript would benefit from a more detailed discussion of what the identified structural changes might mean for channel function, and how they relate to the known pharmacology of T-type calcium channels.
- **Why it matters** The manuscript is positioned as a case study of the Cav3.1 channel, and readers interested in this system will want to understand the potential functional implications of the findings. Without this context, the study reads primarily as a methodological demonstration, and the biological relevance is underdeveloped.
- **Resolution test** The authors should expand the discussion to address the potential functional significance of the identified structural features, relating them to known aspects of Cav3.1 structure-function relationships and T-type channel pharmacology. If the data are insufficient to support such interpretation, this should be stated explicitly.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity / reproducibility
- **Affected element** Methods section 2.2
- **Evidence pointer** Section 2.2
- **Issue** The equation for the Cα–Cα distance is presented without a number and appears to be incomplete in the text provided. The equation itself is standard, but the presentation is unclear.
- **Required correction** Number the equation and ensure it is fully displayed. Consider adding a brief explanation of why the Euclidean distance in Cartesian coordinates is appropriate for this analysis.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Section 3.3, Table 1
- **Evidence pointer** Section 3.3, Table 1
- **Issue** The manuscript reports balanced accuracies for the classification analysis but does not provide confidence intervals or any measure of variability for these estimates. Given the small number of test trajectories (three per fold), the uncertainty in these accuracy estimates is likely substantial.
- **Required correction** Report confidence intervals or a range of accuracy values across the three folds. Consider using a more appropriate performance metric for small sample sizes.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Interpretation / overstatement
- **Affected element** Abstract, Section 5
- **Evidence pointer** Abstract, Section 5
- **Issue** The abstract states that the framework "demonstrate[s] the value of replica-aware analysis for identifying sampling limitations, evaluating model generalization, and calibrating molecular interpretations." This is a reasonable summary, but the word "demonstrate" may overstate the strength of the evidence given the acknowledged limitations in verifying independent initialization.
- **Required correction** Consider softening the language to "illustrate" or "exemplify" to better match the exploratory nature of the findings.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Section 2.1
- **Evidence pointer** Section 2.1
- **Issue** The manuscript states that "the final 300 ns of each trajectory were used for the common structural analyses" but does not provide a rationale for this choice. The sensitivity of the results to the choice of analysis window is partially addressed in Section 3.3, but a more explicit justification would be helpful.
- **Required correction** Add a brief justification for the 300-ns window, and consider reporting results for at least one alternative window length to demonstrate robustness.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Section 2.3
- **Evidence pointer** Section 2.3
- **Issue** The manuscript does not state the software versions or random seeds used for the machine learning analyses. This makes it difficult for others to reproduce the exact results.
- **Required correction** Provide software versions and random seeds in the methods or supporting information.

## Risk / unsupported claims
- The claim that the three runs per condition are independent replicas is unsupported, as the authors acknowledge that independent initialization cannot be verified from retained records.
- The claim that the identified structural features are "pairing-invariant" is supported by the analysis, but the biological significance of these features is not established.
- The claim that the framework "demonstrates" the value of replica-aware analysis is somewhat overstated given the limitations in verifying independence and the small number of replicas.
- The statement that "the broader mZ944-associated response remains provisional" is appropriately cautious, but the manuscript does not provide a clear path toward strengthening this claim.
- The classification results (balanced accuracies) are reported without uncertainty estimates, making it difficult to assess the reliability of the negative findings.
- The tICA analysis is described as a sensitivity test, but the results are not presented in sufficient detail to evaluate whether the conclusions are robust to the choice of lag time.