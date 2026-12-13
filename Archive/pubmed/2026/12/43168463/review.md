## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no full text, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors extend the AlphaFold3-style model Boltz1 to predict and design cyclic peptides containing non-canonical amino acids (ncAAs) by modifying positional offset encoding. They report improved structural prediction accuracy on a benchmark of 17 ncAA-containing cyclic peptides and improved binder design performance against Evobind2 in 4 of 6 test cases, with molecular dynamics simulations suggesting structural stability of MDM2-targeting designs.
- **Visible evidence base** Abstract text only; benchmark metrics (mean Calpha-RMSD 2.132 A, best in 9 of 17 cases), comparison against Boltz1 and Evobind2, and MD simulation outcomes are referenced but no underlying data are visible
- **Missing materials affecting confidence** Full manuscript, methods description, benchmark composition and selection criteria, statistical details, MD simulation parameters and analysis, comparison protocols, and all figures and tables

## Reviewer
- **Overall assessment** The abstract presents a plausible and potentially useful extension of an existing deep learning framework to a challenging and therapeutically relevant problem. The reported improvements over Boltz1 on ncAA-containing cyclic peptides are encouraging, and the integration with ProteinMPNN for design is a sensible direction. However, the evidence base available for this review is limited to the abstract, which prevents verification of benchmark rigor, statistical significance, and methodological soundness. The claims are broadly consistent with the reported metrics, but several important details are unverifiable from the supplied material.
- **Who would be interested in the results, and why** Researchers in computational structural biology, peptide therapeutics, and machine learning for protein design would be interested. The work addresses a specific gap in modeling cyclic peptides with non-canonical amino acids, which is directly relevant to therapeutic peptide development. The design pipeline and benchmark comparisons would also interest those working on binder design and structure-guided peptide optimization.
- **Major strengths** The problem is well-motivated and practically important. The proposed modification to positional offset encoding is described as simple and effective, which is appealing for reproducibility. The inclusion of both prediction and design capabilities, along with MD validation, suggests a comprehensive approach. The reported improvements over Boltz1 and Evobind2, if robust, would represent a meaningful advance.
- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3  
  - R1-M4
- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3
- **Assessment against Nature-style criteria** Originality is moderate; the work extends an existing framework rather than introducing a fundamentally new approach, but the application to ncAA-containing cyclic peptides is a specific and underexplored niche. Scientific importance is potentially high for peptide therapeutics, though the scope of validation is limited. Interdisciplinary readership is plausible, spanning computational biology, chemistry, and drug discovery. Technical soundness cannot be fully assessed from the abstract alone, but the described method is conceptually reasonable. Readability for nonspecialists is adequate, though some domain knowledge is assumed. Overall, the work is promising but the evidence provided is insufficient to fully establish the claims.
- **Recommendation posture** Supportive if technical concerns are resolved, particularly regarding benchmark rigor, statistical significance, and methodological details. Currently not fully established from the provided evidence.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Benchmark validity  
- **Claim pointer** "On a benchmark of 17 ncAA-containing cyclic peptides, CyclicBoltz1 achieved the lowest mean Calpha-RMSD of 2.132 A and the best Calpha-RMSD in 9 of 17 cases"  
- **Evidence pointer** Abstract, Results section; benchmark details not provided  
- **Concern** The benchmark of 17 cyclic peptides is described without any information on how these peptides were selected, their diversity, sequence length range, number and type of ncAAs, or whether they represent a challenging and unbiased test set. The comparison against Boltz1 is reported as mean and per-case best counts, but no statistical significance testing, confidence intervals, or per-case distributions are provided.  
- **Why it matters** Without a clearly defined and justified benchmark, the reported improvements may reflect favorable selection or limited generalizability. Statistical significance is essential to determine whether the observed differences are meaningful or within noise, especially given the small sample size of 17.  
- **Resolution test** Provide a detailed description of benchmark construction, including selection criteria, peptide diversity metrics, and ncAA composition. Report per-case RMSD values, paired statistical tests (e.g., Wilcoxon signed-rank test), and effect sizes. If possible, include an independent or held-out test set to demonstrate generalizability.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Methodological detail  
- **Claim pointer** "We modify the positional offset encoding, using a simple yet effective extension of the cyclic offset encoding based on AlphaFold3's tokenization scheme"  
- **Evidence pointer** Abstract, Methods section; implementation details not provided  
- **Concern** The abstract states that the positional offset encoding is modified but does not describe how the modification handles cyclic topology in combination with ncAA tokens. It is unclear whether the encoding accounts for the cyclic nature of the peptide backbone, the variable side-chain chemistries of ncAAs, or potential interactions between cyclic closure and modified residues.  
- **Why it matters** The core methodological contribution is the encoding modification. Without a clear description, the approach cannot be reproduced or evaluated for correctness. The interaction between cyclic offset encoding and ncAA tokenization is a critical technical detail that determines whether the method is sound.  
- **Resolution test** Provide a formal description of the modified encoding, including pseudocode or equations, and explain how cyclic closure is represented in the tokenization scheme. Include ablation studies or comparisons to alternative encoding strategies to demonstrate that the proposed modification is necessary and sufficient.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Design validation  
- **Claim pointer** "In benchmarking against Evobind2, our method achieves lower ligand RMSD in 4 out of 6 test cases"  
- **Evidence pointer** Abstract, Results section; design benchmark details not provided  
- **Concern** The design pipeline is benchmarked on only 6 test cases, with improvement in 4. This is a very small sample, and the abstract does not specify what the test cases are, how they were selected, what the ligand RMSD values are, or whether the comparison against Evobind2 is apples-to-apples in terms of input features, training data, and evaluation protocol.  
- **Why it matters** A 4-out-of-6 improvement on a small, unspecified test set is weak evidence for a general design capability. The design pipeline is a major claimed contribution, and its validation must be robust to support the conclusion that it is effective for ncAA-containing cyclic peptide binders.  
- **Resolution test** Expand the design benchmark to a larger and more diverse set of targets. Provide detailed case descriptions, including target proteins, peptide sequences, ncAA types, and evaluation criteria. Report full RMSD distributions and statistical comparisons. Clarify whether the same computational resources and input information were used for both methods.

- **Concern ID** R1-M4  
- **Severity** Major  
- **Blocking** No  
- **Axis** Validation depth  
- **Claim pointer** "Molecular dynamics simulations of MDM2-targeting designs suggest that the generated cyclic peptides are structurally stable and compatible with known binding interfaces"  
- **Evidence pointer** Abstract, Results section; MD simulation details not provided  
- **Concern** The MD simulations are mentioned as supporting evidence for structural stability and binding interface compatibility, but no details are given on simulation length, force field, solvent model, temperature, pressure, or analysis metrics (e.g., RMSD over time, contact persistence, binding free energy). The term "suggest" is appropriately cautious, but the evidence is not assessable.  
- **Why it matters** MD simulations can provide useful validation, but their conclusions depend heavily on simulation setup and analysis. Without these details, the claim of stability and compatibility is unverifiable and may be overstated if the simulations were short or under non-physiological conditions.  
- **Resolution test** Provide full MD simulation parameters, trajectory analysis, and convergence checks. Include quantitative measures of stability (e.g., backbone RMSD, radius of gyration) and binding interface contacts over time. If possible, compare with a control or known binder to contextualize the results.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** Abstract, Results section  
- **Evidence pointer** Abstract, Results section  
- **Issue** The abstract states "the best Calpha-RMSD in 9 of 17 cases" but does not clarify whether this means the lowest RMSD among all compared methods for each case, or the best relative improvement.  
- **Required correction** Clarify the definition of "best" in this context, e.g., "lowest Calpha-RMSD among all methods compared" or "best improvement over Boltz1."

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Reproducibility  
- **Affected element** Availability section  
- **Evidence pointer** Abstract, Availability section  
- **Issue** The source code is available on GitHub, but the abstract does not mention whether the benchmark datasets, trained model weights, or evaluation scripts are also provided.  
- **Required correction** State explicitly what is included in the repository, such as model weights, benchmark data, and scripts for reproducing the reported results.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Terminology  
- **Affected element** Abstract, Results section  
- **Evidence pointer** Abstract, Results section  
- **Issue** The term "ligand RMSD" is used in the design benchmark, but it is not defined whether this refers to the peptide ligand alone, the peptide in complex with the target, or a specific subset of atoms.  
- **Required correction** Define "ligand RMSD" precisely, including which atoms are included in the calculation and how superposition is performed.

## Risk / unsupported claims
- The claim that CyclicBoltz1 is an "effective framework" for structure prediction and design is not fully supported by the abstract alone, as the benchmark sizes are small and statistical significance is not reported.
- The claim that the generated cyclic peptides are "structurally stable and compatible with known binding interfaces" is based on unspecified MD simulations and cannot be evaluated from the supplied material.
- The comparison against Evobind2 is based on only 6 cases, which is insufficient to establish general superiority.
- The methodological description of the cyclic offset encoding modification is too brief to assess correctness or novelty.
- No information is provided on training data, model architecture changes beyond the encoding, or computational cost, which limits assessment of practical utility.