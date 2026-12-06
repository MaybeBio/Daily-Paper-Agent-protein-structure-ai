## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no access to methods, figures, tables, or supplementary material
- **Shared manuscript claim summary** The authors propose FlowBack-Adjoint, a post-training enhancement to the FlowBack deep generative model for protein backmapping from Cα traces. The method incorporates physical awareness through auxiliary flow contributions (bond lengths, bond angles, Lennard-Jones interactions) and adjoint matching of molecular mechanics force field energy gradients. Reported benefits include lower single-point energies, reduced bond length errors, elimination of molecular clashes, maintained ensemble diversity, and improved agreement with molecular dynamics-derived contact frequencies in protein-protein interfaces.
- **Visible evidence base** Abstract text only; no quantitative data, figures, tables, or methodological details provided
- **Missing materials affecting confidence** Full manuscript, methods section, all figures and tables, benchmark protocols, dataset descriptions, hyperparameter settings, and statistical analyses

## Reviewer
- **Overall assessment** The abstract presents a conceptually interesting extension to an existing generative model for protein backmapping, with a plausible mechanism for incorporating physical information via adjoint matching. However, the evidence provided in the abstract is insufficient to evaluate the validity, robustness, or generalizability of the claimed improvements. Several quantitative claims lack necessary context, and the absence of methodological detail precludes assessment of technical soundness.
- **Who would be interested in the results, and why** Researchers in computational biophysics, molecular dynamics simulation, and deep learning for structural biology would be interested. The work addresses a practical bottleneck in multiscale simulation workflows, specifically the recovery of atomistic detail from coarse-grained trajectories, which is relevant to those studying protein dynamics, protein-protein interactions, and drug design.
- **Major strengths** The approach is conceptually elegant in leveraging an existing pre-trained model with a lightweight post-training pass, which is computationally efficient. The incorporation of physics-aware terms into a flow-matching framework is a sensible direction that could address known limitations of purely data-driven backmapping. The application to biologically relevant systems such as peptide-MHC complexes and HIV capsid assemblies suggests potential practical utility.
- **Major Concerns** 
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** The abstract claims that FlowBack-Adjoint "lowers single-point energies by a median of ~30 kcal/mol.residue, reduces errors in bond lengths by >95%, eliminates >97% of molecular clashes, maintains excellent diversity of the AA configurational ensemble, and produces configurations capable of initializing stable all-atom molecular dynamics simulations."
  - **Evidence pointer** Abstract only; no figures, tables, or statistical details provided
  - **Concern** The quantitative claims are presented without any supporting data, error bars, or statistical significance tests. The median energy reduction of ~30 kcal/mol.residue is a large effect that would benefit from context regarding the energy scale of the systems studied. The claims of >95% and >97% improvements are presented as point estimates without confidence intervals or comparison to baseline variability.
  - **Why it matters** Without statistical context, it is impossible to determine whether these improvements are robust across different protein systems, whether they represent meaningful physical improvements, or whether they are artifacts of the specific benchmark systems chosen.
  - **Resolution test** Provide full benchmark results with error bars, per-system breakdowns, and statistical tests comparing FlowBack-Adjoint to FlowBack and other baselines.
  
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Methodological clarity
  - **Claim pointer** The abstract states that "Auxiliary contributions to the flow introduce physical awareness of bond lengths, bond angles, and Lennard-Jones interactions, and gradients of a molecular mechanics force field energy are incorporated via adjoint matching."
  - **Evidence pointer** Abstract only; methods section not provided
  - **Concern** The mechanism of adjoint matching is not described in sufficient detail. It is unclear how the adjoint method is applied to the flow-matching framework, what loss functions are used, how the auxiliary contributions are weighted relative to the original training objective, and whether the post-training pass risks overfitting to the energy function at the expense of structural diversity.
  - **Why it matters** The technical contribution hinges on the specific implementation of adjoint matching. Without methodological detail, the approach cannot be reproduced or evaluated for correctness.
  - **Resolution test** Provide a complete description of the adjoint matching procedure, including the mathematical formulation, optimization details, and hyperparameter choices.
  
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Generalizability
  - **Claim pointer** The abstract claims that "In applications to large protein-protein interfaces, including peptide-major-histocompatibility-complexes (peptide-MHCs) and HIV capsid assemblies, the model improves agreement with molecular dynamics-derived contact frequencies and increases recall of experimentally observed interactions."
  - **Evidence pointer** Abstract only; no details on the number of systems, diversity of targets, or comparison metrics
  - **Concern** The abstract reports results on only two classes of protein-protein interfaces. It is unclear how representative these systems are of the broader protein structural space, whether the improvements are consistent across all systems tested, and what the magnitude of improvement is in absolute terms.
  - **Why it matters** The utility of a backmapping method depends on its generalizability across diverse protein topologies and interaction types. Limited system coverage raises questions about whether the method would perform equally well on other classes of proteins.
  - **Resolution test** Provide results on a broader benchmark set with per-system performance metrics and a discussion of system-specific variability.
  
  - **Concern ID** R1-M4
  - **Severity** Major
  - **Blocking** No
  - **Axis** Comparison to alternatives
  - **Claim pointer** The abstract states that FlowBack-Adjoint "demonstrates state-of-the-art performance in backmapping of AA structural ensembles" in reference to the original FlowBack model, and implies that the new method improves upon it.
  - **Evidence pointer** Abstract only; no comparison to other backmapping methods
  - **Concern** The abstract does not compare FlowBack-Adjoint to any other backmapping approaches beyond the original FlowBack. It is unclear whether the improvements are specific to the FlowBack baseline or whether they would also be achieved by applying the same physics-aware post-training to other generative models.
  - **Why it matters** Without comparison to alternative methods, the claim of superiority cannot be established. The field would benefit from knowing whether the adjoint matching approach is a general enhancement or specific to FlowBack.
  - **Resolution test** Include comparisons to at least one or two other backmapping methods under identical benchmark conditions.
- **Minor Comments** 
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity
  - **Affected element** Abstract wording
  - **Evidence pointer** Abstract, first sentence
  - **Issue** The phrase "recovery of accurate all-atom (AA) ensembles from CG simulation trajectories can be essential" is somewhat vague regarding what "accurate" means in this context.
  - **Required correction** Clarify whether "accurate" refers to structural fidelity, energetic correctness, or both.
  
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Reproducibility
  - **Affected element** Model availability
  - **Evidence pointer** Abstract, last sentence
  - **Issue** The abstract does not state whether the code or trained model will be made publicly available.
  - **Required correction** Add a statement on code and model availability.
  
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Terminology
  - **Affected element** "lightweight enhancement"
  - **Evidence pointer** Abstract, second paragraph
  - **Issue** The term "lightweight" is used without quantification of computational cost.
  - **Required correction** Provide a measure of the additional computational cost of the post-training pass relative to the original training.
  
  - **Concern ID** R1-m4
  - **Severity** Minor
  - **Axis** Completeness
  - **Affected element** Simulation stability claim
  - **Evidence pointer** Abstract, third paragraph
  - **Issue** The claim that the method "produces configurations capable of initializing stable all-atom molecular dynamics simulations" lacks detail on simulation length, stability criteria, and comparison to simulations initiated from other backmapping methods.
  - **Required correction** Specify simulation lengths, stability metrics, and comparative data.
- **Technical failings that need to be addressed before the case is established** R1-M1 (evidence sufficiency), R1-M2 (methodological clarity), R1-M3 (generalizability)
- **Assessment against Nature-style criteria** 
  - Originality: The concept of applying adjoint matching to incorporate force field gradients into a flow-matching backmapping model is a novel contribution, though it builds directly on existing work.
  - Scientific importance: The problem addressed is of practical importance to the molecular simulation community, but the abstract does not demonstrate that the improvements translate to new scientific insights or enable previously inaccessible simulations.
  - Interdisciplinary readership: The work sits at the intersection of machine learning and biophysics, which has broad appeal, but the abstract is written primarily for a specialized computational chemistry audience.
  - Technical soundness: Cannot be assessed from the abstract alone. The methodological description is insufficient to evaluate correctness or robustness.
  - Readability for nonspecialists: The abstract is reasonably clear for those familiar with the field but uses jargon that would be challenging for a broader scientific audience.
- **Recommendation posture** Currently not established from the provided evidence. The conceptual idea is promising, but the abstract alone does not provide sufficient evidence to support the quantitative claims or to evaluate the technical implementation. A full review of the complete manuscript would be required to determine whether the method is sound and the claims are supported.

## Risk / unsupported claims
- The quantitative performance claims (energy reduction, bond length error reduction, clash elimination, diversity maintenance) are unsupported by any data in the abstract.
- The claim of "excellent diversity" is subjective and not defined with any metric.
- The claim of "stable all-atom molecular dynamics simulations" is unsupported without details on simulation protocols and stability criteria.
- The claim of "improves agreement with molecular dynamics-derived contact frequencies" is unsupported without quantitative comparison data.
- The claim of "increases recall of experimentally observed interactions" is unsupported without precision-recall statistics or similar metrics.
- The generalizability of the method beyond the tested systems is not established.