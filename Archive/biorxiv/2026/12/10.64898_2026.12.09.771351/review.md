## Review setup
- **Input scope** Full manuscript text (abstract, introduction, results, discussion, methods, and supplementary figure/table references)
- **Assessment boundary** Scientific validity, technical soundness, clarity of claims, and alignment with stated evidence; no assessment of editorial fit or publication venue
- **Shared manuscript claim summary** The authors present GUESSER, an evidential graph neural network that predicts ΔΔG and uncertainty for single and double mutations using explicit physicochemical and energetic descriptors. They claim accuracy approaching pretrained models on single mutants, matching double-mutant accuracy on MegaScale, capturing close-contact epistasis, and providing calibrated uncertainty that improves variant selection and flags poorly predicted proteins. They further claim that integrated gradients on interpretable features reveal biophysical rules governing predictions and confidence.
- **Visible evidence base** Main text figures (Fig 1–5), Extended Data Figures 1–6, Tables 1 and S1–S7, and methods sections 4.1–4.8
- **Missing materials affecting confidence** Supplementary tables (S1–S7) and extended data figures are referenced but not provided in the submitted material; exact hyperparameter values, dataset composition details, and full benchmark results are therefore not independently verifiable

## Reviewer

- **Overall assessment** This manuscript presents a well-motivated and technically competent contribution to protein stability prediction, with a novel combination of evidential regression, local graph construction, and interpretable feature attribution. The uncertainty quantification is thoughtfully evaluated across multiple practical use cases, and the analysis of what drives model confidence is a genuine strength. However, several technical concerns limit the strength of the claims as currently stated, particularly regarding the calibration methodology, the interpretation of the epistasis analysis, and the generalizability of the uncertainty estimates to external benchmarks. The manuscript would benefit from additional validation and clarification before the case is fully established.

- **Who would be interested in the results, and why** Researchers in protein engineering, computational protein design, and variant interpretation would find this work relevant, as it addresses the practical need for trustworthy predictions with calibrated confidence. The interpretability analysis will also appeal to the broader machine learning for molecular sciences community, particularly those interested in explainable AI applied to physical systems. The methodological framework could transfer to other biophysical prediction tasks, which broadens the potential readership.

- **Major strengths**
  1. The evidential regression approach with explicit aleatoric/epistemic decomposition is a principled and timely contribution to protein stability prediction, where uncertainty quantification is underdeveloped.
  2. The use of explicit physicochemical descriptors rather than opaque embeddings enables direct interpretability, which is demonstrated convincingly through the attribution analysis.
  3. The evaluation of uncertainty in practical decision-making scenarios (variant selection, protein-level flagging, positional mapping) is thorough and goes beyond standard calibration checks.
  4. The analysis of what drives model confidence, particularly the finding that uncertainty is higher where biophysical rules are less decisive, is insightful and novel.
  5. The joint modeling of single and double mutations within one architecture, with explicit handling of epistasis, addresses a real gap in the field.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness of calibration methodology
- **Claim pointer** The authors claim that a single calibration factor fitted on the MegaScale validation set (s* = 1.71) produces calibrated uncertainty estimates that transfer to external benchmarks, and that σe "matches their magnitude on the assay scale it was calibrated on."
- **Evidence pointer** Section 2.3, Figure 3A, Table S6
- **Concern** The calibration factor is fitted on the same dataset (MegaScale) used for training and validation, and the authors acknowledge that it underestimates absolute error on higher-RMSE literature sets (ENCE 1.12 on S669, 1.17 on FireProt-HF). This is not merely a scale mismatch; it indicates that the uncertainty estimates are not well-calibrated outside the training distribution. The claim that σe "matches their magnitude" is only true for MegaScale-S, which is the training distribution. The manuscript does not provide a principled method for recalibrating on new datasets, which limits the practical utility of the uncertainty estimates.
- **Why it matters** The central value proposition of this work is that the uncertainty estimates are trustworthy and useful for decision-making. If the calibration does not transfer, then the practical recommendations (e.g., selecting variants for experimental testing) may be based on miscalibrated probabilities when applied to new protein systems or assay types.
- **Resolution test** Provide recalibration results on held-out datasets with different assay types or demonstrate that the calibration factor can be estimated from a small number of labeled examples per new dataset. Alternatively, show that the relative ranking of uncertainty (not absolute magnitude) is sufficient for the claimed practical benefits, and state this limitation explicitly.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Validity of the epistasis analysis
- **Claim pointer** The authors claim that GUESSER "captures close-contact epistasis" and that the correlation between predicted and experimental non-additivity peaks for residues in close contact (Cα–Cα < 6 Å, ρ = 0.49).
- **Evidence pointer** Section 2.2, Figure 2C, Extended Data Figure 1
- **Concern** The analysis of non-additivity is performed on the 16,923 MegaScale-D doubles with both constituent singles measured, but the authors do not report how many of these pairs are in close contact versus distant. The confidence intervals for the ρ values at different distance bins are not reported, and the partial correlation analysis controlling for global saturation is described but the results are not shown. More critically, the claim that the model "captures" epistasis is based on correlation with experimental non-additivity, but the magnitude of the predicted non-additivity (E_calc) is not compared to the experimental values in absolute terms. A correlation of 0.49, while statistically significant, may still represent a small fraction of variance explained.
- **Why it matters** The ability to model epistasis is a key differentiator of this work relative to single-mutant predictors. If the evidence for this claim is weak or the effect size is small, the practical significance of the double-mutant modeling is diminished.
- **Resolution test** Report the distribution of distances in the analysis set, provide confidence intervals for the ρ values, show the partial correlation results, and include a scatter plot of predicted versus experimental non-additivity with the absolute error quantified.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Generalizability of uncertainty to double mutants
- **Claim pointer** The authors state that "mean σe was 20% lower than for single mutants despite a 42% higher MAE, indicating overconfidence in its predictions for doubles" and that "neither measure meaningfully ranked double-mutant errors."
- **Evidence pointer** Section 2.4, Figure 4D, Extended Data Figure 3
- **Concern** The manuscript acknowledges that the uncertainty estimates are overconfident and do not rank errors for double mutants, yet the abstract claims that "uncertainty ranks errors" without qualifying that this applies only to single mutants. This is a significant overstatement of the results. The practical utility of the uncertainty for double mutants, which are arguably more important for engineering applications, is not demonstrated.
- **Why it matters** The abstract and introduction set expectations for the uncertainty quantification that are not met for double mutants. This discrepancy could mislead readers about the scope of the method's applicability.
- **Resolution test** Revise the abstract and summary claims to explicitly state that uncertainty ranking is demonstrated for single mutants only, and discuss the limitations for double mutants. If possible, provide a post-hoc analysis of why the uncertainty fails for doubles (e.g., insufficient training data for double mutants).

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Robustness of attribution analysis
- **Claim pointer** The authors claim that attribution analysis reveals "burial-dependent rules for hydrophobicity, cavity formation, and charge burial" and that "lower confidence where these rules are less decisive."
- **Evidence pointer** Section 2.5, Figure 5, Extended Data Figure 6
- **Concern** The attribution analysis is performed on the model's predictions, not on experimental data. The authors correctly note that these are "the model's internal decision rules and learned biases, not direct causal biophysics," but the presentation in the results section often blurs this distinction. The claim that the model has "no strong dedicated stabilizing signal" is based on attribution magnitudes, but this could be an artifact of the training data distribution (MegaScale is dominated by destabilizing mutations) rather than a property of the underlying biophysics. The stability of the attributions across ensemble members is reported for feature importance rankings but not for the signed attribution values used in the burial-dependent analysis.
- **Why it matters** The interpretability analysis is a major selling point of the work, but if the attributions are not stable or are biased by the training distribution, the conclusions about biophysical rules may not be reliable.
- **Resolution test** Validate the attribution stability more rigorously (e.g., bootstrap confidence intervals on the driving shifts), and explicitly discuss how the training data distribution (destabilization-heavy) might bias the attribution analysis.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of claims
- **Affected element** Abstract
- **Evidence pointer** Abstract, Section 2.3
- **Issue** The abstract states "uncertainty ranks errors" without specifying that this applies to single mutants only. Given the acknowledged failure for double mutants, this is misleading.
- **Required correction** Qualify the claim, e.g., "for single mutations, uncertainty ranks errors" and note the limitation for doubles.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Methods Section 4.3
- **Evidence pointer** Section 4.3, Table S1
- **Issue** The hyperparameters are referenced to Table S1, which is not provided in the submitted material. Key architectural details (e.g., number of layers, hidden dimensions, learning rate schedule) are not verifiable.
- **Required correction** Include the hyperparameter table in the main text or ensure it is available with the submission.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Section 2.2, Figure 2C
- **Evidence pointer** Section 2.2, Figure 2C
- **Issue** Confidence intervals for the correlation coefficients in the distance-binned epistasis analysis are not reported.
- **Required correction** Add confidence intervals or bootstrap estimates for the reported ρ values.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Comparison fairness
- **Affected element** Section 2.2, Table 1
- **Evidence pointer** Section 2.2, Table 1
- **Issue** The comparison with ThermoMPNN on single mutants reports a correlation gap of 0.04–0.08, but it is unclear whether the comparison uses the same train/test splits and whether the reported ThermoMPNN numbers are from the original publication or recomputed.
- **Required correction** Clarify the source of the ThermoMPNN benchmark numbers and ensure the comparison is apples-to-apples.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Presentation of uncertainty decomposition
- **Affected element** Section 4.4
- **Evidence pointer** Section 4.4
- **Issue** The equations for the evidential regression are referenced but not fully written out in the text. The relationship between the NIG parameters and the reported σe and σa is not fully explicit.
- **Required correction** Include the full equations for the NIG parameterization and the derived uncertainty quantities.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Discussion of limitations
- **Affected element** Section 3
- **Evidence pointer** Section 3
- **Issue** The discussion of the antisymmetry failure on SSYM-Rev is brief and does not fully explore the implications for the model's physical consistency.
- **Required correction** Expand the discussion of the antisymmetry limitation and its implications for the model's applicability to reverse mutations.

- **Technical failings that need to be addressed before the case is established**
  - R1-M1: Calibration transfer to external benchmarks is not demonstrated; the single-factor calibration is fitted on the training distribution and underestimates error on higher-RMSE sets.
  - R1-M2: The epistasis analysis lacks key statistical details (distance distribution, confidence intervals, partial correlation results) and does not quantify absolute error in non-additivity prediction.
  - R1-M3: The abstract overstates the uncertainty ranking capability by not qualifying that it applies to single mutants only.

- **Assessment against Nature-style criteria**
  - **Originality**: The combination of evidential regression with explicit physicochemical descriptors and dual attribution (prediction and uncertainty) is a novel contribution. The analysis of what drives model confidence, rather than just prediction accuracy, is a fresh perspective in this domain.
  - **Scientific importance**: The work addresses a real need for trustworthy and interpretable predictions in protein engineering. The uncertainty quantification and its practical evaluation are valuable contributions. However, the demonstrated advantages over existing methods are modest in terms of raw accuracy, and the practical benefits of the uncertainty estimates are shown primarily for single mutants.
  - **Interdisciplinary readership**: The work bridges machine learning, biophysics, and protein engineering. The interpretability analysis makes it accessible to a broader audience, though the methods section assumes familiarity with evidential regression and graph neural networks.
  - **Technical soundness**: The methodology is generally sound, but the calibration transfer issue (R1-M1) and the incomplete statistical reporting in the epistasis analysis (R1-M2) are significant concerns. The attribution stability analysis is also incomplete.
  - **Readability for nonspecialists**: The manuscript is well-written and the figures are informative. The practical use cases in Section 2.4 help ground the technical contributions. However, the abstract could be more precise about the scope of the uncertainty claims.

- **Recommendation posture** Supportive if technical concerns are resolved. The core ideas are promising and the interpretability analysis is a genuine strength, but the calibration transfer issue and the overstatement of uncertainty capabilities for double mutants need to be addressed. The manuscript would be strengthened by additional validation of the uncertainty estimates on external datasets and a more careful qualification of the claims in the abstract and summary.