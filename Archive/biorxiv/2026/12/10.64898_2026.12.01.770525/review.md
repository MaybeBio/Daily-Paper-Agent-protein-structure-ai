## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no figures, methods, or supplementary material were provided
- **Shared manuscript claim summary** The authors use enhanced-sampling molecular dynamics simulations to reconstruct activation free-energy landscapes of CCR5 in apo, antagonist-bound ([5P7]CCL5), and superagonist-bound ([6P4]CCL5) states. They identify the W248 6×48 -Y251 6×51 region as a ligand-sensitive allosteric control point. A Y251A mutation flattens the [6P4]CCL5-bound landscape, reduces chemokine binding affinity, preserves calcium signaling, and impairs arrestin-2 recruitment. The authors propose a workflow for interrogating experimentally elusive conformational ensembles.
- **Visible evidence base** Abstract text only; no figures, tables, methods, or supplementary data were provided
- **Missing materials affecting confidence** Full manuscript, methods details, simulation parameters, force field choices, convergence criteria, experimental protocols, statistical analyses, and all figures and tables

## Reviewer
- **Overall assessment** The abstract presents a potentially interesting integration of computational and experimental approaches to dissect ligand-specific activation mechanisms in CCR5. The identification of a specific structural region as a mechanistic control point is plausible and could be of interest to the GPCR community. However, the abstract alone provides insufficient detail to evaluate the technical rigor of the simulations, the robustness of the free-energy calculations, or the strength of the experimental support. Several claims, particularly regarding landscape flattening and signaling selectivity, require careful scrutiny of the underlying data. The work is potentially significant but not yet established from the provided material.
- **Who would be interested in the results, and why** Researchers studying GPCR activation mechanisms, chemokine receptor biology, biased agonism, and allosteric regulation. The methodological workflow for interrogating experimentally elusive conformational ensembles may also interest computational biologists developing enhanced-sampling approaches for membrane proteins.
- **Major strengths** The study addresses a relevant question about how ligands reshape the thermodynamic landscape of GPCR activation. The combination of enhanced-sampling simulations with mutational and functional experiments is a strong design. The identification of a specific structural region as a control point provides a testable hypothesis. The use of two engineered CCL5 variants differing only in the N-terminus is a clean comparative design.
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
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3
- **Assessment against Nature-style criteria**  
  Originality: The approach of combining enhanced-sampling simulations with mutational analysis to map ligand-specific activation landscapes is not entirely new, but the specific focus on CCR5 and the identification of a novel control point may offer a fresh contribution. Scientific importance: The findings could have implications for understanding chemokine receptor signaling selectivity and for drug design, but the significance depends on the robustness of the evidence. Interdisciplinary readership: The work bridges computational biophysics and cell biology, which could appeal to a broad audience if clearly presented. Technical soundness: Cannot be fully assessed from the abstract; the lack of methodological detail is a major limitation. Readability for nonspecialists: The abstract is reasonably clear but uses specialized terminology that may require some background knowledge.
- **Recommendation posture** Currently not established from the provided evidence. Supportive if technical concerns are resolved and the full data support the claims.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical soundness  
- **Claim pointer** The authors claim to reconstruct the intrinsic activation free-energy landscapes of CCR5 in apo, [5P7]CCL5-bound, and [6P4]CCL5-bound states using enhanced-sampling molecular dynamics simulations.  
- **Evidence pointer** Abstract, methods not provided  
- **Concern** The abstract provides no details on the simulation methodology, including the enhanced-sampling technique used, force field parameters, system setup, simulation length, or convergence criteria. Without this information, the reliability of the free-energy landscapes cannot be assessed.  
- **Why it matters** Free-energy calculations from molecular dynamics are highly sensitive to methodological choices. Inadequate sampling or force field artifacts can lead to incorrect conclusions about conformational preferences and landscape shapes.  
- **Resolution test** Provide detailed methods including the specific enhanced-sampling approach, convergence metrics, and validation against experimental data. Show that the free-energy estimates are robust across independent simulations.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical soundness  
- **Claim pointer** The authors state that the Y251A substitution flattens the [6P4]CCL5-bound activation landscape and alters conformational preferences extending from the transmembrane chemokine-binding pocket to the intracellular coupling surface.  
- **Evidence pointer** Abstract, figures not provided  
- **Concern** The claim of landscape flattening is quantitative and requires demonstration of statistical significance. The abstract does not indicate how the landscapes were compared, whether error bars were computed, or whether the observed differences exceed simulation uncertainty.  
- **Why it matters** A flattened landscape is a strong mechanistic claim. If the difference is within noise, the conclusion would be unsupported.  
- **Resolution test** Provide quantitative comparison of free-energy differences with uncertainty estimates, and show that the flattening is reproducible across multiple independent simulations.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Evidence strength  
- **Claim pointer** The authors claim that Y251A reduces the apparent binding affinity of both chemokines but retains a robust calcium response to [6P4]CCL5, while arrestin-2 recruitment is strongly impaired.  
- **Evidence pointer** Abstract, experimental methods and data not provided  
- **Concern** The abstract reports functional outcomes without providing quantitative data, statistical analyses, or experimental details. The claim of signaling selectivity is central to the paper's significance, but the evidence is not visible.  
- **Why it matters** The dissociation between calcium signaling and arrestin recruitment is a key finding. Without proper dose-response curves, statistical tests, and appropriate controls, the claim cannot be evaluated.  
- **Resolution test** Provide full experimental details, including binding assays, calcium mobilization assays, arrestin recruitment assays, and statistical analyses. Show that the effects are specific to the Y251A mutation and not due to off-target effects.

- **Concern ID** R1-M4  
- **Severity** Major  
- **Blocking** No  
- **Axis** Interpretation  
- **Claim pointer** The authors identify the W248 6×48 -Y251 6×51 region as a ligand-sensitive element of allosteric communication and a mechanistic control point linking chemokine recognition, CCR5 activation thermodynamics, and signaling selectivity.  
- **Evidence pointer** Abstract, structural analysis not provided  
- **Concern** The causal link between the identified structural region and the observed functional effects is inferred but not directly demonstrated. The abstract does not show whether the W248-Y251 region directly contacts the ligands or whether its mutation affects ligand binding through allosteric rather than direct effects.  
- **Why it matters** The central claim of the paper rests on this structural-functional connection. If the mutation affects ligand binding directly, the interpretation of an allosteric control point would be weakened.  
- **Resolution test** Provide structural analysis showing the position of W248 and Y251 relative to the ligand binding site, and discuss whether the mutation is expected to affect direct contacts. Consider additional mutations or computational analyses to support the allosteric interpretation.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** Abstract text  
- **Evidence pointer** Abstract, location not provided  
- **Issue** The term "intrinsic activation free-energy landscapes" is not defined. It is unclear whether this refers to the potential of mean force along a specific reaction coordinate or a more general free-energy surface.  
- **Required correction** Define the term and specify the reaction coordinate or collective variables used to construct the landscapes.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Completeness  
- **Affected element** Abstract text  
- **Evidence pointer** Abstract, location not provided  
- **Issue** The abstract does not state how the engineered CCL5 variants [5P7]CCL5 and [6P4]CCL5 were generated or validated.  
- **Required correction** Briefly describe the nature of the N-terminal modifications and any prior characterization of these variants.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** Abstract text  
- **Evidence pointer** Abstract, location not provided  
- **Issue** The phrase "conformational preferences extending from the transmembrane chemokine-binding pocket to the intracellular coupling surface" is vague. It is unclear which specific conformational changes were observed.  
- **Required correction** Specify the structural changes observed, such as specific helix movements or side-chain rearrangements.

- **Concern ID** R1-m4  
- **Severity** Minor  
- **Axis** Completeness  
- **Affected element** Abstract text  
- **Evidence pointer** Abstract, location not provided  
- **Issue** The abstract does not mention whether the simulations were validated against known experimental structures of CCR5.  
- **Required correction** State whether the simulated inactive and active states were compared to experimental structures and how well they agree.

## Risk / unsupported claims
- The claim that [6P4]CCL5 stabilizes an active-like ensemble corresponding to the G-protein coupled state is not supported by direct evidence in the abstract. The correspondence to the G-protein coupled state is inferred but not demonstrated.
- The claim that the Y251A mutation flattens the activation landscape is quantitative and cannot be evaluated without the underlying free-energy data.
- The claim that the W248-Y251 region is a "mechanistic control point" linking multiple processes is an interpretation that requires stronger evidence than what is presented in the abstract.
- The general workflow claim that the approach "enables the structural interrogation of experimentally elusive conformational ensembles" is plausible but not demonstrated as a broadly applicable method from the abstract alone.