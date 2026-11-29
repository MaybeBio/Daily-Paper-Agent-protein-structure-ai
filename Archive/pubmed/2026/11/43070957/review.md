## Review setup
- **Input scope** Full manuscript text including abstract, introduction, methodology, results and discussion, conclusions, and supplementary material references.
- **Assessment boundary** Scientific content, methodological soundness, interpretation of results, and alignment with claims made in the abstract and conclusions. No assessment of formatting, grammar, or editorial quality.
- **Shared manuscript claim summary** The authors combine atomistic and coarse-grained molecular dynamics simulations with a decomposition-based trajectory analysis to propose a structural pathway for Histatin 1 self-association. They report stable dimer formation in atomistic simulations, progressive assembly into dynamic peptide-rich clusters in coarse-grained simulations, and identify aromatic residue interactions as prominent contributors. They explicitly state that liquid-liquid phase separation is not demonstrated.
- **Visible evidence base** Full text of the manuscript, including all figure references (Figures 1-7, Figures S1-S11), equations, and methodological descriptions. No raw simulation data, trajectories, or analysis scripts were provided.
- **Missing materials affecting confidence** Simulation input files, force field parameter files, raw trajectory data, convergence metrics beyond those described, and the full set of figures (only referenced, not visible in the provided text). The absence of visible figures limits direct verification of the reported results.

## Reviewer
- **Overall assessment** The manuscript presents a methodologically sound multiscale simulation study of Histatin 1 self-association, with appropriate caveats about the limitations of the models used. The work is technically competent and the authors are appropriately cautious in their claims, particularly in distinguishing observed association behavior from demonstrated phase separation. However, the scientific advance over existing knowledge is incremental, and the direct experimental relevance is limited by the use of nonphosphorylated peptide in the coarse-grained simulations and the lack of direct experimental validation. The decomposition-based analysis approach is a useful methodological contribution, but its novelty is modest given prior publication of the protocol.
- **Who would be interested in the results, and why** Researchers studying intrinsically disordered proteins, peptide self-assembly, and biomolecular condensation. The methodological approach may interest computational biophysicists developing trajectory analysis tools. The specific system (Histatin 1) is of interest to the oral biology and antimicrobial peptide communities, though the lack of direct experimental correlation limits broader appeal.
- **Major strengths** 1) Clear and appropriate use of multiscale simulation approach, combining atomistic and coarse-grained methods to span different length and time scales. 2) Honest and explicit acknowledgment of model limitations, including the absence of phosphoserine parameters in the coarse-grained model and the inability to assess secondary structure transitions. 3) The decomposition-based trajectory analysis provides a structured framework for extracting representative states from complex simulation data. 4) Appropriate caution in not overclaiming LLPS demonstration.
- **Major Concerns** 1) The central claim of a "structural pathway" is based on a PCA-based trajectory analysis that selects a pathway along a SASA gradient, but the authors acknowledge this does not determine kinetic rates or free-energy pathways. The biological relevance of this constructed pathway is unclear. 2) The coarse-grained simulations use nonphosphorylated Hst1, while the atomistic simulations use phosphorylated pHst1. The phosphomimetic substitution experiments (S2D, S2E) are not equivalent to actual phosphorylation, and the authors do not adequately address whether the observed assembly behavior is specific to the phosphorylated form. 3) The relationship between the simulated concentrations and physiologically relevant conditions is not discussed. The coarse-grained simulations at approximately 10 mg/mL may not reflect salivary concentrations of Hst1. 4) The claim that aromatic interactions are "prominent contributors" is based on contact frequency analysis, but the authors do not provide energetic or thermodynamic evidence to support this interpretation.
- **Minor Comments** 1) The introduction's framing around global health challenges and antimicrobial resistance is overly broad and not well connected to the specific study. 2) The choice of 200 ns equilibration removal is justified by visual inspection and Figure S1, but a more quantitative convergence criterion would strengthen the analysis. 3) The authors state that the temperature difference between simulations (298 K) and experiments (293 K) is not significant, but this claim is not substantiated with data. 4) The phosphomimetic substitution section would benefit from a more detailed discussion of why Asp and Glu are reasonable proxies for phosphoserine in this context.
- **Technical failings that need to be addressed before the case is established** R1-M1 (phosphorylation discrepancy between atomistic and coarse-grained models), R1-M2 (lack of energetic analysis to support aromatic interaction claims), R1-M3 (unclear biological relevance of the constructed structural pathway).
- **Assessment against Nature-style criteria** Originality: Moderate. The application of an existing decomposition method to a new system is incremental. Scientific importance: Limited. The findings are descriptive rather than mechanistic in a way that would change understanding of IDP assembly. Interdisciplinary readership: Narrow. Primarily of interest to computational biophysicists and oral biology researchers. Technical soundness: Generally sound, with appropriate use of established simulation methods and force fields. Readability for nonspecialists: The manuscript is written in a technical style that assumes familiarity with MD simulation methods and IDP concepts, which is appropriate for the target journal but would not be accessible to a broad scientific audience.
- **Recommendation posture** Supportive if technical concerns are resolved, particularly the phosphorylation discrepancy and the lack of energetic analysis supporting the aromatic interaction claims.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological consistency
- **Claim pointer** The manuscript claims to provide a "multiscale description of Hst1 self-association" that spans from initial dimerization to higher-order assemblies, but the atomistic simulations use phosphorylated pHst1 while the coarse-grained simulations use nonphosphorylated Hst1.
- **Evidence pointer** Methodology sections "Atomistic Histatin 1 Simulations" and "Coarse-Grained Histatin 1 Simulations"; Results section "Effects of Phosphomimetic Substitution"
- **Concern** The two simulation scales use different peptide forms. The atomistic simulations model phosphorylated pHst1, while the coarse-grained simulations model nonphosphorylated Hst1 due to lack of phosphoserine parameters. The phosphomimetic substitutions (S2D, S2E) introduce a negative charge at position 2 but are not chemically identical to phosphoserine. The authors do not adequately address whether the assembly behavior observed in the coarse-grained simulations is representative of the phosphorylated form that is the subject of the atomistic simulations and the broader biological context.
- **Why it matters** The central claim of a multiscale description requires consistency across scales. If the two simulation scales are modeling different molecular species, the integration of results into a single "structural pathway" is not justified. Phosphorylation is known to modulate IDP behavior, and the authors themselves note its importance in the introduction.
- **Resolution test** The authors should either (a) perform coarse-grained simulations with a phosphoserine parameterization, (b) provide a detailed justification for why the nonphosphorylated form is an adequate proxy for the phosphorylated form in the context of self-association, or (c) explicitly reframe the claims to acknowledge that the multiscale description applies to different peptide forms at different scales.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence strength
- **Claim pointer** The manuscript claims that "aromatic residues as prominent contributors to peptide association" and that "aromatic-aromatic interactions appear to dominate in all coarse-grained simulations."
- **Evidence pointer** Results sections "Intermolecular Interaction Patterns" and "Effects of Phosphomimetic Substitution"; Figures 4 and 7
- **Concern** The claim that aromatic interactions are prominent or dominant is based solely on contact frequency analysis. The authors do not provide energetic analysis (e.g., interaction energy decomposition, free energy calculations) to support the interpretation that these contacts are driving association rather than being a consequence of it. Contact frequency alone does not establish thermodynamic or kinetic importance.
- **Why it matters** The manuscript proposes a mechanistic model in which "weak, multivalent peptide-peptide contacts" drive assembly, with aromatic interactions as key contributors. Without energetic evidence, this remains a speculative interpretation rather than a supported conclusion. The distinction is important because the authors use this interpretation to connect their results to the broader IDP phase separation literature.
- **Resolution test** The authors should perform interaction energy decomposition analysis on the atomistic simulations to quantify the energetic contributions of aromatic residues relative to other interaction types. Alternatively, they should temper the language to describe aromatic contacts as frequent rather than "prominent contributors" or "dominating."

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Claim validity
- **Claim pointer** The manuscript claims to reveal "the structural pathway of Histatin 1 self-association" and presents a "representative pathway" reconstructed from the simulation trajectory.
- **Evidence pointer** Results section "Structural Pathway of Self-Association"; Figure 6
- **Concern** The constructed pathway is selected by following the SASA gradient in PCA-reduced space. The authors acknowledge this "does not determine kinetic rates or a free-energy pathway," but the presentation of a single "representative pathway" implies a level of determinism and biological relevance that is not supported. The pathway is an analytical construct from the simulation data, not a demonstrated mechanistic route. The manuscript does not validate that this pathway is robust across replicas or that it represents a dominant assembly route versus one of many possible routes.
- **Why it matters** The title and abstract emphasize the "structural pathway" as a key finding. If the pathway is an arbitrary analytical construct, the central claim of the manuscript is weakened. The distinction between a descriptive analysis of simulation data and a mechanistic pathway is critical for the paper's contribution.
- **Resolution test** The authors should either (a) demonstrate that the extracted pathway is reproducible across independent replicas and robust to the choice of PCA parameters, (b) provide evidence that the pathway represents a dominant assembly route (e.g., through transition path analysis or committor analysis), or (c) revise the claims to describe the work as identifying structural features associated with assembly rather than revealing a pathway.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Presentation
- **Affected element** Introduction
- **Evidence pointer** Introduction, first paragraph
- **Issue** The opening framing around global health challenges, antimicrobial resistance, and the COVID-19 pandemic is overly broad and not well connected to the specific study of Histatin 1 self-association. This framing may mislead readers about the direct translational relevance of the work.
- **Required correction** Revise the introduction to focus on the specific scientific question of IDP self-association and the relevance of Histatin 1 as a model system, rather than opening with broad health challenges.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Methodological detail
- **Affected element** Methodology, atomistic simulations
- **Evidence pointer** Methodology section "Atomistic Histatin 1 Simulations"
- **Issue** The choice of 200 ns for equilibration removal is justified by visual inspection and Figure S1, but a more quantitative convergence criterion (e.g., block averaging with statistical error thresholds) would strengthen the analysis and reduce potential bias.
- **Required correction** Provide quantitative convergence metrics or justify the 200 ns cutoff with additional analysis.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Interpretation
- **Affected element** Results section "Effects of Phosphomimetic Substitution"
- **Evidence pointer** Results section "Effects of Phosphomimetic Substitution"; Figure 7
- **Issue** The comparison between S2D and S2E shows differences in intermediate-state populations, but the authors do not provide a mechanistic explanation for why these two substitutions, which introduce the same charge change, behave differently. This is an interesting observation that is left unexplained.
- **Required correction** Provide a brief discussion of possible reasons for the S2D versus S2E difference, or explicitly state that the origin of this difference is unclear and requires further investigation.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Results section "Structural Pathway of Self-Association"
- **Evidence pointer** Results section "Structural Pathway of Self-Association"; Equation 1
- **Issue** The discretization parameter α is introduced but its value and the sensitivity of the results to this choice are not discussed. The reader cannot assess whether the extracted pathway is robust to this parameter.
- **Required correction** State the value of α used and discuss the sensitivity of the results to this choice.

## Risk / unsupported claims
- The claim that the simulations "reveal the structural pathway" of Hst1 self-association is not fully supported, as the pathway is an analytical construct selected along a SASA gradient without kinetic or thermodynamic validation.
- The claim that aromatic interactions are "prominent contributors" to association is based on contact frequency alone, without energetic analysis to support the interpretation.
- The extrapolation from the coarse-grained simulations (nonphosphorylated Hst1) to the behavior of phosphorylated pHst1 is not adequately justified.
- The relevance of the simulated concentrations to physiological conditions is not discussed, limiting the biological interpretation of the results.
- The connection between the observed dynamic assemblies and biomolecular condensation/LLSP is speculative, as the authors themselves acknowledge that LLPS is not demonstrated.