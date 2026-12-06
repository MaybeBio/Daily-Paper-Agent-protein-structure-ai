## Review setup
- **Input scope** Full manuscript text, including abstract, methods, results, discussion, conclusions, and data availability sections. Figures and tables are referenced but not fully visible; supplementary materials are not accessible.
- **Assessment boundary** Scientific soundness, methodological rigor, internal consistency, and alignment of claims with the evidence presented in the text. No assessment of proprietary software implementation details beyond what is described.
- **Shared manuscript claim summary** The authors use complementary molecular simulation approaches (unbiased MD, alchemical free-energy calculations, and metadynamics) to investigate how clinically relevant ESR1 mutations (Y537S, D538G, Y537S/D538G) affect (Z)-endoxifen binding and ERα conformational behavior relative to 4-hydroxytamoxifen. They report broadly conserved local H12/H11-H12 dynamics in ligand-bound states, modest relative binding free-energy differences between the two ligands, and a pronounced mutation-induced redistribution of apo-state conformational populations favoring active-like states.
- **Visible evidence base** Text descriptions of methods and results, Tables 1-5 (values reported in text), Figure 1-3 descriptions, and references to supplementary figures and videos. Raw trajectory data, full figures, and supplementary files were not available for inspection.
- **Missing materials affecting confidence** Full figures (especially PCA scatterplots and free-energy surfaces), supplementary figures S1-S4, supplementary videos, complete table data with all columns, and details of metadynamics convergence assessment. The absence of these materials limits independent verification of several quantitative claims.

## Reviewer
- **Overall assessment** This manuscript addresses a clinically relevant question regarding the molecular basis of endocrine resistance in ESR1-mutant breast cancer. The methodological combination of unbiased MD, alchemical free-energy calculations, and metadynamics is appropriate and potentially informative. However, the study is largely descriptive and the central claims are modest in scope. The most significant finding, the redistribution of apo-state conformational populations in mutants, is based on metadynamics simulations whose convergence and validation are not fully documented. The alchemical calculations report ΔΔG values with uncertainties that overlap with zero for all variants, limiting the strength of conclusions drawn from that component. The manuscript is clearly written and appropriately cautious in several interpretations, but the overall impact is limited by the absence of ligand-bound enhanced sampling and the lack of direct experimental validation. The work may be of interest to computational chemists and structural biologists working on ERα, but its significance for the broader breast cancer community is not fully established from the provided evidence.

- **Who would be interested in the results, and why** Computational biophysicists and medicinal chemists studying ERα ligand-binding dynamics and resistance mechanisms would find the methodological framework and the apo-state conformational analysis of interest. Researchers developing novel SERMs or SERDs targeting ESR1 mutants may use the qualitative finding that Y537S and D538G shift apo-state equilibria toward active-like conformations as a rationale for designing more potent antagonists. The study also demonstrates a workflow combining multiple simulation techniques that could be adapted to other nuclear receptor systems.

- **Major Strengths**
  - The study addresses a clinically relevant problem with clear translational motivation.
  - The multi-scale approach (local dynamics, binding energetics, and large-scale conformational transitions) is well conceived and complementary.
  - The authors are appropriately cautious in their interpretations, explicitly acknowledging limitations such as the lack of ligand-bound enhanced sampling and the descriptive nature of the PCA results.
  - The data availability statement is commendable, with input files and scripts deposited in Zenodo.
  - The manuscript is generally well written and accessible to a broad scientific audience.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The claim that metadynamics simulations reveal a "pronounced mutation-induced redistribution of intrinsic receptor conformational preferences" with WT showing 96.84% inactive/inactive-like populations versus 33.16% and 39% for Y537S and D538G, respectively.
- **Evidence pointer** Methods (Metadynamics simulations), Results (Hypothesis 3), Tables 3-5, Figure 3
- **Concern** The metadynamics results are presented as quantitative population estimates, but the manuscript does not provide sufficient evidence for convergence of the free-energy surfaces. No convergence plots, time-dependent free-energy estimates, or error analysis beyond single-run uncertainties are shown. The use of only two collective variables (RMSD to active and inactive states) may not capture all relevant slow degrees of freedom, and the 17 Å restraint on CVs is unusually large, potentially allowing unphysical sampling. The classification of conformational states as "antagonist-compatible" versus "antagonist-incompatible" is based on a heuristic 7 Å CV1 threshold, which is acknowledged but not rigorously justified. The population percentages are derived from a single metadynamics run per system, and no replicate simulations or block analysis are reported. Without convergence assessment, the quantitative population differences (96.84% vs. 33-39%) cannot be considered reliable.
- **Why it matters** The apo-state population shift is the central novel finding of the manuscript and the primary basis for the proposed mechanism of reduced antagonist sensitivity. If the metadynamics results are not converged or the CVs do not adequately describe the relevant conformational space, the conclusion is not supported. Quantitative population estimates from unconverged simulations could mislead subsequent experimental or computational studies.
- **Resolution test** Provide convergence evidence including free-energy estimates as a function of simulation time, multiple independent metadynamics runs with error bars on population estimates, and validation that the chosen CVs capture the relevant conformational transitions (e.g., by comparing with unbiased MD or additional CVs). Justify the 7 Å threshold with sensitivity analysis or structural rationale. If convergence cannot be demonstrated, the population percentages should be presented as qualitative trends rather than quantitative values.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The alchemical free-energy calculations report ΔΔG values for (Z)-endoxifen versus 4-OHT binding across WT and mutant variants, with values of 0.09 ± 0.62, -0.13 ± 0.63, 0.09 ± 0.76, and -0.84 ± 0.58 kcal/mol for WT, Y537S, D538G, and Y537S/D538G, respectively.
- **Evidence pointer** Methods (Alchemistry simulations), Results (Hypothesis 2), Table 1
- **Concern** The reported uncertainties (standard deviations of 0.58-0.76 kcal/mol across three replicates) are large relative to the mean values, and all ΔΔG values are within uncertainty of zero. The manuscript does not describe the specific alchemical protocol in sufficient detail: no information is provided on the number of intermediate states, the length of each switching run, the equilibration protocol, or the treatment of electrostatic and van der Waals interactions during the transformation. The use of a nonequilibrium switching approach with only 80 ps switching time may be insufficient for reliable estimates, particularly for a transformation involving a methyl group addition. The dual-topology framework avoids atom mapping but can introduce artifacts if the two ligands occupy different volumes in the binding site. The manuscript does not report whether the calculated ΔΔG values are consistent with experimental binding data for these ligands in WT ERα.
- **Why it matters** The alchemical calculations are presented as a key component of the three-pronged approach, but the results are statistically indistinguishable from zero for all variants. If the calculations are not sufficiently converged or the protocol is not adequately described, the reader cannot assess whether the method is capable of resolving the small free-energy differences that would be clinically relevant. The lack of experimental benchmarking undermines confidence in the method's accuracy.
- **Resolution test** Provide a detailed description of the alchemical protocol including the number of intermediate states, switching times, and equilibration procedures. Report convergence diagnostics such as work value distributions and hysteresis checks. Benchmark the method on a system with known experimental binding affinities (e.g., WT ERα with 4-OHT and endoxifen). If the uncertainties cannot be reduced, state explicitly that the alchemical results are inconclusive and do not support claims of differential binding between variants.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Scientific importance
- **Claim pointer** The manuscript states that "these results identify a pronounced mutation-induced redistribution of intrinsic receptor conformational preferences that may contribute to reduced apparent antagonist sensitivity."
- **Evidence pointer** Results (Hypothesis 3), Discussion
- **Concern** The connection between the apo-state conformational populations and antagonist sensitivity is inferred but not directly demonstrated. The manuscript does not present ligand-bound metadynamics or free-energy calculations that would show how the presence of (Z)-endoxifen or 4-OHT shifts the conformational equilibrium. The claim that reduced inactive-state population "may contribute" to reduced antagonist sensitivity is appropriately hedged, but the translational significance of the finding remains unclear. The authors acknowledge this limitation in the Discussion, but the framing in the Abstract and Conclusions gives the finding more weight than the evidence supports.
- **Why it matters** The clinical relevance of the study depends on the link between conformational populations and drug efficacy. Without ligand-bound simulations or experimental validation, the study remains a descriptive computational analysis of apo-state dynamics. The significance for understanding endocrine resistance is therefore not fully established.
- **Resolution test** Perform ligand-bound metadynamics or enhanced sampling to demonstrate that (Z)-endoxifen binding shifts the conformational equilibrium toward inactive states in WT but less effectively in mutants. Alternatively, provide experimental data (e.g., from the cited literature) that directly links conformational populations to antagonist potency. If such data are not available, temper the conclusions to reflect the speculative nature of the proposed mechanism.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Readability for nonspecialists
- **Affected element** Abstract and Introduction
- **Evidence pointer** Abstract, Introduction
- **Issue** The abstract and introduction assume familiarity with ERα structural biology and molecular simulation terminology. Terms such as "H11-H12/H12 conformational behavior," "alchemical free-energy calculations," and "enhanced sampling" are used without brief definitions. The clinical context is well presented, but the technical aspects may be challenging for readers from a clinical oncology background.
- **Required correction** Add brief parenthetical explanations for key technical terms in the abstract and introduction, or provide a short glossary. For example, "alchemical free-energy calculations (a computational method to estimate relative binding affinities)" and "enhanced sampling (simulation techniques that accelerate exploration of rare conformational changes)."

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Methods (Molecular dynamics simulations)
- **Evidence pointer** Methods, first paragraph
- **Issue** The manuscript states that a nonbonded cutoff of 10 nm was applied. This is unusually large for a cutoff-based scheme and may be a typographical error, as typical cutoffs are 1.0-1.2 nm. If a 10 nm cutoff was indeed used, this is computationally expensive and unusual; if it is a typo, it should be corrected.
- **Required correction** Verify the nonbonded cutoff value and correct if erroneous. If 10 nm is correct, provide justification for this choice.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Results (Hypothesis 1)
- **Evidence pointer** Results, Hypothesis 1, Figure 2 description
- **Issue** The text states that "the third principal component (PC3), which accounted for approximately 10% of the variance, revealed a more distinct signature for the Y537S mutant." However, the description of Figure 2 indicates that Y537S extends to the highest PC3 values while Y537S/D538G extends to the lowest. The biological or structural interpretation of this PC3 variance is not discussed, and the reader is left to infer what conformational motion PC3 represents.
- **Required correction** Provide a description of the structural motion captured by PC3 (e.g., which residues move and in what direction) and discuss the potential functional relevance of the increased variance observed for Y537S.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Scientific importance
- **Affected element** Results (Hypothesis 2), Table 2
- **Evidence pointer** Table 2
- **Issue** Table 2 presents experimental binding/inhibition data from literature sources, but the table is incomplete. Only Ki values for 4-OHT are shown for WT, Y537S, and D538G; no data are provided for (Z)-endoxifen, and the Ki values for 4-OHT are listed as 0.34, 2.61, and 3.42 nM for WT, Y537S, and D538G, respectively. The text does not discuss these values or compare them with the computational results. The relevance of this table to the study's findings is unclear.
- **Required correction** Either expand Table 2 to include all relevant experimental data (including endoxifen where available) and discuss how these data relate to the computational results, or remove the table if it is not central to the study.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Readability for nonspecialists
- **Affected element** Results (Hypothesis 3), Tables 3-5
- **Evidence pointer** Tables 3-5
- **Issue** The tables list numerous conformational states with labels (A through N for WT, A through Y for Y537S) and provide free energies and population percentages. However, the criteria for identifying these states as distinct populations are not described, and the relationship between the table entries and the free-energy surfaces in Figure 3 is not explicitly explained. The reader cannot easily determine how the "antagonist-compatible" classification was applied to each state.
- **Required correction** Add a description of how conformational states were identified and clustered, and provide a clear explanation of how the "antagonist-compatible" label was assigned to each state. Consider simplifying the tables or moving detailed state information to supplementary materials.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Methods (Metadynamics simulations)
- **Evidence pointer** Methods, Metadynamics simulations paragraph
- **Issue** The manuscript states that "Free energy was restored after 80,000 Gaussian functions had been deposited during the simulation." The term "restored" is unclear; presumably this means the free-energy surface was reconstructed or the simulation was stopped after this number of hills. Additionally, no information is provided on the well-tempered metadynamics bias factor, the initial hill height, or the criteria for determining that the simulation had converged.
- **Required correction** Clarify the language and provide the missing metadynamics parameters, including the bias factor, hill width and height, and convergence criteria.

- **Concern ID** R1-m7
- **Severity** Minor
- **Axis** Scientific importance
- **Affected element** Discussion
- **Evidence pointer** Discussion, first paragraph
- **Issue** The Discussion states that "there are no evident modifications in the orientation of the H11/H12 loop compared to the WT in the presence of antagonists." This is a negative result, and the authors do not discuss the possibility that the 500 ns simulation time is insufficient to capture relevant conformational changes, or that the force field may not accurately model the mutant structures. The limitations of the MD approach are not fully acknowledged.
- **Required correction** Add a discussion of the limitations of the MD simulations, including the timescale accessible, the force field accuracy, and the potential for rare events that may not be captured in 500 ns.

## Risk / unsupported claims
- The quantitative population percentages (96.84%, 33.16%, 39%) derived from metadynamics are not supported by demonstrated convergence and should be treated as qualitative trends.
- The claim that alchemical free-energy calculations "evaluated the relative binding energetics" is technically supported, but the results are statistically indistinguishable from zero and do not support any conclusion about differential binding between variants.
- The statement that "these results identify a pronounced mutation-induced redistribution of intrinsic receptor conformational preferences that may contribute to reduced apparent antagonist sensitivity" is a reasonable hypothesis but is not directly supported by the data, as the link between apo-state populations and ligand-bound antagonist sensitivity is not established.
- The claim that "the corresponding ligand-bound populations were not determined" is appropriately stated, but this limitation significantly weakens the translational relevance of the findings.
- The manuscript references "Supplemental Fig. 1" and "Supplemental Fig. 2" in the text but also refers to "Supplementary Figures S1-S4" and "Supplementary Figure S2" in the results; the numbering is inconsistent and should be harmonized.
- The statement in the Discussion that "the are data is insufficient" contains a grammatical error and should be corrected to "the data are insufficient."