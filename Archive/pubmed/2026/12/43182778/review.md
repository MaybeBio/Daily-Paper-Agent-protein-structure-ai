## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no access to full manuscript, figures, tables, or supplementary materials
- **Shared manuscript claim summary** The authors present a prospective, mechanism-aware workflow for antimicrobial peptide (AMP) optimization that integrates an ESM-2 ensemble for minimum inhibitory concentration (MIC) prediction, a beam search with physicochemical constraints for sequence evolution, a multilabel mechanism prediction model, and experimental validation including antimicrobial activity assays, membrane disruption studies, DNA binding assays, and preliminary safety assessments.
- **Visible evidence base** Abstract text only; specific numerical results reported for model performance (Pearson correlations, ROC-AUC, AUPRC), experimental hit rates, and qualitative safety observations
- **Missing materials affecting confidence** Full methods, model architecture details, training and test set compositions, hyperparameters, statistical analyses, experimental protocols, raw data, figures, tables, and supplementary information

## Reviewer
- **Overall assessment** The abstract describes an ambitious and potentially valuable workflow that combines protein language model predictions with constrained sequence optimization and experimental validation. The reported results are encouraging, particularly the prospective success rate of seven out of nine synthesized candidates and the restoration of activity to an inactive natural scaffold. However, the abstract alone provides insufficient detail to assess the robustness of the modeling approach, the rigor of the experimental validations, and the statistical significance of the reported differences. Several claims, especially regarding the dual-action mechanism and safety assessments, require substantially more evidence than can be evaluated from the abstract.
- **Who would be interested in the results, and why** Researchers in antimicrobial peptide discovery, computational protein engineering, and machine learning applications in drug design would find this work relevant. The emphasis on traceability and mechanistic interpretation may also appeal to those working on explainable AI in biology and to experimentalists seeking practical guidance for peptide optimization.
- **Major strengths** The prospective design is a notable strength, as many computational AMP studies rely on retrospective benchmarks. The integration of multiple prediction layers (activity, mechanism) with experimental validation creates a complete design-evolve-test-explain loop. The reported experimental hit rate is promising, and the inclusion of mechanistic assays (electron microscopy, membrane uptake, DNA binding) adds depth beyond simple activity measurements.
- **Major Concerns** The discrepancy between the held-out AMP correlation (0.449) and the full test set correlation (0.900) raises questions about the evaluation protocol, particularly the inclusion of 655 non-AMPs with a fixed MIC value. The mechanism model performance is reported without clear context on class balance or the difficulty of the multilabel task. The safety assessment is described as preliminary and qualitative, which is insufficient to support claims of safety. The mechanistic conclusions, while supported by multiple assays, are presented without quantitative details or statistical comparisons.
- **Minor Comments** The abstract would benefit from clearer reporting of the number of beam search steps, the nature of the physicochemical constraints, and the criteria for candidate selection. The term "cluster-aware dataset" requires definition. The relationship between the ESM-2 ensemble and the mechanism model is not specified.
- **Technical failings that need to be addressed before the case is established** The evaluation protocol for the activity model needs clarification, particularly the handling of non-AMPs with fixed MIC values and the implications for the reported correlations. The statistical significance of the experimental results, including the hit rate and the mechanistic assay outcomes, must be established with appropriate replicates and controls.
- **Assessment against Nature-style criteria** Originality: The workflow is a useful integration of existing components rather than a fundamentally new method, but the prospective and mechanism-aware framing adds value. Scientific importance: The potential to guide AMP optimization with interpretable models is important, though the demonstrated impact is preliminary. Interdisciplinary readership: The work bridges computational biology, microbiology, and drug discovery, which could attract broad interest. Technical soundness: Cannot be fully assessed from the abstract; the evaluation protocol concerns must be resolved. Readability for nonspecialists: The abstract is generally clear, though some technical terms and metrics may require additional context for a general audience.
- **Recommendation posture** Supportive if technical concerns are resolved, particularly regarding the evaluation protocol and the statistical rigor of the experimental validations.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evaluation methodology
- **Claim pointer** The ESM-2 ensemble achieved a Pearson correlation of 0.449 on 654 held-out AMPs and 0.900 on the full test set of 1,309 peptides including 655 non-AMPs with fixed MIC of 8,192 muM.
- **Evidence pointer** Abstract, results section
- **Concern** The large discrepancy between the held-out AMP correlation (0.449) and the full test set correlation (0.900) suggests that the inclusion of 655 non-AMPs with a fixed MIC value may dominate the correlation calculation. If all non-AMPs are assigned the same MIC, the model could trivially achieve high correlation by correctly classifying these as inactive, while the actual predictive performance on AMPs is substantially lower.
- **Why it matters** The reported correlation of 0.900 may overstate the model's practical utility for AMP optimization, where accurate MIC prediction for active peptides is critical. The 0.449 correlation on held-out AMPs is more relevant but still modest, and the abstract does not explain why this value is considered sufficient for guiding optimization.
- **Resolution test** Provide separate performance metrics for AMPs and non-AMPs, report the correlation excluding the fixed-MIC non-AMPs, and clarify the evaluation protocol. Additionally, show that the model's predictions on the held-out AMPs are sufficiently accurate to guide the beam search toward active candidates.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Experimental validation rigor
- **Claim pointer** Seven of nine synthesized candidates inhibited at least one tested bacterial strain, two exhibited broad-spectrum activity, and model-guided substitutions restored antibacterial activity to an inactive natural peptide scaffold.
- **Evidence pointer** Abstract, experimental validation section
- **Concern** The abstract reports hit rates and qualitative outcomes without providing details on the number of replicates, the statistical significance of the activity measurements, the concentration ranges tested, or the criteria for defining "inhibition" and "broad-spectrum activity." The restoration of activity to an inactive scaffold is a key claim but is presented without quantitative MIC values or comparisons to controls.
- **Why it matters** Without statistical rigor and clear definitions, the experimental results cannot be independently evaluated. The claim of successful optimization rests on these outcomes, and the lack of detail prevents assessment of whether the improvements are meaningful and reproducible.
- **Resolution test** Provide full experimental methods, including replicate numbers, statistical tests, dose-response curves, and MIC values for all candidates and controls. Define the criteria for inhibition and broad-spectrum activity explicitly.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Mechanistic evidence
- **Claim pointer** In Aeromonas veronii, electron microscopy and NPN- and PI-uptake assays supported disruption of both the outer and cytoplasmic membranes, whereas gel retardation demonstrated concentration-dependent genomic DNA binding in vitro, consistent with the predicted dual-action mechanism.
- **Evidence pointer** Abstract, mechanistic characterization section
- **Concern** The mechanistic claims are supported by multiple assay types, but the abstract provides no quantitative data, such as the extent of membrane disruption, the concentrations at which effects were observed, or the binding affinity for DNA. The link between the in vitro DNA binding and the in vivo mechanism is not established.
- **Why it matters** The dual-action mechanism is a central claim of the workflow's explanatory power. Without quantitative evidence and a clear connection between the assays and the proposed mechanism, the conclusion remains speculative.
- **Resolution test** Provide quantitative results for each assay, including appropriate controls and statistical analyses. Discuss how the in vitro DNA binding relates to the observed antimicrobial activity and whether the concentrations used are physiologically relevant.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Safety assessment
- **Claim pointer** Preliminary qualitative safety assessments showed no visible hemolytic halos on sheep-blood agar and no overt morphological damage to HEK293T cells exposed to the lead peptides at 300 mug mL-1 for 12 h.
- **Evidence pointer** Abstract, safety assessment section
- **Concern** The safety assessment is described as preliminary and qualitative, with no quantitative measurements of hemolysis or cytotoxicity. The single concentration and time point tested are insufficient to support claims of safety, and the lack of positive controls or dose-response data limits interpretability.
- **Why it matters** Safety is a critical consideration for therapeutic peptide development. The current evidence is too limited to support any conclusion about the safety profile of the lead peptides.
- **Resolution test** Provide quantitative hemolysis and cytotoxicity data across a range of concentrations, include appropriate positive and negative controls, and report statistical analyses.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of methods
- **Affected element** Beam search description
- **Evidence pointer** Abstract, workflow description
- **Issue** The abstract states that a beam search introduced "traceable, stepwise amino-acid substitutions under physicochemical constraints" but does not specify the beam width, the number of steps, or the nature of the constraints.
- **Required correction** Provide these details in the full manuscript and briefly summarize them in the abstract if space permits.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Terminology
- **Affected element** "Cluster-aware dataset"
- **Evidence pointer** Abstract, mechanism model description
- **Issue** The term "cluster-aware dataset" is not defined, and it is unclear how clustering was performed or how it affected model training and evaluation.
- **Required correction** Define the clustering approach and explain its purpose in the methods section.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Model integration
- **Affected element** Relationship between activity and mechanism models
- **Evidence pointer** Abstract, workflow description
- **Issue** The abstract does not clarify whether the mechanism model is used independently or in conjunction with the activity model during the optimization process.
- **Required correction** Describe how the two models interact in the workflow and whether mechanism predictions influence candidate selection.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Performance metrics
- **Evidence pointer** Abstract, model performance section
- **Issue** The abstract reports Pearson correlation, ROC-AUC, and AUPRC without confidence intervals or measures of variability, which limits the ability to assess the precision of these estimates.
- **Required correction** Report confidence intervals or standard errors for all performance metrics.

## Risk / unsupported claims
- The claim that the workflow is "prospective and experimentally accountable" is supported by the design but requires the full experimental details to be fully assessed.
- The claim of "dual-action mechanism" is supported by multiple assays but lacks quantitative evidence and a clear mechanistic link.
- The safety assessment is too preliminary to support any claim of safety.
- The performance of the ESM-2 ensemble on the full test set (0.900) is potentially misleading due to the inclusion of fixed-MIC non-AMPs.
- The statement that the workflow moves "beyond static sequence scoring" is a reasonable framing but is not directly evidenced by the abstract alone.