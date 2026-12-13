## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no access to full manuscript, figures, tables, or supplementary materials
- **Shared manuscript claim summary** The authors use molecular dynamics simulations to compare wild-type HiCel6A with two catalytically impaired mutants (D416A and D405N). They report that the wild type samples the broadest conformational ensemble, mutants show restricted loop dynamics and more compact substrate binding sites, hydration of most catalytic residues is conserved, and differences are confined to mutated sites and a few neighbors. They propose that D405 and D416 maintain dynamic coupling of loops flanking the catalytic tunnel, and that catalytic impairment can arise from disruption of active site dynamics and organization even when substrate binding, fold, and catalytic residue hydration are preserved.
- **Visible evidence base** Abstract text only; no simulation methods, system setup, force field parameters, convergence criteria, statistical analyses, or structural figures are provided
- **Missing materials affecting confidence** Full methods, simulation trajectories and analysis details, structural figures, quantitative data (RMSF, RMSD, hydration numbers, binding energies, hydrogen bond occupancies), validation of force field and system preparation, and any experimental context for the mutants

## Reviewer

- **Overall assessment** The abstract presents a plausible and mechanistically interesting hypothesis linking loop dynamics and active site hydration to catalytic impairment in GH6 cellobiohydrolases. However, the evidence base is limited to a summary of simulation findings without quantitative support or methodological detail. The central claims, particularly the dynamic coupling of D405 and D416 and the proposed distinction between conserved hydration and localized reorganization, cannot be rigorously evaluated from the abstract alone. The work may be of interest to the cellulase and glycoside hydrolase communities, but the case is not fully established from the provided material.
- **Who would be interested in the results, and why** Researchers studying glycoside hydrolase mechanism and engineering, particularly those focused on cellobiohydrolases and cellulase cocktails for biomass conversion. The proposed link between conformational dynamics and catalytic impairment, independent of substrate binding, could inform rational design of more efficient or stable cellulases. Computational enzymologists interested in loop dynamics and hydration in enzyme active sites may also find the approach relevant.
- **Major strengths** The abstract addresses a mechanistically important question, namely whether catalytic impairment in GH6 enzymes can arise from disrupted dynamics rather than direct loss of catalytic chemistry. The comparison of two mutants with distinct roles (D416A removing an acid-base candidate, D405N altering a proposed water-organizing residue) is a sensible design. The claim that hydration of most catalytic residues is conserved while differences are localized is a potentially valuable observation that could distinguish global from local effects.
- **Major Concerns** The abstract lacks quantitative data to support the central claims. No simulation lengths, replica counts, convergence metrics, or statistical uncertainties are reported. The claim that D405 and D416 are "key for maintaining the loops flanking the catalytic tunnel dynamically coupled" is presented as a conclusion but the supporting analysis is not visible. The statement that mutants "retain substrate contacts and favorable binding energies" is not backed by any numerical values. The final model, while coherent, is presented as a definitive interpretation rather than a hypothesis supported by specific evidence.
- **Minor Comments** The abstract contains a grammatical issue in the sentence beginning "in addition molecular electrostatic organization of the active site" which appears incomplete. The phrase "catalytically impaired" is used without specifying the degree of impairment or the experimental basis for this designation. The abstract would benefit from stating the simulation time scale and whether the observed dynamics are likely to capture the relevant conformational transitions.
- **Technical failings that need to be addressed before the case is established** None can be identified from the abstract alone, but the absence of methods and quantitative results means that technical soundness cannot be assessed. The case for the central claims requires full simulation details and statistical analysis.
- **Assessment against Nature-style criteria** Originality: moderate, as the idea that dynamics contribute to catalysis is not new, but the specific focus on hydration and loop coupling in GH6 mutants is a reasonable contribution. Scientific importance: potentially relevant to cellulase engineering but not of broad cross-disciplinary significance. Interdisciplinary readership: limited to computational enzymology and cellulase research communities. Technical soundness: not assessable from the abstract. Readability for nonspecialists: the abstract is largely accessible but uses field-specific terms without definition.
- **Recommendation posture** Supportive if technical concerns are resolved, but currently not established from the provided evidence. The abstract presents a coherent hypothesis, but the lack of quantitative support and methodological detail prevents a definitive assessment.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The wild type sampled the broadest conformational ensemble, whereas D405N and especially D416A showed progressively restricted loop dynamics and more compact substrate binding sites.
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract reports qualitative differences in conformational ensemble breadth and loop dynamics among the three systems, but no quantitative metrics such as RMSF, RMSD distributions, principal component analysis, or free energy landscapes are provided. The claim of "progressively restricted" dynamics implies a graded trend that requires statistical comparison across replicates.
- **Why it matters** Without quantitative support and error estimates, the reader cannot determine whether the observed differences are statistically robust or within thermal fluctuation. The central thesis that dynamics differ across the variants depends entirely on this claim.
- **Resolution test** Provide quantitative measures of loop flexibility and conformational sampling with appropriate statistical analysis, including confidence intervals or significance tests, and show that the trend is reproducible across independent simulations.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** D405 and D416 are key for maintaining the loops flanking the catalytic tunnel dynamically coupled.
- **Evidence pointer** Abstract, location not provided
- **Concern** The claim of dynamic coupling between the two loops and the specific roles of D405 and D416 in maintaining this coupling is presented as a conclusion, but no correlation analysis, mutual information, or dynamical network analysis is described in the abstract. The mechanistic link between the two residues and loop coupling is asserted rather than demonstrated.
- **Why it matters** This is a central mechanistic claim that distinguishes the work from a simple description of mutant behavior. If the coupling analysis is not robust, the proposed model loses its specificity.
- **Resolution test** Present a clear analysis of dynamical coupling between the loops, such as cross-correlation matrices or dynamical network models, and show that coupling is significantly reduced in the mutants relative to the wild type.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The mutants retain substrate contacts and favorable binding energies.
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract states that mutants retain substrate contacts and favorable binding energies, but no binding energy values, contact occupancy data, or comparison to experimental binding affinities are provided. The term "favorable" is undefined.
- **Why it matters** This claim is used to argue that catalytic impairment is not due to loss of substrate binding. Without quantitative support, the argument is weakened, and the reader cannot assess whether the binding energies are indeed comparable across systems.
- **Resolution test** Provide computed binding free energies or interaction energies with error estimates, and show that they are not significantly different between wild type and mutants, or provide experimental binding data for comparison.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** Hydration of most catalytic residues, including those proposed to organize the catalytic water (D180, S186 and the D405 backbone carbonyl) was conserved across systems.
- **Evidence pointer** Abstract, location not provided
- **Concern** The claim of conserved hydration is presented without any quantitative hydration numbers, water residence times, or radial distribution functions. The distinction between conserved hydration of most residues and altered hydration at the mutated sites is central to the argument, but the supporting data are not visible.
- **Why it matters** The proposed model depends on the idea that catalytic impairment occurs despite preserved hydration of key catalytic residues. Without quantitative evidence, this claim cannot be evaluated, and the model loses its foundation.
- **Resolution test** Provide hydration numbers or water occupancy data for the relevant residues in each system, with statistical comparison, and show that the differences are confined to the mutated sites and a few neighbors as claimed.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract text
- **Evidence pointer** Abstract, location not provided
- **Issue** The sentence "in addition molecular electrostatic organization of the active site" appears grammatically incomplete and unclear.
- **Required correction** Revise the sentence to clearly state the observation regarding molecular electrostatic organization, for example "in addition to changes in the molecular electrostatic organization of the active site."

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Terminology
- **Affected element** Abstract text
- **Evidence pointer** Abstract, location not provided
- **Issue** The term "catalytically impaired" is used without specifying the experimental or computational basis for this designation, such as measured activity reductions or prior characterization.
- **Required correction** Briefly state the basis for the catalytic impairment designation, or cite prior work establishing the reduced activity of these mutants.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Abstract text
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract does not state the simulation time scale, number of replicas, or force field used, which are essential for interpreting the dynamics results.
- **Required correction** Add a brief statement of simulation length and methodology, or refer to the methods section for these details.

## Risk / unsupported claims

- The claim that D405 and D416 are "key for maintaining the loops flanking the catalytic tunnel dynamically coupled" is unsupported in the abstract, as no coupling analysis is described.
- The claim that mutants "retain substrate contacts and favorable binding energies" is unsupported, as no quantitative binding data are provided.
- The claim that hydration of most catalytic residues is conserved while differences are confined to mutated sites and a few neighbors is unsupported, as no hydration data are provided.
- The claim that "catalytic impairment can result from disruption of the dynamics and organization of the active site" is presented as a model, but the evidence for this specific mechanism is not visible in the abstract.
- The overall simulation methodology, including system setup, equilibration, and sampling adequacy, is not assessable from the abstract.