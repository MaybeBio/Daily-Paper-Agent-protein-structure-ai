## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no full text, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors propose t2pmhc, a structure-informed graph neural network (GNN) framework, to predict TCR-pMHC binding using predicted complex structures. They report competitive performance on seen peptides and improved generalization to unseen peptides across public datasets, with high-confidence predictions when using crystallographic structures. Attention analysis reveals biologically consistent patterns, including downweighting of MHC anchor residues and upweighting of potential TCR-binding residues in the peptide.
- **Visible evidence base** Abstract text only; no quantitative results, dataset details, or methodological specifics are available
- **Missing materials affecting confidence** Full manuscript, all figures and tables, dataset descriptions, baseline comparisons, statistical analyses, and code documentation

## Reviewer
- **Overall assessment** The abstract presents a plausible and timely approach to a challenging problem in immunoinformatics. The core idea of using predicted structures rather than sequences alone is well motivated by prior evidence. However, the abstract provides insufficient quantitative detail to assess the validity of the performance claims, the robustness of the generalization results, or the biological interpretability of the attention patterns. The claims are promising but currently not verifiable from the supplied material.
- **Who would be interested in the results, and why** Researchers in computational immunology, TCR repertoire analysis, and precision immunotherapy development would be interested. The potential to improve generalization to unseen peptides is directly relevant to vaccine design and neoantigen prioritization. Additionally, the attention analysis offers a bridge between predictive modeling and structural immunology, which may appeal to a broader structural biology audience.
- **Major strengths** The motivation is clear and well grounded in existing literature. The use of predicted structures is a novel angle relative to most sequence-based methods. The inclusion of both GCN and Graph Attention Network architectures provides a comparative element. The attention analysis, if robust, offers mechanistic insight that goes beyond simple prediction accuracy.
- **Major Concerns** None identified from the supplied material, as the abstract lacks sufficient detail to formulate specific technical concerns. However, the absence of quantitative evidence means that all performance claims are currently unverifiable.
- **Minor Comments** None identified from the supplied material, as the abstract does not provide enough granularity for minor technical comments.
- **Technical failings that need to be addressed before the case is established** The abstract does not report any numerical results, such as AUC, accuracy, or correlation coefficients, nor does it specify the datasets used, the baselines compared, or the statistical significance of the improvements. Without these, the central claims of competitive performance and improved generalization cannot be evaluated.
- **Assessment against Nature-style criteria**  
  - Originality: The approach is original in its explicit use of predicted structures within a GNN framework, though the underlying concept of structure-based prediction is not entirely new.  
  - Scientific importance: The problem is of high importance, and improved generalization to unseen peptides would be a meaningful advance.  
  - Interdisciplinary readership: The work bridges machine learning, structural biology, and immunology, which could attract a broad audience if the results are convincingly demonstrated.  
  - Technical soundness: Not assessable from the abstract alone; no methodological details or validation metrics are provided.  
  - Readability for nonspecialists: The abstract is generally clear, but terms such as "GCN" and "Graph Attention Network" are used without explanation, which may hinder nonspecialist comprehension.
- **Recommendation posture** Currently not established from the provided evidence. The abstract is intriguing, but the lack of quantitative results and methodological detail prevents any assessment of validity. A full manuscript with rigorous benchmarking and statistical analysis would be required to support the claims.

## Risk / unsupported claims
- The claim of "competitive performance on seen peptides" is unsupported, as no performance metrics are provided.
- The claim of "improved generalization to unseen peptides" is unsupported, as no datasets, baselines, or effect sizes are given.
- The claim that "structure-prediction accuracy currently is the principal limitation" is an interpretation that cannot be verified without comparative analysis of prediction errors.
- The attention analysis claims, including downweighting of anchor residues and upweighting of TCR-binding residues, are unsupported without quantitative or statistical evidence.