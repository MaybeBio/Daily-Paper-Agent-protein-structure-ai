## Review setup
- **Input scope** Abstract only
- **Assessment boundary** The assessment is limited to the claims, logic, and presentation of the abstract. No full text, figures, tables, or supplementary materials were provided.
- **Shared manuscript claim summary** The abstract argues that in the post-AlphaFold era, physics-based simulations remain essential for connecting protein structures to biological function, that AI and simulation should be integrated, and that a community Molecular Dynamics Database (MDDB) is needed to make simulation data reusable, though a portable and interpretable representation of dynamic ensembles remains an open challenge.
- **Visible evidence base** Abstract text only. No experimental data, simulation results, case studies, or methodological details are provided.
- **Missing materials affecting confidence** Full manuscript, figures, tables, references, methodological descriptions, and any quantitative results. The absence of these materials prevents evaluation of the technical claims and the proposed MDDB framework.

## Reviewer
- **Overall assessment** The abstract presents a well-written and timely perspective on the integration of AI, molecular simulation, and experiment in structural biology. The central argument that structure is not function and that dynamics must be captured is scientifically sound and aligns with current debates in the field. However, the abstract is largely programmatic and lacks concrete evidence or examples to substantiate its claims. The proposal for an MDDB is interesting but underdeveloped, and the claim that no portable object exists for dynamics is asserted without supporting analysis. The abstract reads as a perspective or opinion piece rather than a research article, and its impact will depend on the depth and rigor of the full text.
- **Who would be interested in the results, and why** Computational biophysicists, structural biologists, and AI researchers developing methods for protein dynamics would find this perspective relevant. Researchers working on integrative modeling, enhanced sampling, and the reuse of simulation data would also be interested, as the MDDB proposal speaks directly to data-sharing and standardization challenges in the field. The abstract may also appeal to funding agencies and community initiatives focused on data infrastructure.
- **Major strengths** The abstract clearly articulates a key limitation of current AI-based structure prediction, namely that static structures do not capture conformational populations, transitions, or allosteric mechanisms. The framing of the post-AlphaFold era is accurate and timely. The call for a community database for simulation data is a constructive and forward-looking suggestion that addresses a real gap in the field. The writing is clear and accessible to a broad scientific audience.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** The abstract does not provide any concrete evidence, examples, or quantitative analysis to support the claim that current AI models fail to capture dynamics or that the proposed MDDB would solve the identified problems. The assertion that no portable object exists for dynamics is made without a survey of existing efforts (e.g., Markov state models, coarse-grained representations, or ensemble formats). Without such support, the central thesis remains an opinion rather than an established case.
- **Assessment against Nature-style criteria** 
  - Originality: The perspective is not entirely novel, as similar arguments about the limits of static structures and the need for dynamics have been made elsewhere. However, the specific proposal for an MDDB and the framing of a portable dynamic object add a degree of originality.
  - Scientific importance: The topic is of high importance to the structural biology and computational chemistry communities. The abstract addresses a genuine bottleneck in moving from structure to function.
  - Interdisciplinary readership: The abstract is written in a way that should appeal to researchers in AI, biophysics, and structural biology. The language is accessible, though some terms (e.g., "statistical-mechanical framework") may be less familiar to AI specialists.
  - Technical soundness: The abstract does not present technical details, so soundness cannot be assessed. The claims are plausible but unverified.
  - Readability for nonspecialists: The abstract is well-structured and readable, but the lack of concrete examples may make it less engaging for nonspecialists.
- **Recommendation posture** Supportive if the full text provides concrete evidence, case studies, and a more detailed discussion of the MDDB proposal. Currently, the abstract alone does not establish the case, as it is primarily a perspective without supporting data or analysis.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence and support
- **Claim pointer** The abstract claims that "Current AI models generally do not determine which states are populated under specific conditions, how those states inter-convert, or how perturbations propagate through allosteric networks, reveal cryptic pockets, or produce collective and cellular behavior."
- **Evidence pointer** Abstract text, location not provided
- **Concern** This claim is broad and categorical, but no specific examples, benchmarks, or references are provided to support it. While it is plausible that many AI models focus on static structure prediction, the abstract does not acknowledge recent advances in AI-based dynamics prediction or generative models that sample conformational ensembles.
- **Why it matters** The claim is central to the motivation of the paper. If it is overstated or incomplete, the rationale for the proposed integration of AI and simulation is weakened. A balanced assessment of current AI capabilities is necessary for the argument to be credible.
- **Resolution test** The full text should provide a survey of recent AI methods for dynamics, with specific examples of their limitations, and ideally a benchmark comparison showing where AI fails and simulation is required.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Conceptual clarity
- **Claim pointer** The abstract proposes a "community Molecular Dynamics Database (MDDB)" and states that "preserving trajectories alone is insufficient" and that "neither a raw trajectory nor an AI-generated ensemble is yet a portable, interpretable object."
- **Evidence pointer** Abstract text, location not provided
- **Concern** The concept of a "portable, interpretable object" for dynamics is introduced but not defined. It is unclear what this object would look like, what information it would contain, or how it would differ from existing formats such as Markov state models or ensemble files. The abstract does not discuss prior or ongoing efforts in this direction, which weakens the novelty of the proposal.
- **Why it matters** The MDDB proposal is a key contribution of the paper. Without a clear definition of the proposed object and a discussion of existing standards, the proposal remains vague and difficult to evaluate or implement.
- **Resolution test** The full text should define the proposed object in concrete terms, compare it with existing representations, and discuss technical challenges and potential solutions for its implementation.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Scope and focus
- **Claim pointer** The abstract states that "Physics-based simulations provide a statistical-mechanical framework for testing structural hypotheses and connecting experimental observations to conformational populations, thermodynamics, kinetics, and molecular mechanisms, although their conclusions remain limited by force-field accuracy and sampling."
- **Evidence pointer** Abstract text, location not provided
- **Concern** The abstract acknowledges limitations of simulations but does not discuss how these limitations are addressed in the proposed integrated framework. The role of experiment is mentioned but not elaborated. The abstract would benefit from a clearer articulation of how AI, simulation, and experiment complement each other in practice.
- **Why it matters** The paper's thesis is about integration, but the abstract does not provide a concrete vision of how the three components work together. This reduces the impact of the perspective and leaves the reader with an incomplete picture.
- **Resolution test** The full text should include case studies or examples where AI, simulation, and experiment are combined, showing how each contributes and how their limitations are mitigated.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Readability
- **Affected element** Abstract text
- **Evidence pointer** Abstract text, location not provided
- **Issue** The phrase "reveal cryptic pockets" is used without context or explanation. Nonspecialist readers may not understand what cryptic pockets are or why they are relevant.
- **Required correction** Provide a brief explanation or example of cryptic pockets in the full text, or rephrase to make the concept more accessible.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Terminology
- **Affected element** Abstract text
- **Evidence pointer** Abstract text, location not provided
- **Issue** The term "post-AlphaFold era" is used without defining what this era entails. While it is likely familiar to the target audience, a brief clarification would improve accessibility.
- **Required correction** Define the term or provide a reference in the full text to establish the context.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Abstract text
- **Evidence pointer** Abstract text, location not provided
- **Issue** The abstract does not mention any specific challenges or limitations of the proposed MDDB, such as data storage, standardization, or privacy concerns.
- **Required correction** The full text should address these practical considerations to strengthen the proposal.

## Risk / unsupported claims
- The claim that "Current AI models generally do not determine which states are populated under specific conditions" is unsupported in the abstract and may be an overgeneralization.
- The assertion that "neither a raw trajectory nor an AI-generated ensemble is yet a portable, interpretable object" is made without a survey of existing efforts or standards.
- The proposal for an MDDB is presented as a novel idea, but the abstract does not acknowledge prior or ongoing community efforts in data sharing for molecular dynamics.
- The statement that "preserving trajectories alone is insufficient" is plausible but not substantiated with examples or analysis.