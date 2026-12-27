## Review setup
- **Input scope** Full manuscript text (abstract, introduction, methodology, experiments, conclusion) without supplementary appendices or figures
- **Assessment boundary** Scientific validity, methodological soundness, claims versus evidence, and presentation quality of the described algorithm and its evaluation
- **Shared manuscript claim summary** The authors introduce PACK*, a randomized algorithm for partition function estimation in ensemble-based protein design. It uses branch decomposition to exactly normalize a learned proposal distribution, draws independent samples for importance reweighting, and provides finite-sample confidence intervals with PAC-style guarantees. Empirical results show high agreement with the prior MARK* method and speedups up to three orders of magnitude, plus a case study on SHV-1 beta-lactamase/BLIP mutation effects.
- **Visible evidence base** Main text sections 1-5, including equations, experimental descriptions, and summary statistics. Figures referenced but not directly viewable. Appendix mentioned but not provided.
- **Missing materials affecting confidence** Figures, tables, appendix sections (including proofs, algorithm pseudocode, and detailed experimental protocols), and the open-source code repository. These are essential for verifying statistical claims, implementation details, and reproducibility.

## Reviewer
- **Overall assessment** The manuscript presents a novel and potentially impactful approach to a computationally hard problem in protein design. The core idea of combining branch decomposition with importance sampling for partition function estimation is creative and well-motivated. The theoretical framework is carefully constructed, and the empirical results are promising. However, the absence of key materials (figures, appendix, code) limits the ability to fully assess the validity of the claims. Several technical details require clarification, particularly regarding the conditional mean excess assumption, the choice of clipping threshold, and the interpretation of the case study results.
- **Who would be interested in the results, and why** Computational protein designers, structural biologists, and researchers in statistical sampling methods for molecular systems. The work addresses a bottleneck in ensemble-based design and offers a practical speedup, which could enable larger design spaces. The methodological contribution on exact normalization of learned proposal distributions may also interest the broader Monte Carlo and machine learning communities.
- **Major strengths** 1) Novel combination of branch decomposition and importance sampling for partition function estimation, extending prior work in a meaningful way. 2) Rigorous theoretical framework with finite-sample guarantees, a clear improvement over asymptotic-only methods. 3) Strong empirical validation against exact enumeration and comparison with the state-of-the-art MARK* method. 4) Demonstrated practical utility through a biologically relevant case study. 5) Open-source implementation in the established Osprey suite.
- **Major Concerns** 
  - R1-M1: The conditional mean excess assumption (Eq. 9) is central to the theoretical guarantee but its practical verifiability and robustness are not adequately discussed. The manuscript states a hypothesis test is used, but details are deferred to the appendix. The assumption may be difficult to validate in practice, and violations could lead to invalid confidence intervals.
  - R1-M2: The choice of clipping threshold B is not justified. The manuscript mentions it is chosen before final sampling but does not explain how it is selected or how sensitive the results are to this choice. An arbitrary or poorly chosen threshold could significantly affect the width and validity of the confidence intervals.
  - R1-M3: The case study on SHV-1/BLIP, while interesting, is presented as a validation of the method's ability to capture mutation-induced conformational changes. However, the comparison is qualitative, and the claim that the results are "consistent with experimentally observed interactions" is weak. The manuscript acknowledges that the precise chi-2 geometry is not fully recovered, which raises questions about the accuracy of the underlying energy model and the interpretability of the ensemble predictions.
  - R1-M4: The speedup claims are based on a comparison with MARK* under specific resource allocations (e.g., 128 CPUs for PACK* vs. 64 for MARK*). The manuscript does not clearly separate the effects of algorithmic improvement from those of increased parallel resources. A fairer comparison would involve matched computational budgets.
- **Minor Comments** 
  - R1-m1: The abstract states "up to three orders of magnitude" speedup, but the main text reports a maximum of 2282.1-fold, which is slightly over three orders. The phrasing is acceptable but should be consistent.
  - R1-m2: The introduction mentions "34 clinical trials" for Osprey-based designs. This is a strong claim that should be referenced or qualified, as it may be seen as promotional.
  - R1-m3: The manuscript uses the term "probably approximately correct" which is standard, but the connection to the PAC learning framework could be made more explicit for readers unfamiliar with the term.
  - R1-m4: The description of the L-distribution learning process is brief. A more detailed explanation of the regression procedure and the role of the two-fold cross-validation would improve clarity.
  - R1-m5: The manuscript states that "CPU execution provided higher aggregate CCD throughput than GPU execution" but does not provide data to support this claim. This is relevant for understanding the resource trade-offs.
- **Technical failings that need to be addressed before the case is established** The conditional mean excess assumption and the clipping threshold selection are not sufficiently justified or analyzed. The case study's qualitative nature and the resource-mismatched speedup comparison weaken the empirical claims. The lack of access to the appendix and figures prevents full verification of the theoretical proofs and experimental details.
- **Assessment against Nature-style criteria** 
  - Originality: High. The combination of branch decomposition with importance sampling for partition function estimation is novel and extends the state of the art.
  - Scientific importance: High. The problem of efficient partition function estimation is central to computational protein design, and a practical speedup with guarantees could have broad impact.
  - Interdisciplinary readership: Moderate. The work is primarily of interest to computational biologists and method developers. The statistical and algorithmic aspects may appeal to a wider audience, but the presentation is specialized.
  - Technical soundness: Moderate. The theoretical framework appears sound, but key assumptions and implementation details are not fully verifiable from the provided material. The empirical validation is promising but has limitations.
  - Readability for nonspecialists: Moderate. The manuscript is well-structured but assumes familiarity with protein design and Monte Carlo methods. The abstract is accessible, but the methodology section is dense.
- **Recommendation posture** Supportive if technical concerns are resolved. The core idea is promising and the results are encouraging, but the manuscript requires substantial revisions to address the concerns about assumptions, threshold selection, and the strength of the empirical claims. Access to the appendix and code is essential for a full evaluation.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Theoretical validity
- **Claim pointer** The manuscript claims that under the conditional mean excess assumption (Eq. 9), the confidence interval in Theorem 2 contains the true partition function with probability at least 1-delta.
- **Evidence pointer** Section 3, Eq. 9, Theorem 2
- **Concern** The conditional mean excess assumption is a strong condition on the tail behavior of the importance weights. The manuscript states that a hypothesis test is used to check this assumption, but the details are deferred to the appendix. Without seeing the test, it is unclear how powerful it is, how it handles the multiple testing problem across the three molecular states, and what happens if the assumption is violated. The assumption is not standard and its practical implications are not discussed.
- **Why it matters** If the assumption is violated, the confidence interval may not have the claimed coverage probability, undermining the PAC-style guarantee. The practical utility of the method depends on the assumption being verifiable and reasonably mild.
- **Resolution test** Provide the hypothesis test details in the main text or appendix, including its power analysis and behavior under model misspecification. Discuss the consequences of assumption violation and whether the method degrades gracefully.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological robustness
- **Claim pointer** The manuscript claims that PACK* yields finite-sample confidence intervals with user-specified accuracy epsilon and failure probability delta.
- **Evidence pointer** Section 2.3, Section 3, Eq. 10
- **Concern** The clipping threshold B is a key parameter that controls the bias-variance trade-off in the importance sampling estimator. The manuscript does not explain how B is chosen, what its units are, or how sensitive the results are to this choice. A poor choice could lead to either overly wide intervals (if B is too small) or invalid intervals (if B is too large and the tail assumption is violated).
- **Why it matters** The method's practical reliability depends on the user being able to choose B in a principled way. Without guidance, the method may be difficult to use correctly.
- **Resolution test** Provide a clear procedure for selecting B, including any theoretical justification or empirical sensitivity analysis. Show how the results vary with B in the benchmarks.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Empirical validation
- **Claim pointer** The manuscript claims that PACK* revealed mutation-induced reorganization of the SHV-1 D104 side-chain, with the population of a salt-bridge proxy increasing from nearly zero to approximately 52% in the E73M mutant.
- **Evidence pointer** Section 4.4, Figure 3
- **Concern** The case study is presented as a validation of the method's ability to capture biologically relevant conformational changes. However, the comparison with experimental data is qualitative, and the manuscript acknowledges that the precise chi-2 geometry is not fully recovered. This raises questions about whether the ensemble predictions are accurate enough for practical use in understanding mutation effects.
- **Why it matters** The case study is a key demonstration of the method's utility beyond benchmark numbers. If the predictions are only qualitatively correct, the practical value for guiding experimental work is limited.
- **Resolution test** Provide a more quantitative comparison with experimental data, such as distance distributions or population ratios, and discuss the implications of the incomplete chi-2 recovery for the method's applicability.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Fairness of comparison
- **Claim pointer** The manuscript claims speedups of up to 2282.1-fold over MARK*.
- **Evidence pointer** Section 4.3, Figure 2B
- **Concern** The speedup comparison uses different resource allocations for the two methods (128 CPUs for PACK* vs. 64 for MARK*). This confounds algorithmic improvement with increased parallel resources. A fairer comparison would use matched computational budgets or report scaling behavior.
- **Why it matters** The speedup claim is a major selling point of the method. If it is partly due to resource differences, the true algorithmic advantage may be smaller.
- **Resolution test** Provide a comparison with matched resources or report the scaling of both methods with CPU count. Clarify the contribution of algorithmic vs. resource effects to the observed speedup.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Consistency
- **Affected element** Abstract
- **Evidence pointer** Abstract
- **Issue** The abstract states "up to three orders of magnitude" while the main text reports a maximum speedup of 2282.1-fold, which is slightly over three orders. The phrasing is acceptable but should be consistent.
- **Required correction** Use a consistent phrasing, e.g., "up to 2282-fold" or "over three orders of magnitude."

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Claim substantiation
- **Affected element** Introduction
- **Evidence pointer** Introduction
- **Issue** The claim that Osprey-based designs are in "34 clinical trials" is strong and not referenced. This could be seen as promotional and may not be verifiable.
- **Required correction** Add a reference or qualify the claim, e.g., "as of the time of writing, designs using Osprey have been reported in clinical trials."

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Section 3
- **Evidence pointer** Section 3
- **Issue** The connection between the PAC-style guarantee and the classical PAC learning framework is not made explicit. Readers unfamiliar with the term may not understand the analogy.
- **Required correction** Briefly explain the analogy to PAC learning, e.g., "similar in spirit to probably approximately correct learning, where the guarantee holds with high probability over the sampling process."

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Presentation
- **Affected element** Section 2.3
- **Evidence pointer** Section 2.3
- **Issue** The description of the L-distribution learning process is brief. The regression procedure and the role of cross-validation are not fully explained.
- **Required correction** Provide a more detailed description of the learning algorithm, including the feature representation and the objective function.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Technical detail
- **Affected element** Section 4.3
- **Evidence pointer** Section 4.3
- **Issue** The claim that CPU execution provided higher aggregate CCD throughput than GPU execution is not supported by data. This is relevant for understanding the resource trade-offs.
- **Required correction** Provide benchmark data or a reference to support this claim, or soften the statement.

## Risk / unsupported claims
- The claim that PACK* provides "the first use of branch decomposition in computational protein design to compute q_eta exactly" is not verifiable without a thorough literature search, but it is plausible and appropriately scoped.
- The claim that the case study results are "consistent with experimentally observed interactions" is weak and qualitative; the manuscript acknowledges incomplete recovery of chi-2 geometry, which limits the strength of this claim.
- The speedup claims are confounded by resource allocation differences and should be interpreted with caution.
- The practical validity of the conditional mean excess assumption is not established from the provided material; the hypothesis test details are in the appendix, which was not available for review.