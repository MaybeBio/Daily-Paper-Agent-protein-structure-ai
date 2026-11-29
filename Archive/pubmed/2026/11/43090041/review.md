## Review setup
- **Input scope** Full manuscript text (abstract, introduction, methods, results, discussion, conclusions)
- **Assessment boundary** Scientific content, methodological rigor, validity of claims, and presentation quality as presented in the provided text
- **Shared manuscript claim summary** The authors integrate computational variant-effect prediction, biophysical stability prediction, and molecular dynamics simulations to characterize 93 human-observed missense variants in the mature region of human β-defensin 1 (hBD-1), identifying variant-specific perturbation signatures that complement static prediction approaches and prioritize variants for functional testing.
- **Visible evidence base** Main text including 3 figures (referenced as Figure 1A–G, 2A–D, 3A–D), 1 table (Table 1), and supplementary materials (Tables S1–S3, Figures S1–S4, Equations S1–S14, Dataset S1)
- **Missing materials affecting confidence** Figures, tables, and supplementary materials are referenced but not provided; no raw data, trajectory files, or code are available for independent verification

## Reviewer
- **Overall assessment** This manuscript presents a systematic computational analysis of hBD-1 missense variants using a multi-layered approach that combines established variant-effect predictors, biophysical stability tools, and molecular dynamics simulations. The conceptual framework of treating naturally occurring substitutions as a perturbation series across a compact defensin scaffold is reasonable and potentially useful for variant prioritization. However, the study is entirely computational and predictive, with no experimental validation. The novelty is limited given that similar integrative approaches have been applied to other proteins, and the specific claims about "distinct perturbation signatures" are descriptive rather than mechanistically validated. The manuscript is generally well-written and the methods are described in sufficient detail for reproduction, but several technical concerns regarding the MD simulation protocol, statistical treatment, and interpretation of results need to be addressed before the conclusions can be considered robust.

- **Who would be interested in the results, and why** Researchers studying antimicrobial peptides, particularly defensins, and those interested in the molecular consequences of genetic variation in innate immune effectors. The variant prioritization framework may also be of interest to computational biologists developing integrative approaches for variant effect prediction. Clinicians involved in transplantation medicine might find the contextual relevance to infection susceptibility of interest, though the study does not directly address clinical outcomes.

- **Major strengths** 
  1. The integration of multiple computational approaches (sequence-based prediction, biophysical stability, and MD simulations) provides a more comprehensive view of variant effects than any single method alone.
  2. The explicit treatment of discordance between prediction domains is thoughtful and highlights the limitations of relying on any single computational tool.
  3. The sensitivity analyses (construct comparison, bootstrap resampling) demonstrate awareness of methodological limitations and add credibility to the robustness claims.
  4. The discussion appropriately acknowledges the exploratory nature of the findings and the need for experimental validation.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness of MD simulation protocol
- **Claim pointer** The authors claim that MD simulations reveal "variant-specific molecular perturbation signatures" and that these provide "mechanistic hypotheses" for functional consequences.
- **Evidence pointer** Section 2.4 (Molecular Dynamics Simulations); Section 3.4–3.7; Figures 2 and 3 (not provided)
- **Concern** The MD simulation protocol uses an implicit solvent model with only 10 ns production runs per replicate. For a small, disulfide-constrained peptide, this may be insufficient to capture meaningful conformational sampling, particularly for assessing perturbations to β-sheet occupancy and contact networks. The use of a distance-dependent implicit solvent model is a significant simplification that may not accurately represent the electrostatic and solvation effects that are critical for a cationic antimicrobial peptide. Additionally, the analysis window of the "final 2.5 ns" of a 10 ns trajectory is short, and it is unclear whether the systems reached equilibrium within this timeframe.
- **Why it matters** The central claims of the manuscript rest on the ability of the MD simulations to distinguish meaningful variant-induced perturbations from normal thermal fluctuations. If the simulation protocol is insufficient to sample the conformational landscape adequately, the derived scores (SRMSF, SRg/SASA, Sfold, SMD) may reflect simulation artifacts rather than genuine biophysical differences between variants.
- **Resolution test** Provide evidence of convergence (e.g., RMSD stabilization plots, block averaging) for the 10 ns trajectories. Justify the choice of implicit solvent and demonstrate that the key findings are robust to simulation length (e.g., by showing that scores stabilize with longer simulations) or to the use of explicit solvent for a subset of variants. Show that the 2.5 ns analysis window is representative of the equilibrated state.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Statistical rigor and multiple testing
- **Claim pointer** The authors report "nominally significant differences" for Rg (24 variants) and SASA (9 variants), with only 3 variants retaining significance after Benjamini-Hochberg correction.
- **Evidence pointer** Section 3.5; Supplementary Figure S4 (not provided)
- **Concern** The statistical framework for comparing variant versus WT MD-derived metrics is not fully described. It is unclear how the 10 replicate simulations per variant are used in hypothesis testing (e.g., are replicate means compared, or are individual trajectory frames treated as independent observations?). The use of "nominally significant" p-values without correction for the 93 variants tested is problematic, as multiple testing would be expected to produce false positives. The authors do not report effect sizes or confidence intervals for the differences they claim.
- **Why it matters** The identification of specific variants as "high perturbation" or "intermediate perturbation" depends on the statistical reliability of the underlying comparisons. Without proper multiple testing correction and effect size reporting, the prioritization of variants for functional testing may be based on noise.
- **Resolution test** Clearly describe the statistical test used for each comparison, including how replicate simulations are handled. Report effect sizes (e.g., Cohen's d) alongside p-values. Apply appropriate multiple testing correction across all 93 variants for each metric, or justify why such correction is not needed. Consider using bootstrap-based confidence intervals for the derived scores.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Validation and generalizability of findings
- **Claim pointer** The authors state that the study "prioritizes variants for direct structure-function testing" and that the findings "provide a mechanistic framework for investigating how naturally occurring hBD-1 variation may influence peptide behavior."
- **Evidence pointer** Section 4 (Discussion); Section 5 (Conclusions)
- **Concern** The study is entirely computational with no experimental validation of any kind. While the authors appropriately acknowledge this limitation, the claim that the framework "prioritizes" variants implies a level of predictive validity that has not been demonstrated. The comparison to experimental mutagenesis data (R61, K63, K65, K68) is post-hoc and involves only a small number of positions. No attempt is made to validate the MD-derived scores against any functional readout, such as antimicrobial activity, stability measurements, or binding affinity.
- **Why it matters** Without experimental validation, it is unclear whether the computational perturbation scores correspond to any biologically meaningful property. The framework may be useful for hypothesis generation, but the current manuscript does not establish that the prioritized variants are more likely to have functional consequences than non-prioritized variants.
- **Resolution test** Include at least a small set of experimental validation experiments (e.g., antimicrobial activity assays, circular dichroism spectroscopy, or thermal stability measurements) for a subset of high- and low-perturbation variants. Alternatively, validate the approach against a larger set of experimentally characterized defensin variants from the literature.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Novelty and scientific importance
- **Claim pointer** The authors claim that the study "identifies multiple molecular routes through which sequence variation can remodel an endogenous antimicrobial peptide" and that this provides a "mechanistic framework."
- **Evidence pointer** Section 1 (Introduction); Section 4 (Discussion)
- **Concern** The conceptual approach of combining variant effect prediction with MD simulations to characterize the molecular consequences of missense variants is not new. Similar integrative frameworks have been applied to other proteins, including enzymes, signaling proteins, and ion channels. The specific application to hBD-1 is novel, but the manuscript does not clearly articulate what generalizable insights are gained beyond the specific peptide studied. The "perturbation signatures" are descriptive categories (high, intermediate, low) rather than mechanistically distinct classes, and the biological significance of these categories is not established.
- **Why it matters** For a Nature-journal audience, the study needs to demonstrate either a novel methodological advance, a generalizable biological principle, or a clinically actionable finding. The current manuscript is primarily a descriptive computational analysis of one peptide, and the broader significance is not clearly established.
- **Resolution test** Clearly articulate what new biological or methodological insight is provided that could not be obtained from existing approaches. Demonstrate that the framework is generalizable by applying it to at least one additional defensin family member or related antimicrobial peptide. Alternatively, provide evidence that the specific findings for hBD-1 have direct clinical or translational relevance.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity and reproducibility
- **Affected element** Methods section, variant curation
- **Evidence pointer** Section 2.1
- **Issue** The description of variant curation states that variants were obtained from multiple sources but does not specify the exact criteria for inclusion or exclusion beyond "missense substitutions within the mature hBD-1 region." It is unclear whether all possible missense variants in the mature region were included, or only those observed in specific populations or databases.
- **Required correction** Provide a detailed flowchart or table describing the variant curation process, including the number of variants from each source, any filtering criteria applied (e.g., allele frequency thresholds, quality filters), and the final list of 93 variants with their genomic and protein coordinates.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Methods section, MD simulation parameters
- **Evidence pointer** Section 2.4
- **Issue** The manuscript states that simulations were performed using "Discovery Studio 2026" with the CHARMm force field, but does not specify the temperature coupling method, pressure coupling (if any), or the specific parameters for the implicit solvent model. The choice of pH 7.4 is mentioned but the protonation states of titratable residues are not described.
- **Required correction** Provide complete simulation parameters including thermostat/barostat algorithms, cutoff distances, integration time step, and details of the implicit solvent model. Describe how protonation states were assigned and whether this was consistent across all variants.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Presentation and accessibility
- **Affected element** Results section, Figure 3
- **Evidence pointer** Section 3.7; Figure 3 (not provided)
- **Issue** The description of the relationship between SMD scores and the static prediction domains is somewhat convoluted. The statement that "SMD showed little correlation with either the variant-effect (ρ = 0.07) or biophysical (ρ = −0.18) static domains" is presented as a key finding, but the interpretation of this lack of correlation is not fully developed.
- **Required correction** Provide a clearer explanation of why the lack of correlation is biologically or methodologically meaningful. Consider presenting the data in a more accessible format, such as a scatter plot with color-coded variant classes, and discuss what types of variants are captured by each domain.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Clarity and reproducibility
- **Affected element** Methods section, scoring equations
- **Evidence pointer** Section 2.4; Supplementary Equations S1–S14
- **Issue** The manuscript refers to detailed equations in the supplementary materials but does not provide a clear summary of the scoring methodology in the main text. The description of how SRMSF, SRg/SASA, Sfold, and SMD are calculated is fragmented across multiple sections.
- **Required correction** Provide a concise summary of the scoring framework in the main text, including the key equations and the rationale for the chosen normalization and weighting schemes. This will make the methodology more accessible to readers who do not consult the supplementary materials.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Results section, cysteine variant analysis
- **Evidence pointer** Section 3.8; Figure 3D (not provided)
- **Issue** The analysis of cysteine variants is interesting but the interpretation is limited by the fact that the simulations start from a folded structure with intact disulfide bonds. The authors acknowledge this limitation but do not discuss alternative approaches, such as simulating unfolded or partially folded states, which might be more relevant for understanding the consequences of cysteine loss.
- **Required correction** Add a brief discussion of how the choice of starting structure affects the interpretation of cysteine variant effects, and consider whether additional simulations starting from alternative conformations would strengthen the conclusions.

## Risk / unsupported claims
- The claim that MD-derived perturbation scores "prioritize" variants for functional testing is unsupported without experimental validation or a demonstrated correlation with any functional readout.
- The claim that "distinct perturbation signatures" represent mechanistically different classes of variants is not supported, as the signatures are descriptive summaries of different computational metrics rather than validated mechanistic categories.
- The assertion that the findings "provide a mechanistic framework for investigating how naturally occurring hBD-1 variation may influence peptide behavior" is overstated given the purely computational nature of the study and the lack of experimental confirmation.
- The generalizability of the approach to other defensins or antimicrobial peptides is claimed but not demonstrated.
- The clinical relevance implied by the introduction (transplantation, infection susceptibility) is not directly addressed by the study design or results.
- The statistical significance of specific variant-level findings cannot be fully assessed without access to the underlying data and a complete description of the statistical methods.