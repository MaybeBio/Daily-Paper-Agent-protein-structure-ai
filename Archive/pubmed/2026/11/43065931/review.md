## Review setup
- **Input scope** Full manuscript text including abstract, introduction, results, discussion, conclusion, and methods
- **Assessment boundary** Computational structural biology study using AlphaFold3 prediction, molecular dynamics simulations, and bioinformatics analyses; no experimental validation
- **Shared manuscript claim summary** The authors present the first structural and dynamic characterization of Mycobacterium tuberculosis IspQ (Rv0338c), showing it adopts an EtfD-like fold with a conserved electron-transfer network comprising four iron-sulfur clusters, heme b, and a menaquinone-binding pocket. They claim that native mycobacterial membrane composition stabilizes the protein and its cofactor-coordinating residues, maintaining the catalytic pocket in a geometry closest to the experimental cofactor-loaded structure, and identify lipid-binding hotspots as candidate drug targets.
- **Visible evidence base** AlphaFold3 structure predictions, TM-score and RMSD comparisons, sequence alignments, ConSurf conservation analysis, Folddisco structural homolog searches, three 500 ns MD replicates per membrane system (nine total), RMSD/RMSF analyses, pocket geometry measurements, PyLipID lipid interaction analyses, DSSP secondary structure analysis, DCCM correlation analysis
- **Missing materials affecting confidence** Supplementary figures and tables referenced but not provided (Figures S1-S8, Tables S1-S3); no experimental structural data for IspQ; no cofactor parametrization in simulations; no raw trajectory data or validation metrics for MD simulations

## Reviewer

- **Overall assessment** This manuscript presents a purely computational characterization of IspQ, a potential antitubercular drug target. The work is technically competent in its use of modern structural bioinformatics tools and MD simulations, and the central observation that membrane composition modulates protein dynamics is plausible. However, the study is fundamentally limited by its reliance on a predicted structure with mapped cofactors rather than an experimentally determined holo-structure. The key claims about membrane-dependent stabilization and the functional relevance of the identified lipid interfaces cannot be fully evaluated without experimental validation or at minimum cofactor-inclusive simulations. The manuscript would benefit from clearer presentation of the significance of the findings relative to existing knowledge and from tempering of claims that exceed what the computational evidence can support.

- **Who would be interested in the results, and why** Researchers working on Mycobacterium tuberculosis metabolism and persistence, particularly those interested in respiratory electron transport and lipid catabolism as therapeutic targets. The work may also interest computational biologists studying membrane protein dynamics and lipid-protein interactions, as well as medicinal chemists seeking structural templates for antitubercular drug design. The identification of conserved, membrane-stabilized pockets could inform future drug discovery efforts, though experimental validation would be needed before such efforts could proceed with confidence.

- **Major strengths**
  1. The study addresses a clinically relevant and understudied target, IspQ, which is genetically and chemically validated as essential for Mtb persistence
  2. The computational workflow is modern and well-integrated, combining AlphaFold3 prediction, cofactor mapping, evolutionary analysis, and multi-replicate MD simulations across three membrane environments
  3. The comparison of three membrane systems of increasing complexity is a thoughtful design that allows isolation of composition-specific effects
  4. The authors appropriately acknowledge limitations, including the absence of cofactors in simulations and the modest statistical basis of three replicates
  5. The identification of specific lipid-binding interfaces and their potential as drug targets provides a concrete, actionable hypothesis

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency for central claim
- **Claim pointer** The manuscript claims that "the native mycobacterial membrane produces the lowest global conformational deviation, reduces the flexibility of cofactor-coordinating residues by 24% relative to a simple bilayer, and maintains the catalytic menaquinone-binding heme pocket in a geometry closest to that of the cofactor-loaded experimental structure."
- **Evidence pointer** Results sections on global dynamics, electron-transfer residue flexibility, and MQ-heme pocket geometry; Figures referenced but not provided in the submitted material
- **Concern** The central claim of membrane-dependent stabilization rests entirely on MD simulations performed on the apo form of IspQ, with all cofactors removed. The authors acknowledge this limitation but do not adequately address how the absence of cofactors might differentially affect the three membrane systems. If cofactor binding stabilizes the protein in a manner that is itself membrane-dependent, the observed differences between membranes could be artifacts of the apo state. The claim that the native membrane "maintains" the pocket in a near-native geometry is particularly problematic, as the reference geometry comes from a different protein (EtfD) with cofactors bound, while the simulations lack those cofactors entirely. The comparison is therefore between an apo simulated state and a holo experimental reference, which conflates the effects of cofactor absence with membrane composition. Without cofactor-inclusive simulations or experimental validation, the central claim that the native membrane specifically stabilizes the electron-transfer machinery cannot be considered established.

- **Why it matters** The title and abstract present membrane-dependent stabilization of the electron-transfer cofactor network as the primary finding. If this claim is not robust to the apo-state limitation, the core message of the paper is undermined. The drug-target implications also depend on the identified lipid interfaces being functionally relevant in the holo state, which cannot be assessed from the present data.

- **Resolution test** The authors should either (a) perform additional simulations with cofactors included, using reasonable parameters for the iron-sulfur clusters and heme, to test whether the membrane-dependent stabilization persists in the holo state, or (b) substantially temper the claims to describe stabilization of the apo scaffold only, explicitly stating that the relevance to the cofactor-loaded state is unknown. Experimental validation, such as hydrogen-deuterium exchange or limited proteolysis in different membrane environments, would provide the strongest support but may be beyond the scope of a computational study.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Validation of predicted structure
- **Claim pointer** The manuscript states that "IspQ adopts an EtfD-like fold containing four iron-sulfur clusters, a heme b, and a menaquinone-binding pocket, mapped from the experimental EtfD structure, with all 25 coordinating residues corresponding one-to-one with their experimentally assigned counterparts."
- **Evidence pointer** Results section on structural mapping; Table S1 referenced but not provided
- **Concern** The entire structural analysis rests on the AlphaFold3-predicted model of IspQ, with cofactors transferred from the experimental EtfD structure by superposition. While the high sequence identity (74.6%) and TM score (0.958) provide reasonable confidence in the overall fold, the specific placement of cofactors and the assignment of coordinating residues are inferences, not observations. The claim of "one-to-one correspondence" of all 25 residues is presented as a validation, but it is essentially a restatement of the sequence alignment used to map the cofactors in the first place. This circularity is not acknowledged. Furthermore, AlphaFold3 predictions for membrane proteins can be unreliable in the transmembrane regions, and the authors do not report any validation of the predicted structure beyond the global similarity metrics. The absence of any experimental data for IspQ means that the cofactor arrangement, particularly the unusual linear [3Fe-4S] cluster, remains speculative.

- **Why it matters** The electron-transfer pathway reconstruction and all downstream analyses depend on the accuracy of the cofactor placement. If the predicted coordination is incorrect, the identification of functionally important residues and the interpretation of their dynamics would be compromised. The drug-target implications also depend on the structural model being reliable.

- **Resolution test** The authors should provide a more critical assessment of the confidence in the cofactor placement, including per-residue pLDDT scores for the coordinating residues, the local structural environment around each cofactor, and a discussion of the limitations of cofactor transfer by superposition. Ideally, they would validate the model using additional approaches, such as coevolution analysis or comparison with homologous structures from other organisms. If such validation is not possible, the claims should be framed as predictions requiring experimental confirmation.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Statistical robustness of MD comparisons
- **Claim pointer** The manuscript reports differences in RMSD, RMSF, and pocket geometry between membrane systems, with statements such as "the native mycobacterial membrane produces the lowest global conformational deviation" and "reduces the flexibility of cofactor-coordinating residues by 24%."
- **Evidence pointer** Results sections on global dynamics and electron-transfer residue flexibility; Figures referenced but not provided
- **Concern** The comparisons between membrane systems are based on three independent replicates per system. While this is better than single trajectories, three replicates provide limited statistical power, particularly for detecting modest differences in conformational properties. The authors report means and standard deviations but do not appear to have performed any formal statistical testing (e.g., bootstrapping, permutation tests, or block averaging) to assess whether the observed differences are significant relative to within-system variability. The 24% reduction in flexibility is presented as a key quantitative result, but its uncertainty is not characterized. Additionally, the use of different thermostat and barostat algorithms for the Mtb-specific system (Nosé-Hoover/Parrinello-Rahman for simple and complex, velocity-rescale/C-rescale for Mtb-specific) introduces a potential confound, as the authors acknowledge but do not fully address. If the coupling schemes differ in their dynamical properties, the observed differences in flexibility could be partially attributable to the simulation setup rather than the membrane composition.

- **Why it matters** The quantitative claims about membrane-dependent stabilization are a central part of the paper's contribution. If the differences between systems are within the range of statistical uncertainty, the conclusions would not be supported. The use of different coupling algorithms for the key comparison system further complicates interpretation.

- **Resolution test** The authors should perform formal statistical comparisons between systems, such as bootstrap resampling of replicate means or permutation tests, and report confidence intervals for the key metrics. They should also either use identical coupling schemes across all systems or provide a more thorough analysis demonstrating that the choice of thermostat/barostat does not affect the reported differences. If the statistical power is insufficient, this should be acknowledged and the claims tempered accordingly.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Functional significance of lipid interactions
- **Claim pointer** The manuscript claims that "native lipids form persistent interactions with IspQ, defining conserved protein-lipid interfaces" and identifies "these interfaces as candidate sites for structure-guided antitubercular drug discovery."
- **Evidence pointer** Results section on lipid interaction profiles; PyLipID analyses referenced but not provided in detail
- **Concern** The identification of lipid binding sites and the proposal that they represent drug targets is an interesting hypothesis, but the functional significance of these interactions is not demonstrated. The manuscript does not show how the identified lipid interfaces relate to the electron-transfer function, whether they are conserved across mycobacterial species, or whether they are accessible to drug-like molecules. The claim that these are "candidate sites" for drug discovery is speculative without any analysis of druggability, such as pocket size, hydrophobicity, or comparison with known drug binding sites. Furthermore, the simulations were performed on the apo protein, and lipid interactions in the absence of cofactors may not reflect the native state.

- **Why it matters** The drug discovery implications are a major motivation for the study. If the identified lipid interfaces are not functionally relevant or druggable, the translational significance of the work is substantially reduced. The authors should provide a more rigorous assessment of the potential of these sites as drug targets.

- **Resolution test** The authors should provide additional analysis supporting the functional and translational relevance of the identified lipid interfaces, such as conservation analysis across pathogenic mycobacteria, comparison with known drug binding sites on other respiratory proteins, or assessment of pocket druggability using established computational tools. They should also discuss how the apo-state simulations might affect the identification of lipid binding sites.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of methods
- **Affected element** MD simulation protocols
- **Evidence pointer** Methods section on MD simulations
- **Issue** The manuscript states that different thermostat and barostat algorithms were used for the Mtb-specific system compared to the simple and complex systems, but the rationale for this difference is not explained. The authors state that "all remaining production parameters... were identical across the three systems" but the coupling scheme is a fundamental aspect of the simulation ensemble.
- **Required correction** Provide a clear justification for the use of different coupling algorithms, or use identical algorithms across all systems. If the difference was due to technical constraints, this should be stated explicitly.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Presentation of results
- **Affected element** Quantitative comparisons
- **Evidence pointer** Results sections throughout
- **Issue** The manuscript reports means and standard deviations for various metrics but does not provide confidence intervals or effect sizes. For a study with only three replicates per condition, the uncertainty in the estimates is substantial and should be more clearly communicated.
- **Required correction** Include confidence intervals or other measures of uncertainty for the key quantitative claims, and consider reporting effect sizes to help readers assess the magnitude of the observed differences.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Interpretation of conservation analysis
- **Affected element** ConSurf and Folddisco analyses
- **Evidence pointer** Results section on evolutionary conservation
- **Issue** The manuscript states that conserved residues are "a hallmark of catalytically essential sites" and that this "indicates that the electron-transfer machinery of IspQ is under strong purifying selection." While this interpretation is reasonable, the analysis does not distinguish between conservation due to structural stability versus catalytic function. Many conserved residues in membrane proteins are conserved for structural reasons.
- **Required correction** Acknowledge the limitation that sequence conservation alone cannot distinguish between structural and functional constraints, and consider whether the conserved residues cluster specifically around the cofactor binding sites versus the protein core.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Completeness of supplementary material
- **Affected element** Figures S1-S8 and Tables S1-S3
- **Evidence pointer** Referenced throughout the manuscript
- **Issue** The supplementary figures and tables are referenced extensively but were not provided for review. This makes it impossible to evaluate key aspects of the analysis, including the per-residue confidence scores, the full sequence alignment, the MD convergence metrics, and the detailed PyLipID results.
- **Required correction** Ensure that all supplementary materials are provided in the final submission and are of sufficient quality to support the claims made in the main text.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Language precision
- **Affected element** Abstract and conclusions
- **Evidence pointer** Abstract, "The present study tests the hypothesis..."
- **Issue** The abstract states that the findings "establish a structural and dynamic framework for IspQ" and "identify these interfaces as candidate sites for structure-guided antitubercular drug discovery." The word "establish" is too strong for a purely computational study with no experimental validation. Similarly, "candidate sites" implies a level of confidence that is not supported by the evidence.
- **Required correction** Use more measured language, such as "propose a structural and dynamic framework" and "suggest these interfaces as potential sites for further investigation in drug discovery efforts."

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Discussion of related work
- **Affected element** Introduction and Discussion
- **Evidence pointer** Introduction, Discussion
- **Issue** The manuscript cites the experimental EtfD structure (PDB 9OJN) and the DBPI inhibitor studies but does not discuss in detail how the present computational findings extend or challenge the experimental observations. For example, the authors mention that Courbon and colleagues observed loss of heme density in some cryo-EM particles, but do not explore the implications of this for their own model.
- **Required correction** Expand the Discussion to more thoroughly contextualize the computational findings relative to the experimental literature, including a more detailed comparison of the predicted IspQ structure with the experimental EtfD structure and a discussion of how the membrane-dependent stabilization hypothesis relates to the observed conformational heterogeneity in the cryo-EM data.

- **Technical failings that need to be addressed before the case is established**
  1. The apo-state simulations cannot support claims about stabilization of the cofactor-loaded electron-transfer network. Simulations with cofactors included, or explicit acknowledgment that the findings apply only to the apo scaffold, are required.
  2. The statistical basis for comparing membrane systems is weak (three replicates, no formal testing). Additional replicates or appropriate statistical analysis are needed.
  3. The use of different thermostat/barostat algorithms for the key comparison system introduces a potential confound that must be addressed.
  4. The circularity in the cofactor mapping validation (using the same alignment to map and validate) should be acknowledged and addressed.
  5. The manuscript claims drug-target relevance without any druggability assessment of the identified lipid interfaces.

- **Assessment against Nature-style criteria**
  - **Originality**: Moderate. The application of modern computational methods to a specific Mtb protein is not conceptually novel, though the focus on membrane-dependent stabilization of a respiratory protein in a native-like mycobacterial membrane is a relatively fresh angle. The work does not introduce new methods or concepts.
  - **Scientific importance**: Moderate. IspQ is a validated drug target, and understanding its structure and dynamics could inform drug discovery. However, the purely computational nature of the study limits its immediate impact, and the findings are largely confirmatory of what would be expected from the high sequence similarity to EtfD.
  - **Interdisciplinary readership**: Limited. The study is primarily of interest to computational structural biologists and Mtb researchers. The findings are unlikely to attract attention from a broader scientific audience without experimental validation.
  - **Technical soundness**: The computational methods are generally appropriate and well-executed, but the apo-state limitation, the statistical weakness of the comparisons, and the confound in coupling algorithms are significant technical concerns that need to be addressed.
  - **Readability for nonspecialists**: The manuscript is clearly written and the logic is easy to follow. However, the significance of the findings for a general audience is not well articulated, and the abstract overstates the strength of the conclusions.

- **Recommendation posture** Currently not established from the provided evidence. The manuscript presents a competent computational analysis, but the central claim of membrane-dependent stabilization of the electron-transfer network is not adequately supported by the apo-state simulations, and the statistical basis for the key comparisons is weak. The work could become publishable in a specialized computational biology or biophysics journal after substantial revision, including additional simulations with cofactors, more rigorous statistical analysis, and tempering of the claims. However, the study does not meet the bar for a high-impact general journal such as Nature, given the lack of experimental validation and the incremental nature of the computational findings.

## Risk / unsupported claims
- The claim that the native mycobacterial membrane "maintains" the catalytic pocket in a geometry closest to the cofactor-loaded experimental structure is not supported, as the simulations lack cofactors and the comparison conflates cofactor absence with membrane composition effects.
- The claim that the identified lipid interfaces are "candidate sites for structure-guided antitubercular drug discovery" is speculative without any druggability assessment or demonstration of functional relevance.
- The claim that the 25 coordinating residues "correspond one-to-one with their experimentally assigned counterparts" is presented as validation but is circular, as the mapping was used to assign the cofactors in the first place.
- The statement that the findings "establish a structural and dynamic framework for IspQ" overstates the strength of purely computational evidence without experimental confirmation.
- The claim that the native membrane "reduces the flexibility of cofactor-coordinating residues by 24%" lacks statistical characterization and may be confounded by the use of different coupling algorithms for the Mtb-specific system.
- The biological significance of the observed differences in lipid diffusion and protein dynamics between membrane systems is asserted but not demonstrated, as no functional assays or activity measurements are presented.