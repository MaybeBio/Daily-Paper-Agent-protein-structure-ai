## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as stated in the abstract; no methods, figures, tables, or supplementary material were provided
- **Shared manuscript claim summary** The authors propose that sequence-based ranking metrics derived from protein language models (PLMs), specifically the L1 distance between embedding representations, can serve as computationally efficient surrogates for predicting structure-disrupting mutations, thereby reducing the need for full structure prediction in high-throughput protein engineering.
- **Visible evidence base** Abstract text only; no quantitative results, dataset descriptions, benchmark details, or statistical analyses are available
- **Missing materials affecting confidence** Full manuscript, methods section, all figures and tables, supplementary information, code availability, and any quantitative performance metrics

## Reviewer
- **Overall assessment** The abstract presents a conceptually appealing and practically motivated idea: using PLM embedding distances to screen for structure-disrupting mutations without performing expensive structure prediction. The premise is well grounded in the current literature on protein language models and their structural encoding capabilities. However, the abstract provides no quantitative evidence, no benchmark comparisons, no dataset descriptions, and no statistical validation. As such, the central claim of robustness and efficiency cannot be evaluated from the supplied material. The work may be of interest to the protein engineering community, but the evidence base is insufficient to establish the case.
- **Who would be interested in the results, and why** Researchers in protein engineering, directed evolution, and computational protein design would be interested, as the proposed approach could accelerate variant screening pipelines. Additionally, developers of protein language models and those working on structure prediction surrogates would find the comparative evaluation of embedding-based metrics relevant.
- **Major strengths** The problem addressed is timely and practically important, given the computational bottleneck of structure prediction in high-throughput settings. The use of PLM embeddings as structural surrogates is a well-motivated and plausible approach. The abstract clearly articulates the potential impact of reducing computational cost while maintaining sensitivity to large structural perturbations.
- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3
- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1 (no quantitative evidence), R1-M2 (no benchmark or dataset description), R1-M3 (no comparison to existing methods)
- **Assessment against Nature-style criteria**  
  - Originality: The idea of using PLM embedding distances for mutation screening is not entirely novel, as similar concepts have been explored in the literature, but the specific focus on structure-disrupting mutation identification may offer a new angle.  
  - Scientific importance: Potentially high for applied protein engineering, but the lack of demonstrated performance limits the current importance.  
  - Interdisciplinary readership: The topic bridges machine learning and protein engineering, which could attract a broad audience if the results are compelling.  
  - Technical soundness: Cannot be assessed from the abstract alone; no methodological details or validation are provided.  
  - Readability for nonspecialists: The abstract is clearly written and accessible, with appropriate context for readers unfamiliar with PLMs.
- **Recommendation posture** Currently not established from the provided evidence. The concept is promising, but the abstract lacks the quantitative and methodological detail required to support the claims. A full manuscript with rigorous benchmarking would be needed to assess whether the approach is genuinely robust and efficient.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Evidence sufficiency  
- **Claim pointer** The authors claim that embedding distance, particularly the L1 distance, provides a "robust and computationally efficient signal for identifying structure-disrupting mutations."  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The abstract provides no quantitative results, no performance metrics, no statistical significance tests, and no comparison against baseline methods. The claim of robustness is unsupported by any visible data.  
- **Why it matters** Without quantitative evidence, the reader cannot assess whether the proposed metric actually works, how well it performs relative to existing approaches, or whether the observed effects are meaningful or due to chance.  
- **Resolution test** Provide performance metrics such as correlation coefficients, area under the ROC curve, precision-recall values, or similar measures, along with confidence intervals and statistical tests, for the proposed metric across the evaluated proteins and mutation regimes.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Reproducibility  
- **Claim pointer** The authors state that they conducted a "systematic evaluation across multiple proteins, mutation regimes, and structure-prediction backbones."  
- **Evidence pointer** Abstract; location not provided  
- **Concern** No details are given about which proteins were used, how many mutations were evaluated, what mutation types were considered, or which structure-prediction backbones were employed. The scope of the evaluation is entirely unspecified.  
- **Why it matters** Reproducibility is a core requirement for scientific claims. Without a clear description of the datasets and experimental setup, the results cannot be replicated or verified by independent researchers.  
- **Resolution test** Include a detailed methods section describing the protein datasets, mutation generation protocols, structure-prediction tools used, and the exact procedure for computing embedding distances.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Comparative validity  
- **Claim pointer** The authors imply that their sequence-level screening approach can "substantially reduce the need for expensive structure prediction while preserving sensitivity to large structural perturbations."  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The abstract does not compare the proposed method against existing sequence-based or structure-based screening approaches. It is unclear whether the L1 embedding distance outperforms simpler metrics such as sequence identity, substitution matrix scores, or other PLM-derived measures.  
- **Why it matters** Without a baseline comparison, the claimed advantage of the proposed method cannot be established. The reader cannot determine whether the approach offers a genuine improvement over existing tools or merely replicates their performance.  
- **Resolution test** Provide a benchmark comparing the proposed L1 embedding distance against at least one or two established sequence-based metrics and, if feasible, against structure-based predictions, with appropriate statistical analysis.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** Definition of "structure-disrupting"  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The abstract does not define what constitutes a "structure-disrupting" mutation. Is this based on RMSD thresholds, fold changes, or some other criterion?  
- **Required correction** Provide an explicit operational definition of structure disruption in the abstract or methods.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Technical detail  
- **Affected element** Choice of L1 distance  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The abstract states that L1 distance was found to be robust, but no rationale is given for why L1 was chosen over other distance metrics such as L2, cosine similarity, or Mahalanobis distance.  
- **Required correction** Briefly justify the choice of L1 distance or state that other metrics were tested and L1 performed best.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Generalizability  
- **Affected element** Scope of evaluation  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The abstract mentions "multiple proteins" but does not indicate the diversity of these proteins in terms of fold class, size, or evolutionary distance.  
- **Required correction** Specify the range of protein families and structural classes included in the evaluation to support claims of generalizability.

## Risk / unsupported claims
- The claim that L1 embedding distance is "robust" is unsupported due to the absence of any quantitative results.
- The claim that sequence-level screening can "substantially reduce the need for expensive structure prediction" is unsupported without comparative runtime or cost data.
- The claim of "preserving sensitivity to large structural perturbations" is unsupported without defined thresholds or sensitivity analyses.
- The generalizability of the findings across proteins and mutation regimes is not assessable given the lack of dataset descriptions.