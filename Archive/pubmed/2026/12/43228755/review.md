## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no methods, figures, tables, or supplementary material were available for inspection
- **Shared manuscript claim summary** The authors present BackMapNet, a lightweight, non-equivariant protein backmapping framework combining a two-stage backbone CNN and a side-chain MLP with geometric constraints and Ramachandran-guided refinement. Trained on 12 proteins, it achieves sub-angstrom whole-protein RMSDs on three unseen test proteins, with further corrections yielding mean RMSDs of 0.471, 0.487, and 0.497 A for DENV capsid, IgE, and SARS-CoV-2 Spike, respectively. No handedness-screen outliers remained across 5,602 test frames. Additional evaluations on PDB29K and PED00003 support generalization.
- **Visible evidence base** Abstract text only; no numerical tables, figures, methodological details, or statistical analyses were provided
- **Missing materials affecting confidence** Full methods, training and test set details, per-residue error distributions, comparison with existing backmapping methods, computational cost benchmarks, definition of stereochemical criteria, and the full PDB29K and PED00003 evaluation results

## Reviewer
- **Overall assessment** The abstract reports a technically plausible backmapping framework with promising accuracy metrics. However, the evidence base is limited to summary statistics, and several claims regarding generalization and stereochemical correctness cannot be fully assessed without methodological detail and per-system results. The work is potentially of interest to the molecular simulation community, but the current abstract does not establish the case beyond the reported RMSD values.
- **Who would be interested in the results, and why** Researchers in coarse-grained molecular dynamics, protein structure prediction, and multiscale simulation method development would be interested. The lightweight architecture and sub-angstrom reconstruction accuracy are relevant to those seeking efficient backmapping tools for large biomolecular systems, particularly for applications involving viral capsids, antibodies, and spike proteins.
- **Major strengths** The reported sub-angstrom whole-protein RMSDs on three diverse test proteins are notable. The staged architecture with separate backbone and side-chain components is a sensible design choice. The inclusion of geometric constraints and Ramachandran-guided refinement addresses known backmapping pitfalls. The additional evaluations on PDB29K and an ensemble suggest an effort to demonstrate broader applicability.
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
- **Assessment against Nature-style criteria**  
  - Originality: Moderate. Non-equivariant backmapping with a staged CNN-MLP architecture is a reasonable incremental contribution, but the abstract does not clearly differentiate it from existing backmapping methods beyond the architectural choice.  
  - Scientific importance: Moderate. Improved backmapping accuracy is useful, but the significance for broader biological discovery is not articulated beyond the three test systems.  
  - Interdisciplinary readership: Limited. The abstract is written for a specialized computational chemistry audience; the broader biological implications are not developed.  
  - Technical soundness: Not fully assessable from the abstract. The reported metrics are promising, but the absence of methodological detail and error analysis prevents verification.  
  - Readability for nonspecialists: Adequate for the target audience, but the abstract assumes familiarity with CG simulations and RMSD conventions.
- **Recommendation posture** Supportive if technical concerns are resolved. The reported accuracy is encouraging, but the current evidence base is insufficient to fully establish the generalization and stereochemical claims.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical soundness  
- **Claim pointer** "BackMapNet achieved sub-A mean whole-protein RMSDs on three unseen test proteins without retraining"  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The abstract reports mean whole-protein RMSDs but does not provide the standard deviation, per-system breakdown, or the number of frames per test protein. Without these, the stability and consistency of the reported accuracy cannot be evaluated.  
- **Why it matters** Mean RMSD alone can mask high variance or occasional large errors, which are critical for assessing whether the method is reliable for production use.  
- **Resolution test** Provide per-system mean, standard deviation, and distribution of RMSDs across all frames for each test protein.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical soundness  
- **Claim pointer** "Following correction, no handedness-screen outliers remained across 5,602 evaluated test frames under the defined stereochemical criteria"  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The definition of the handedness screen and stereochemical criteria is not provided. The claim of zero outliers is only meaningful if the criteria are stringent and clearly specified.  
- **Why it matters** Without a clear definition, the reader cannot judge whether the stereochemical quality is genuinely high or whether the screen is too permissive.  
- **Resolution test** Specify the exact stereochemical criteria, the handedness detection algorithm, and the threshold for classifying an outlier.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Generalizability  
- **Claim pointer** "Further evaluations using the PDB29K data set and PED00003 beta-synuclein ensemble supported generalization beyond the three test proteins"  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The abstract does not report any quantitative results for PDB29K or PED00003. The phrase "supported generalization" is vague and does not allow the reader to assess the magnitude of errors or the criteria for success.  
- **Why it matters** Generalization claims require quantitative evidence. Without numbers, the claim is not verifiable.  
- **Resolution test** Report mean and median RMSDs, success rates, or other relevant metrics for PDB29K and PED00003, along with the evaluation protocol.

- **Concern ID** R1-M4  
- **Severity** Major  
- **Blocking** No  
- **Axis** Comparison with existing methods  
- **Claim pointer** "a lightweight, nonequivariant protein backmapping framework"  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The abstract does not compare BackMapNet with existing backmapping methods, such as equivariant models or other deep learning approaches. The advantage of being "lightweight" is not quantified.  
- **Why it matters** Without a comparison, the reader cannot judge whether the method offers a meaningful improvement over the state of the art.  
- **Resolution test** Include a benchmark table comparing accuracy, speed, and model size against at least one or two established backmapping methods.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** "two-stage backbone CNN and side-chain MLP"  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The abstract does not explain what the two stages are or how they interact.  
- **Required correction** Briefly describe the function of each stage and how they are integrated.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Reproducibility  
- **Affected element** "Trained on 12 structurally diverse proteins"  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The list of training proteins is not provided, and the diversity criterion is not defined.  
- **Required correction** List the training proteins and describe the diversity metric used for selection.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Statistical reporting  
- **Affected element** "mean whole-protein RMSDs to 0.471, 0.487, and 0.497 A"  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The number of significant figures implies high precision, but the sample size and variance are not reported.  
- **Required correction** Report the number of frames and standard deviation for each mean RMSD value.

## Risk / unsupported claims
- The claim of "no handedness-screen outliers" is unsupported without the definition of the screen and criteria.
- The claim of "supported generalization" for PDB29K and PED00003 is unsupported without quantitative results.
- The claim of "sub-A mean whole-protein RMSDs" is only weakly supported without variance or per-system data.
- The claim of being "lightweight" is unquantified and not compared with alternatives.
- The overall claim that the method "can achieve low reconstruction errors across different protein structures and conformations" is not fully established from the abstract alone.