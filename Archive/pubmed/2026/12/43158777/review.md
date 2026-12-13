## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no methods, figures, tables, or supplementary material were provided
- **Shared manuscript claim summary** The authors propose NucleoScan, a framework that converts independently predicted amino-terminal protein fragments into residue-level rankings of hydrogen/deuterium-exchange (HDX) protection. A fragment-emergence score (FES) combines a prefix-scan axis and a native-topology axis. The framework is benchmarked against Start2Fold HDX protection classes across 57 proteins, reporting median AUC-ROC values and precision-at-K improvements over a confidence-only baseline. The authors conclude that FES is a transparent, structure-informed prioritization score for small proteins with known native structure.
- **Visible evidence base** Abstract text only; no figures, tables, methods details, or supplementary data were provided
- **Missing materials affecting confidence** Full methods, all numerical results beyond those cited in the abstract, definition of FES components, details of baselines and ablations, bootstrap and Holm adjustment procedures, protein selection criteria, and any validation of the Start2Fold label alignment

## Reviewer
- **Overall assessment** The abstract presents a potentially useful scoring framework for HDX protection prioritization, but the central claim of added value from prefix scanning is not supported by the reported results. The authors themselves report that the native-topology axis alone performs comparably to or better than the full FES for the key protection classes, and that the prefix-scan axis alone is substantially weaker. The reported advantage over a confidence-only baseline is attributed mainly to native topology, not to the novel prefix-scanning component. The abstract is honest about this limitation, which is commendable, but the framing as a "language-model prefix scanning" contribution is not justified by the evidence shown. The performance decline with chain length further limits the scope of applicability. The work may be of interest to the HDX community, but the case for the specific methodological novelty is not established from the supplied material.
- **Who would be interested in the results, and why** Researchers in protein biophysics and structural biology who use HDX to probe protein dynamics and folding, particularly those working with small proteins of known structure. The framework could be of interest to computational biologists seeking structure-informed prioritization tools that do not require experimental HDX data. The transparent and auditable nature of the score may appeal to method developers.
- **Major strengths** The abstract is unusually candid about the limitations of the proposed method, including the lack of demonstrated added value from the prefix-scan axis and the performance decline with chain length. The benchmarking design, including multiple baselines, ablations, and per-protein AUC-ROC with bootstrap confidence intervals, suggests a rigorous evaluation approach. The use of paired statistical tests with Holm adjustment for multiple comparisons is appropriate.
- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3  
  - R1-M4
- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1 (central claim not supported), R1-M2 (native-topology axis outperforms full FES), R1-M3 (chain-length dependence limits scope)
- **Assessment against Nature-style criteria**  
  - Originality: The combination of fragment-level prediction with native-topology features is not clearly novel, and the abstract does not demonstrate that the prefix-scanning component adds value beyond existing structure-based approaches. The originality claim is therefore weak.  
  - Scientific importance: HDX protection prediction is a relevant problem, but the demonstrated performance is modest and limited to small proteins, reducing the likely impact.  
  - Interdisciplinary readership: The work sits at the interface of computational biology and biophysics, but the abstract does not make a compelling case for broad interdisciplinary interest.  
  - Technical soundness: The statistical approach appears sound, but the absence of methods details prevents full assessment. The reported results are internally consistent and honestly presented.  
  - Readability for nonspecialists: The abstract is dense and assumes familiarity with HDX, ESMFold, and AUC-ROC terminology. It is not accessible to a broad scientific audience.
- **Recommendation posture** Currently not established from the provided evidence. The abstract itself acknowledges that the prefix-scanning component does not add demonstrable value, and the native-topology axis alone performs comparably or better. The case for the proposed framework as a novel contribution would require additional evidence, likely from a full manuscript with detailed methods and additional analyses.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Claim validity  
- **Claim pointer** The abstract claims that FES is a "transparent, structure-informed prioritization score" and implies that the prefix-scanning component contributes to its performance.  
- **Evidence pointer** Abstract, results section  
- **Concern** The central claim of the framework is that independently predicted amino-terminal fragments are converted into residue-level HDX protection rankings. However, the reported results show that the native-topology axis alone, which uses no prediction, is not distinguishable from FES for early protection (AUC-ROC 0.772 vs. 0.746, paired difference -0.005) and scores higher for strong protection. The prefix-scan axis alone is substantially weaker (0.626). The authors state that "the advantage over confidence therefore derives mainly from native topology, and an added contribution of prefix scanning was not demonstrated."  
- **Why it matters** The proposed methodological novelty is the prefix-scanning approach. If the prefix-scanning component does not add value beyond native topology, the framework reduces to a structure-based scoring method that does not require language-model predictions. The title and framing emphasize "Language-Model Prefix Scanning," which is not supported by the evidence.  
- **Resolution test** Provide an analysis that isolates the contribution of the prefix-scan axis, such as a comparison of FES against the native-topology axis alone across all protection classes and metrics, with statistical testing. If the prefix-scan axis adds no significant value, the claim should be revised to reflect that the framework is primarily a native-topology-based method.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Comparative performance  
- **Claim pointer** The abstract reports that FES "raised median P@K over a confidence-only baseline from 0.290 to 0.400" for early protection, implying a meaningful improvement.  
- **Evidence pointer** Abstract, results section  
- **Concern** The improvement over the confidence-only baseline is attributed mainly to native topology, not to the prefix-scanning component. The native-topology axis alone achieved a P@K of 0.414 for early protection, which is higher than the full FES P@K of 0.400. This suggests that the prefix-scanning component may actually reduce performance relative to native topology alone.  
- **Why it matters** The reported improvement over baseline is not attributable to the proposed method's novel component. This undermines the case for the framework as presented and raises questions about whether the prefix-scanning component is beneficial or detrimental.  
- **Resolution test** Report the P@K and AUC-ROC for the native-topology axis alone and the prefix-scan axis alone for all protection classes, with confidence intervals and paired tests against FES. If the native-topology axis alone outperforms FES, the framework should be simplified or the prefix-scanning component should be redesigned.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Generalizability  
- **Claim pointer** The abstract states that "performance declined with chain length (Spearman rho = -0.48), as it did for native contact degree."  
- **Evidence pointer** Abstract, results section  
- **Concern** The framework is presented as a general prioritization score, but the performance decline with chain length is substantial (rho = -0.48). The authors conclude that FES is suitable for "small proteins with a known native structure," which is a narrow scope. The abstract does not report the range of protein sizes in the benchmark or the threshold at which performance becomes unacceptable.  
- **Why it matters** If the method only works for small proteins, its utility is limited. The abstract does not provide sufficient information to assess whether the chain-length dependence is a fundamental limitation or an artifact of the benchmark set.  
- **Resolution test** Provide a stratified analysis of performance by protein size, including the distribution of chain lengths in the benchmark, and identify the size range where FES remains reliable. If the method fails for larger proteins, this should be stated as a clear limitation with implications for applicability.

- **Concern ID** R1-M4  
- **Severity** Major  
- **Blocking** No  
- **Axis** Reproducibility  
- **Claim pointer** The abstract describes a benchmark against "six Start2Fold HDX protection classes in 57 proteins (184 protein-by-class evaluations) after sequence alignment of labels and native references."  
- **Evidence pointer** Abstract, methods description (location not provided)  
- **Concern** The abstract does not provide details on how the sequence alignment of labels and native references was performed, how the six protection classes are defined, or how the 57 proteins were selected. The definition of the fragment-emergence score components (native-contact recovery, backbone agreement, compactness, prediction confidence, contact degree, secondary structure, betweenness) is not given.  
- **Why it matters** Without these details, the results cannot be reproduced or independently verified. The abstract-level description is insufficient for a rigorous assessment of the methodology.  
- **Resolution test** Provide a full methods section with precise definitions of all score components, the alignment procedure, the protection class definitions, and the protein selection criteria. The methods should be detailed enough for an independent group to replicate the benchmark.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** Abstract title and framing  
- **Evidence pointer** Title  
- **Issue** The title emphasizes "Language-Model Prefix Scanning," but the results show that the prefix-scanning component does not add demonstrable value. The title may overstate the contribution of the language-model component.  
- **Required correction** Consider revising the title to reflect that the framework is primarily a native-topology-based method, or provide evidence that the prefix-scanning component contributes meaningfully.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Statistical reporting  
- **Affected element** Confidence intervals  
- **Evidence pointer** Abstract, results section  
- **Issue** The abstract reports 95% bootstrap confidence intervals for median AUC-ROC but does not report confidence intervals for the P@K values or the paired differences. The paired difference for P@K (0.087) is reported with a confidence interval, but the P@K values themselves lack intervals.  
- **Required correction** Report confidence intervals for all key metrics, including P@K and the native-topology-axis and prefix-scan-axis results, to allow a full assessment of uncertainty.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Scope statement  
- **Affected element** Conclusion  
- **Evidence pointer** Abstract, conclusion  
- **Issue** The conclusion states that FES is suitable for "small proteins with a known native structure," but the abstract does not define "small" or provide a quantitative threshold.  
- **Required correction** Provide a quantitative definition of the size range for which FES is reliable, based on the chain-length analysis.

## Risk / unsupported claims
- The claim that FES provides a "residue-level prioritization" of HDX protection is not fully supported because the abstract does not report per-residue performance metrics beyond AUC-ROC and P@K, which are aggregate measures.
- The claim that the framework is "auditable" is not defined or demonstrated in the abstract.
- The claim that the prefix-scanning component contributes to performance is explicitly contradicted by the reported results and is therefore unsupported.
- The generalizability of the framework beyond the 57 benchmark proteins is not established, particularly given the chain-length dependence.
- The performance of FES relative to other existing HDX prediction methods beyond the four baselines mentioned is not reported, so the comparative advantage is unclear.