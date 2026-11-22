## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the supplied abstract; no full manuscript, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors present IMPRESS, a framework for adaptive, stateful AI-coupled HPC workflows for protein design. They claim that adaptive parameterization outperforms fixed filter cascades on three protein design problems, specifically solving active-site motifs on discontinuous residue islands, shifting task allocation toward cheaper sequence exploration, and producing broad but input-proximal sequence ensembles. All reported comparisons are in silico.
- **Visible evidence base** Abstract text only; no quantitative results, methodological details, or experimental protocols are provided
- **Missing materials affecting confidence** Full manuscript, all figures and tables, supplementary information, code availability, benchmark definitions, model specifications, and statistical analyses

## Reviewer
- **Overall assessment** The abstract presents a conceptually interesting framework for adaptive protein design pipelines, addressing a real limitation of fixed filter cascades. However, the evidence base is limited to qualitative claims without quantitative support. The core assertions regarding improved performance on discontinuous active-site motifs, task-mix shifts, and sequence ensemble properties cannot be evaluated from the supplied material. The work has potential relevance to computational protein design practitioners, but the current abstract does not establish the case.
- **Who would be interested in the results, and why** Computational protein designers, machine learning researchers working on generative models for biomolecules, and HPC workflow developers. The adaptive framework concept addresses practical bottlenecks in multi-stage design pipelines, and the claimed improvements on challenging active-site motifs would interest enzyme engineering groups. The asynchronous decision-making approach may also appeal to those developing scalable scientific workflows.
- **Major strengths** The problem framing is clear and identifies a genuine limitation of fixed filter cascades. The proposed solution, treating pipelines as stateful objects with asynchronous adaptive decisions, is conceptually novel and potentially generalizable. The application to three distinct protein design problems suggests breadth of applicability.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
  - R1-M4
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3, R1-M4
- **Assessment against Nature-style criteria** Originality: the adaptive stateful pipeline concept appears novel in the context of protein design workflows. Scientific importance: potentially high for computational protein design, but unproven from the abstract alone. Interdisciplinary readership: the work bridges ML, HPC, and structural biology, which could attract broad interest if the evidence is compelling. Technical soundness: cannot be assessed from the abstract; no methodological details or validation metrics are provided. Readability for nonspecialists: the abstract is reasonably accessible, though terms like "discontinuous residue islands" and "inverse-folding model" assume domain familiarity.
- **Recommendation posture** Currently not established from the provided evidence. The concept is promising, but the abstract lacks the quantitative support needed to assess whether the framework delivers on its claims. A full manuscript with detailed results would be required for a supportive posture.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "Adaptive parameterization solves active-site motifs carried on three or more discontinuous residue islands that a fixed cascade does not solve"
- **Evidence pointer** Abstract; location not provided
- **Concern** The abstract states that adaptive parameterization solves active-site motifs on three or more discontinuous residue islands that a fixed cascade does not solve, but no quantitative data, success rates, or comparison metrics are provided. The term "solves" is undefined, and the number of test cases, baseline performance, and statistical significance are absent.
- **Why it matters** This is the central performance claim of the work. Without quantitative evidence, the reader cannot determine whether the improvement is marginal or substantial, whether it generalizes across motif types, or whether the comparison to the fixed cascade is fair and adequately controlled.
- **Resolution test** Provide success rates, sample counts, and statistical comparisons between IMPRESS and the fixed cascade for each test case. Define "solves" operationally, and report the number of independent runs and variability.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "shifts the realized task mix toward inexpensive sequence exploration"
- **Evidence pointer** Abstract; location not provided
- **Concern** The claim that adaptive parameterization shifts the task mix toward inexpensive sequence exploration is presented without any quantitative characterization. No metrics for computational cost, task distribution, or comparison to the fixed cascade's allocation are given.
- **Why it matters** This claim relates to the efficiency advantage of the framework, which is a key motivation for the work. Without cost measurements or allocation statistics, the practical benefit of the adaptive approach cannot be evaluated.
- **Resolution test** Report computational cost per stage, the distribution of sampling effort across stages for both IMPRESS and the fixed cascade, and any wall-clock or resource usage comparisons.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "produces sequence ensembles that explore broadly but stay near their inputs"
- **Evidence pointer** Abstract; location not provided
- **Concern** The abstract claims that sequence ensembles explore broadly while remaining near their inputs, but no diversity metrics, sequence identity distributions, or comparisons to the fixed cascade are provided. The phrase "explore broadly but stay near their inputs" is internally tension-laden and requires quantitative definition.
- **Why it matters** This claim addresses the quality and utility of the generated sequences. Without metrics such as pairwise sequence identity, diversity indices, or distance-to-input distributions, the reader cannot assess whether the ensembles are useful for downstream experimental validation.
- **Resolution test** Provide quantitative diversity metrics, sequence identity distributions relative to inputs, and comparisons to ensembles generated by the fixed cascade.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Scope and generalizability
- **Claim pointer** "We expect that adaptive parameterization will matter most for targets furthest from the training distributions of the underlying models"
- **Evidence pointer** Abstract; location not provided
- **Concern** This expectation is stated without supporting evidence. The abstract does not report any analysis of how performance varies with distance from training distributions, nor does it provide a framework for quantifying such distance.
- **Why it matters** This is a predictive claim about the conditions under which the method is most valuable. Without evidence, it remains speculation, and the reader cannot judge whether the method is broadly applicable or only useful in narrow regimes.
- **Resolution test** Provide analyses correlating performance gains with measures of distribution shift, or present case studies spanning a range of target difficulty relative to model training data.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Terminology
- **Evidence pointer** Abstract; location not provided
- **Issue** The term "stateful objects" is used without elaboration. For readers unfamiliar with software engineering terminology, this may obscure the meaning of the framework's design.
- **Required correction** Briefly define what "stateful" means in this context, such as pipelines that retain and use their own execution history for subsequent decisions.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Experimental scope
- **Evidence pointer** Abstract; location not provided
- **Issue** The abstract states that all comparisons are between in silico metrics but does not mention whether any experimental validation is planned or underway. This limits the immediate practical relevance.
- **Required correction** Clarify whether experimental validation is part of the ongoing work or future plans, or explicitly state that the current study is purely computational.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Resource availability
- **Evidence pointer** Abstract; location not provided
- **Issue** No mention of code availability, data availability, or model specifications. This is important for reproducibility in a computational methods paper.
- **Required correction** State where code, data, and model configurations will be made available, or note any restrictions.

## Risk / unsupported claims
- The claim that adaptive parameterization "solves" active-site motifs on three or more discontinuous residue islands is unsupported by quantitative evidence in the abstract.
- The claim that the framework "shifts the realized task mix toward inexpensive sequence exploration" is unsupported by cost or allocation data.
- The claim that sequence ensembles "explore broadly but stay near their inputs" is unsupported by diversity or distance metrics.
- The expectation that adaptive parameterization will matter most for targets far from training distributions is speculative and not evidenced.
- The general effectiveness of IMPRESS relative to fixed cascades cannot be assessed from the abstract alone.