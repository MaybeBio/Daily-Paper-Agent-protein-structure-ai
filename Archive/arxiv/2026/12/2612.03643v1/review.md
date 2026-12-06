## Review setup

- **Input scope** Abstract only (title, author list, and arXiv landing page metadata; no full text, figures, tables, or supplementary material were provided)
- **Assessment boundary** Assessment is limited to the claims and content visible in the supplied abstract and bibliographic record. No methodological detail, experimental results, or formal derivations are available for evaluation.
- **Shared manuscript claim summary** The manuscript proposes EbX, an explanation-guided acquisition strategy for active learning under expensive oracle conditions. The central claim, as inferable from the title and abstract context, is that explanation-based signals can improve acquisition efficiency relative to standard active learning approaches when oracle queries are costly.
- **Visible evidence base** Title, author list, submission date, DOI/ID, arXiv category (Quantitative Biology, Biomolecules), and the abstract text as reproduced in the submission. No figures, tables, code, or data are accessible.
- **Missing materials affecting confidence** Full manuscript text, all figures and tables, experimental protocols, baseline comparisons, statistical analyses, code availability, and any supplementary information. The abstract itself is truncated and does not include a complete statement of methods, results, or conclusions.

## Reviewer

- **Overall assessment** The submission addresses a relevant problem in active learning, specifically the challenge of expensive oracles, and proposes an explanation-guided acquisition mechanism. The concept is timely and could be of interest to the machine learning and computational biology communities. However, the provided material is insufficient to evaluate the technical soundness, originality, or empirical validity of the proposed method. The abstract is incomplete and does not present any quantitative results, baseline comparisons, or methodological specifics. As such, the case for the manuscript's claims is not established from the supplied evidence.
- **Who would be interested in the results, and why** Researchers in active learning, particularly those working on acquisition function design and oracle cost reduction, would be the primary audience. Additionally, practitioners in computational biology and biomolecular discovery, where labeling or experimental validation is expensive, may find the approach relevant. The interdisciplinary appeal is plausible but not demonstrable from the abstract alone.
- **Major strengths** The problem framing is clear and practically motivated. The idea of using explanation signals to guide acquisition is conceptually interesting and could offer a novel angle relative to uncertainty-based or diversity-based acquisition strategies. The focus on expensive oracles is a well-recognized bottleneck in applied machine learning.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** The manuscript claims, implicitly through its title and framing, that EbX provides an effective explanation-guided acquisition strategy for active learning under expensive oracles.
  - **Evidence pointer** Abstract, location not provided
  - **Concern** The abstract does not contain any description of the proposed method, its algorithmic components, or the nature of the explanation signals used. No experimental setup, datasets, baselines, or performance metrics are reported. The central claim of improved acquisition efficiency is entirely unsupported by the visible material.
  - **Why it matters** Without methodological detail and empirical validation, the reader cannot assess whether the proposed approach is novel, technically sound, or practically effective. The claim of improved efficiency under expensive oracles is a strong empirical assertion that requires comparative evidence.
  - **Resolution test** Provide the full manuscript with a complete methods section, experimental design, baseline comparisons, and statistical analysis. The abstract should include a summary of key results, such as quantitative improvements over standard acquisition strategies.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Originality and positioning
  - **Claim pointer** The title implies a novel contribution, but the abstract does not articulate how EbX differs from existing explanation-based or active learning methods.
  - **Evidence pointer** Abstract, location not provided
  - **Concern** No related work is discussed, and the abstract does not state what is new relative to prior acquisition strategies, explanation methods, or active learning frameworks. The novelty claim is unverifiable from the supplied material.
  - **Why it matters** For a contribution to be assessed, the authors must clearly delineate the gap they address and the specific advance they offer. Without this positioning, the work cannot be distinguished from existing literature.
  - **Resolution test** Include a related work section and an explicit statement of novelty in the abstract, such as the specific limitations of prior methods that EbX overcomes.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** The method is described as explanation-guided, but no technical details are provided on how explanations are generated, integrated into the acquisition function, or computationally managed.
  - **Evidence pointer** Abstract, location not provided
  - **Concern** The abstract does not specify the type of explanations used (for example, feature attributions, counterfactuals, or model internals), how they are computed, or how they are combined with other acquisition criteria. Computational overhead, which is critical for active learning, is not addressed.
  - **Why it matters** The feasibility and efficiency of the approach depend on these technical choices. Without this information, the method cannot be reproduced or evaluated for its practical utility.
  - **Resolution test** Provide a detailed methods section describing the explanation mechanism, its integration into the acquisition function, and an analysis of computational cost relative to standard methods.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Completeness of abstract
  - **Affected element** Abstract
  - **Evidence pointer** Abstract, location not provided
  - **Issue** The abstract is truncated and does not include a results summary, conclusion, or statement of broader impact.
  - **Required correction** Complete the abstract with a concise summary of key findings, including quantitative results and a clear statement of the contribution.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Reproducibility
  - **Affected element** Code and data availability
  - **Evidence pointer** arXiv landing page, location not provided
  - **Issue** No mention of code, data, or reproducibility materials is present in the visible record.
  - **Required correction** State in the abstract or manuscript whether code and data will be made available, and provide a link if applicable.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Clarity of scope
  - **Affected element** Application domain
  - **Evidence pointer** arXiv category, Biomolecules
  - **Issue** The abstract does not specify the intended application domain, despite the arXiv category suggesting biomolecular relevance.
  - **Required correction** Clarify in the abstract whether the method is domain-agnostic or tailored to biomolecular problems, and if the latter, provide an example use case.
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3. The absence of methodological detail, empirical results, and novelty positioning means the core claims cannot be evaluated.
- **Assessment against Nature-style criteria** Originality: Not assessable from the abstract, as no comparison to existing work is provided. Scientific importance: The problem of expensive oracles is important, but the potential impact of the proposed solution is unclear. Interdisciplinary readership: The topic has cross-disciplinary appeal, but the abstract does not demonstrate relevance beyond a narrow machine learning audience. Technical soundness: Not assessable, as no technical content is provided. Readability for nonspecialists: The abstract is too incomplete to judge, though the title is accessible.
- **Recommendation posture** Currently not established from the provided evidence. The manuscript may merit reconsideration if the full text provides rigorous methodological detail, empirical validation, and clear novelty positioning, but the supplied abstract alone does not support the claims.

## Risk / unsupported claims

- The claim that EbX provides an effective explanation-guided acquisition strategy is unsupported, as no method or results are presented.
- Any implied improvement in acquisition efficiency under expensive oracles is unsupported, as no comparative data are provided.
- The novelty of the approach relative to existing active learning or explanation methods is unverifiable from the supplied material.
- The applicability of the method to biomolecular problems, suggested by the arXiv category, is not stated or evidenced in the abstract.