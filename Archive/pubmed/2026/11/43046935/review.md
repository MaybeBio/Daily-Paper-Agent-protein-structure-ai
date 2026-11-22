## Review setup
- **Input scope** Full manuscript text (abstract, introduction, methods, results, discussion, conclusion, supplementary material references)
- **Assessment boundary** Scientific soundness, methodological rigor, claim-evidence alignment, and clarity of the ANCHOR pipeline as presented in the provided manuscript
- **Shared manuscript claim summary** The authors present ANCHOR, a two-stage AI-NGS consensus hierarchy for prioritizing high-affinity binders from affinity maturation campaigns. Using a Fyn SH2 domain model system, they report strong model performance (classification AUROC = 0.974; regression Pearson's r = 0.870), a biopanning-guided filter reducing search space by ~4 orders of magnitude with ~90% overlap with exhaustive screening, and a 56% hit rate among 16 evaluable consensus variants, several exceeding a previously established superbinder. They also demonstrate computational portability to an anti-HER2 scFv dataset.
- **Visible evidence base** Full manuscript text including methods, results, tables (referenced as Table 1-4), figures (referenced as Fig 1-6), and supplementary materials (referenced as Supplementary Tables S1-S31, Supplementary Figures S1-S18)
- **Missing materials affecting confidence** Actual figures and supplementary tables/figures were not provided; only referenced. This limits verification of detailed data, statistical analyses, and visual representations.

## Reviewer

- **Overall assessment** The manuscript presents a well-structured and thoughtfully designed computational pipeline for affinity maturation candidate prioritization. The core idea of decoupling model scores from candidate ranking and using conservation-guided consensus refinement is novel and addresses a genuine problem in display-based protein engineering. The experimental validation in the Fyn SH2 system is commendable, with a reasonable sample size of tested variants. However, several methodological details require clarification, and the reliance on a structural proxy for key comparative analyses weakens the strength of some claims. The transferability demonstration to the anti-HER2 dataset is computational only and lacks experimental validation, which is appropriately acknowledged but limits the generalizability claim.

- **Who would be interested in the results, and why** Researchers in protein engineering, display technologies (phage/yeast display), computational biology, and AI-guided protein design would find this work relevant. The ANCHOR pipeline offers a practical framework for those working with NGS data from affinity maturation campaigns, particularly where enrichment-affinity correlation is poor. The comparative benchmarking against language model zero-shot scoring and GP-based methods would interest computational protein engineers seeking robust prioritization strategies.

- **Major strengths** 
  1. The score-decoupled prioritization principle is conceptually novel and addresses a well-recognized limitation in display-based screening.
  2. The biopanning-guided filtering strategy is practical and computationally efficient, with a clear demonstration of ~4 orders of magnitude reduction in search space.
  3. The experimental validation with 16 consensus variants, including SPR-based affinity measurements, provides direct evidence for the pipeline's utility.
  4. The robustness analyses, including the Hamming-distance buffering and parameter sensitivity studies, demonstrate methodological thoroughness.
  5. The comparative benchmarking against multiple alternative approaches (ESM-2, ProtT5, GP-PI, hierarchical clustering) is comprehensive.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "ANCHOR reduced the searchable sequence space by approximately four orders of magnitude while maintaining a ~90% overlap with exhaustive screening"
- **Evidence pointer** Results section "A biopanning-guided filtering strategy to reduce computational load"; Supplementary Figure S7 and Supplementary Table S4
- **Concern** The ~90% overlap claim is based on comparison with exhaustive screening of the full 2.56 × 10^10 variant space. However, the exhaustive screening itself relies on the same classifier model applied to the full space, which is a computational prediction rather than experimental validation. The overlap metric therefore measures consistency between two computational approaches, not experimental recovery.
- **Why it matters** The claim of maintaining ~90% overlap with exhaustive screening is presented as a key advantage of the filtering strategy. If this overlap is between two computational predictions, it does not directly demonstrate that the filtered space retains experimentally validated high-affinity binders. The actual experimental hit rate (56%) is the more meaningful metric, but the overlap claim could be misinterpreted as experimental validation.
- **Resolution test** Clarify explicitly that the overlap is between computational predictions. If possible, provide experimental validation of a random sample of variants from the filtered space versus the exhaustive space to demonstrate that the filtering does not systematically exclude experimentally validated binders.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological rigor
- **Claim pointer** "Exploratory analyses using a structural proxy indicated robustness to parameter choices and a higher observed hit rate for ANCHOR than for the evaluated alternatives."
- **Evidence pointer** Results section "Proxy-based evaluation of ANCHOR robustness and comparative performance"; Table 4; Supplementary Figures S11-S16
- **Concern** The structural proxy (AF3-PLIP interaction count) is used as the primary outcome metric for multiple comparative analyses, including benchmarking against alternative methods. However, the proxy is validated only at the group level (high vs. low affinity), with a moderate and non-significant correlation with KD (Spearman's rho = -0.453, P = 0.139). Using this proxy to classify individual variants as "putative high-affinity" with a threshold of ≥10 interactions is not well-justified, given the weak individual-level correlation.
- **Why it matters** The comparative performance claims (ANCHOR vs. alternatives) rest heavily on this proxy. If the proxy is not reliable at the individual variant level, the comparative hit rates may not reflect true affinity differences. This is particularly concerning for the claim that ANCHOR outperforms GP-PI and other methods.
- **Resolution test** Provide additional validation of the proxy, such as correlation with experimentally measured KD for a larger set of variants, or use experimentally confirmed high/low affinity variants as the primary outcome for the comparative benchmarking. Alternatively, present the proxy-based results as purely exploratory and clearly separate them from experimentally validated claims.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Generalizability
- **Claim pointer** "Application to a public anti-HER2 scFv yeast-display NGS dataset demonstrated computational portability across datasets and library designs."
- **Evidence pointer** Results section "Computational application to a public anti-HER2 scFv display dataset"; Supplementary Figures S17-S18; Supplementary Table S31
- **Concern** The transferability demonstration is entirely computational. The authors identify 18 prioritized variants and use structural modeling to predict that 4 form more contacts with the antigen than WT. However, no experimental validation of these predictions is provided. The claim of "computational portability" is accurate, but the framing in the abstract and discussion could be interpreted as broader validation.
- **Why it matters** The utility of ANCHOR for other protein engineering campaigns depends on whether the computational prioritization translates to experimentally confirmed improved binders. Without experimental validation in a second system, the generalizability claim remains speculative.
- **Resolution test** Either temper the language to clearly state this is a computational demonstration only, or provide experimental validation of at least a subset of the prioritized anti-HER2 variants.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Statistical rigor
- **Claim pointer** "9 of 16 (56%) matched or exceeded the affinity of TrM" and "5 of 9 versus 0 of 6 (P = .0440)" after excluding previously reported binders
- **Evidence pointer** Results section "Conservation-guided consensus refinement improves the recovery of high-affinity variants"; Table 1; Table 2
- **Concern** The statistical comparison between ANCHOR and the regression-only baseline relies on very small sample sizes (9 vs. 6 after exclusions). The Fisher's exact test P-value of 0.0440 is marginally significant and would not survive multiple testing correction if multiple comparisons were considered. Additionally, the selection of which variants to exclude (previously reported binders) could introduce bias.
- **Why it matters** The claim that consensus refinement outperforms direct regression-based selection is a central finding. With such small sample sizes, the robustness of this conclusion is uncertain. The authors should acknowledge the exploratory nature of this comparison.
- **Resolution test** Provide confidence intervals for the hit rate differences, or acknowledge the limited statistical power and frame the comparison as preliminary. Consider whether additional experimental validation of more variants would strengthen the comparison.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Methods section "Construction of convolutional neural network prediction models"
- **Evidence pointer** Methods section; Figure 3a
- **Issue** The description of the CNN architecture is somewhat brief. While the grid-search procedure is mentioned, the final selected hyperparameters (beyond learning rate and batch size) are not fully specified. The kernel sizes for the four Conv1D layers are mentioned (1, 3, 9, 10) but other architectural details such as activation functions, padding strategies, and the exact structure of the dense layers could be clearer.
- **Required correction** Provide a more complete specification of the final model architectures, including activation functions, padding, and any regularization techniques. This would enhance reproducibility.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Data availability
- **Affected element** Data and code availability section
- **Evidence pointer** Data and code availability section
- **Issue** The raw sequencing data are available under accession PRJNA664254, but it is unclear whether this accession corresponds to the specific dataset used in this study or includes additional data from previous work. The GitHub repository is provided, but the specific version (v1.2.1) is noted as the "revision" version, which may cause confusion about which version corresponds to the published results.
- **Required correction** Clarify the relationship between the SRA accession and the specific dataset used here. Ensure the GitHub repository version is clearly linked to the published manuscript.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Interpretation
- **Affected element** Discussion section, paragraph on language model comparison
- **Evidence pointer** Discussion section; Supplementary Figure S14
- **Issue** The authors note that ESM-2 and ProtT5 zero-shot scores did not separate high- and low-affinity groups, and interpret this as indicating these models capture general sequence plausibility rather than target-specific affinity. While this interpretation is reasonable, the authors could more explicitly discuss the implications for the broader field of AI-guided protein engineering, where such models are increasingly used.
- **Required correction** Consider adding a brief discussion of how ANCHOR's approach complements or contrasts with language model-based methods, and under what conditions each might be preferred.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Presentation
- **Affected element** Abstract
- **Evidence pointer** Abstract
- **Issue** The abstract is dense and technical, which may limit accessibility for non-specialist readers. The key innovation (score-decoupled prioritization) is mentioned but could be explained more intuitively.
- **Required correction** Consider adding one sentence that explains the score-decoupled concept in plain language, e.g., "Instead of ranking candidates solely by model scores, ANCHOR uses model predictions to define a candidate pool and then derives consensus sequences within groups defined by the most variable position."

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Methods section "Phage biopanning"
- **Evidence pointer** Methods section
- **Issue** The biopanning procedure is described as "previously described [7]" with some details provided. However, the number of panning rounds, the specific washing conditions, and the criteria for increasing stringency across rounds are not fully detailed. This limits the reproducibility of the experimental protocol.
- **Required correction** Provide a more complete description of the biopanning protocol, including the number of rounds, washing conditions, and how stringency was increased.

## Risk / unsupported claims
- The claim of "~90% overlap with exhaustive screening" is between computational predictions, not experimentally validated, and could be misinterpreted.
- The comparative performance claims against alternative methods (ESM-2, ProtT5, GP-PI, hierarchical clustering) rely heavily on the AF3-PLIP structural proxy, which has weak individual-level correlation with KD.
- The transferability to the anti-HER2 scFv system is demonstrated computationally only, with no experimental validation.
- The statistical comparison between ANCHOR and regression-only baseline is based on small sample sizes and may not be robust.
- The statement "ANCHOR provides a practical framework for prioritizing affinity-maturation candidates" is supported for the Fyn SH2 system but broader applicability remains to be demonstrated.