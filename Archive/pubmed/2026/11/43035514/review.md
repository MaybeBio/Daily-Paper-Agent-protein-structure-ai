## Review setup
- **Input scope** Full manuscript text including abstract, introduction, results, discussion, methods, and figure legends
- **Assessment boundary** Scientific content, technical soundness, structural evidence, and claims as presented in the provided manuscript text
- **Shared manuscript claim summary** The authors report cryo-ET and subtomogram averaging structures of the HIV-1 CA lattice in complex with the MxB N-terminal fragment (MxB1-35), identifying a stable α-helix spanning residues 10–20 that engages the CA trimer interface. They combine these structures with EM-guided all-atom MD simulations to propose residue-specific electrostatic interactions, and they suggest that capsid curvature is a critical determinant of MxB engagement.
- **Visible evidence base** Figures 1–4, Supplementary Figures S1–S9, Supplementary Tables S1–S4, Methods section
- **Missing materials affecting confidence** The manuscript text does not include the actual cryo-ET density maps, FSC curves, or validation statistics beyond what is mentioned in the text. The supplementary figures are referenced but not provided in the submitted material. The authors state that the STA density does not resolve side chains, which limits direct validation of the proposed interactions. The mutant validation experiments were uninformative due to assembly defects, leaving the proposed binding interface without experimental validation.

## Reviewer

- **Overall assessment** This manuscript addresses an important and timely question in HIV-1 biology: the structural basis of MxB-mediated capsid recognition. The combination of cryo-ET/STA with MD simulations is appropriate and the authors are to be commended for tackling a challenging system. However, the central claim that MxB residues 10–20 adopt a stable α-helix at the CA trimer interface rests on a 5.3 Å resolution density map that cannot resolve side chains, and the MD simulations are built from a model that was computationally generated and fitted into this low-resolution density. The proposed residue-specific interactions are therefore not directly validated by the experimental data. The failure of the mutant validation experiments to provide interpretable results further weakens the case. While the work is potentially interesting, the evidence as presented does not fully establish the mechanistic claims made in the title and abstract.

- **Who would be interested in the results, and why** Structural biologists studying virus–host interactions, particularly those focused on HIV-1 capsid biology and restriction factors. The work is also relevant to researchers studying arginine-rich motif-mediated protein–protein interactions and to those interested in the application of cryo-ET/STA to challenging macromolecular assemblies. The proposed "flexible tethering" model for MxB dimer engagement of the capsid lattice may be of interest to the broader retrovirus field.

- **Major strengths** The study addresses a long-standing question in the field with a technically challenging approach. The use of cryo-ET/STA on tubular assemblies is appropriate and the authors have made efforts to combine experimental density with computational modelling. The observation that MxB binding sites occur in pairs with defined distances is interesting and potentially significant. The comparison between curved and flat lattice simulations is a thoughtful approach to understanding the role of capsid geometry.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence strength
- **Claim pointer** The title states that "MxB N-terminus adopts a stable alpha-helix to engage the HIV-1 capsid trimer interface," and the abstract claims that "residues 10-20 of the MxB N-terminus adopt an α-helical conformation that stabilizes binding at the CA trimer interface."
- **Evidence pointer** Figure 2, Figure 3, Supplementary Figure S2, Methods section
- **Concern** The central structural claim is based on a 5.3 Å resolution cryo-ET/STA map (Class 1). At this resolution, secondary structure elements can sometimes be discerned, but side-chain positions cannot be assigned with confidence. The authors acknowledge this limitation in the text ("the STA density does not provide sufficient resolution to directly resolve residue side chains or unambiguously identify MxB-CA residue interactions"). The α-helix assignment for residues 10–20 is therefore inferred from the MD simulations, which were seeded from a RosettaCM model built into this low-resolution density. This creates a circularity problem: the density-guided modelling assumes the α-helix, and the MD simulations then "confirm" its stability.
- **Why it matters** The title and abstract make a definitive claim about the α-helical conformation of MxB residues 10–20. If this claim is not directly supported by the experimental density, the central message of the paper is overstated. The distinction between "the density is consistent with an α-helix" and "the MxB N-terminus adopts a stable α-helix" is critical for the paper's scientific integrity.
- **Resolution test** The authors should provide a more detailed analysis of the density at the MxB binding site, including a local resolution map and a clear visual comparison of the density with the α-helical model versus alternative conformations. If possible, higher-resolution data (e.g., from focused refinement or alternative sample preparation) should be presented. At minimum, the language in the title and abstract should be tempered to reflect the resolution limitations.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Experimental validation
- **Claim pointer** The abstract states that the study "identifies residue-specific interactions between MxB and the CA trimer interfaces," and the Discussion claims that "the conserved RRR motif forming key salt bridges with acidic residues lining this interface."
- **Evidence pointer** Figure 3, Supplementary Figure S7, Methods section
- **Concern** The proposed residue-specific interactions (e.g., R11–13 with E213, K3 with E98, K6 with E76/E79) are derived entirely from MD simulations. The authors attempted to validate these interactions through mutagenesis, but the mutants disrupted CA-NC tube assembly, making the binding assays uninformative. The authors state that "it is currently unfeasible to decouple their assembly role from MxB binding." This means there is no experimental validation of the proposed interaction interface.
- **Why it matters** The field has seen multiple instances where computationally predicted protein–protein interfaces were not confirmed by higher-resolution structures or functional studies. Without experimental validation, the specific interactions proposed here remain speculative. The paper's contribution to understanding MxB-mediated restriction is substantially weakened if the proposed interface cannot be tested.
- **Resolution test** The authors should either (a) identify mutations that do not disrupt CA assembly but do affect MxB binding, (b) use an alternative experimental approach (e.g., cross-linking mass spectrometry, NMR, or higher-resolution cryo-EM) to validate the interface, or (c) clearly present the proposed interactions as a model requiring future validation, with appropriate caveats in the title and abstract.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Functional relevance
- **Claim pointer** The Discussion states that "such crosslinking of the capsid lattice is likely to contribute to MxB's potent restriction activity by modulating capsid stability and potentially perturbing uncoating dynamics."
- **Evidence pointer** Figure 2, Discussion section
- **Concern** The observation that MxB binding sites occur in pairs with distances of 5.5 nm and 9.5 nm is interesting, but the functional significance of this bivalent binding is not tested. The authors speculate that this crosslinking contributes to restriction activity, but no experiments are presented to support this claim. The relationship between the proposed binding mode and the known antiviral activity of MxB remains correlative.
- **Why it matters** The paper would be substantially strengthened by functional experiments linking the proposed binding geometry to restriction activity. Without such experiments, the relevance of the structural observations to MxB's biological function is unclear.
- **Resolution test** The authors should perform experiments that test whether the bivalent binding mode is required for restriction activity, for example by engineering MxB variants with altered spacing between the two N-terminal binding domains or by testing whether mutations that disrupt the 5.5 nm or 9.5 nm spacing affect antiviral activity.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Model validation
- **Claim pointer** The Methods describe a RosettaCM density-guided modelling procedure that generated 2,500 independent models with backbone RMSDs ranging from 7.4 to 49.8 Å relative to the initial AlphaFold2 template.
- **Evidence pointer** Methods section, Supplementary Figure S6
- **Concern** The large spread in backbone RMSDs (7.4–49.8 Å) in the RosettaCM ensemble suggests that the density-guided modelling did not converge to a unique solution. The authors selected the model with the highest FSC and lowest Rosetta energy, but it is unclear how robust this selection is. The MD simulations were then started from this single model, and the results may be highly dependent on the initial conformation chosen.
- **Why it matters** If the modelling procedure produces a wide range of possible conformations, the specific interactions identified in the MD simulations may not be representative of the true binding mode. The paper does not provide an analysis of how the MD results depend on the starting model.
- **Resolution test** The authors should run MD simulations starting from multiple RosettaCM models (e.g., the top 5–10 by FSC/energy) and show that the key interactions are conserved across simulations. Alternatively, they should provide a cluster analysis of the RosettaCM ensemble to demonstrate that the selected model is representative of a dominant conformational family.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Figure 2c
- **Evidence pointer** Figure 2c
- **Issue** The comparison of CA trimer interfaces in the absence and presence of MxB1-35 shows a pronounced displacement of CACTD helices with an RMSD of 4.95 Å. It is unclear whether this displacement is a result of MxB binding or an artifact of the limited resolution of the MxB-bound map.
- **Required correction** The authors should clarify whether this displacement is observed consistently across all trimer interfaces in the MxB-bound sample, and whether the displacement is statistically significant given the resolution of the maps.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Methods section, "MxB1-35 modelling"
- **Evidence pointer** Methods section
- **Issue** The description of the RosettaCM modelling procedure is dense and lacks some details that would be needed for reproducibility, such as the specific scoring function weights used in each stage and the criteria for selecting the final model.
- **Required correction** The authors should provide a more detailed description of the modelling parameters, possibly in a supplementary methods section, to allow others to reproduce the procedure.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Interpretation
- **Affected element** Figure 4b–f
- **Evidence pointer** Figure 4b–f
- **Issue** The proposed full-length MxB dimer binding configurations are purely illustrative and are not directly supported by experimental data. The models are built using MODELLER and are speculative.
- **Required correction** The authors should clearly label these as speculative models and avoid giving them the same weight as the experimentally derived structures.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Consistency
- **Affected element** Abstract and Discussion
- **Evidence pointer** Abstract, Discussion
- **Issue** The abstract states that the study "identifies residue-specific interactions," while the Discussion more cautiously states that the authors "propose" these interactions. This inconsistency in language could mislead readers about the level of evidence.
- **Required correction** The authors should use consistent language throughout the manuscript, with the abstract reflecting the same level of certainty as the Discussion.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Technical detail
- **Affected element** Methods section, "CryoET data collection"
- **Evidence pointer** Methods section
- **Issue** The defocus range for the cryo-ET data is reported as –2.0 to –5.5 µm, which is quite broad. It is unclear how this range affected the resolution of the final maps.
- **Required correction** The authors should report the distribution of defocus values used in the final reconstructions and discuss any potential impact on resolution.

## Risk / unsupported claims
- The claim that MxB residues 10–20 "adopt a stable α-helix" is not directly supported by the experimental density at 5.3 Å resolution; this is inferred from MD simulations seeded from a computationally generated model.
- The proposed residue-specific interactions (R11–13 with E213, K3 with E98, K6 with E76/E79, etc.) are not experimentally validated; the mutant experiments were uninformative due to assembly defects.
- The claim that capsid curvature is a "critical determinant" of MxB engagement is based on a comparison between two different simulation systems and is not experimentally tested.
- The functional significance of the observed bivalent binding mode (5.5 nm and 9.5 nm distances) is speculative and not supported by functional experiments.
- The full-length MxB dimer binding configurations shown in Figure 4b–f are purely illustrative models with no direct experimental support.
- The statement that the CA-NC tubular assembly system "avoids the use of high salt... or high concentrations of IP6" is presented as an advantage, but the authors do not demonstrate that this system more faithfully recapitulates the native capsid environment than previously used systems.