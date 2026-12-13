## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no methods, figures, or supplementary materials were provided for verification
- **Shared manuscript claim summary** The authors report that an AI agent (Claude Opus 4.8 and Mythos Preview) operating from a single protocol prompt, with no human design input, autonomously executed de novo protein binder design campaigns against 16 targets, achieving a 27% overall hit rate (354/1,320 designs) and a 49% hit rate among top-ranked designs, with performance exceeding a recent open competition on the RBX1 target (28/90 vs. 9/245, best KD 3.9 nM vs. 45 nM), and cross-species reactivity in 130/233 evaluable binders.
- **Visible evidence base** Abstract text only; no methods, figures, tables, or supplementary data provided
- **Missing materials affecting confidence** Full methods, protocol prompt text, target list, design details, binding assay protocols, raw data, statistical analyses, computational model specifications, and comparison datasets

## Reviewer
- **Overall assessment** The abstract describes a potentially significant advance in autonomous protein design, with striking reported hit rates and a compelling benchmark comparison. However, the absence of methodological detail, raw data, and statistical context prevents independent evaluation of the core claims. The work is of high interest to the protein engineering and AI-for-science communities, but the evidence base as presented is insufficient to establish the case.
- **Who would be interested in the results, and why** Protein engineers and computational biologists interested in autonomous design pipelines; AI researchers focused on agentic systems for scientific discovery; pharmaceutical and biotechnology researchers seeking accessible binder design methods; and the broader structural biology community interested in benchmark datasets for de novo design.
- **Major strengths** The reported hit rates (27% overall, 49% top-ranked) substantially exceed typical de novo binder design success rates, suggesting a meaningful advance. The head-to-head comparison against an open competition on RBX1 provides a concrete, externally anchored benchmark. The emphasis on open-source tools and release of prompts and data aligns with reproducibility values. The demonstration of cross-species reactivity adds practical value.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
  - R1-M4
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
  - R1-m4
- **Technical failings that need to be addressed before the case is established** R1-M1 (assay validation), R1-M2 (statistical rigor), R1-M3 (autonomy verification), R1-M4 (comparison fairness)
- **Assessment against Nature-style criteria** Originality is high, as autonomous agent-driven design with no human input represents a novel contribution. Scientific importance is potentially substantial, given the reported success rates and accessibility implications. Interdisciplinary readership is broad, spanning AI, protein engineering, and drug discovery. Technical soundness cannot be assessed from the abstract alone, with critical gaps in assay validation and statistical reporting. Readability for nonspecialists is adequate, though technical terms (e.g., KD, ortholog) are used without definition.
- **Recommendation posture** Currently not established from the provided evidence; supportive if technical concerns are resolved with full methods and data.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "354 of 1,320 designs bound, a hit rate of 27%" and "The tightest of them bound with a K D of 3.9 nM"
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract reports binding measurements from two contract research organizations but provides no details on the assay format (e.g., ELISA, SPR, MST), the threshold for defining a "binder," the number of replicates, or the statistical significance of the KD values. Without this information, the hit rates and affinity measurements cannot be independently interpreted.
- **Why it matters** Binding assay artifacts (e.g., false positives from aggregation, non-specific binding, or assay-specific noise) are common in protein design studies. The reported 27% hit rate is unusually high, and the 3.9 nM KD claim requires rigorous validation to rule out experimental artifacts.
- **Resolution test** Provide full assay protocols, define the binding threshold with justification, report replicate numbers and error bars, and include negative controls (e.g., non-binder designs or known non-binders) to demonstrate assay specificity.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "49% bound" among top-ranked designs and "hit rates of 26.7% and 22.6%" for multi-target campaigns
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract reports hit rates without confidence intervals, statistical tests, or correction for multiple comparisons. The comparison between campaign modes (14 targets at once vs. 1 target at a time) and between models (Mythos Preview vs. Opus 4.8) lacks any statistical analysis, making it unclear whether observed differences are meaningful.
- **Why it matters** Without statistical rigor, the reported differences could be due to random variation, target selection bias, or other confounders. The claim of superiority over the RBX1 competition (28/90 vs. 9/245) requires a formal statistical test to establish significance.
- **Resolution test** Provide per-target hit rates, confidence intervals, and appropriate statistical tests (e.g., Fisher's exact test for proportions, permutation tests for campaign comparisons). Report the number of independent campaigns per target and model.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Reproducibility
- **Claim pointer** "without human input into any design decision except as described in Methods"
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract claims full autonomy but references Methods for exceptions. The nature and extent of human input are not specified, and the protocol prompt is not shown. It is unclear whether the agent had access to prior knowledge of the targets, whether it could query external databases, or whether any post-hoc selection occurred.
- **Why it matters** The central claim of autonomy is the manuscript's key novelty. If human intervention occurred at any stage (e.g., target selection, epitope choice, or design ranking), the claim of "autonomous" design is weakened, and the results may not be reproducible by others.
- **Resolution test** Provide the full protocol prompt, a detailed log of agent actions, and a transparent description of all human interventions. Demonstrate that the same prompt and agent can reproduce similar results on new targets without additional human input.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Scientific importance
- **Claim pointer** "28 of Claude's 90 designs bound" on RBX1 vs. "9 of 245" in the competition, and "K D of 3.9 nM" vs. "45 nM"
- **Evidence pointer** Abstract only; location not provided
- **Concern** The comparison to the RBX1 competition is presented as a benchmark, but the abstract does not specify whether the competition's designs were re-synthesized and measured under identical conditions, except for the winning entry. The competition's hit rate (9/245) may reflect different assay conditions, design criteria, or target definitions.
- **Why it matters** An unfair comparison would inflate the apparent advantage of the agent. The claim of superiority must be based on matched experimental conditions and comparable design criteria.
- **Resolution test** Provide details of the competition's assay conditions and confirm that all designs (agent and competition) were measured in the same assay with the same threshold. Report the full distribution of affinities for both sets, not just the best KD.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** "15 of the 16 targets giving interpretable measurements"
- **Evidence pointer** Abstract only; location not provided
- **Issue** The abstract does not explain why one target lacked interpretable measurements, which could indicate a technical failure or a target-specific issue.
- **Required correction** Specify the reason for the excluded target and whether this exclusion affects the overall hit rate calculation.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** "Every model Claude used is open-source"
- **Evidence pointer** Abstract only; location not provided
- **Issue** The abstract does not list the specific open-source models used, making it difficult to assess the pipeline's accessibility.
- **Required correction** Enumerate the models and versions used in the Methods section.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Clarity
- **Affected element** "130 of the 233 binders with an evaluable titration against the mouse ortholog"
- **Evidence pointer** Abstract only; location not provided
- **Issue** The abstract does not define the threshold for "evaluable titration" or the criteria for cross-species binding.
- **Required correction** Define the titration criteria and the binding threshold for cross-reactivity.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Readability
- **Affected element** "K D of 3.9 nM"
- **Evidence pointer** Abstract only; location not provided
- **Issue** The dissociation constant is reported without error bars or replicate information, which is insufficient for a quantitative claim.
- **Required correction** Report the KD with standard deviation and the number of replicates.

## Risk / unsupported claims
- The overall hit rate of 27% and top-ranked hit rate of 49% are unsupported without assay validation and statistical context.
- The claim of full autonomy is unverifiable without the protocol prompt and a detailed log of human interventions.
- The superiority over the RBX1 competition is not established without matched experimental conditions and statistical testing.
- The cross-species reactivity claim (130/233) is unsupported without defined criteria for "evaluable titration" and binding.
- The KD of 3.9 nM is unsupported without replicate measurements and error analysis.
- The claim that "campaigns of this kind are within reach of any laboratory" is an extrapolation not directly supported by the abstract's evidence.