## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the supplied abstract; no full text, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors report that a combined sequence and structure-based SVM-filtered screening approach identified the V177A substitution as the most potentially disruptive variant in the MBD2 methyl-CpG binding domain. Using normal mode simulations of wild-type and mutant domains, they claim that V177A erodes hydrophobic core packing, impedes long-range stabilization, increases conformational heterogeneity, alters local rigidity and hydrogen bonding, and impairs DNA-binding geometry, with docking and electrostatic analyses showing loss of favorable charge disposition and realignment of interaction networks. They conclude that these changes potentially contribute to epigenetic dysfunction.
- **Visible evidence base** Abstract text only; no quantitative results, methodological details, or validation data are provided
- **Missing materials affecting confidence** Full manuscript, all figures and tables, simulation parameters, force field and software details, ensemble sizes, statistical analyses, docking protocols, and any validation or comparison with experimental data

## Reviewer
- **Overall assessment** The abstract presents a plausible computational study addressing a clinically relevant question, namely the effect of a specific mutation on the conformational dynamics of MBD2. The workflow is logical and the range of analyses is broad. However, the abstract lacks quantitative results, methodological transparency, and any form of validation, which prevents assessment of the robustness and significance of the claims. The conclusions are stated with confidence that exceeds the evidence presented.
- **Who would be interested in the results, and why** Researchers in computational biophysics, epigenetics, and structural biology would be interested. Those studying MBD family proteins, DNA methylation readout mechanisms, or mutation-induced conformational changes in protein domains would find the topic relevant. Clinically oriented groups investigating epigenetic dysregulation in cancer and autoimmune diseases may also take note, though the translational relevance is not established.
- **Major strengths** The study addresses a specific and biologically meaningful question. The combination of multiple conformational descriptors, including RMSD, RMSF, SASA, R(g), PCA, and FEL, is comprehensive. The use of a screening algorithm to prioritize mutations adds a rational element to variant selection. The authors explicitly note that the mutation preserves the overall fold, which is a measured and credible observation.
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
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3, R1-M4
- **Assessment against Nature-style criteria**  
  Originality: The question is not novel in concept, as mutation-induced conformational analysis is a common computational approach. The specific application to MBD2 V177A may be new, but the abstract does not demonstrate a unique methodological or conceptual advance.  
  Scientific importance: The potential link to epigenetic dysfunction is interesting, but the abstract does not provide evidence that the observed in silico changes translate to functional consequences. The importance is therefore suggestive rather than established.  
  Interdisciplinary readership: The topic bridges structural biology, biophysics, and epigenetics, which could attract a broad audience. However, the abstract is written in a way that assumes familiarity with normal mode analysis and ensemble descriptors, which may limit accessibility.  
  Technical soundness: The abstract does not provide sufficient methodological detail to assess technical soundness. No parameters, validation, or statistical measures are reported.  
  Readability for nonspecialists: The abstract is dense and uses specialized terminology without sufficient context. A nonspecialist would struggle to understand the significance of the findings.
- **Recommendation posture** Currently not established from the provided evidence. The abstract describes a reasonable computational workflow, but the absence of quantitative data, methodological detail, and validation means the core claims cannot be evaluated. The authors should be encouraged to resubmit with a full manuscript that provides the missing evidence.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical soundness  
- **Claim pointer** The authors claim that V177A erodes hydrophobic core packing and impedes long-range stabilization while preserving the overall fold.  
- **Evidence pointer** Abstract, location not provided  
- **Concern** The abstract provides no quantitative data to support this claim. No RMSD values, R(g) values, or interaction energy changes are reported. The statement that the fold is preserved is made without any structural comparison metric, such as a per-residue deviation threshold or a structural alignment score.  
- **Why it matters** The central conclusion of the study depends on the distinction between local destabilization and global unfolding. Without quantitative evidence, the reader cannot judge whether the observed changes are within normal thermal fluctuation or represent a meaningful perturbation.  
- **Resolution test** Provide numerical values for RMSD, R(g), and interaction energies for both wild-type and mutant systems, with appropriate error estimates. Include a structural alignment or a per-residue deviation analysis that demonstrates fold preservation.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical soundness  
- **Claim pointer** The authors claim that increased local rigidity and altered hydrogen bonding impair optimal DNA-binding geometry.  
- **Evidence pointer** Abstract, location not provided  
- **Concern** The abstract does not specify which residues show increased rigidity, how hydrogen bonding was analyzed, or what constitutes optimal DNA-binding geometry. No reference to a known DNA-bound structure or a defined binding interface is provided. The docking analysis is mentioned but no docking scores, interface contacts, or comparison with the wild-type complex are reported.  
- **Why it matters** The functional relevance of the mutation hinges on the claim that DNA binding is impaired. Without a defined reference geometry and quantitative comparison, this claim is unsupported.  
- **Resolution test** Define the DNA-binding interface using a known structure or a validated model. Report per-residue flexibility changes, hydrogen bond occupancy differences, and docking scores for both variants. Show that the observed changes are statistically significant and correlate with reduced binding affinity.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Reproducibility  
- **Claim pointer** The authors state that a combined screening approach of sequence and structure-reliant algorithm based on support vector machine filtered V177A as the most potentially disruptive variant.  
- **Evidence pointer** Abstract, location not provided  
- **Concern** The abstract does not identify the specific algorithms, training data, or scoring thresholds used in the SVM-based screening. No details are given on how the structure-reliant component was implemented or how the final selection was made. This makes the screening step impossible to reproduce or evaluate.  
- **Why it matters** The choice of V177A as the focus of the study is the foundation of the entire work. If the screening method is not transparent, the rationale for selecting this mutation cannot be assessed.  
- **Resolution test** Provide full details of the screening pipeline, including software names, versions, parameters, training datasets, and the scores for all candidate mutations. Justify why V177A was ranked highest and show that the result is robust to parameter variation.

- **Concern ID** R1-M4  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Validation  
- **Claim pointer** The authors conclude that the observed changes potentially contribute to epigenetic dysfunction.  
- **Evidence pointer** Abstract, location not provided  
- **Concern** The abstract provides no experimental validation or comparison with known functional data for MBD2 V177A. No reference to existing literature on this mutation or its clinical associations is given. The leap from in silico conformational changes to epigenetic dysfunction is speculative.  
- **Why it matters** The broader significance of the study depends on the biological relevance of the mutation. Without any link to experimental data, the conclusion remains a hypothesis rather than a finding.  
- **Resolution test** Cite any existing experimental or clinical data on V177A. If none exist, clearly state that the functional implications are speculative and discuss how the computational predictions could be tested experimentally.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** Abstract wording  
- **Evidence pointer** Abstract, location not provided  
- **Issue** The phrase "erodes hydrophobic core packing" is vague and could be interpreted in multiple ways.  
- **Required correction** Specify which residues are involved in the hydrophobic core and quantify the change in packing, for example by reporting changes in contact numbers or interaction energies.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Completeness  
- **Affected element** Simulation details  
- **Evidence pointer** Abstract, location not provided  
- **Issue** The abstract does not state the length of the simulation, the number of modes used, or the ensemble size.  
- **Required correction** Include basic simulation parameters, such as the number of normal modes, the temperature, and the equilibration protocol, in the methods section of the full manuscript.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Interpretation  
- **Affected element** Free energy landscape description  
- **Evidence pointer** Abstract, location not provided  
- **Issue** The term "undulating free energy landscape" is descriptive but not quantitative.  
- **Required correction** Report the energy barriers between conformational states and the relative populations of the states for both wild-type and mutant systems.

- **Concern ID** R1-m4  
- **Severity** Minor  
- **Axis** Presentation  
- **Affected element** Abstract structure  
- **Evidence pointer** Abstract, location not provided  
- **Issue** The abstract is dense and lists many analyses without prioritizing the most important findings.  
- **Required correction** Restructure the abstract to highlight the two or three most significant results and their implications, rather than enumerating all descriptors used.

## Risk / unsupported claims
- The claim that V177A is the most potentially disruptive variant is unsupported because the screening methodology and comparative scores are not provided.
- The claim that the mutation impairs DNA-binding geometry is unsupported because no reference geometry or quantitative docking results are reported.
- The claim that the observed changes potentially contribute to epigenetic dysfunction is unsupported because no experimental or clinical data are cited.
- The claim that the overall fold is preserved is weakly supported because no structural comparison metric is provided.
- All quantitative claims regarding RMSD, RMSF, SASA, R(g), PCA, and FEL are unverifiable from the abstract alone.