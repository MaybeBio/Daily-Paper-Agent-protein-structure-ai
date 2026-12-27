## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no methods, figures, tables, or supplementary material provided
- **Shared manuscript claim summary** The authors report a Kaggle code competition for RNA 3D structure prediction involving over 1,700 teams and 43 previously unreleased structures. They claim that the top three submitted algorithms performed within statistical error of CASP16 winners, that the top strategy used template-based modeling without deep learning, and that an integrated model, RNAPro, retrospectively outperformed individual Kaggle models on the same test set. They conclude that template-based modeling is of growing importance in RNA structure prediction.
- **Visible evidence base** Abstract text only; no quantitative results, statistical details, or methodological descriptions are provided
- **Missing materials affecting confidence** Full manuscript, methods section, figures, tables, supplementary information, competition design details, benchmark definitions, and statistical analysis

## Reviewer
- **Overall assessment** The abstract describes a potentially significant community effort in RNA structure prediction, with a surprising and interesting finding regarding the success of template-based approaches over deep learning. However, the abstract alone provides insufficient detail to evaluate the validity of the central claims. Key quantitative outcomes, statistical methods, and the nature of the "retrospective" comparison are not described. The scientific importance is potentially high, but the evidence base is too thin to assess technical soundness or reproducibility.
- **Who would be interested in the results, and why** Structural biologists, RNA biologists, computational biologists, and researchers in machine learning applied to biomolecular structure prediction. The results are relevant to those interested in the comparative performance of template-based versus deep learning methods, and to the broader community engaged in community-driven benchmarking efforts such as CASP and Kaggle competitions.
- **Major strengths** The scale of the competition, with over 1,700 teams and 43 previously unreleased structures, is substantial and suggests a rigorous blind test. The finding that a non-deep-learning template-based strategy won is unexpected and could challenge current assumptions in the field. The integration of multiple strategies into a single model, RNAPro, is a constructive step toward practical application.
- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3
- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3
- **Technical failings that need to be addressed before the case is established** The abstract does not provide any quantitative metrics, statistical error estimates, or details on how "within statistical error" was determined. The "retrospective outperformance" of RNAPro is not defined in terms of the comparison protocol, and the possibility of overfitting or information leakage in the integration step cannot be assessed. The absence of any methodological detail prevents evaluation of the template-discovery pipeline.
- **Assessment against Nature-style criteria**  
  Originality: The finding that a template-based approach outperforms deep learning in a blind competition is original and potentially field-changing, but the abstract does not provide enough context to establish novelty relative to prior work.  
  Scientific importance: High, if the claims hold, as RNA structure prediction is a long-standing problem and the result could redirect research efforts.  
  Interdisciplinary readership: The topic is of interest to structural biology, computational biology, and machine learning communities, but the abstract is written in a way that is accessible to a broad scientific audience.  
  Technical soundness: Not assessable from the abstract alone; no metrics, statistical tests, or methodological details are provided.  
  Readability for nonspecialists: The abstract is clear and concise, but the lack of quantitative context limits its accessibility to nonspecialists who may not understand the significance of "within statistical error" without further explanation.
- **Recommendation posture** Currently not established from the provided evidence. The claims are potentially important, but the abstract alone does not provide sufficient evidence to support them. A full manuscript with detailed methods and results is required for proper evaluation.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Evidence quality  
- **Claim pointer** "The top three submitted algorithms achieved scores within statistical error of the winners of the recent CASP16 competition."  
- **Evidence pointer** Abstract, location not provided  
- **Concern** The abstract states that the top three algorithms performed within statistical error of CASP16 winners, but no specific scores, error bars, or statistical tests are reported. It is unclear what metric was used, how statistical error was defined, and whether the comparison was made on identical targets or under comparable conditions.  
- **Why it matters** This is the central quantitative claim of the abstract. Without explicit numbers and statistical methodology, the claim cannot be verified or reproduced, and the reader cannot judge the significance of the result.  
- **Resolution test** Provide the specific evaluation metric, the scores for the top three Kaggle algorithms and CASP16 winners, the statistical test used to determine equivalence, and the number of targets compared.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Methodological clarity  
- **Claim pointer** "The top Kaggle strategy involved a pipeline for discovering 3D templates, without the use of deep learning."  
- **Evidence pointer** Abstract, location not provided  
- **Concern** The abstract does not describe the template-discovery pipeline in any detail. It is unclear how templates were identified, what structural databases were used, how the pipeline handled novel folds, and why this approach succeeded over deep learning methods.  
- **Why it matters** This is the most surprising and potentially field-changing claim. Without methodological detail, the reader cannot assess whether the result is robust, generalizable, or an artifact of the specific competition design.  
- **Resolution test** Describe the template-discovery pipeline in the methods, including algorithmic steps, input features, database sources, and any heuristics. Provide an analysis of why it outperformed deep learning approaches on the competition targets.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Comparison validity  
- **Claim pointer** "We integrated this template-modeling pipeline and other Kaggle strategies to develop a single model, RNAPro, that retrospectively outperformed individual Kaggle models on the same test set."  
- **Evidence pointer** Abstract, location not provided  
- **Concern** The term "retrospectively outperformed" is ambiguous. It is unclear whether RNAPro was trained or tuned on the test set, which would constitute a form of overfitting, or whether the integration was performed in a blind manner. The abstract does not specify the comparison protocol or the magnitude of the improvement.  
- **Why it matters** If RNAPro was developed with knowledge of the test set results, the comparison is not a valid measure of generalization. This claim is critical to the conclusion that template-based modeling is of growing importance, and the validity of the comparison directly affects the interpretation.  
- **Resolution test** Clarify the development timeline of RNAPro relative to the test set. Specify whether any test set information was used during integration, and provide a clear description of the comparison protocol, including the metric and the improvement magnitude.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** Competition description  
- **Evidence pointer** Abstract, location not provided  
- **Issue** The abstract states "over 1,700 teams" but does not specify the number of unique submissions, the duration of the competition, or the nature of the "code competition" format.  
- **Required correction** Provide brief details on the competition format, including the number of submissions, the evaluation procedure, and the timeline.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Context  
- **Affected element** Comparison to CASP16  
- **Evidence pointer** Abstract, location not provided  
- **Issue** The abstract does not explain how the Kaggle competition targets relate to CASP16 targets, which is necessary to interpret the comparison.  
- **Required correction** State whether the same targets were used, or describe the relationship between the two benchmark sets.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Terminology  
- **Affected element** "RNAPro"  
- **Evidence pointer** Abstract, location not provided  
- **Issue** The name "RNAPro" is introduced without explanation of its architecture or how it integrates the various strategies.  
- **Required correction** Provide a brief description of RNAPro's architecture and the integration approach in the abstract or methods.

## Risk / unsupported claims
- The claim that the top three algorithms performed within statistical error of CASP16 winners is unsupported without quantitative data and statistical details.
- The claim that the top strategy involved template discovery without deep learning is unsupported without methodological description.
- The claim that RNAPro retrospectively outperformed individual models is unsupported without a clear comparison protocol and results.
- The conclusion that template-based modeling is of growing importance is an interpretation that cannot be evaluated from the abstract alone.