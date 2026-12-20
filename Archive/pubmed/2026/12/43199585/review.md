## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no methods, figures, tables, or supplementary material were provided
- **Shared manuscript claim summary** The authors introduce IDPFold2, a generative framework based on flow-matching with a mixture-of-experts architecture, which predicts conformational ensembles for folded domains, intrinsically disordered regions, and multidomain proteins, and extends to protein assemblies. They claim state-of-the-art performance in capturing functional states and fitting experimental data, and generalizability to large macromolecular complexes.
- **Visible evidence base** Abstract text only; no quantitative results, benchmark details, or experimental validation are visible
- **Missing materials affecting confidence** Full manuscript, methods section, all figures and tables, supplementary information, benchmark definitions, and any statistical or comparative analyses

## Reviewer
- **Overall assessment** The abstract presents a potentially significant advance in conformational ensemble prediction, addressing a clear gap in the field. However, the claims of state-of-the-art performance and generalizability are not supported by any visible quantitative evidence. The methodological novelty, while plausible, cannot be evaluated without technical details. The abstract is well written and accessible, but the scientific case is currently not established from the provided material.
- **Who would be interested in the results, and why** Structural biologists, computational biophysicists, and researchers studying intrinsically disordered proteins and protein dynamics would be interested. The work also has relevance for those developing deep learning methods for biomolecular structure prediction and for experimentalists seeking to interpret ensemble-based functional mechanisms.
- **Major strengths** The problem addressed is important and timely, as conformational heterogeneity remains a major limitation of current structure prediction tools. The proposed architecture, combining mixture-of-experts with flow-matching, is conceptually innovative and plausibly suited to the task. The extension to protein assemblies and IDR binding modes broadens the potential impact.
- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3
- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3
- **Assessment against Nature-style criteria**  
  Originality: The mixture-of-experts plus flow-matching approach appears novel, but the abstract does not provide enough detail to distinguish it from prior generative methods. Scientific importance: The problem is of high importance, and a robust solution would be of broad interest. Interdisciplinary readership: The abstract is written to appeal to both computational and experimental audiences, but the lack of quantitative results limits its persuasive power. Technical soundness: Cannot be assessed from the abstract alone; no methodological or validation details are provided. Readability for nonspecialists: The abstract is clear and accessible, with appropriate context and minimal jargon.
- **Recommendation posture** Currently not established from the provided evidence. The claims are plausible but unsupported. A full manuscript with quantitative benchmarks, methodological details, and validation against experimental data would be required to assess the case.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Evidence sufficiency  
- **Claim pointer** "IDPFold2 outperforms state-of-the-art methods in capturing key functional states and fitting the experimental observations across local and global scales."  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** The abstract claims superior performance over state-of-the-art methods, but no quantitative results, benchmark names, comparison metrics, or statistical significance are provided.  
- **Why it matters** A performance claim of this type is central to the paper's contribution. Without visible data, the claim is unverifiable and cannot be distinguished from promotional language.  
- **Resolution test** Provide benchmark datasets, comparison methods, evaluation metrics (e.g., RMSD, ensemble overlap, experimental observable fitting), and error bars or statistical tests in the full manuscript.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical detail  
- **Claim pointer** "IDPFold2 accurately predicts conformational ensembles for folded domains, IDRs and multidomain proteins."  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** The abstract does not describe the training data, model architecture specifics, loss functions, or how the mixture-of-experts routing is implemented. The term "accurately" is undefined.  
- **Why it matters** Reproducibility and technical evaluation require these details. Without them, the methodological novelty cannot be assessed, and the accuracy claim is meaningless.  
- **Resolution test** Include a full methods section with architecture diagrams, training details, data sources, and hyperparameters. Define accuracy with specific metrics and thresholds.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Scope validation  
- **Claim pointer** "we describe an extension of IDPFold2 to protein assemblies, deciphering the complex binding modes of IDRs within large macromolecular complexes, providing a generalizable tool for exploring the dynamic proteome."  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** The extension to assemblies is mentioned as a description, but no results, case studies, or validation are shown. The claim of generalizability is unsupported.  
- **Why it matters** The assembly extension is a major part of the claimed contribution. Without evidence, the reader cannot judge whether the method works on realistic complexes or only on toy examples.  
- **Resolution test** Provide at least one or two case studies on experimentally characterized complexes, with quantitative comparison to known binding modes or experimental data.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** Terminology  
- **Evidence pointer** Abstract, first sentence  
- **Issue** The phrase "structural continuum" is used without definition, which may confuse nonspecialist readers.  
- **Required correction** Briefly define or rephrase to clarify that proteins sample a range of conformations from ordered to disordered.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Completeness  
- **Affected element** Related work  
- **Evidence pointer** Abstract, references 3 and 4  
- **Issue** The abstract cites only two references for the challenge of conformational diversity, which may underrepresent the breadth of prior work.  
- **Required correction** Consider citing additional relevant methods or reviews to contextualize the novelty.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Precision  
- **Affected element** Claim wording  
- **Evidence pointer** Abstract, "fitting the experimental observations"  
- **Issue** The phrase is vague; it is unclear which experimental observables are meant (e.g., SAXS, FRET, NMR).  
- **Required correction** Specify the types of experimental data used for validation in the abstract or full text.

## Risk / unsupported claims
- The claim of outperforming state-of-the-art methods is unsupported by any visible quantitative comparison.
- The claim of accurate ensemble prediction is unsupported without defined metrics or validation data.
- The claim of generalizability to large macromolecular complexes is unsupported without case studies or benchmarks.
- The methodological novelty of the mixture-of-experts and flow-matching integration is plausible but not assessable from the abstract alone.