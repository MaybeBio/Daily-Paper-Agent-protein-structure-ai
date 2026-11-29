## Review setup
- **Input scope** Abstract and significance statement only
- **Assessment boundary** Claims and evidence presented in the supplied abstract and significance statement; no methods, figures, tables, or supplementary material were provided
- **Shared manuscript claim summary** The authors state that the conformational landscape of 7SK SL-1 changes dramatically with pH and Mg²⁺, that these two factors act orthogonally to favor base triple formation, and that the dynamic behavior of base triples may modulate 7SK-HEXIM interactions and transcriptional output. They further claim that combining MD simulations, free energy calculations, NMR, and SAXS provides an atomic-level framework for how environmental factors reshape biomolecular free energy surfaces.
- **Visible evidence base** Abstract text and significance statement only; no quantitative results, experimental details, or statistical measures are visible
- **Missing materials affecting confidence** Full manuscript, methods section, all figures and tables, simulation parameters, NMR and SAXS experimental protocols, free energy calculation details, and any statistical analyses

## Reviewer
- **Overall assessment** The abstract presents a compelling and timely question regarding the mechanistic basis of base triple formation in 7SK SL-1, with a strong multidisciplinary approach that is well suited to the problem. However, the supplied material contains no quantitative evidence to support the central claims of orthogonal pH and Mg²⁺ effects, dramatic conformational landscape changes, or the proposed regulatory mechanism. The claims are plausible but currently unverifiable from the provided text. The significance statement overreaches relative to what the abstract demonstrates, particularly in claiming a "framework" for reshaping biomolecular free energy surfaces without presenting any free energy data.
- **Who would be interested in the results, and why** Structural biologists and biophysicists studying RNA conformational dynamics, researchers in transcription regulation who focus on 7SK and P-TEFb biology, and computational chemists interested in ion and pH effects on nucleic acid structure. The work could also appeal to method developers combining simulation with solution-state biophysics, given the integration of MD, NMR, and SAXS.
- **Major strengths** The research question is well defined and mechanistically important. The combination of complementary techniques (MD, free energy calculations, NMR, SAXS) is appropriate for deconvoluting coupled environmental factors. The focus on protonated base triples and their role in protein binding is a timely and underexplored area. The orthogonal design of pH and Mg²⁺ perturbation is conceptually clean.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** The abstract provides no quantitative data, no error estimates, no comparison between simulation and experiment, and no demonstration that the proposed orthogonal effects are statistically distinguishable from coupled or synergistic effects. Without these, the central claims cannot be evaluated.
- **Assessment against Nature-style criteria** Originality is high, as the specific deconvolution of pH and Mg²⁺ effects on 7SK SL-1 base triples is not previously reported. Scientific importance is potentially high given the regulatory role of 7SK, but the significance statement overstates the generalizability of the findings. Interdisciplinary readership is plausible given the combination of simulation and biophysics, but the abstract does not yet make the case accessible to nonspecialists in terms of what was actually measured. Technical soundness cannot be assessed from the supplied material. Readability for nonspecialists is adequate at the level of the abstract, though the significance statement uses jargon without sufficient context.
- **Recommendation posture** Currently not established from the provided evidence. The approach is promising and the question is important, but the abstract alone does not provide sufficient quantitative support for the central claims. A full manuscript with data would be required to assess whether the case can be made.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "We find that the conformational landscape of 7SK SL-1 dramatically changes depending on the pH and presence of Mg 2+ , and that pH and Mg 2+ act orthogonally to favor the formation of base triples."
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract asserts dramatic landscape changes and orthogonal effects of pH and Mg²⁺ without presenting any quantitative measure of these changes, such as free energy differences, population shifts, or statistical comparisons. No data are shown to support the claim of orthogonality, which requires demonstrating that the effects are independent rather than synergistic or antagonistic.
- **Why it matters** The central mechanistic conclusion of the paper rests on the orthogonal action of pH and Mg²⁺. Without quantitative evidence, the claim is unfalsifiable from the supplied material and cannot be distinguished from alternative models where the two factors interact.
- **Resolution test** Provide free energy differences or population fractions for base triple formation under at least four conditions (pH low/high crossed with Mg²⁺ absent/present), with error estimates and a statistical test for interaction effects.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Claim-evidence alignment
- **Claim pointer** "We combine molecular dynamics (MD) simulations, free energy calculations, nuclear magnetic resonance (NMR), and small angle X-ray scattering (SAXS) to conduct a detailed investigation into the mechanism and dynamics of base triple formation in 7SK SL-1, and deconvolute the effects of pH and Mg 2+ ."
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract claims a detailed investigation using four techniques but provides no indication of how each technique contributed to the conclusions. There is no mention of which specific NMR observables were measured, what SAXS parameters were derived, how simulations were validated against experiment, or whether the free energy calculations were corroborated by the experimental data.
- **Why it matters** For a multidisciplinary study, the value lies in the integration and cross-validation of methods. Without showing how the techniques inform each other, the reader cannot assess whether the conclusions are robust or whether the techniques merely provide parallel but unconnected observations.
- **Resolution test** In the full manuscript, clearly map each technique to specific results and show at least one quantitative cross-validation between simulation and experiment, such as comparing calculated and measured chemical shifts or SAXS profiles.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Scope of inference
- **Claim pointer** "We discuss how the dynamic behavior of the base triples may provide a means for 7SK to regulate its interactions with HEXIM, modulating the transcriptional output of RNA polymerase II."
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract extends the findings to a regulatory mechanism involving HEXIM binding and transcriptional modulation, but the study is performed "free of protein partners" as stated in the significance statement. No data are presented to connect the observed conformational behavior to functional outcomes in the presence of HEXIM or in a transcriptional context.
- **Why it matters** The functional implications are the primary motivation for the work, but the leap from isolated RNA conformational dynamics to transcriptional regulation is substantial and requires at least a plausible structural or biochemical link. Without any experimental evidence of altered HEXIM binding or transcriptional activity, this claim is speculative.
- **Resolution test** Either temper the claim to a hypothesis for future work, or provide additional data such as HEXIM binding assays under the same pH and Mg²⁺ conditions, or structural evidence that the base triple conformations directly affect the binding interface.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract wording
- **Evidence pointer** Abstract, location not provided
- **Issue** The phrase "act orthogonally" is used without definition. In biophysical contexts, orthogonal can mean independent, but it can also imply perpendicular in a geometric sense. The intended meaning should be explicit.
- **Required correction** Replace with "act independently" or define "orthogonally" as "without significant cross-talk between the two factors."

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Methods description
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract does not specify the range of pH values or Mg²⁺ concentrations tested, nor the RNA construct used (e.g., full-length SL-1 vs. truncated variants). This information is essential for interpreting the claims.
- **Required correction** Include the specific pH range and Mg²⁺ concentrations in the abstract or ensure they are prominently stated in the full manuscript.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Precision
- **Affected element** Significance statement
- **Evidence pointer** Significance statement, location not provided
- **Issue** The significance statement claims a "framework for how environmental factors can dramatically reshape biomolecular free energy surfaces," which is a broad generalization from a single RNA system. This overstates the scope of the findings.
- **Required correction** Qualify the claim by specifying that the framework applies to 7SK SL-1 and potentially related RNA systems, rather than implying general applicability to all biomolecules.

## Risk / unsupported claims
- The claim of "dramatic" conformational landscape changes is unsupported without quantitative population or free energy data.
- The claim of orthogonal pH and Mg²⁺ effects is unsupported without a statistical interaction test.
- The claim that base triple dynamics "may provide a means for 7SK to regulate its interactions with HEXIM" is speculative and not supported by any data in the supplied material.
- The significance statement's claim of a general framework for reshaping biomolecular free energy surfaces is not supported by the abstract alone.
- The assertion that the study "deconvolutes" the effects of pH and Mg²⁺ is not verifiable without seeing the experimental design and analysis.