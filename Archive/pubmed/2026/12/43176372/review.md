## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no methods, figures, tables, or supplementary material were provided
- **Shared manuscript claim summary** The authors report that replica exchange molecular dynamics (REMD) simulations using AMBER ff99SB and the OBC implicit solvent model reveal that the T72M variant of alpha-synuclein exhibits broader conformational sampling, altered free energy landscapes, greater conformational heterogeneity, and differences in secondary structure, residue-residue contacts, salt bridges, hydrogen bonds, and correlated motions relative to wild-type alpha-synuclein. They conclude that these observations provide molecular-level insight into the structural consequences of the T72M variant and demonstrate the value of ensemble-based analyses for disease-associated mutations in intrinsically disordered proteins.
- **Visible evidence base** Abstract text only; no quantitative results, simulation validation metrics, convergence analyses, or comparative statistical measures are provided
- **Missing materials affecting confidence** Full methods, simulation convergence criteria, force field parameter validation, free energy landscape figures, principal component analysis results, cluster analysis details, secondary structure assignments, contact maps, salt bridge and hydrogen bond occupancy data, correlated motion analyses, disorder propensity calculations, and any statistical comparisons between WT and T72M ensembles

## Reviewer
- **Overall assessment** The abstract presents a plausible and well-motivated computational study of a clinically relevant alpha-synuclein variant. The methodological framework is appropriate for exploring conformational ensembles of intrinsically disordered proteins. However, the abstract provides only qualitative descriptions of differences between WT and T72M, with no quantitative evidence, statistical validation, or convergence assessment. The central claims of altered conformational dynamics and interaction networks are therefore not established from the supplied material. The study has potential value for the molecular understanding of Parkinson's disease-associated mutations, but the evidence base is insufficient to support the conclusions as stated.
- **Who would be interested in the results, and why** Researchers studying Parkinson's disease genetics and pathogenesis, particularly those focused on alpha-synuclein structure and aggregation; computational biophysicists interested in intrinsically disordered proteins and ensemble-based simulation methods; and investigators developing therapeutic strategies targeting alpha-synuclein conformations would find these results relevant. The study addresses a recently identified familial mutation with limited prior characterization, which increases its potential interest to the neurodegeneration community.
- **Major strengths** The study addresses a clinically relevant and understudied mutation. The use of REMD is appropriate for sampling conformational ensembles of intrinsically disordered proteins. The analysis plan is comprehensive, covering multiple structural and dynamic descriptors. The authors appropriately frame the findings within the context of ensemble-based analyses for intrinsically disordered proteins.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
  - R1-m4
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3
- **Assessment against Nature-style criteria** Originality: The study addresses a recently identified variant with limited prior characterization, which is a point of originality. However, the general approach of using REMD to study alpha-synuclein mutations is well established, and the abstract does not articulate a novel methodological or conceptual advance. Scientific importance: The T72M variant is clinically relevant, and understanding its conformational effects could inform disease mechanisms. However, the importance is moderated by the lack of experimental validation and the inherent limitations of implicit solvent simulations. Interdisciplinary readership: The topic bridges computational biophysics and neurodegeneration research, which could attract readers from both fields. Technical soundness: The choice of AMBER ff99SB and OBC implicit solvent is reasonable but dated, and the abstract provides no evidence of convergence, force field validation, or comparison with experimental data. Readability for nonspecialists: The abstract is clearly written and accessible, with technical terms used appropriately, though some descriptors could benefit from brief definitions.
- **Recommendation posture** Currently not established from the provided evidence. The study has potential merit, but the abstract alone does not provide sufficient quantitative or methodological detail to support the central claims. A supportive posture would require access to the full manuscript with convergence analyses, quantitative comparisons, and validation against experimental data.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The T72M variant showed broader conformational sampling, a redistribution of projected free energy minima, and greater conformational heterogeneity relative to WT alpha-synuclein.
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract reports qualitative differences in conformational sampling and free energy landscapes without providing any quantitative metrics, such as ensemble-averaged radii of gyration, root-mean-square fluctuations, free energy differences between minima, or statistical measures of heterogeneity. No convergence assessment is mentioned, which is critical for REMD simulations to ensure that the sampled ensembles are representative. Without these data, the claimed differences cannot be evaluated for significance or reproducibility.
- **Why it matters** The central conclusion of the study rests on the existence of meaningful conformational differences between WT and T72M. If the simulations are not converged or the differences are within sampling noise, the conclusions would be invalid. Quantitative evidence is essential to distinguish genuine biophysical effects from simulation artifacts.
- **Resolution test** Provide ensemble-averaged structural metrics with standard errors, free energy differences with uncertainty estimates, and convergence analyses such as block averaging or replica exchange acceptance rates. Demonstrate that the observed differences exceed sampling noise.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The T72M variant showed differences in local secondary structure preferences, residue-residue contacts, salt bridge occupancies, hydrogen bond networks, and correlated motions.
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract lists multiple interaction descriptors that differ between WT and T72M but provides no quantitative values, no statistical comparisons, and no indication of the magnitude or persistence of these differences. For example, salt bridge occupancies and hydrogen bond networks are highly sensitive to the choice of cutoffs and the implicit solvent model. Without detailed methods and numerical results, these claims are unverifiable.
- **Why it matters** These interaction-level differences are presented as mechanistic explanations for the variant's effects. If they are not robustly quantified and shown to be statistically significant, the mechanistic interpretation is unsupported. The OBC implicit solvent model is known to have limitations in representing salt bridges and hydrogen bonding, which could bias the results.
- **Resolution test** Provide occupancy values with standard deviations, statistical tests comparing WT and T72M distributions, and a discussion of how the implicit solvent model affects these interaction metrics. Include sensitivity analyses for cutoff choices.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Scientific importance
- **Claim pointer** The findings provide molecular-level insight into the structural consequences of the T72M variant and demonstrate the value of ensemble-based analyses of disease-associated mutations in intrinsically disordered proteins.
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract does not connect the simulation findings to any experimentally observable property or functional consequence. There is no comparison with experimental data on T72M, such as aggregation kinetics, membrane binding, or cellular toxicity. The claim of molecular-level insight is therefore limited to the simulation model and has not been validated against biological reality.
- **Why it matters** For the study to have scientific importance beyond a purely computational exercise, the simulated differences must be linked to experimentally testable predictions or known biological effects. Without such connections, the relevance to Parkinson's disease pathogenesis remains speculative.
- **Resolution test** Include a discussion of how the observed conformational differences might relate to aggregation propensity or other functional properties, and ideally compare with any available experimental data on T72M. Provide testable predictions that could be validated experimentally.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Force field choice
- **Evidence pointer** Abstract, location not provided
- **Issue** The AMBER ff99SB force field and OBC implicit solvent model are reasonable but not state-of-the-art for intrinsically disordered proteins. More recent force fields such as ff99SB-ILDN or CHARMM36m with explicit solvent are often preferred for such systems.
- **Required correction** Justify the choice of force field and solvent model, or acknowledge limitations and discuss how they might affect the conclusions.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Readability for nonspecialists
- **Affected element** Terminology
- **Evidence pointer** Abstract, location not provided
- **Issue** Terms such as "correlated motions" and "configurational entropy contributions" are used without brief definitions, which may hinder readers outside the computational biophysics field.
- **Required correction** Add brief parenthetical explanations for these terms or provide a short introductory sentence in the abstract.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Scientific importance
- **Affected element** Clinical relevance
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract does not mention the clinical significance of the T72M variant beyond its identification as a familial Parkinson's disease-associated mutation. The severity or phenotype associated with this variant is not described.
- **Required correction** Include one sentence on the clinical context of T72M, such as age of onset or disease severity, to strengthen the motivation.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Simulation length
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract does not report the total simulation time or the number of replicas used in the REMD simulations, which are important for assessing sampling adequacy.
- **Required correction** Report the simulation length, number of replicas, and temperature range in the abstract or methods.

## Risk / unsupported claims
- The claim that T72M shows "broader conformational sampling" and "greater conformational heterogeneity" is unsupported without quantitative metrics and convergence analyses.
- The claim of differences in "salt bridge occupancies" and "hydrogen bond networks" is unsupported without numerical values and statistical comparisons.
- The claim that the findings provide "molecular-level insight into the structural consequences" is not established without connection to experimental data or functional predictions.
- The generalizability of the findings beyond the specific simulation conditions (AMBER ff99SB, OBC implicit solvent) is not assessable from the abstract.