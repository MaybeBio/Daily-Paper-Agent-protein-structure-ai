## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no access to full methods, figures, tables, or supplementary data
- **Shared manuscript claim summary** The authors report development of a rule-constrained large language model (LLM) agent for affinity engineering of the hyaluronic acid (HA)-binding carbohydrate-binding module SrCBM70. After two rounds of iterative optimization, the double mutant E29W/T112S achieved a Kd of 154 ± 7 nM, a 20.9-fold improvement over wild type, with retained HA specificity. Mechanistic analysis suggested E29W enhances CH-π interactions and T112S expands the protein-HA contact interface. The authors claim this provides a nanomolar HA-recognition element for food analysis and establishes a generalizable agentic protein engineering strategy.
- **Visible evidence base** Abstract text only; no experimental methods, sequence data, binding assay details, structural data, or computational pipeline descriptions provided
- **Missing materials affecting confidence** Full methods, binding assay protocols and replicates, structural or computational validation of proposed mechanisms, specificity data against other polysaccharides, comparison with alternative engineering approaches, and details of the LLM agent architecture and rule constraints

## Reviewer
- **Overall assessment** The abstract presents a potentially interesting application of LLM-based protein engineering to a carbohydrate-binding module with relevance to food analysis. The reported affinity improvement is substantial and the retained specificity is encouraging. However, the abstract alone provides insufficient evidence to evaluate the technical soundness of the computational approach, the robustness of the binding measurements, or the validity of the proposed mechanistic explanations. The claim of a generalizable strategy is plausible but not established from the supplied material.
- **Who would be interested in the results, and why** Researchers in protein engineering, computational biology, and glycobiology would be interested in the application of LLM agents to affinity maturation of carbohydrate-binding proteins. The food science community, particularly those working on analytical methods for polysaccharide quantification, would be interested in the improved HA-binding reagent. The broader AI-for-science community may find the rule-constrained agent approach of interest.
- **Major strengths** The reported 20.9-fold affinity improvement is substantial and practically meaningful. The retained specificity after engineering is an important positive result. The iterative feedback loop between computational design and experimental validation is a sound overall strategy. The choice of a CBM as a target for affinity engineering addresses a real analytical need.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1 (binding data robustness), R1-M2 (mechanistic claims), R1-M3 (generalizability claim)
- **Assessment against Nature-style criteria** Originality: moderate to high, as applying LLM agents to CBM affinity engineering appears novel. Scientific importance: moderate, with practical relevance to food analysis but limited fundamental insight demonstrated in the abstract. Interdisciplinary readership: potentially broad, spanning computational biology, glycobiology, and food science. Technical soundness: not assessable from the abstract alone, particularly regarding the computational pipeline and binding measurements. Readability for nonspecialists: the abstract is clear and accessible, though some domain terms are used without definition.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The double mutant E29W/T112S reached a Kd of 154 ± 7 nM, a 20.9-fold improvement over WT SrCBM70.
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract reports a single Kd value with an error estimate but provides no information on the number of replicates, the assay method used, the protein preparation quality, or the statistical analysis performed. The 20.9-fold improvement is presented as a single point comparison without confidence intervals or replicate-level data.
- **Why it matters** Binding affinity measurements are sensitive to assay conditions, protein purity, and batch variability. Without evidence of reproducibility and appropriate statistical treatment, the reported improvement cannot be considered robust. This is the central quantitative claim of the work.
- **Resolution test** Provide full binding assay details, including method (e.g., ITC, SPR, fluorescence polarization), number of independent replicates, protein purity assessment, and statistical analysis. Show that the improvement is reproducible across batches and robust to assay conditions.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Claim-evidence alignment
- **Claim pointer** Mechanistic analysis suggested that E29W enhanced CH-π interactions and T112S expanded the protein-HA contact interface.
- **Evidence pointer** Abstract, location not provided
- **Concern** The mechanistic explanation is presented as a suggestion but no supporting evidence is described. It is unclear whether this is based on structural modeling, molecular dynamics simulations, crystallography, or mutagenesis validation. The abstract does not indicate whether these proposed mechanisms were experimentally tested.
- **Why it matters** Mechanistic claims, even when hedged as suggestions, require appropriate evidence to be credible. If the mechanisms are inferred solely from computational modeling without experimental validation, they should be clearly labeled as hypotheses. If experimental validation was performed, it should be described.
- **Resolution test** Describe the evidence supporting the proposed mechanisms, including whether they derive from structural data, simulations, or experimental mutagenesis. If computational only, clearly label as hypotheses and discuss alternative explanations.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Generalizability
- **Claim pointer** This work establishes an agentic protein engineering strategy with potential extension to CBM affinity engineering.
- **Evidence pointer** Abstract, location not provided
- **Concern** The claim of establishing a generalizable strategy is based on a single application to one CBM with one target ligand. No evidence is presented that the approach transfers to other CBMs, other polysaccharide targets, or even other mutations of SrCBM70 beyond the single double mutant reported.
- **Why it matters** Generalizability claims require demonstration across multiple cases or at least a clear articulation of the scope and limitations of the approach. Without such evidence, the claim of establishing a strategy is overstated.
- **Resolution test** Either provide additional examples of the approach applied to other CBM-ligand pairs, or temper the claim to reflect that this is a proof-of-concept demonstration requiring further validation.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Rule-constrained LLM agent description
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract states that the agent converts structural, energetic, and evolutionary information into rule constraints that compress the mutation search space, but does not explain what these rules are, how they were derived, or how they interact with the LLM. The term "rule-constrained" is not defined.
- **Required correction** Provide a brief explanation of the rule constraints and how they guide the LLM, or refer to a methods section where this is described in detail.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Specificity evidence
- **Affected element** Retained HA specificity claim
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract states that the mutant retained HA specificity but does not describe what other polysaccharides or glycans were tested, nor the assay used to assess specificity.
- **Required correction** Specify the panel of non-target polysaccharides tested and the method used to assess specificity, or indicate where this data is presented.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Context
- **Affected element** Comparison with existing methods
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract does not compare the performance of the engineered CBM with existing HA recognition elements or quantification methods, making it difficult to assess the practical significance of the 20.9-fold improvement.
- **Required correction** Briefly contextualize the achieved affinity relative to existing HA-binding reagents or detection methods, or indicate where such a comparison is presented.

## Risk / unsupported claims
- The claim of a 20.9-fold improvement in binding affinity is not fully supported without replicate-level data and assay details.
- The mechanistic explanation involving CH-π interactions and contact interface expansion is unsupported in the abstract, as no evidence is described.
- The claim of establishing a generalizable agentic protein engineering strategy is not supported by the single example presented.
- The retained specificity claim is not supported without specification of the tested non-target ligands and assay method.
- The practical utility for food analysis is asserted but not demonstrated with any application data.