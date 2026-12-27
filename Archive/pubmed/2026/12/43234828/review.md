## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and arguments presented in the abstract; no methods, figures, tables, or main text provided
- **Shared manuscript claim summary** The abstract argues that protein machine learning models are trained on a narrow biological slice, leading to performance failures on orphan proteins, membrane proteins, disordered regions, and understudied lineages. It proposes a five-axis taxonomy of protein-specific domain shifts, documents data leakage inflating current benchmarks, surveys mitigation strategies, and argues that some model failures should be interpreted as biological signal rather than error.
- **Visible evidence base** Abstract text only; no supporting data, figures, tables, or methodological details
- **Missing materials affecting confidence** Full manuscript, all figures and tables, methodological descriptions, benchmark definitions, taxonomy details, and any quantitative evidence supporting claims of data leakage or performance degradation

## Reviewer
- **Overall assessment** The abstract presents a potentially valuable conceptual framework for understanding domain shift in protein machine learning, a topic of growing importance. However, the claims are broad and largely unsupported by the visible evidence. The five-axis taxonomy is mentioned but not defined, the data leakage claim is asserted without quantification, and the final interpretive argument about biological signal is provocative but requires substantial justification. The manuscript may have merit, but the current evidence base is insufficient to evaluate its core contributions.
- **Who would be interested in the results, and why** Computational biologists, machine learning researchers working on biological sequence models, and experimental biologists who rely on protein structure and function predictions. The review addresses practical limitations of widely used tools, which would interest practitioners applying these models to non-model organisms or challenging protein classes.
- **Major strengths** The topic is timely and relevant. The abstract identifies a real and recognized problem in the field. The proposed framing of a taxonomy for protein-specific shifts is a useful organizing concept. The final argument about failures as biological signal is intellectually interesting and could stimulate productive discussion.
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
- **Assessment against Nature-style criteria** Originality: the framing appears novel but cannot be fully assessed without the taxonomy details. Scientific importance: high, given the widespread use of protein ML models. Interdisciplinary readership: potentially broad, spanning ML and biology. Technical soundness: not assessable from the abstract alone. Readability for nonspecialists: the abstract is clear and accessible, though the term "domain shift" may need definition for a general audience.
- **Recommendation posture** Currently not established from the provided evidence. The abstract promises a substantial review, but the visible material does not allow verification of the central claims. A full manuscript with detailed evidence would be required for a supportive recommendation.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The abstract claims that "data leakage inflates current benchmarks" as a documented finding.
- **Evidence pointer** Abstract only; location not provided
- **Concern** The claim of data leakage inflating benchmarks is presented as a documented fact, but no quantitative evidence, specific examples, or methodological details are provided in the visible material.
- **Why it matters** This is a strong and consequential claim that could affect how the community interprets existing benchmark results. Without supporting evidence, the claim is unverifiable and could be misleading if overstated.
- **Resolution test** Provide specific examples of leakage with quantitative impact on benchmark scores, or clearly frame this as a general observation with cited prior work.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Conceptual clarity
- **Claim pointer** The abstract proposes a "five-axis taxonomy of protein-specific shifts" as a central contribution.
- **Evidence pointer** Abstract only; location not provided
- **Concern** The five axes are named but not defined. The reader cannot evaluate whether the taxonomy is comprehensive, mutually exclusive, or practically useful.
- **Why it matters** The taxonomy appears to be a core contribution of the review. Without definitions, the framework cannot be assessed for validity or utility.
- **Resolution test** Define each axis with concrete examples and explain how they differ from generic domain shift categories in machine learning.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Support for interpretive claim
- **Claim pointer** The abstract argues that "some failures mark the boundary where learned rules stop applying, and are better read as biological signal than as error."
- **Evidence pointer** Abstract only; location not provided
- **Concern** This is a strong interpretive claim that requires careful argumentation and case studies. The abstract provides no examples or reasoning to support it.
- **Why it matters** This argument could be a distinctive contribution, but if not well supported, it risks being seen as speculative or unfalsifiable.
- **Resolution test** Provide at least one concrete case study where a model failure was shown to correspond to a genuine biological phenomenon, with evidence distinguishing signal from error.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Scope and coverage
- **Claim pointer** The abstract states the review "traces the origins of that mismatch" and "surveys mitigation strategies."
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract does not indicate the depth or breadth of the survey, the criteria for including studies, or whether the coverage is systematic or selective.
- **Why it matters** For a review article, the methodology of literature selection and synthesis is critical for establishing reliability and completeness.
- **Resolution test** Describe the search strategy, inclusion criteria, and any systematic review methods in the full manuscript.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Terminology
- **Affected element** "Domain shift"
- **Evidence pointer** Abstract
- **Issue** The term "domain shift" is used without definition, which may be unclear to nonspecialist readers.
- **Required correction** Define the term at first use, or provide a brief explanation of its meaning in the protein ML context.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Precision
- **Affected element** "Narrow slice of biology"
- **Evidence pointer** Abstract
- **Issue** This phrase is vivid but imprecise. The abstract does not specify the extent of the bias or its quantitative impact.
- **Required correction** Provide specific statistics or examples of database bias, such as the proportion of sequences from model organisms.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Clarity of framing
- **Affected element** "A final argument runs the other way"
- **Evidence pointer** Abstract
- **Issue** The transition to the final argument is abrupt and the relationship to the preceding content is not explicit.
- **Required correction** Clarify how the interpretive argument connects to the taxonomy and the data leakage discussion.

## Risk / unsupported claims
- The claim that data leakage inflates current benchmarks is unsupported by quantitative evidence in the visible material.
- The five-axis taxonomy is unassessable without definitions.
- The argument that model failures can be read as biological signal is unsupported by examples or case studies.
- The claim that models "falter precisely where biologists need them most" is plausible but not quantified or referenced in the abstract.
- The overall scope and methodology of the review are not described, making coverage and completeness unassessable.