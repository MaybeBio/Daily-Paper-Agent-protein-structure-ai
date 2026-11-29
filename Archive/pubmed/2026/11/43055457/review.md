## Review setup
- **Input scope** Full manuscript text including abstract, introduction, methods, results, discussion, and supplementary material references.
- **Assessment boundary** Scientific content, methodological soundness, internal consistency, and support of claims by presented evidence. No assessment of formatting or editorial fit.
- **Shared manuscript claim summary** The authors propose that Tau diffusion along microtubules emerges from the heterogeneous translational behaviors of multiple weakly coupled MT-interacting subdomains, with the proline-rich region acting as a persistent anchor and the MT-binding region contributing most translational displacement, mediated by flexible, charged tubulin C-terminal tails.
- **Visible evidence base** Abstract, full methods section, results section with figure references, discussion, and supplementary material references. No actual figures, tables, or supplementary files were provided.
- **Missing materials affecting confidence** All figures, tables, and supplementary files referenced in the text are absent. Experimental data from prior studies cited for comparison are not available. Simulation parameter files and analysis code are not provided.

## Reviewer
- **Overall assessment** The manuscript addresses a significant and timely question in the field of microtubule-associated protein dynamics. The authors employ coarse-grained molecular dynamics simulations to propose a mechanistic model of Tau diffusion involving distinct functional roles for the PRR and MTBR domains. The conceptual framework is interesting and potentially impactful. However, the absence of all figures, tables, and supplementary materials severely limits the ability to evaluate the validity of the claims. The methodological descriptions are detailed but several key analyses and validations cannot be assessed. The manuscript is well-written and logically structured, but the evidence base as provided is insufficient to fully establish the proposed mechanism.
- **Who would be interested in the results, and why** Researchers studying microtubule-associated proteins, intrinsically disordered proteins, facilitated diffusion mechanisms on biological polymers, and computational biophysics of protein-polymer interactions. The proposed division of labor between anchoring and translocating domains could inform studies of other multivalent IDPs and their interactions with cytoskeletal elements.
- **Major strengths** The manuscript addresses a fundamental mechanistic question with clear significance. The use of full-length Tau at domain and subdomain resolution is appropriate. The systematic perturbation approach (charge neutralization, tail stiffening) is well-designed to dissect contributions of specific interactions. The connection to broader principles of protein diffusion on biological polymers is thoughtful and potentially generalizable.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence completeness
  - **Claim pointer** The claim that Tau diffusion emerges from heterogeneous translational behaviors of multiple weakly coupled MT-interacting subdomains, with specific diffusion coefficients for full-length Tau (D = 0.061 μm²/s), PRR (D = 0.038 μm²/s), and MTBR (D = 0.093 μm²/s).
  - **Evidence pointer** Results section, Figures B, C, and D (figures not provided)
  - **Concern** All quantitative results, including diffusion coefficients, contact probabilities, and conformational analyses, are presented only as figure references. None of the actual data, plots, or statistical analyses are visible. The reader cannot verify the magnitude of the reported effects, the quality of the fits, or the statistical significance of the differences between domains.
  - **Why it matters** The central claims of the manuscript rest entirely on these quantitative results. Without access to the figures, the validity of the diffusion coefficient measurements, the contact probability distributions, and the conformational landscape analysis cannot be independently assessed. This is a fundamental barrier to evaluating the manuscript's conclusions.
  - **Resolution test** Provide all figures and tables with appropriate axis labels, error bars, and statistical annotations. The diffusion coefficient values should be shown with their distributions across replicates, not just means and standard deviations.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Methodological validation
  - **Claim pointer** The claim that the CG-MD simulations reproduce experimentally observed Tau diffusion behavior, specifically the increase in diffusion coefficient with increasing ionic strength from 0.050 μm²/s at 10 mM to 0.098 μm²/s at 40 mM.
  - **Evidence pointer** Methods section "Simulation Setup", Results section, Figure S2 (not provided)
  - **Concern** The manuscript states that the simulations reproduce the experimental diffusion coefficient to within 2.5-fold and its increase with ionic strength, but no direct comparison to experimental data is shown. The experimental value of 0.153 μm²/s is cited from prior work, but the simulated values at comparable ionic strength are not directly compared in a quantitative manner. The time-mapping procedure (effective time unit of approximately 50 ps) is stated but not validated for this specific system.
  - **Why it matters** The credibility of the simulation results depends on demonstrating that the CG model produces quantitatively reasonable behavior. Without a clear validation against experimental data, the reported diffusion coefficients and the mechanistic conclusions drawn from them remain uncertain.
  - **Resolution test** Provide a direct comparison plot of simulated versus experimental diffusion coefficients across ionic strengths. Justify the time-mapping procedure with reference to specific validation tests or prior applications.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** No
  - **Axis** Statistical rigor
  - **Claim pointer** The claim that coordinated movements account for approximately 20% of all detected events, with codirectional movements at 13% and counter-directional movements at 6%.
  - **Evidence pointer** Results section, Figure D (not provided)
  - **Concern** The classification of movement events into independent, codirectional, and counter-directional categories relies on a threshold for what constitutes a "coordinated" event (within 50 simulation frames). The sensitivity of the results to this threshold is not discussed. Additionally, the statistical significance of the difference between 13% and 6% is not assessed.
  - **Why it matters** The claim of weak coupling between PRR and MTBR movements is a key part of the proposed mechanism. If the classification threshold substantially affects the proportions, the conclusion about weak coupling could be an artifact of the analysis parameters.
  - **Resolution test** Provide a sensitivity analysis of the event classification threshold. Include confidence intervals or statistical tests for the proportions of event types.
  - **Concern ID** R1-M4
  - **Severity** Major
  - **Blocking** No
  - **Axis** Model limitations
  - **Claim pointer** The claim that the proposed mechanism provides a general framework for understanding how multivalent IDPs achieve efficient diffusion without dissociation.
  - **Evidence pointer** Discussion section
  - **Concern** The simulations use a single Tau molecule on a single protofilament, excluding lateral interactions, lattice defects, and competition from other proteins. The authors acknowledge this limitation but argue it is unlikely to alter the qualitative mechanism. However, the generalization to a "general framework" for multivalent IDPs may be premature given the specific system studied and the simplified model.
  - **Why it matters** The broader significance of the work depends on the generality of the proposed mechanism. Without testing the model under more complex conditions or in other IDP systems, the claim of generalizability is speculative.
  - **Resolution test** Moderate the language regarding generalizability, or provide additional simulations with more complex conditions (e.g., multiple Tau molecules, full MT lattice) to support the broader claims.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity
  - **Affected element** Methods section "Diffusion Analysis along the Protofilament"
  - **Evidence pointer** Methods section
  - **Issue** The description of how diffusion coefficients are extracted from MSD curves states linear regression over time lags of 30-80 frames, but the rationale for this specific range is not provided. The choice of time lag range can significantly affect the estimated diffusion coefficient.
  - **Required correction** Justify the choice of time lag range or show that the results are robust to this choice.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Completeness
  - **Affected element** Results section "Tau Samples a Continuous Conformational Landscape"
  - **Evidence pointer** Results section, Figure S1 (not provided)
  - **Issue** The manuscript states that phosphorylation shifted the dominant free-energy minimum toward more compact conformations, but the magnitude of this effect and its statistical significance are not described in the text.
  - **Required correction** Provide quantitative details of the phosphorylation-induced shift, including effect size and uncertainty.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Interpretation
  - **Affected element** Discussion section
  - **Evidence pointer** Discussion section
  - **Issue** The authors speculate that the "kiss-and-hop" behavior of Tau in neurons may involve MTBR-driven scanning with PRR-mediated transient attachment. This speculation is reasonable but is presented without discussion of alternative interpretations or how it could be tested.
  - **Required correction** Briefly discuss how this hypothesis could be experimentally tested, or acknowledge alternative interpretations.
  - **Concern ID** R1-m4
  - **Severity** Minor
  - **Axis** Technical detail
  - **Affected element** Methods section "Electrostatic Interaction Analysis"
  - **Evidence pointer** Methods section
  - **Issue** The Debye-Hückel potential parameters are not fully specified. The dielectric constant, ionic strength dependence, and any cutoff or smoothing parameters are not stated.
  - **Required correction** Provide complete parameter values for the electrostatic model.
  - **Concern ID** R1-m5
  - **Severity** Minor
  - **Axis** Reproducibility
  - **Affected element** Methods section "Simulation Setup"
  - **Evidence pointer** Methods section
  - **Issue** The manuscript states that additional details of the model can be found in a reference, but the specific version of the model and any modifications made for this study are not described.
  - **Required correction** Describe any modifications to the referenced model or state explicitly that the model is used without modification.

## Technical failings that need to be addressed before the case is established
- R1-M1: Absence of all figures and tables prevents verification of quantitative claims.
- R1-M2: Lack of direct validation of simulated diffusion coefficients against experimental data.
- R1-M3: Sensitivity of event classification to analysis parameters not assessed.

## Risk / unsupported claims
- The claim that the proposed mechanism constitutes a "general framework" for multivalent IDP diffusion is not supported by the evidence presented, which is limited to a single system under simplified conditions.
- The claim that phosphorylation at six AD-associated sites increased Tau diffusion is referenced only to a supplementary figure that was not provided.
- The speculation regarding "kiss-and-hop" behavior in neurons is presented without direct evidence or a clear experimental test.
- The statement that the simulations reproduce experimental diffusion coefficients "to within 2.5-fold" is not substantiated with a direct comparison.
- The claim that stiffening the tails weakened PRR anchoring is stated but the quantitative effect is not described in the text.

## Assessment against Nature-style criteria
- **Originality** The proposed division of labor between PRR and MTBR in Tau diffusion is a novel conceptual contribution that extends prior work on multivalent IDP interactions. The mechanistic model is distinct from simple rigid-body sliding or uniform electrostatic interactions.
- **Scientific importance** Understanding how IDPs achieve efficient one-dimensional diffusion while maintaining association is a fundamental question in molecular biophysics. The results could have implications for understanding Tau function in neurons and potentially other IDP-microtubule systems.
- **Interdisciplinary readership** The topic bridges biophysics, cell biology, and computational chemistry. The findings would be of interest to researchers in these fields, though the technical nature of the methods may limit accessibility to a broader audience.
- **Technical soundness** The methodological approach is appropriate and the simulation design is thoughtful. However, the inability to assess the actual data due to missing figures and the lack of direct experimental validation are significant technical weaknesses that must be addressed.
- **Readability for nonspecialists** The manuscript is clearly written and the logical flow is easy to follow. The introduction and discussion effectively contextualize the work. However, some methodological details may be challenging for readers without a computational biophysics background.

## Recommendation posture
Supportive if technical concerns are resolved. The conceptual framework is interesting and potentially significant, but the current submission cannot be fully evaluated due to the absence of all figures and tables. The authors must provide the complete data and address the validation and statistical rigor concerns before the proposed mechanism can be considered established.