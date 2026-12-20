## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no methods, figures, tables, or supplementary material were provided
- **Shared manuscript claim summary** The authors propose a motif-level deep learning approach to expand a reusable RNA 3D template library, addressing coverage limitations of template-assembly methods. The workflow decomposes target RNA secondary structures into motifs, retrieves candidate templates from experimental and predicted libraries using sequence-similarity thresholds, assembles global structures, generates templates on demand for unmatched motifs, and optionally refines challenging topologies. On a benchmark of 53 nonredundant RNAs, the workflow reportedly improves global structure prediction accuracy while remaining computationally efficient on a CPU.
- **Visible evidence base** Abstract text only; no quantitative results, benchmark details, or methodological specifics are provided
- **Missing materials affecting confidence** Full manuscript, methods section, benchmark definitions, evaluation metrics, baseline comparisons, computational cost measurements, and any figures or tables

## Reviewer
- **Overall assessment** The abstract presents a conceptually interesting strategy that reframes the RNA structure prediction problem at the motif level, which could plausibly mitigate the template coverage bottleneck. However, the evidence provided is insufficient to evaluate the validity of the central claims. No quantitative results, benchmark composition, comparison baselines, or methodological details are visible. The claim of improved accuracy is unverifiable from the supplied material, and the computational efficiency claim lacks any supporting measurements. The work may have merit, but the case is not established from the abstract alone.
- **Who would be interested in the results, and why** Computational structural biologists and bioinformaticians working on RNA 3D structure prediction, particularly those developing template-based or hybrid approaches. Researchers interested in deep learning applications to structural biology with limited training data may also find the motif-level strategy relevant. The potential to reduce dependence on end-to-end regression methods could appeal to groups seeking computationally efficient alternatives.
- **Major strengths** The conceptual framing is clear and addresses a recognized limitation in the field, namely incomplete template coverage. The idea of generating templates on demand for unmatched motifs is a sensible and potentially practical contribution. The stated goal of scalable template-library expansion is well motivated and could have broad utility if validated.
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
  Originality: The motif-level template generation strategy is a plausible conceptual contribution, though similar ideas may exist in protein structure prediction; the abstract does not establish novelty relative to prior RNA-specific work.  
  Scientific importance: If validated, the approach could improve RNA structure prediction accessibility and efficiency, which is a meaningful goal. However, the importance is not demonstrated without quantitative evidence.  
  Interdisciplinary readership: The work sits at the intersection of structural biology, machine learning, and bioinformatics, and the abstract is written in a way that nonspecialists can follow the general logic.  
  Technical soundness: Cannot be assessed from the abstract. No methodological detail, evaluation protocol, or statistical analysis is visible.  
  Readability for nonspecialists: The abstract is generally clear and avoids excessive jargon, though terms such as "motif" and "template library" are used without definition.
- **Recommendation posture** Currently not established from the provided evidence. The conceptual direction is worth pursuing, but the abstract alone does not support the claims of improved accuracy or computational efficiency. A full manuscript with quantitative results and methodological transparency would be required to assess the work fairly.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Evidence sufficiency  
- **Claim pointer** The workflow "improves global structure prediction accuracy" on a benchmark of 53 nonredundant RNAs.  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The abstract states that the workflow improves global structure prediction accuracy, but no quantitative results are provided. There are no accuracy metrics, no comparison to existing methods, no statistical significance tests, and no description of the evaluation protocol.  
- **Why it matters** The central claim of the paper is that the proposed method outperforms existing approaches. Without any numerical evidence, the claim is unsupported and cannot be evaluated by readers or reviewers.  
- **Resolution test** Provide accuracy metrics (e.g., RMSD, TM-score, or equivalent) for the proposed workflow and at least one established baseline on the same benchmark, with appropriate statistical analysis.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Evidence sufficiency  
- **Claim pointer** The workflow "remains computationally efficient on a CPU."  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The computational efficiency claim is made without any supporting data. No runtime measurements, hardware specifications, or comparisons to alternative methods are provided.  
- **Why it matters** Computational efficiency is presented as a key advantage over end-to-end approaches. Without quantitative evidence, this claim is unverifiable and may mislead potential users.  
- **Resolution test** Report wall-clock runtime and resource usage for the full workflow on the benchmark set, with a clear description of the CPU hardware and comparison to at least one alternative method.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Methodological transparency  
- **Claim pointer** The model "generates templates for motifs extracted from large secondary-structure resources" and "templates are generated on demand for motifs without suitable matches."  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The abstract does not describe the deep learning architecture, training data, motif definition, sequence-similarity thresholds, or the template generation process. The benchmark composition and the criteria for "nonredundant" are also unspecified.  
- **Why it matters** Reproducibility is a core requirement for computational biology research. Without methodological detail, the work cannot be replicated, and the validity of the approach cannot be independently assessed.  
- **Resolution test** Provide a complete methods section describing the model architecture, training procedure, motif extraction and definition, similarity thresholds, template generation, assembly algorithm, and benchmark construction criteria.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** Terminology  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The terms "motif" and "template library" are used without definition, which may confuse nonspecialist readers.  
- **Required correction** Define these terms at first use, or provide a brief contextual explanation.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Scope justification  
- **Affected element** Benchmark size  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The benchmark of 53 nonredundant RNAs is mentioned without justification for its size or composition. It is unclear whether this is a standard benchmark or a custom set.  
- **Required correction** State whether the benchmark is established in the field or newly constructed, and briefly justify its adequacy for evaluating the claims.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Comparative framing  
- **Affected element** Baseline description  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The abstract mentions "end-to-end approaches" and "template-assembly approaches" as comparators but does not specify which particular methods were used for comparison.  
- **Required correction** Name the specific baseline methods used in the evaluation, or clarify that no direct comparison was performed.

## Risk / unsupported claims
- The claim of improved global structure prediction accuracy is unsupported by any quantitative data in the provided material.
- The claim of computational efficiency on a CPU is unsupported by any runtime or resource measurements.
- The generalizability of the approach beyond the stated benchmark cannot be assessed.
- The novelty of the motif-level template generation strategy relative to existing RNA or protein structure prediction methods cannot be evaluated without a literature comparison.
- The practical utility of the workflow for real-world RNA structure prediction tasks is not demonstrated.