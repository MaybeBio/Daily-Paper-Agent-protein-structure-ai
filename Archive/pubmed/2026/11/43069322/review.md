## Review setup
- **Input scope** Full manuscript text including abstract, background, methods, data record, technical validation, usage notes, and figure captions.
- **Assessment boundary** Scientific and technical evaluation of the dataset description, simulation methodology, validation approach, and claims of utility for permeability prediction. No assessment of editorial fit or publication policy.
- **Shared manuscript claim summary** The authors present CycPeptMPDB-4D, a dataset of 5,160 cyclic peptides with 50-ns explicit-solvent MD trajectories in water and hexane, designed to capture solvent-dependent conformational ensembles relevant to membrane permeability. They claim the ensembles reproduce experimental NMR data, show expected chameleon-like behavior, and provide descriptors suitable for training deep learning models.
- **Visible evidence base** Abstract, Background & Summary, Methods (peptide curation, MD simulation, descriptor calculation), Data Record, Technical Validation (NMR comparison, global structural behavior, backbone dihedral validation), Usage Notes, Figures 1-6, Table 1.
- **Missing materials affecting confidence** No actual data files or descriptor values were provided for independent verification. No code was provided for review. No statistical details of the NMR comparison beyond the stated RMSD threshold. No information on the distribution of peptide lengths or sequence diversity beyond the stated 6, 7, and 10-mer composition. No comparison of the curated 5,160-peptide subset against the full CycPeptMPDB to assess representativeness.

## Reviewer
- **Overall assessment** The manuscript describes a potentially valuable resource for the cyclic peptide permeability prediction community. The dataset addresses a genuine gap by providing explicit-solvent MD ensembles in two solvents for a large and chemically diverse peptide set. The validation against NMR data is appropriate in concept, and the observed solvent-dependent conformational changes are consistent with established chameleon behavior. However, several technical aspects require clarification or strengthening before the dataset's utility can be fully assessed. The choice of AMBER14SB for cyclic peptides containing unnatural residues is not justified, the NMR validation is limited to six peptides, and the claim that the dataset will "facilitate" improved deep learning predictions is plausible but not demonstrated. The manuscript is clearly written and the resource is well organized, but the technical validation needs additional depth.
- **Who would be interested in the results, and why** Computational chemists and medicinal chemists working on macrocyclic drug discovery, particularly those developing permeability prediction models. Researchers in the machine learning for molecular property prediction community would also find the dataset useful as a benchmark for 3D/4D-aware models. The resource could also interest experimentalists studying conformational behavior of cyclic peptides in membrane environments.
- **Major strengths** The dataset addresses a clear gap in available resources by providing explicit-solvent MD ensembles in both aqueous and membrane-mimicking environments for a large, chemically diverse peptide set. The inclusion of unnatural residues, N-methylation, and D-residues in two topologies enhances the practical relevance. The validation against experimental NMR data, while limited in scope, is a rigorous approach. The descriptor set is thoughtfully chosen and directly relevant to permeability mechanisms. The manuscript is well structured and the data organization is clear.
- **Major Concerns** 
- **Minor Comments** 
- **Technical failings that need to be addressed before the case is established** R1-M1 (force field justification), R1-M2 (NMR validation scope), R1-M3 (demonstration of utility for prediction).
- **Assessment against Nature-style criteria** Originality: The dataset is novel in combining large scale, explicit solvent, and dual-solvent sampling for cyclic peptides. Scientific importance: Potentially high for the macrocycle drug discovery field, but the impact depends on demonstrated utility. Interdisciplinary readership: The work bridges computational chemistry, structural biology, and machine learning, and is written accessibly for all three. Technical soundness: Generally sound but with gaps in force field justification and validation depth. Readability for nonspecialists: The manuscript is clearly written with appropriate context for each section.
- **Recommendation posture** Supportive if technical concerns are resolved.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The authors state that "Each peptide was simulated using the AMBER14SB force field" and that "The unnatural residues were parameterized using the antechamber module of AmberTools."
- **Evidence pointer** Methods, "MD simulation" subsection; location not provided
- **Concern** The AMBER14SB force field is a standard protein force field parameterized for natural amino acids. Its application to cyclic peptides containing unnatural residues, N-methylated backbones, and D-residues requires careful validation. The use of antechamber with GAFF-type parameters for unnatural residues introduces a mixed force field approach that may have inconsistent treatment of electrostatic and torsional terms. The authors do not provide any validation of the force field's ability to reproduce known conformational preferences of cyclic peptides beyond the six NMR-validated cases. Given that the entire dataset's value depends on the physical accuracy of the ensembles, this is a critical gap.
- **Why it matters** If the force field produces biased or inaccurate conformational ensembles, the dataset could mislead downstream model training and prediction efforts. The chameleon-like behavior claimed in the abstract depends on the force field correctly capturing solvent-dependent conformational preferences.
- **Resolution test** The authors should provide a systematic comparison of simulated ensembles against experimental data for a larger set of cyclic peptides, or at minimum demonstrate that the force field reproduces known conformational preferences for representative N-methylated and D-amino acid containing peptides. Alternatively, they could justify the choice of AMBER14SB with reference to published benchmarks on cyclic peptide simulations.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The authors state that "Technical validation demonstrates that the simulated ensembles are in high agreement with experimental NMR data, covering NMR conformers within an RMSD of 1.6 Å."
- **Evidence pointer** Technical Validation, "Validation on NMR experiments" subsection; Figures 2 and 3; location not provided
- **Concern** The NMR validation is performed on only six peptides from two publications. While the authors note the limited availability of NMR data, this small sample size raises questions about the generalizability of the validation. The six peptides may not represent the full chemical diversity of the 5,160-peptide dataset, particularly regarding unnatural residues, N-methylation patterns, and ring sizes. Additionally, the validation is performed in chloroform, not in the water and hexane solvents used for the main dataset, which limits the direct relevance of the validation to the actual dataset conditions.
- **Why it matters** The claim of "high agreement" with NMR data is the primary evidence for the physical accuracy of the ensembles. If this validation is not representative of the full dataset, the overall quality of the resource is uncertain.
- **Resolution test** The authors should either expand the NMR validation set, provide a clear argument for why the six peptides are representative, or acknowledge the limitation more prominently and provide additional validation approaches such as comparison with known permeability trends or computational free energy calculations.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Scientific importance
- **Claim pointer** The authors state that "This resource is designed to facilitate the development of deep learning models that incorporate 3D or 4D (trajectory- or ensemble-based) information to improve the prediction of cyclic peptide membrane permeability."
- **Evidence pointer** Abstract; Background & Summary; location not provided
- **Concern** The manuscript does not demonstrate that the dataset actually improves permeability prediction. While the authors describe the dataset's features and validate its physical plausibility, they do not provide any baseline prediction results or comparisons showing that models trained on this dataset outperform those trained on existing 2D or 3D resources. The claim of utility is therefore aspirational rather than demonstrated.
- **Why it matters** The scientific importance of the dataset depends on its ability to enable better predictions. Without a demonstration of this capability, the resource's value proposition is weakened.
- **Resolution test** The authors should include a proof-of-concept experiment showing that a model trained on the 4D descriptors or ensembles achieves better permeability prediction accuracy than a baseline model using 2D descriptors or static 3D structures. This could be a simple benchmark on a held-out test set.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Simulation protocol
- **Evidence pointer** Methods, "MD simulation" subsection; location not provided
- **Issue** The simulation protocol uses a 45 × 45 × 45 Å box for all peptides regardless of size. For larger 10-mer peptides, this box may be too small to avoid periodic boundary artifacts, particularly for extended conformations.
- **Required correction** The authors should either justify the fixed box size or describe how the box size was chosen relative to peptide dimensions. If needed, they should note any checks performed to ensure the box size is adequate for all peptide lengths.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Data availability
- **Evidence pointer** Data Record; location not provided
- **Issue** The manuscript states that trajectories are provided in PDB format with 100 frames per trajectory. However, PDB format is not ideal for trajectories as it lacks velocity and periodic box information, and the file sizes may be large. The choice of format may limit usability.
- **Required correction** The authors should consider providing trajectories in a more standard format such as XTC or DCD, or at minimum provide the PDB files alongside a clear description of the frame ordering and any periodic box information needed for analysis.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Descriptor definitions
- **Evidence pointer** Table 1; location not provided
- **Issue** The descriptor "Desolvation free energy" is listed as being computed with MMPBSA.py, but the exact protocol (e.g., which solvent model, ionic strength, or dielectric constant) is not specified. This makes it difficult for users to reproduce or interpret the values.
- **Required correction** The authors should provide the full MMPBSA.py command or a detailed description of the parameters used for the desolvation free energy calculation.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Dataset coverage
- **Evidence pointer** Methods, "Peptide curation" subsection; location not provided
- **Issue** The authors state that some peptides were excluded due to difficulties in parameterizing unnatural residues, and the list is provided in a CSV file. However, the manuscript does not describe the criteria for "difficult to parameterize" or how many peptides were excluded.
- **Required correction** The authors should provide a brief summary of the exclusion criteria and the number of excluded peptides in the main text, with the full list in the supplementary material.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Simulation length
- **Evidence pointer** Methods, "MD simulation" subsection; location not provided
- **Issue** The production run is 50 ns per peptide, with 100 frames extracted from the last 30 ns. For large, flexible macrocycles, 50 ns may not be sufficient to achieve converged conformational ensembles, particularly in water where conformational transitions can be slow.
- **Required correction** The authors should either provide evidence of convergence (e.g., block averaging or comparison of independent runs) or acknowledge this limitation and discuss its potential impact on the dataset's utility.

## Risk / unsupported claims
- The claim that the dataset "facilitate[s] the development of deep learning models... to improve the prediction of cyclic peptide membrane permeability" is not supported by any demonstration of improved prediction performance.
- The claim of "high agreement" with NMR data is based on only six peptides and may not be representative of the full dataset.
- The assertion that the force field produces "physically plausible peptide backbone trajectories" is supported only by the limited NMR validation and the ω dihedral comparison, which is a narrow metric.
- The statement that hexane "effectively mimics lipid tail interactions" is referenced to prior work but not validated in this manuscript.
- The generalizability of the chameleon-like behavior observation to the full dataset is inferred from aggregate trends in Figures 4 and 5, but no statistical significance testing is reported.