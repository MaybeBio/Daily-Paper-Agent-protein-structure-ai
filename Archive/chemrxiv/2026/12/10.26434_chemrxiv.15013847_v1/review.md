## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no methods, figures, tables, or supplementary materials provided
- **Shared manuscript claim summary** The authors report that existing protein NMR chemical-shift predictors suffer from test-set leakage inflating their accuracy; they introduce a new corpus of re-referenced shift–structure pairs (12,710 shift sets, 12,896 structures) with homology-audited splits; they present DeepShift, a transformer using only atom types and interatomic distances, predicting 64 of 69 standard chemical shifts; the abstract is truncated mid-sentence.
- **Visible evidence base** Abstract text only; no quantitative performance metrics, benchmark comparisons, or validation details are provided
- **Missing materials affecting confidence** Full methods, performance tables, benchmark definitions, corpus construction details, homology-auditing procedure, model architecture specifics, and any comparison against existing predictors

## Reviewer
- **Overall assessment** The abstract presents a potentially important claim regarding test-set leakage in existing chemical-shift predictors and introduces a new large-scale corpus and a structure-only transformer model. However, the abstract is incomplete, and no quantitative evidence is provided to support the central claims of accuracy, scalability, or the leakage problem. The scientific premise is interesting, but the case is not established from the supplied material.
- **Who would be interested in the results, and why** Researchers in NMR spectroscopy, structural biology, and computational protein science would be interested, particularly those working on resonance assignment, structure validation, and ensemble refinement. The claim of leakage in existing predictors, if substantiated, would have broad implications for the field. The release of a large corpus would also be valuable for benchmarking and method development.
- **Major strengths** The identification of test-set leakage as a potential systemic issue in a mature field is a valuable and timely contribution. The scale of the proposed corpus, described as five times larger than previous resources, is a significant practical asset. The simplicity of the model input, using only atom types and interatomic distances, is a conceptually clean design choice that could improve generalizability.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** The abstract provides no numerical results, no benchmark comparisons, and no statistical evidence for the leakage claim. The truncation of the abstract prevents assessment of the final performance statement. Without these, the core claims are unsupported.
- **Assessment against Nature-style criteria** Originality is potentially high, as the leakage claim challenges established practice. Scientific importance is substantial if the claims hold, given the widespread use of chemical-shift predictors. Interdisciplinary readership is plausible, spanning NMR and machine learning communities. Technical soundness cannot be evaluated from the abstract alone. Readability for nonspecialists is adequate, though the truncated ending undermines clarity.
- **Recommendation posture** Currently not established from the provided evidence. The abstract is promising but incomplete, and the central claims require full quantitative support.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The authors claim that test-set leakage inflated the reported accuracy of leading protein NMR chemical-shift predictors.
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract asserts that test-set leakage inflated reported accuracy but provides no data, analysis, or methodological description to support this claim. No specific predictors are named, no leakage mechanism is described, and no quantitative comparison of inflated versus corrected accuracy is shown.
- **Why it matters** This is the foundational claim of the manuscript. If unsupported, the motivation for the new corpus and model is weakened. The claim also has potentially serious implications for the credibility of existing tools, so it must be rigorously demonstrated.
- **Resolution test** Provide a detailed analysis showing how leakage occurred in specific predictors, with quantitative evidence of accuracy inflation, and a description of the audit methodology used to detect it.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The authors claim that DeepShift predicts 64 of 69 standard chemical shifts, implying high accuracy and broad coverage.
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract states that DeepShift predicts 64 of 69 standard chemical shifts, but no performance metrics are provided. It is unclear whether this refers to prediction accuracy, coverage of shift types, or something else. No comparison to existing predictors is shown, and the sentence is truncated, leaving the claim incomplete.
- **Why it matters** The central contribution of the model is its predictive capability. Without quantitative results, such as correlation coefficients, root-mean-square deviations, or error distributions, the claim cannot be evaluated. The truncation further obscures the intended message.
- **Resolution test** Provide full performance metrics for DeepShift on the new corpus and on established benchmarks, with comparisons to existing predictors, and complete the statement of the 64 of 69 claim.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Reproducibility
- **Claim pointer** The authors claim to assemble and release the largest re-referenced shift–structure corpus with homology-audited splits.
- **Evidence pointer** Abstract, location not provided
- **Concern** The corpus is described as containing 12,710 shift sets and 12,896 structures, but no details are given on the re-referencing procedure, the homology-auditing method, the criteria for split construction, or the validation of corpus quality. The release mechanism and accessibility are also not described.
- **Why it matters** A corpus of this scale is a major resource, but its utility depends entirely on its quality and the rigor of its construction. Without methodological detail, the corpus cannot be assessed or reproduced, and downstream users cannot trust the splits.
- **Resolution test** Describe the re-referencing protocol, the homology-auditing algorithm, the split construction criteria, and provide a validation analysis demonstrating corpus quality and split integrity.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract structure
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract is truncated mid-sentence, which prevents full comprehension of the final claim and the overall conclusion.
- **Required correction** Complete the abstract with the full final sentence and ensure all claims are fully stated.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Precision
- **Affected element** Terminology
- **Evidence pointer** Abstract, location not provided
- **Issue** The phrase "64 of 69 standard chemical shifts" is ambiguous. It is unclear whether this refers to atom types, shift types, or a specific benchmark set.
- **Required correction** Define what the 69 standard chemical shifts are and clarify what "predicting" means in this context, such as coverage versus accuracy.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Context
- **Affected element** Benchmark description
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract mentions "leading protein NMR chemical-shift predictors" but does not name them or describe the benchmark used to assess leakage.
- **Required correction** Name the specific predictors evaluated and describe the benchmark protocol used to detect leakage.

## Risk / unsupported claims
- The claim that test-set leakage inflated reported accuracy of existing predictors is unsupported by any data or analysis in the abstract.
- The claim that DeepShift predicts 64 of 69 standard chemical shifts is unverifiable without performance metrics and is incomplete due to truncation.
- The claim of assembling the largest re-referenced corpus is plausible but unverifiable without methodological detail on re-referencing, homology auditing, and split construction.
- The general implication that DeepShift achieves accurate prediction at scale is not supported by any quantitative evidence in the abstract.