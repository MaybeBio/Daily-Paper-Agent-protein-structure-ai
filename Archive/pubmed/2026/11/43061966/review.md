## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no access to full manuscript, figures, tables, or supplementary materials
- **Shared manuscript claim summary** The authors propose AMY-SA-XGBoost, a machine learning model based on XGBoost, to predict amylase specific activity from amino acid sequences. They report construction of a curated dataset of 178 samples, model performance with R2 of 0.9378 and RMSE of 0.4329, identification of impactful residues, and experimental validation of 14 predicted high-activity mutants, with S359N achieving 9573 +/- 21.30 U/mg.
- **Visible evidence base** Abstract text only; no dataset description, model architecture details, feature encoding, cross-validation strategy, or experimental protocols are provided
- **Missing materials affecting confidence** Full manuscript, dataset composition and curation criteria, model hyperparameters, feature importance analysis, experimental methods for mutant construction and activity assays, statistical analysis details, and any supplementary data

## Reviewer
- **Overall assessment** The abstract presents a potentially useful application of machine learning to enzyme engineering, but the evidence provided is insufficient to evaluate the robustness of the model, the quality of the dataset, or the validity of the experimental validation. The reported performance metrics are promising, yet key methodological details are absent, and the small dataset size raises concerns about generalizability and overfitting. The claim that the model can identify impactful residues and predict mutant activity is not substantiated by the abstract alone.
- **Who would be interested in the results, and why** Researchers in enzyme engineering, protein engineering, and industrial biotechnology would be interested, as the approach could reduce the cost and time of screening amylase variants for food and pharmaceutical applications. Machine learning practitioners focused on protein function prediction may also find the methodology relevant.
- **Major strengths** The problem is practically important, as experimental activity measurement is resource-intensive. The inclusion of experimental validation for 14 predicted mutants is a notable strength, as it provides a direct test of the model's utility. The reported performance metrics are strong, if reproducible.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
  - R1-M4
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3, R1-M4
- **Assessment against Nature-style criteria** Originality is moderate, as machine learning for enzyme property prediction is an active field, though the specific application to amylase specific activity may be novel. Scientific importance is moderate, given the industrial relevance of amylase, but the impact is limited by the narrow scope and small dataset. Interdisciplinary readership is plausible, spanning synthetic biology, bioinformatics, and biocatalysis. Technical soundness cannot be assessed from the abstract alone, as critical details on data curation, model validation, and experimental methods are missing. Readability for nonspecialists is adequate, but the abstract lacks sufficient context on the machine learning approach and its limitations.
- **Recommendation posture** Currently not established from the provided evidence. The abstract suggests potential, but the absence of methodological detail and the small dataset size preclude a supportive recommendation without full manuscript review.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Dataset quality and size
- **Claim pointer** The authors claim to have constructed a high-quality dataset comprising 178 samples suitable for studying amylase catalytic efficiency.
- **Evidence pointer** Abstract, dataset description; location not provided
- **Concern** The dataset contains only 178 samples, which is very small for training a machine learning model to predict a continuous enzymatic activity value. The abstract does not describe how the data were collected, screened, or normalized, nor does it specify the range of amylase sequences, organisms, or activity values included. The term "high-quality" is asserted without supporting criteria.
- **Why it matters** A small, potentially heterogeneous dataset risks overfitting and limits the generalizability of the model to unseen amylase variants. Without clear curation criteria, the reproducibility and applicability of the model are questionable.
- **Resolution test** Provide a detailed description of the dataset, including source databases, inclusion and exclusion criteria, sequence diversity metrics, activity value distribution, and any normalization or outlier handling. Demonstrate that the dataset size is sufficient for the model complexity, for example through learning curve analysis or cross-validation performance.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Model validation and performance
- **Claim pointer** The XGBoost-based model exhibited strong predictive performance for amylase activity, with an R2 of 0.9378 and an RMSE of 0.4329.
- **Evidence pointer** Abstract, performance metrics; location not provided
- **Concern** The abstract reports only R2 and RMSE without specifying the validation scheme, such as train-test split, cross-validation, or independent test set. It is unclear whether these metrics reflect performance on held-out data or on the training set. The units of RMSE are not stated, and the range of specific activity values is not given, making the RMSE difficult to interpret.
- **Why it matters** Without a clear validation strategy, the reported performance may be optimistically biased. The interpretability of RMSE depends on the activity scale, and the absence of this context undermines the claim of strong predictive performance.
- **Resolution test** Specify the validation protocol, including the proportion of data used for training and testing, the number of cross-validation folds if used, and the distribution of activity values. Report performance metrics on an independent test set and provide the units and scale of the activity values.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Experimental validation
- **Claim pointer** The authors screened 14 amylase mutants with the highest predicted increases in specific activity and experimentally validated each mutant. Experimental results confirm that AMY-SA-XGBoost accurately predicts the specific activity of amylase mutants based on their amino acid sequences, successfully identifying variants with higher activity.
- **Evidence pointer** Abstract, experimental validation; location not provided
- **Concern** The abstract states that 14 mutants were validated, but it does not provide details on the experimental methods, such as expression system, purification protocol, activity assay conditions, or the number of replicates. Only one mutant, S359N, is mentioned with a specific activity value, and the error is reported as 9573 +/- 21.30 U/mg, but the number of replicates and the statistical analysis are not described. The claim that the model "accurately predicts" is based on a small number of validated mutants, and the abstract does not report how many of the 14 mutants showed increased activity or the correlation between predicted and measured values.
- **Why it matters** Experimental validation is the key evidence for the model's practical utility. Without detailed methods and a full reporting of results for all 14 mutants, the claim of accurate prediction is not supported. The selection of only the top 14 predicted mutants may introduce selection bias, and the absence of negative controls or comparison to baseline methods weakens the conclusion.
- **Resolution test** Provide full experimental details, including expression and assay protocols, replicate numbers, and statistical error analysis. Report the predicted and measured specific activities for all 14 mutants, including any that did not show improvement, and present a correlation or error analysis between predictions and measurements.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Feature and residue importance
- **Claim pointer** The AMY-SA-XGBoost can capture specific activity changes in mutated enzymes and identify amino acid residues with substantial impact on specific activity.
- **Evidence pointer** Abstract, residue identification; location not provided
- **Concern** The abstract claims that the model can identify impactful residues, but no details are given on the feature encoding, the method for assessing residue importance, or the specific residues identified. The claim is presented without supporting evidence, such as a list of residues, a comparison to known functional residues, or experimental validation of residue contributions.
- **Why it matters** Identifying impactful residues is a potentially valuable outcome, but the abstract does not demonstrate that the model's importance scores are biologically meaningful. Without validation, this claim remains speculative and could mislead readers about the model's interpretability.
- **Resolution test** Describe the feature encoding and the method used to derive residue importance, such as SHAP values or permutation importance. Provide a list of identified residues and validate their impact through mutagenesis experiments or comparison to published functional data.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of model naming
- **Affected element** Model name
- **Evidence pointer** Abstract, title; location not provided
- **Issue** The model name "AMY-SA-XGBoost" is descriptive but the abstract does not explain the acronym or the rationale for the name.
- **Required correction** Define the acronym in the abstract, for example, "AMY-SA-XGBoost (Amylase Specific Activity XGBoost)".

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Error reporting
- **Affected element** Experimental result for S359N
- **Evidence pointer** Abstract, experimental validation; location not provided
- **Issue** The value "9573 +/- 21.30 U/mg" is reported without specifying the number of replicates or the type of error (standard deviation or standard error).
- **Required correction** Specify the number of replicates and the error type, for example, "mean +/- SD from three independent measurements".

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Context for performance comparison
- **Affected element** Model performance
- **Evidence pointer** Abstract, performance metrics; location not provided
- **Issue** The abstract does not compare the model's performance to any baseline or alternative method, such as other machine learning models or traditional sequence-based predictors.
- **Required correction** Include a brief comparison to a baseline model or a statement on why XGBoost was chosen over other approaches.

## Risk / unsupported claims
- The claim that the dataset is "high-quality" is unsupported without curation details.
- The claim that the model "can capture specific activity changes in mutated enzymes and identify amino acid residues with substantial impact" is unsupported without feature importance analysis or validation.
- The claim that experimental results "confirm that AMY-SA-XGBoost accurately predicts" is not fully supported, as results for only one of 14 mutants are reported.
- The generalizability of the model to diverse amylase sequences is not assessable from the abstract.