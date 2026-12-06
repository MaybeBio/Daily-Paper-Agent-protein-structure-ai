## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no full text, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors propose AminSFlow, a position-aware discrete flow-matching framework for protein inverse folding. The method constructs discrete probability paths between structure-derived sequence priors and native sequences, uses position-dependent interpolation schedules and compatibility-weighted training, and applies residue-specific update probabilities with Bernoulli sampling during inference. The authors claim excellent performance across application scenarios.
- **Visible evidence base** Abstract text only; no quantitative results, benchmark descriptions, or methodological details are available
- **Missing materials affecting confidence** Full manuscript, all figures and tables, benchmark definitions, baseline comparisons, hyperparameter settings, and code repository contents

## Reviewer

- **Overall assessment** The abstract presents a conceptually interesting extension of discrete flow matching to protein inverse folding, with a plausible motivation regarding position-aware refinement. However, the abstract provides no quantitative evidence, no benchmark comparisons, and insufficient methodological detail to assess whether the claimed advantages over existing autoregressive and diffusion-based approaches are substantiated. The core claims of improved performance and diversity cannot be evaluated from the supplied material.
- **Who would be interested in the results, and why** Computational protein design researchers, particularly those working on inverse folding and generative models for biomolecular sequences. The position-aware refinement mechanism and discrete flow-matching formulation may interest method developers in the generative modeling community. Structural biologists seeking improved sequence design tools for protein scaffolds could also find the work relevant.
- **Major strengths** The motivation is clearly articulated, identifying specific limitations of autoregressive decoding and uniform refinement schedules. The proposed position-aware refinement mechanism is a reasonable conceptual response to heterogeneous structural constraints. The use of discrete flow matching is timely and methodologically appropriate for the sequence generation task.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** The abstract claims that AminSFlow "excels at generating suitable residue sequences for desired protein scaffolds and exhibits excellent performance in a variety of application scenarios."
  - **Evidence pointer** Abstract, Results section; location not provided
  - **Concern** No quantitative results are presented. There are no performance metrics, no comparisons to existing methods, no benchmark datasets named, and no statistical measures of significance or diversity. The phrase "excellent performance" is unsupported by any visible data.
  - **Why it matters** The central claim of the work is that the proposed method outperforms existing approaches. Without any numerical evidence, the reader cannot assess whether the method achieves its stated goals or whether the claimed advantages are real.
  - **Resolution test** Provide quantitative results on standard inverse folding benchmarks, including sequence recovery rates, diversity metrics, and comparisons to at least autoregressive and diffusion-based baselines, with appropriate statistical analysis.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Methodological clarity
  - **Claim pointer** The abstract describes "position-dependent interpolation schedules," "compatibility-weighted training," and "residue-specific update probabilities" as key components of the method.
  - **Evidence pointer** Abstract, Methods description; location not provided
  - **Concern** These components are named but not defined. The reader cannot understand how position-dependent schedules are computed, what compatibility weights are based on, or how residue-specific update probabilities are derived. Without this information, the method cannot be reproduced or evaluated for soundness.
  - **Why it matters** Reproducibility is a core requirement for computational methods. The abstract-level description is insufficient to determine whether the proposed mechanisms are well-founded or whether they introduce unintended biases.
  - **Resolution test** Provide formal definitions of all schedule and weighting functions, including their inputs, outputs, and any learnable parameters, in the full manuscript.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** No
  - **Axis** Comparison adequacy
  - **Claim pointer** The abstract states that "existing autoregressive and diffusion-based approaches have advanced inverse folding" but implies limitations that AminSFlow addresses.
  - **Evidence pointer** Abstract, Motivation section; location not provided
  - **Concern** No specific baseline methods are named, and no comparison results are shown. The claimed limitations of existing methods are stated without citation or empirical demonstration.
  - **Why it matters** The scientific contribution depends on demonstrating that the proposed method improves upon the state of the art. Without named baselines and comparative results, the incremental value of the method is unclear.
  - **Resolution test** Name specific baseline methods and present head-to-head comparisons on identical benchmarks with controlled experimental conditions.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity
  - **Affected element** Abstract, Availability section
  - **Evidence pointer** Abstract, Availability and Implementation section; location not provided
  - **Issue** The sentence "The source code of the proposed method are available" contains a subject-verb agreement error.
  - **Required correction** Change to "The source code of the proposed method is available."
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Completeness
  - **Affected element** Abstract, Results section
  - **Evidence pointer** Abstract, Results section; location not provided
  - **Issue** The abstract mentions "a variety of application scenarios" but does not specify what these scenarios are.
  - **Required correction** List the specific application scenarios evaluated, such as motif scaffolding, sequence design for novel folds, or other relevant tasks.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Terminology
  - **Affected element** Abstract, Methods description
  - **Evidence pointer** Abstract, Results section; location not provided
  - **Issue** The term "structure-derived sequence priors" is used without explanation of what these priors are or how they are constructed.
  - **Required correction** Briefly define what constitutes a structure-derived sequence prior and how it is computed from backbone coordinates.
- **Technical failings that need to be addressed before the case is established** R1-M1 and R1-M2 are blocking. The absence of quantitative results and the lack of methodological definitions prevent any assessment of whether the proposed method works as claimed.
- **Assessment against Nature-style criteria** Originality: The position-aware discrete flow-matching formulation appears conceptually novel, though the abstract does not allow verification against prior work. Scientific importance: Inverse folding is a significant problem in computational protein design, and improvements in sequence diversity and structural compatibility would be valuable, but the importance of this specific contribution cannot be assessed without results. Interdisciplinary readership: The work bridges machine learning and structural biology, which could attract broad interest, but the abstract is written primarily for a computational audience. Technical soundness: Cannot be evaluated from the abstract alone; the described mechanisms lack formal definitions. Readability for nonspecialists: The abstract is reasonably clear for readers familiar with generative models and protein design, but terms such as "discrete flow matching" and "compatibility-weighted training" are not explained for a broader audience.
- **Recommendation posture** Currently not established from the provided evidence. The conceptual framing is promising, but the abstract provides no quantitative support and insufficient methodological detail. A supportive stance would require the full manuscript to demonstrate that the method works as claimed and outperforms existing approaches.

## Risk / unsupported claims

- The claim of "excellent performance in a variety of application scenarios" is unsupported by any visible data.
- The implied superiority over existing autoregressive and diffusion-based approaches is not substantiated.
- The functional benefits of "position-dependent interpolation schedules," "compatibility-weighted training," and "residue-specific update probabilities" are not demonstrated.
- The claim that the method "maintains variability across generated sequences" is not supported by any diversity metrics.
- The availability of working code at the provided GitHub URL cannot be verified from the abstract alone.