## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and arguments presented in the abstract, without access to the full manuscript text, figures, tables, or supplementary materials
- **Shared manuscript claim summary** The authors survey recent deep learning advances in RNA secondary structure, tertiary structure, and small-molecule interaction prediction. They report three observations: (1) gains in generalization to unseen data have come mainly from richer biological and physical inputs rather than architectural innovations; (2) generalization remains a critical weakness, with thermodynamic and expert-guided methods still outperforming learned models on non-homologous benchmarks; (3) the structural resolution needed for RNA-ligand modeling remains an open question, challenging the assumption that high-throughput virtual screening always requires full 3D atomic coordinates. They highlight underexplored routes to predicting RNA-ligand complexes and argue that simultaneous folding and binding (SFB) approaches at intermediate resolution could complement existing computational drug discovery pipelines.
- **Visible evidence base** Abstract text only; no figures, tables, methods, benchmark descriptions, or literature citations are provided in the supplied material
- **Missing materials affecting confidence** Full manuscript text, all figures and tables, benchmark definitions, dataset descriptions, comparison protocols, and the complete reference list are not available. The abstract does not specify which methods were compared, on which benchmarks, or with what quantitative outcomes.

## Reviewer
- **Overall assessment** The abstract presents a timely and potentially valuable perspective on the state of deep learning for RNA structure and ligand interaction prediction. The three observations are plausible and align with trends in the broader structural biology machine learning literature. However, the abstract alone provides insufficient evidence to evaluate the rigor of the survey, the accuracy of the claims, or the novelty of the proposed SFB direction. The argument that intermediate-resolution SFB approaches could complement existing pipelines is interesting but is presented without supporting data or detailed justification. The manuscript may be of interest to computational biologists and drug discovery researchers, but the case for its specific claims is not established from the supplied material.
- **Who would be interested in the results, and why** Computational biologists working on RNA structure prediction, machine learning researchers developing methods for biomolecular structure and interaction modeling, and computational drug discovery scientists interested in RNA-targeting small molecules would find this review relevant. The discussion of generalization limitations and the proposed SFB direction could inform method development priorities in these communities.
- **Major strengths** The abstract identifies a clear and important problem space, namely the gap between deep learning successes in protein structure prediction and the relative lag in RNA. The three observations provide a structured framework that could help organize a useful review. The emphasis on generalization as a critical weakness and the questioning of the assumption that full 3D coordinates are always necessary for virtual screening are thought-provoking and potentially valuable contributions to the field.
- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3
- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3
- **Assessment against Nature-style criteria** Originality: The abstract suggests a novel perspective in questioning the resolution requirements for RNA-ligand modeling and proposing SFB approaches, but the originality cannot be fully assessed without the full text and comparison to prior reviews. Scientific importance: The topic is important, as RNA is an emerging therapeutic target and deep learning methods for RNA lag behind those for proteins. However, the abstract does not provide evidence that the review offers new insights beyond existing surveys. Interdisciplinary readership: The topic bridges machine learning, structural biology, and drug discovery, which could attract a broad audience, but the abstract is written at a level that assumes familiarity with both deep learning and RNA biology. Technical soundness: The claims about generalization and resolution requirements are plausible but are not supported by quantitative evidence in the abstract. Readability for nonspecialists: The abstract is concise and generally clear, though terms such as "non-homologous benchmarks" and "simultaneous folding and binding" may require additional context for nonspecialist readers.
- **Recommendation posture** Currently not established from the provided evidence. The abstract presents a reasonable perspective, but the full manuscript would need to demonstrate a comprehensive and accurate survey, provide evidence for the three observations, and justify the SFB proposal with concrete examples or preliminary data before the case is made.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The authors claim that "gains in generalization to unseen data have so far come mainly from richer biological and physical inputs" and that "thermodynamic and expert-guided methods still outperforming learned models on non-homologous benchmarks."
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract makes two strong empirical claims about the state of the field without providing any quantitative data, benchmark names, or specific method comparisons. No information is given about which deep learning methods were surveyed, which thermodynamic or expert-guided methods were used as baselines, or on which non-homologous benchmarks the comparisons were made.
- **Why it matters** These claims are central to the review's framing and would be a key takeaway for readers. Without supporting evidence, the claims could be misleading or could misrepresent the current state of the field, particularly if the survey is not comprehensive or if the benchmarks are not representative.
- **Resolution test** The full manuscript must provide a systematic comparison with specific benchmark datasets, quantitative performance metrics, and a clear description of the methods included. The claims should be verifiable from the presented data.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Claim justification
- **Claim pointer** The authors argue that "the structural resolution needed for RNA-ligand modeling remains an open question, challenging the assumption that high-throughput virtual screening always requires full 3D atomic coordinates."
- **Evidence pointer** Abstract only; location not provided
- **Concern** This is a provocative and potentially important claim, but the abstract provides no evidence or reasoning to support it. No examples are given of cases where intermediate-resolution or coarse-grained approaches have succeeded in RNA-ligand prediction, nor is there any discussion of the theoretical or practical basis for questioning the need for full 3D coordinates.
- **Why it matters** This claim underpins the proposed SFB direction and is likely a key novel contribution of the review. If not adequately justified, the proposal will appear speculative and may not convince readers of its value.
- **Resolution test** The full manuscript must provide concrete examples, case studies, or preliminary data demonstrating that intermediate-resolution approaches can be effective for RNA-ligand modeling. The argument should be grounded in specific evidence rather than assertion.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Proposal feasibility
- **Claim pointer** The authors argue that "simultaneous folding and binding (SFB) approaches, which jointly predict folding and small-molecule binding predictions, at intermediate resolution, could complement existing computational drug discovery pipelines."
- **Evidence pointer** Abstract only; location not provided
- **Concern** The SFB proposal is presented as a promising direction, but the abstract does not describe how such approaches would be implemented, what architectural or algorithmic innovations they would require, or how they would integrate with existing pipelines. No existing work is cited as a proof of concept, and no challenges or limitations are acknowledged.
- **Why it matters** A review that proposes a new direction should provide enough detail for readers to assess its feasibility and potential impact. Without this, the proposal remains an unsupported opinion rather than a well-reasoned recommendation.
- **Resolution test** The full manuscript must provide a more detailed description of the SFB concept, including potential implementation strategies, relevant prior work, and a discussion of expected challenges and how they might be addressed.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Terminology
- **Evidence pointer** Abstract; location not provided
- **Issue** The phrase "simultaneous folding and binding (SFB) approaches, which jointly predict folding and small-molecule binding predictions" contains a redundancy ("predict" and "predictions") and could be more concise.
- **Required correction** Revise to "simultaneous folding and binding (SFB) approaches, which jointly predict folding and small-molecule binding at intermediate resolution."

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Scope definition
- **Affected element** Survey scope
- **Evidence pointer** Abstract; location not provided
- **Issue** The abstract states that the survey covers "RNA secondary structure, tertiary structure, and small-molecule interaction prediction," but it does not specify the time frame of the survey or the criteria for inclusion of methods.
- **Required correction** Add a sentence in the abstract or introduction specifying the period covered and the inclusion criteria for surveyed methods.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Readability
- **Affected element** Audience accessibility
- **Evidence pointer** Abstract; location not provided
- **Issue** The term "non-homologous benchmarks" may be unclear to readers outside the immediate field of structural bioinformatics.
- **Required correction** Briefly define or rephrase the term, for example, "benchmarks where test sequences share little sequence similarity with training data."

## Risk / unsupported claims
- The claim that gains in generalization have come mainly from richer biological and physical inputs is unsupported in the abstract, as no comparative data are provided.
- The claim that thermodynamic and expert-guided methods outperform learned models on non-homologous benchmarks is unsupported without specific benchmark results.
- The claim that the structural resolution needed for RNA-ligand modeling is an open question is presented without evidence or examples.
- The proposal that SFB approaches at intermediate resolution could complement existing pipelines is unsupported by any cited prior work or preliminary data.
- The overall survey scope and comprehensiveness cannot be assessed from the abstract alone.