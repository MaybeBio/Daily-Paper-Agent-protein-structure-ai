## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no methods, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors present AMES, a computational simulator, and use it to compare evolutionary trajectories of short RNA molecules versus RNA-peptide complexes. They report that short random peptides accelerate RNA evolution, stabilize RNA folds, and increase structural diversity of evolving RNA molecules. They hypothesize that the primordial RNA world was in fact an "RNA-peptide world" in which non-templated short peptides interacted with RNA from the earliest stages, potentially driving the evolution of the translation machinery.
- **Visible evidence base** Abstract text only; no quantitative results, simulation details, or structural data are visible
- **Missing materials affecting confidence** Full manuscript, methods description, simulation parameters, validation benchmarks, all figures and tables, statistical analyses, and any comparison with experimental or prior computational work

## Reviewer
- **Overall assessment** The abstract presents an intriguing and potentially important hypothesis that bridges the RNA world and protein-based life. The central claim, that short random peptides enhance RNA evolution in silico, is plausible and would be of broad interest. However, the abstract provides no quantitative evidence, no description of the simulation methodology, and no validation of the AMES simulator. As presented, the case is not established. The hypothesis is framed as a general statement about the origin of life, but the evidence base is limited to unspecified simulations. The work could be significant if the underlying simulations are rigorous and the results are robust, but this cannot be assessed from the supplied material.
- **Who would be interested in the results, and why** Researchers in origin-of-life studies, RNA biochemistry, computational evolutionary biology, and prebiotic chemistry would be interested. The claim that peptides could have co-evolved with RNA from the earliest stages challenges the conventional RNA world model and could reshape thinking about the transition to protein-based life. The AMES simulator, if validated, could be a useful tool for the community.
- **Major strengths** The hypothesis is conceptually novel and addresses a long-standing gap in origin-of-life models. The idea of an RNA-peptide world is a natural extension of existing theories and could unify observations about ribozyme catalysis and peptide-assisted folding. The use of atomistic simulation to explore evolutionary trajectories is a modern and potentially powerful approach.
- **Major Concerns** The abstract lacks all quantitative detail. No simulation outcomes, no statistical comparisons, no measures of "acceleration," "stabilization," or "structural diversity" are reported. The AMES simulator is introduced without any description of its architecture, force field, or validation. The claim that short random peptides "accelerate RNA evolution" is ambiguous without a defined fitness metric or evolutionary timescale. The extrapolation from in silico observations to a general hypothesis about the origin of life is a large inferential leap that is not supported by the evidence presented.
- **Minor Comments** The abstract would benefit from a brief statement of the simulation scale (e.g., number of trajectories, sequence lengths, simulation time). The term "non-templated manner" is used without explanation of how such peptide synthesis is modeled. The relationship between the simulated system and plausible prebiotic conditions is not addressed.
- **Technical failings that need to be addressed before the case is established** R1-M1 (no quantitative evidence), R1-M2 (simulator unvalidated), R1-M3 (evolutionary claim undefined)
- **Assessment against Nature-style criteria** Originality: high, the RNA-peptide world concept is a fresh angle on a classic problem. Scientific importance: potentially high, as it could reframe origin-of-life research, but the importance is contingent on the robustness of the simulations. Interdisciplinary readership: the topic bridges chemistry, biology, and computational science, and the abstract is written accessibly, but the lack of technical detail limits its utility to specialists. Technical soundness: not assessable from the abstract; no methods or validation are visible. Readability for nonspecialists: the abstract is clear and well-written, but the absence of concrete results makes it difficult for a nonspecialist to gauge the strength of the claims.
- **Recommendation posture** Currently not established from the provided evidence. The hypothesis is interesting and the work could be publishable in a high-impact venue if the full manuscript provides rigorous simulation details, validation, and quantitative results. I am supportive of the concept but cannot endorse the claims based on the abstract alone.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The authors claim that "short random peptides accelerate RNA evolution, stabilize RNA folds, and boost the structural diversity of evolving RNA molecules."
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract states these outcomes but provides no numerical data, no effect sizes, no confidence intervals, and no statistical tests. There is no indication of how "acceleration," "stabilization," or "diversity" were measured.
- **Why it matters** Without quantitative evidence, the reader cannot evaluate the magnitude or significance of the reported effects. The claims could be based on marginal differences or artifacts of the simulation setup.
- **Resolution test** Provide specific metrics (e.g., mean fitness increase, fold stability scores, diversity indices) with associated uncertainties and statistical comparisons between RNA-only and RNA-peptide conditions.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical validation
- **Claim pointer** The authors introduce AMES as a tool for "Atomistic Molecular Evolution Simulator" and use it to draw evolutionary conclusions.
- **Evidence pointer** Abstract, location not provided
- **Concern** No description of the simulator is given. There is no mention of the force field, the integration scheme, the treatment of solvent, the mutation model, or the selection criteria. There is no benchmark against known RNA structures or experimental evolutionary data.
- **Why it matters** If the simulator is not validated, the evolutionary trajectories it produces may not reflect real biophysical or evolutionary processes. The entire conclusion rests on the reliability of this tool.
- **Resolution test** Include a methods section describing the simulator in detail, and provide validation results showing that AMES reproduces known RNA folding behavior or evolutionary outcomes in test cases.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Claim precision
- **Claim pointer** The authors state that "short random peptides accelerate RNA evolution."
- **Evidence pointer** Abstract, location not provided
- **Concern** The term "accelerate RNA evolution" is undefined. Does it mean faster accumulation of functional structures, higher fitness at a given time point, or a greater number of evolutionary trajectories reaching a target structure? Without a defined fitness function and evolutionary timescale, the claim is not falsifiable.
- **Why it matters** A central conclusion of the paper is that peptides enhance RNA evolution. If the metric for "acceleration" is not specified, the claim cannot be tested or reproduced by others.
- **Resolution test** Define the evolutionary fitness metric, the simulation duration, and the criteria for "acceleration" in the full manuscript, and show that the effect is robust across multiple random seeds and initial conditions.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract, description of peptide synthesis
- **Evidence pointer** Abstract, location not provided
- **Issue** The phrase "synthesized in a non-templated manner" is vague. It is unclear whether this refers to a specific prebiotic mechanism (e.g., ribosome-independent peptide formation) or a modeling assumption.
- **Required correction** Clarify the intended mechanism and state how it is represented in the simulations.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Scope
- **Affected element** Abstract, generalizability of the hypothesis
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract extrapolates from simulations of "short RNA molecules" to a general hypothesis about the origin of the translation machinery. The scale of the simulated system relative to real biological complexity is not addressed.
- **Required correction** Acknowledge the limitations of the simulation scale and discuss how the results might scale to more complex systems.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Abstract, simulation parameters
- **Evidence pointer** Abstract, location not provided
- **Issue** No information is given about the length of RNA molecules, the number of peptide residues, the concentration of peptides, or the number of simulation replicates.
- **Required correction** Provide these parameters in the abstract or indicate that they are detailed in the full manuscript.

## Risk / unsupported claims
- The claim that "short random peptides accelerate RNA evolution" is unsupported in the abstract due to the absence of any quantitative evolutionary metric.
- The claim that peptides "stabilize RNA folds" is unsupported without structural data or free-energy calculations.
- The claim that peptides "boost the structural diversity" is unsupported without diversity measures or structural comparisons.
- The hypothesis that the RNA world was an "RNA-peptide world" is presented as a general conclusion but is an extrapolation from unspecified simulations; it is not established from the provided evidence.
- The performance and validity of the AMES simulator are not assessable from the abstract.