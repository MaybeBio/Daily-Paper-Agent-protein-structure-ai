## Review setup
- **Input scope** Full manuscript text, including abstract, introduction, methods, results, discussion, conclusion, and author contributions. Figures, tables, and supporting information are referenced but not fully provided.
- **Assessment boundary** Scientific soundness, clarity of claims, methodological rigor, and alignment of evidence with conclusions. No assessment of grammar or style beyond readability for a general scientific audience.
- **Shared manuscript claim summary** The authors report the synthesis of two diastereoisomeric α,β-dipeptides containing the acyclic anti-β2,3-amino acid β-Clpg, characterize their monomer conformations via NMR and DFT, and demonstrate that both diastereoisomers self-assemble into submicrometric spheres. They propose that self-assembly is driven primarily by hydrophobic interactions between aryl groups, with stereochemistry playing a minor role, and that the N-terminal group acts as a morphological switch.
- **Visible evidence base** Synthetic procedures and characterization data for compounds 2, 3a,b, 4a,b, and 5a; single-crystal X-ray diffraction of 5a; NMR data (1H, 13C, COSY, NOESY, HSQC, HMBC) at two concentrations; variable temperature NMR; DLS and SEM data for self-assembled structures; DFT conformational analysis; accelerated molecular dynamics (aMD) simulations in water and dichloromethane.
- **Missing materials affecting confidence** Full crystallographic details (only summarized), complete NMR spectra and assignments (referenced to Supporting Information), SEM micrographs (referenced to figures not provided), DLS correlation functions and size distributions (tables referenced but not shown), computational details for aMD (force field parameters, convergence criteria, and error analysis not fully described), and raw data for aggregation propensity calculations.

## Reviewer
- **Overall assessment** This manuscript presents a systematic study of the self-assembly behavior of two diastereoisomeric α,β-dipeptides containing a novel acyclic β2,3-amino acid. The work is well-organized and the combination of experimental and computational methods is commendable. However, several claims, particularly regarding the role of stereochemistry and the mechanism of self-assembly, are not fully supported by the evidence presented. The manuscript would benefit from additional quantitative analyses and clearer presentation of key data.
- **Who would be interested in the results, and why** Researchers in peptide self-assembly, peptidomimetics, and nanostructured biomaterials would find this work relevant. The introduction of acyclic β2,3-amino acids as building blocks for self-assembling systems could expand the design space for peptide-based nanomaterials. The computational approach to studying aggregation may also interest computational chemists working on supramolecular systems.
- **Major strengths**
  1. The synthesis of the novel β2,3-amino acid and its incorporation into dipeptides is clearly described, with appropriate characterization.
  2. The combination of NMR, DFT, and aMD provides a multi-faceted view of the system, which is a strength in principle.
  3. The observation that both diastereoisomers form spheres, despite different monomer conformations, is an interesting finding that challenges assumptions about stereochemical control in self-assembly.
  4. The identification of the N-terminal group as a key determinant of morphology is a useful design principle.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** The claim that "the stereochemistry of the β2,3-residue governs the monomer conformation in a solvent-dependent fashion, whereas the morphology of the assemblies is dictated by the hydrophobic collapse of the diaryl side chains and by the nature of the N-terminal group" is central to the manuscript.
  - **Evidence pointer** Results and Discussion, sections "Self-Assembly Studies" and "Computational Investigation"; Figures 3, 5, 6; Tables 1, S1-S8
  - **Concern** The claim that stereochemistry does not influence morphology is based on a limited set of conditions. Only two diastereoisomers were tested, and the self-assembly was studied under a narrow range of solvent conditions and concentrations. The authors do not provide a systematic comparison of the assembly kinetics, thermodynamics, or critical aggregation concentrations for 3a versus 3b. The aMD simulations show differences in internal organization (e.g., H-bonding patterns), but the link between these microscopic differences and the observed macroscopic morphology (spheres for both) is not quantitatively established. The conclusion that stereochemistry is irrelevant to morphology may be premature without testing a wider parameter space.
  - **Why it matters** The central message of the paper is that stereochemical information is not transmitted to the supramolecular level when hydrophobic forces dominate. If this claim is not robustly supported, the design principles proposed may be misleading for future applications.
  - **Resolution test** Provide a more extensive experimental matrix (e.g., varying solvent composition, concentration, temperature) and show that both diastereoisomers consistently form spheres across this range. Alternatively, use a quantitative metric (e.g., size distribution, shape factor from image analysis) to demonstrate that the assemblies are statistically indistinguishable. For the computational part, show that the differences in H-bonding patterns do not lead to differences in aggregate morphology over longer timescales or with different initial configurations.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Methodological rigor
  - **Claim pointer** The aMD simulations are used to support the claim that "aggregation is principally driven by hydrophobic contacts involving the aryl groups."
  - **Evidence pointer** Results and Discussion, section "Self-Assembly Dynamics"; Figures 6, S16-S18; Tables S16-S18
  - **Concern** The aMD methodology is not described in sufficient detail to assess its validity. Key parameters such as the boost parameters for aMD, the choice of water model, the equilibration protocol, and the criteria for defining a "cluster" are either missing or only briefly mentioned. The authors state that "SHAKE was disabled and a 1 fs timestep was used," which is unusual and could introduce artifacts. The aggregation propensity (AP) calculation is mentioned but not fully explained. Without these details, the computational results cannot be independently reproduced or evaluated.
  - **Why it matters** The computational results are a key pillar of the mechanistic argument. If the simulations are not methodologically sound, the conclusions drawn from them are unreliable.
  - **Resolution test** Provide a complete description of the simulation setup, including force field parameters, water model, box size, ion concentration, equilibration and production run lengths, boost parameter determination, and clustering algorithm. Justify the choice to disable SHAKE and use a 1 fs timestep. Show convergence of the results (e.g., by running multiple independent simulations or extending the simulation time).
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** No
  - **Axis** Data presentation
  - **Claim pointer** The claim that "well-defined spherical assemblies were formed without aggregation" for the best conditions (80% H2O, 20% HFIP, 1 mM) is presented as a key result.
  - **Evidence pointer** Results and Discussion, section "Self-Assembly Studies"; Figure 3; Table 1
  - **Concern** The SEM micrographs are not provided in the manuscript text, and the reader is referred to the Supporting Information. The DLS data are summarized in tables, but the actual size distributions and correlation functions are not shown. The statement that spheres are "well-defined" and "without aggregation" is qualitative and not supported by quantitative image analysis or statistical measures of size and shape uniformity.
  - **Why it matters** The morphology of the assemblies is the primary experimental outcome. Without clear visual and quantitative evidence, the reader cannot assess the validity of the claims.
  - **Resolution test** Include representative SEM images in the main text, with scale bars and a description of the image analysis method (e.g., number of particles counted, size distribution histogram, shape factor). Show DLS correlation functions and intensity-weighted size distributions for the key samples, with error bars from replicate measurements.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity
  - **Affected element** Abstract
  - **Evidence pointer** Abstract, first sentence
  - **Issue** The abstract states that "cyclic β2,3 residues... are established building blocks" but does not define the abbreviations (e.g., trans-ACPC, trans-ACHC) for readers outside the field.
  - **Required correction** Spell out the full names of these residues or provide a brief explanation of their relevance.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Completeness
  - **Affected element** Methods, "Accelerated Molecular Dynamics"
  - **Evidence pointer** Methods, "Accelerated Molecular Dynamics" section
  - **Issue** The description of the aMD method is incomplete. The authors mention "boost parameters" but do not specify how they were determined. The force field parameters for the unnatural amino acid are said to be "developed as previously described," but no reference is given in the text.
  - **Required correction** Provide a reference for the parameter development or include the parameters in the Supporting Information. Describe the procedure for determining boost parameters.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Interpretation
  - **Affected element** Results and Discussion, "NMR Analyses for Dipeptides 3"
  - **Evidence pointer** Results and Discussion, section "NMR Analyses for Dipeptides 3"
  - **Issue** The variable temperature NMR data are used to infer H-bonding, but the interpretation is somewhat speculative. The authors state that low Δδ/ΔT values "may be attributed to free or intramolecularly H-bonded NHs," which is a broad range of possibilities.
  - **Required correction** Clarify the interpretation by comparing with the computational predictions more explicitly, or acknowledge the ambiguity in the text.
  - **Concern ID** R1-m4
  - **Severity** Minor
  - **Axis** Consistency
  - **Affected element** Results and Discussion, "Self-Assembly Studies"
  - **Evidence pointer** Results and Discussion, section "Self-Assembly Studies"
  - **Issue** The authors state that "the use of the highly MeOH/HFIP volatile medium was detrimental to the formation of well-defined spherical assemblies" but do not provide a mechanistic explanation for why this is the case.
  - **Required correction** Add a brief discussion of the possible reasons (e.g., solvent polarity, evaporation rate) or remove the speculative statement.
- **Technical failings that need to be addressed before the case is established**
  1. Incomplete description of aMD simulation parameters and methodology (R1-M2).
  2. Lack of quantitative analysis of SEM and DLS data to support the claim of uniform spherical assemblies (R1-M3).
  3. The claim that stereochemistry does not affect morphology is based on a limited experimental matrix and requires broader testing (R1-M1).
- **Assessment against Nature-style criteria**
  - **Originality** The use of acyclic β2,3-amino acids with diaryl side chains for self-assembly is a novel contribution, as the authors correctly note that prior work focused on cyclic residues. The finding that stereochemistry is not transmitted to morphology in this system is potentially interesting.
  - **Scientific importance** The work addresses a fundamental question in peptide self-assembly: how molecular structure and stereochemistry influence supramolecular morphology. The identification of hydrophobic collapse as the dominant driving force, with stereochemistry playing a minor role, could inform the design of future peptidomimetic nanomaterials. However, the importance is somewhat limited by the narrow scope of the study (only two diastereoisomers, one sequence).
  - **Interdisciplinary readership** The topic bridges organic chemistry, materials science, and computational chemistry. The manuscript is written in a way that is accessible to researchers in these fields, though some specialized terminology (e.g., β2,3-amino acids, aMD) may require background knowledge.
  - **Technical soundness** The synthetic chemistry and NMR analysis appear sound. The computational methods, however, are not described in sufficient detail to assess their validity, and the link between simulation and experiment is not quantitatively established. The lack of detailed SEM/DLS data weakens the experimental claims.
  - **Readability for nonspecialists** The manuscript is generally well-written and logically organized. The abstract and introduction provide sufficient context. However, the results section is dense and would benefit from clearer summaries of key findings at the end of each subsection.
- **Recommendation posture** Supportive if technical concerns are resolved. The core idea is interesting and the experimental work is largely sound, but the computational methodology needs to be fully described and the morphological claims need to be supported with quantitative data. The claim about stereochemistry independence requires a broader experimental matrix to be convincing.

## Risk / unsupported claims
- The claim that "the morphology of the assemblies is dictated by the hydrophobic collapse of the diaryl side chains" is supported by aMD simulations, but the simulations are not described in sufficient detail to be fully assessed.
- The claim that "the stereochemistry of the β2,3-residue governs the monomer conformation in a solvent-dependent fashion" is supported by NMR and DFT, but the solvent-dependent aspect is not systematically explored.
- The claim that "the nature of the N-terminal group... switches the system between spherical assemblies and crystalline solids" is based on a comparison of 3 versus 4, but the data for 4 are only briefly described and the crystallization tendency is not quantified.
- The statement that "the same stereochemical control operates for acyclic β2,3-residues" is not directly tested, as the authors do not compare with cyclic analogs under identical conditions.