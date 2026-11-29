## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no methods, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors present GlycoBind, a computational toolkit that predicts protein-glycan binding from a protein structure (PDB format) and an IUPAC-condensed glycan, without requiring a complex or docking pose. The method combines a frozen protein representation from DeepGlycanSite with frozen GlycanGT graph representations through a trainable classifier. Reported performance includes a mean AUROC of 0.767 across five protein-grouped holdouts and improved aggregate ranking and high-intensity recovery on six external glycan-array datasets compared to existing models.
- **Visible evidence base** Abstract text only; no figures, tables, methods, or dataset descriptions were supplied
- **Missing materials affecting confidence** Full methods, model architecture details, training and evaluation protocols, dataset descriptions, baseline model specifications, statistical significance tests, and all quantitative results beyond the single AUROC value

## Reviewer
- **Overall assessment** The abstract describes a potentially useful tool for a challenging problem in glycobiology, namely binding prediction for intact glycans. The conceptual combination of frozen protein and glycan representations is reasonable and the reported external validation is encouraging. However, the abstract alone provides insufficient detail to assess methodological soundness, reproducibility, or the robustness of the performance claims. The single AUROC value and qualitative statements about external dataset performance cannot be independently evaluated without access to the underlying data and analysis.
- **Who would be interested in the results, and why** Researchers in glycobiology, structural bioinformatics, and computational drug discovery would be interested. The tool addresses a gap in predicting binding to structurally diverse intact glycans, which is relevant for understanding host-pathogen interactions, immune recognition, and glycan-targeted therapeutic development. The claim of a general, user-friendly toolkit requiring only a PDB file and an IUPAC glycan string would appeal to experimentalists seeking prioritization of binding candidates.
- **Major strengths** The problem addressed is important and underexplored. The design choice to use frozen representations from established models (DeepGlycanSite and GlycanGT) is pragmatic and potentially generalizable. The inclusion of external glycan-array datasets for validation, with cleaning procedures for both models, suggests attention to fair comparison. The stated output, a binding score without requiring a complex or docking pose, is a practical advantage for users.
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
  Originality: The combination of frozen protein and glycan representations for intact glycan binding prediction appears novel, but the abstract does not clarify how this differs from prior work beyond the specific models used. Scientific importance: The problem is significant, and a general toolkit would be valuable, but the evidence presented is too limited to establish importance beyond the conceptual level. Interdisciplinary readership: The work bridges glycobiology and machine learning, and the abstract is written accessibly for both communities. Technical soundness: Cannot be assessed from the abstract; no methodological details or statistical analyses are provided. Readability for nonspecialists: The abstract is clear and well-structured, with technical terms defined, though the reliance on model names without context may challenge some readers.
- **Recommendation posture** Currently not established from the provided evidence. The abstract is promising, but the absence of methods, data, and detailed results prevents a supportive recommendation. A full manuscript with complete methodological and statistical reporting would be required to assess whether the claims are substantiated.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical soundness  
- **Claim pointer** "GlycoBind achieved a mean area under the receiver operating characteristic curve (AUROC) of 0.767" across five protein-grouped holdouts.  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** The abstract reports a single mean AUROC value without any measure of variance, confidence intervals, or per-holdout results. No information is given on the number of proteins, glycans, or binding pairs in the holdouts, nor on the class balance or the definition of a positive binding event.  
- **Why it matters** AUROC values are highly sensitive to dataset composition and class balance. Without these details, the reported value cannot be interpreted as robust or generalizable. The claim of "protein-grouped holdouts" suggests an attempt to avoid leakage, but the abstract does not describe how grouping was performed or whether performance varied substantially across groups.  
- **Resolution test** Provide per-holdout AUROC values with confidence intervals, dataset sizes, class distributions, and a clear definition of positive and negative binding labels. Report whether performance was consistent across holdouts or driven by a subset.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical soundness  
- **Claim pointer** "On six external glycan-array datasets after exact protein and glycan cleaning for both models, GlycoBind showed higher aggregate binding-strength ranking performance and stronger recovery of high-intensity binding pairs than the existing models."  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** The abstract makes a comparative claim against "existing models" but does not name these models, specify the evaluation metrics, or report any numerical results. The phrase "aggregate binding-strength ranking performance" is vague, and "stronger recovery of high-intensity binding pairs" is not defined. No statistical tests are mentioned to support the claim of superiority.  
- **Why it matters** Comparative claims require transparent baselines and quantitative evidence. Without naming the comparators, defining metrics, and reporting effect sizes with significance testing, the claim of improved performance cannot be evaluated or reproduced. The "exact protein and glycan cleaning" step is critical, as it may affect both models differently, but the abstract does not describe what this cleaning entailed.  
- **Resolution test** Name the baseline models, define all evaluation metrics, report numerical results for each dataset and each model, and include statistical significance tests. Describe the cleaning procedure in detail and justify its fairness to all models.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Reproducibility  
- **Claim pointer** "GlycoBind adopts the frozen residue-state representation of DeepGlycanSite... and combines this protein representation with frozen GlycanGT graph representations through a compact trainable classifier."  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** The abstract provides no details on the classifier architecture, training procedure, hyperparameters, or the nature of the frozen representations. It is unclear how the protein and glycan representations are combined, what the output score represents, or how the model was trained and validated.  
- **Why it matters** Reproducibility is a core requirement for computational tools. Without architectural and training details, other researchers cannot implement or benchmark GlycoBind. The claim of being a "general toolkit" also implies usability, but no information is given on runtime, input requirements, or availability of code.  
- **Resolution test** Provide a full methods section with architecture diagrams, training details, hyperparameters, and a statement on code and model availability. Include a usage example or benchmark to demonstrate practical applicability.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** Abstract wording  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The phrase "frozen residue-state representation" and "frozen GlycanGT graph representations" assumes familiarity with the cited models. A brief explanation of what "frozen" means in this context, such as fixed pretrained features, would improve accessibility.  
- **Required correction** Add a parenthetical clarification, for example "fixed pretrained features" after the first use of "frozen."

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Completeness  
- **Affected element** External validation description  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The abstract states that six external glycan-array datasets were used but does not describe the types of glycans, the organisms, or the experimental platforms. This context is important for judging the generalizability of the claims.  
- **Required correction** Briefly describe the nature of the external datasets, such as glycan types and experimental assay formats, in the abstract or indicate that full details are in the methods.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Scope  
- **Affected element** Claim of generality  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The abstract calls GlycoBind a "general toolkit" but only reports performance on protein-grouped holdouts and external glycan arrays. It is unclear whether the method has been tested across diverse protein families or glycan classes.  
- **Required correction** Qualify the generality claim or provide evidence of performance across a broad range of protein and glycan types in the full manuscript.

## Risk / unsupported claims
- The claim of "higher aggregate binding-strength ranking performance and stronger recovery of high-intensity binding pairs" on external datasets is unsupported because no numerical results, baseline names, or statistical tests are provided.
- The mean AUROC of 0.767 is presented without variance or dataset context, making it uninterpretable as a measure of general performance.
- The claim that GlycoBind "may support mechanistic studies" and "rational development of glycan-targeted therapeutics" is speculative and not supported by any evidence in the abstract.
- The "general toolkit" designation is not substantiated by evidence of broad applicability across protein and glycan diversity.