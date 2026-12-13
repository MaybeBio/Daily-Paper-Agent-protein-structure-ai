## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no full-text, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors present RPcontact, a sequence-only language-model-based framework for RNA-protein contact prediction, combining ERNIE-RNA and ESM-2 representations with attention-based inference. They report generalization from ribosome-associated training data to non-ribosomal complexes, and superior global contact ranking performance on a hard benchmark (TS_hard) compared to AlphaFold 3 and RoseTTAFoldNA, with modest gains from alternative language model combinations, while acknowledging overall low precision.
- **Visible evidence base** Abstract text only; benchmark name (TS_hard), metrics (Global auROC 0.78, Global auPR 0.0098), model names, and repository/DOI links
- **Missing materials affecting confidence** Full manuscript, methods section, benchmark construction details, all numerical results beyond the two headline metrics, supplementary data, code verification, and any statistical significance testing

## Reviewer
- **Overall assessment** The abstract presents a plausible and potentially useful contribution to RNA-protein contact prediction, addressing a real gap in sequence-only methods. The core idea of combining two language models with attention is reasonable, and the reported benchmark comparison against structure-based methods is interesting. However, the evidence base is too thin to evaluate technical soundness, statistical robustness, or the practical utility of the method. The extremely low auPR value raises questions about real-world applicability, and the lack of methodological detail prevents verification of the central claims.
- **Who would be interested in the results, and why** Computational biologists working on RNA-protein interactions, developers of deep learning methods for biomolecular structure prediction, and researchers in RNA biology who need contact-level predictions without structural inputs. The sequence-only approach could appeal to those studying systems where RNA or complex structures are unavailable.
- **Major strengths** The problem is well-motivated and practically relevant. The method avoids MSA, templates, and predicted structures, which is a meaningful simplification. The benchmark design (TS_hard with sequence and structural redundancy filtering) appears thoughtful. The comparison against AlphaFold 3 and RoseTTAFoldNA is ambitious and relevant. The code and data are publicly archived.
- **Major Concerns** The auPR of 0.0098 is extremely low, suggesting that the vast majority of predicted contacts are false positives, which undermines practical utility. The abstract does not report how this metric compares to a random baseline or to simpler sequence-based methods. The claim of "generalization" is based on unspecified test sets, and the statistical significance of the performance differences is not stated. The "slight further improvement" from alternative language models is not quantified. The abstract does not clarify whether the auROC/auPR are computed per-complex or pooled across complexes, which materially affects interpretation.
- **Minor Comments** The abstract would benefit from reporting precision at a fixed recall level, which is more interpretable than auPR for sparse contact prediction. The choice of ERNIE-RNA and ESM-2 is not justified relative to other available models. The abstract does not state the number of training complexes or the diversity of the training set. The phrase "global contact ranking" should be defined more precisely. The GitHub and Zenodo links are provided but their contents cannot be verified from the abstract.
- **Technical failings that need to be addressed before the case is established** The extremely low auPR without a baseline comparison; the absence of statistical significance testing for the reported improvements; the lack of methodological detail needed to reproduce the benchmark; the unquantified "slight further improvement" claim.
- **Assessment against Nature-style criteria** Originality: moderate, as combining existing language models is incremental but the sequence-only focus is a useful niche. Scientific importance: potentially relevant to RNA biology and structure prediction, but the low precision limits impact. Interdisciplinary readership: the abstract is accessible to computational biologists but may be too technical for experimental RNA biologists. Technical soundness: cannot be assessed from the abstract alone; the low auPR raises concerns. Readability for nonspecialists: the abstract is clear but assumes familiarity with auROC/auPR and language model terminology.

## Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "RPcontact achieved a Global auROC of 0.78 and a Global auPR of 0.0098, outperforming MSA- and template-assisted AlphaFold 3 and RoseTTAFoldNA for global contact ranking"
- **Evidence pointer** Abstract, Results section (location not provided)
- **Concern** The reported auPR of 0.0098 is exceptionally low. Without a comparison to a random baseline, a trivial predictor, or a simpler sequence-based method, it is impossible to determine whether this value represents any meaningful predictive signal. The claim of "outperforming" AlphaFold 3 and RoseTTAFoldNA is presented without the corresponding metrics for those methods, and without any statistical significance testing.
- **Why it matters** An auPR near 0.01 could indicate that the method is barely better than random guessing for a sparse contact prediction problem. If the comparison methods achieve similar or only slightly lower auPR values, the practical advantage of RPcontact is negligible. The core claim of the paper depends on demonstrating that the method provides useful contact information, which the current evidence does not establish.
- **Resolution test** Provide auPR and auROC for a random predictor, for a simple sequence-composition baseline, and for AlphaFold 3 and RoseTTAFoldNA on the same benchmark. Report confidence intervals or significance tests for the differences. Additionally, report precision at recall levels of 0.1, 0.2, and 0.5 to give a more interpretable picture of practical utility.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Reproducibility
- **Claim pointer** "Trained on ribosome-associated complexes, RPcontact generalizes to non-ribosomal dimeric complexes and multimeric RNA-protein interfaces"
- **Evidence pointer** Abstract, Results section (location not provided)
- **Concern** The abstract does not specify the composition of the training set, the number of complexes, the sequence identity thresholds used for splitting, or the exact definition of the test sets. The claim of generalization is made without describing how the test complexes differ from the training distribution, and without reporting performance on each test category separately.
- **Why it matters** Generalization claims are only meaningful if the train/test separation is clearly defined and if performance is reported per test category. Without this information, the reader cannot assess whether the method truly generalizes or whether the test sets are inadvertently similar to the training data. This is a fundamental reproducibility issue.
- **Resolution test** Describe the training set composition, the redundancy filtering criteria, and the exact construction of the test sets. Report performance separately for non-ribosomal dimeric complexes and multimeric interfaces, with the number of complexes and contacts in each set.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Metric interpretation
- **Claim pointer** "Combining the best replacements (RESM-650M and ESMC-6B, respectively) showed a slight further improvement over the ERNIE-RNA and ESM-2 combination"
- **Evidence pointer** Abstract, Results section (location not provided)
- **Concern** The "slight further improvement" is not quantified, and it is unclear whether this improvement is consistent across all test sets or driven by a subset. The abstract does not state whether this improvement is statistically significant or practically meaningful given the overall low precision.
- **Why it matters** The choice of language model combination is a key design decision. If the improvement is negligible or not robust, the simpler ERNIE-RNA and ESM-2 combination may be preferable for computational efficiency. The current claim is too vague to inform model selection.
- **Resolution test** Report the exact auROC and auPR values for both model combinations on all test sets, with significance testing. State whether the improvement is consistent across individual complexes or only apparent in pooled metrics.

## Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Benchmark description
- **Evidence pointer** Abstract, Results section (location not provided)
- **Issue** The term "TS_hard" is introduced without explaining what "TS" stands for or how the benchmark was constructed beyond the stated filtering criteria.
- **Required correction** Define "TS" and provide a brief description of the benchmark construction, including the source of the complexes and the number of test cases.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Interpretability
- **Affected element** Metric reporting
- **Evidence pointer** Abstract, Results section (location not provided)
- **Issue** The abstract reports only auROC and auPR, which are aggregate metrics. For a contact prediction problem, precision at fixed recall levels is more actionable for users.
- **Required correction** Add precision at recall 0.1, 0.2, and 0.5, or state that these values are available in the full manuscript.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Context
- **Affected element** Baseline comparison
- **Evidence pointer** Abstract, Results section (location not provided)
- **Issue** The abstract does not mention any comparison to simpler sequence-based methods, such as coevolution-based approaches or basic neural network baselines, which would help contextualize the benefit of using language models.
- **Required correction** Include at least one non-structure-based baseline in the comparison, or state in the abstract that such comparisons are provided in the full manuscript.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Accessibility
- **Affected element** Code availability
- **Evidence pointer** Abstract, Availability section
- **Issue** The abstract states that code is available but does not specify the license, the programming language, or the hardware requirements for running the model.
- **Required correction** Add a sentence in the availability section or the full manuscript specifying the license and basic usage requirements.

## Risk / unsupported claims
- The claim of outperforming AlphaFold 3 and RoseTettaFoldNA is unsupported because the comparison metrics for those methods are not provided in the abstract.
- The claim of generalization to non-ribosomal complexes is unsupported because the test set composition and per-category performance are not described.
- The "slight further improvement" from alternative language models is unquantified and therefore not assessable.
- The practical utility of the method is questionable given the auPR of 0.0098, but this cannot be fully evaluated without baseline comparisons.
- The overall performance claims cannot be independently verified from the abstract alone; full numerical results and methodology are required.