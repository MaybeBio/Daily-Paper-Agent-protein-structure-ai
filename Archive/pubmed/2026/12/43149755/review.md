## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no methods, figures, tables, or supplementary material were provided
- **Shared manuscript claim summary** The authors introduce NA-MPNN, a message-passing neural network that unifies protein, DNA, and RNA representation in a shared geometric graph framework. They claim it outperforms prior methods on RNA pseudoknot sequence design and fixed-dock protein-DNA specificity prediction from predicted geometries, and enables sequence design of DNA and protein-bound nucleic acids, with utility for de novo design and structure-based specificity assessment.
- **Visible evidence base** Abstract text only; no quantitative results, benchmark descriptions, dataset details, or methodological specifications are available
- **Missing materials affecting confidence** Full manuscript, all figures and tables, methods section, benchmark definitions, training and test data splits, baseline comparisons, statistical significance tests, and code availability

## Reviewer
- **Overall assessment** The abstract presents a potentially valuable unification of nucleic acid inverse folding tasks within a single deep learning architecture. The conceptual framing is clear and the claimed scope is broad. However, the abstract alone provides no quantitative evidence, no benchmark details, and no methodological specifics. The central claims of performance superiority and broad applicability cannot be evaluated from the supplied material. The work may be of interest to the protein and nucleic acid design communities, but the case is not established at this stage.
- **Who would be interested in the results, and why** Computational biologists and bioengineers working on nucleic acid design, RNA structure prediction, protein-DNA interaction modeling, and de novo protein-nucleic acid complex design. The promise of a unified model with shared geometric representation would appeal to those seeking generalizable inverse folding tools beyond task-specific solutions.
- **Major strengths** The conceptual unification of DNA, RNA, and protein in a single geometric graph framework is a clear and potentially impactful advance. The framing of both sequence design and specificity prediction as inverse folding problems is elegant and likely to resonate with a broad audience. The claimed extension to protein-bound nucleic acids and DNA sequence design suggests a wider applicability than existing tools.
- **Major Concerns**  
  - **Concern ID** R1-M1  
    **Severity** Major  
    **Blocking** Yes  
    **Axis** Evidence sufficiency  
    **Claim pointer** "NA-MPNN outperforms previous methods on RNA pseudoknot sequence design and fixed-dock protein-DNA specificity prediction from predicted geometries"  
    **Evidence pointer** Abstract; location not provided  
    **Concern** The abstract states performance superiority without any quantitative data, benchmark names, or comparison metrics. No effect sizes, p-values, or confidence intervals are given.  
    **Why it matters** The central claim of the manuscript is that NA-MPNN is better than existing methods. Without numerical evidence, this claim is unverifiable and the scientific contribution cannot be assessed.  
    **Resolution test** Provide benchmark results with clear metrics (e.g., recovery rates, specificity AUC, design success rates) and statistical significance tests against all cited baselines, ideally in main figures or tables.
  - **Concern ID** R1-M2  
    **Severity** Major  
    **Blocking** Yes  
    **Axis** Methodological transparency  
    **Claim pointer** "a message-passing neural network that represents proteins, DNA and RNA within a shared geometric graph framework"  
    **Evidence pointer** Abstract; location not provided  
    **Concern** No details are given on the graph construction, node and edge features, training procedure, loss functions, or how the shared framework handles the chemical differences between DNA, RNA, and protein.  
    **Why it matters** The novelty and reproducibility of the method depend on these specifics. Without them, readers cannot judge whether the approach is genuinely unified or merely a concatenation of task-specific modules.  
    **Resolution test** Include a full methods section describing the architecture, training data, hyperparameters, and any task-specific adaptations, plus code release.
  - **Concern ID** R1-M3  
    **Severity** Major  
    **Blocking** Yes  
    **Axis** Scope validation  
    **Claim pointer** "enabling sequence design of DNA and protein-bound nucleic acids"  
    **Evidence pointer** Abstract; location not provided  
    **Concern** The abstract claims new capabilities for DNA and protein-bound nucleic acid design, but no examples, case studies, or success metrics are provided.  
    **Why it matters** These are claimed as novel contributions beyond prior work. Without demonstration, the reader cannot determine whether these capabilities are real or whether they are trivial extensions of existing methods.  
    **Resolution test** Provide at least one concrete design example for DNA and one for protein-bound nucleic acids, with experimental or high-confidence computational validation.
- **Minor Comments**  
  - **Concern ID** R1-m1  
    **Severity** Minor  
    **Axis** Clarity  
    **Affected element** Terminology  
    **Evidence pointer** Abstract; location not provided  
    **Issue** The term "fixed-dock" is used without definition. It is unclear whether this refers to a fixed protein conformation with flexible nucleic acid, or a fixed complex geometry with sequence optimization.  
    **Required correction** Define "fixed-dock" explicitly in the abstract or introduction.
  - **Concern ID** R1-m2  
    **Severity** Minor  
    **Axis** Completeness  
    **Affected element** Benchmark description  
    **Evidence pointer** Abstract; location not provided  
    **Issue** The abstract mentions "predicted geometries" for specificity prediction, but does not specify which prediction method or whether these are from the authors' own pipeline.  
    **Required correction** State the source of predicted geometries and whether the same predictions were used for all compared methods.
  - **Concern ID** R1-m3  
    **Severity** Minor  
    **Axis** Accessibility  
    **Affected element** Availability statement  
    **Evidence pointer** Abstract; location not provided  
    **Issue** No mention of code or model availability, which is standard for method papers in this field.  
    **Required correction** Add a data and code availability statement in the manuscript.
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3. The absence of quantitative results, methodological detail, and demonstrated new capabilities means the core claims are currently unsupported.
- **Assessment against Nature-style criteria**  
  - Originality: The unified framework is conceptually original, but originality cannot be fully assessed without seeing how it differs architecturally from prior task-specific models.  
  - Scientific importance: Potentially high, given the broad applicability to nucleic acid design and specificity prediction, but importance depends on demonstrated performance gains.  
  - Interdisciplinary readership: Likely to appeal to computational biologists, structural biologists, and synthetic biologists; the abstract is written accessibly.  
  - Technical soundness: Not assessable from the abstract; no methodological or validation details are provided.  
  - Readability for nonspecialists: The abstract is clear and well-structured, though terms like "fixed-dock" and "inverse folding" may need brief explanation for a general audience.
- **Recommendation posture** Currently not established from the provided evidence. The conceptual advance is promising, but the abstract alone does not support the performance and scope claims. I would be supportive if the full manuscript provides rigorous benchmarks, methodological transparency, and demonstrated new capabilities.

## Risk / unsupported claims
- The claim that NA-MPNN "outperforms previous methods" is unsupported without quantitative data.
- The claim of "enabling sequence design of DNA and protein-bound nucleic acids" is unsupported without examples or validation.
- The claim of broader applicability and utility for de novo design is speculative without demonstrated case studies.
- The existence of a "shared geometric graph framework" is asserted but not described in sufficient detail to verify its novelty or function.