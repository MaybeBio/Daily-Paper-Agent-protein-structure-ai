## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as presented in the abstract, without access to full methods, simulation details, or quantitative results
- **Shared manuscript claim summary** The authors propose a molecular mechanism for Tau diffusion along microtubules based on coarse-grained molecular dynamics simulations. They claim that diffusion emerges from heterogeneous translational behaviors of multiple weakly coupled MT-interacting subdomains, with proline-rich regions acting as persistent anchors and MT-binding repeats contributing most net displacement. They further claim that electrostatic perturbations act locally, that both charge and flexibility of tubulin C-terminal tails are essential, and that Tau segments transiently wrap around individual CTTs to remain attached while rearranging.
- **Visible evidence base** Abstract text only. No figures, tables, methods, simulation parameters, or quantitative data were provided.
- **Missing materials affecting confidence** Full manuscript, simulation methodology, force field parameters, system setup, validation details, quantitative diffusion coefficients, statistical analyses, and all figures and tables

## Reviewer

- **Overall assessment** The abstract presents a plausible and potentially interesting mechanistic model for Tau diffusion on microtubules, with a level of subdomain resolution that could be valuable to the field. However, the evidence base available for this review is limited to the abstract, which precludes verification of the central claims. The mechanistic decomposition into anchor and displacement contributions is conceptually appealing, but the abstract does not provide sufficient quantitative detail to assess the robustness of this interpretation. The claim of local regulation by electrostatic perturbation and the wrapping mechanism around CTTs are intriguing but require careful validation that cannot be evaluated from the supplied material.
- **Who would be interested in the results, and why** Researchers studying microtubule-associated proteins, intrinsically disordered proteins, one-dimensional diffusion mechanisms on biopolymers, and the biophysics of protein-DNA or protein-filament interactions more broadly. The work could also interest those developing coarse-grained simulation approaches for disordered protein systems.
- **Major strengths** The abstract offers a subdomain-resolved mechanistic picture that goes beyond prior descriptions of Tau diffusion. The proposed division of labor between proline-rich regions as anchors and MT-binding repeats as displacement contributors is a testable and conceptually clear framework. The inclusion of CTT charge and flexibility as separate essential factors adds mechanistic nuance. The wrapping mechanism provides a physical explanation for how persistent association and mobility can be reconciled.
- **Major Concerns** 
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** The claim that Tau diffusion emerges from heterogeneous translational behaviors of multiple weakly coupled MT-interacting subdomains, with PRRs as persistent anchors and MT-binding repeats contributing most net displacement
  - **Evidence pointer** Abstract only, location not provided
  - **Concern** The abstract asserts a specific decomposition of diffusive behavior into subdomain contributions but provides no quantitative metrics such as diffusion coefficients, mean squared displacements, correlation times, or comparative magnitudes of subdomain displacements. Without these, the assignment of "persistent anchor" versus "net displacement" roles cannot be evaluated. The term "weakly coupled" is also not defined operationally.
  - **Why it matters** The central mechanistic claim rests on this subdomain decomposition. If the coupling strength or the relative contributions are not robustly quantified, the proposed mechanism may be an artifact of the specific coarse-grained model or analysis approach rather than a general property of Tau.
  - **Resolution test** Provide quantitative measures of per-subdomain mean squared displacement, residence times, and cross-correlation functions, with error bars and statistical comparisons across independent simulation replicates. Define "weakly coupled" with a specific metric such as a correlation coefficient or coupling energy threshold.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** The claim that electrostatic perturbations primarily altered the dynamics of the directly perturbed domain, supporting a locally regulated mechanism
  - **Evidence pointer** Abstract only, location not provided
  - **Concern** The abstract states that electrostatic perturbations affected mainly the directly perturbed domain, but no details are given about which perturbations were applied, how many were tested, what the magnitude of effects was, or how "primarily" was determined. The possibility of compensatory or indirect effects in other domains is not addressed.
  - **Why it matters** The local regulation claim is used to support a specific mechanistic picture. If perturbations propagate to other domains in ways not captured by the chosen metrics, the conclusion of locality could be misleading. The claim also has implications for how Tau function might be modulated in cellular contexts.
  - **Resolution test** Show perturbation-response matrices for all domains under each electrostatic perturbation, with quantitative effect sizes and statistical significance. Demonstrate that effects on non-targeted domains are within noise or substantially smaller than effects on the targeted domain.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** The claim that both the charge and the flexibility of the CTTs were essential, with neutralizing beta-tubulin tails having the strongest effect and stiffening tails weakening PRR anchoring
  - **Evidence pointer** Abstract only, location not provided
  - **Concern** The abstract reports qualitative outcomes of CTT charge neutralization and stiffening but does not provide quantitative comparisons, such as fold-changes in binding affinity or diffusion coefficients. The claim that charge neutralization had the "strongest effect" implies a comparison across perturbation types, but the comparator set is not specified.
  - **Why it matters** The essentiality claim for both charge and flexibility is a key mechanistic conclusion. Without quantitative effect sizes and a clear comparison framework, the relative importance of these factors cannot be assessed, and the claim may overstate the distinctness of their roles.
  - **Resolution test** Provide quantitative binding and mobility metrics for wild-type, charge-neutralized, and stiffened CTT conditions, with statistical comparisons. Specify the full set of perturbations tested and justify why the chosen comparators establish "strongest effect."
  - **Concern ID** R1-M4
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** The claim that Tau segments transiently wrap around individual CTTs, allowing them to remain attached while rearranging
  - **Evidence pointer** Abstract only, location not provided
  - **Concern** The wrapping mechanism is presented as a finding, but the abstract provides no structural or dynamical evidence for wrapping, such as contact maps, wrapping angles, occupancy times, or comparison to non-wrapping configurations. The functional link between wrapping and the ability to remain attached while rearranging is asserted rather than demonstrated.
  - **Why it matters** The wrapping mechanism is a distinctive and potentially important contribution. If not rigorously characterized, it may be an interpretation of simulation trajectories that could also be described by other models, such as transient electrostatic tethering without full wrapping.
  - **Resolution test** Provide quantitative characterization of wrapping events, including definition criteria, frequency, duration, and structural metrics. Show that wrapping correlates with retention and that its removal or disruption impairs the described behavior.
- **Minor Comments** 
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Readability for nonspecialists
  - **Affected element** Terminology
  - **Evidence pointer** Abstract, location not provided
  - **Issue** The term "partially coordinated yet asynchronous diffusion mechanism" is vague and could be interpreted in multiple ways.
  - **Required correction** Define "partially coordinated" and "asynchronous" with specific observables, such as correlation times or phase relationships between subdomain motions.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Scientific importance
  - **Affected element** Contextualization
  - **Evidence pointer** Abstract, location not provided
  - **Issue** The abstract does not state how these findings differ from or advance prior models of Tau diffusion or one-dimensional search mechanisms on microtubules.
  - **Required correction** Add a sentence in the abstract or introduction that explicitly contrasts the proposed mechanism with existing models and states the novel contribution.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Technical soundness
  - **Affected element** Model validation
  - **Evidence pointer** Abstract, location not provided
  - **Issue** No mention is made of how the coarse-grained model was validated against experimental data or atomistic simulations.
  - **Required correction** Include a brief statement in the abstract or methods about model validation, such as comparison to experimental diffusion coefficients or binding affinities.
  - **Concern ID** R1-m4
  - **Severity** Minor
  - **Axis** Interdisciplinary readership
  - **Affected element** Biological relevance
  - **Evidence pointer** Abstract, location not provided
  - **Issue** The abstract does not discuss the potential functional implications of the proposed mechanism for Tau biology, such as its role in microtubule stabilization or in pathological aggregation.
  - **Required correction** Add a sentence on the broader biological significance of the mechanism, which would broaden reader interest.

## Technical failings that need to be addressed before the case is established

R1-M1, R1-M2, R1-M3, R1-M4. The abstract alone does not provide sufficient quantitative evidence to establish the proposed mechanism. All four major concerns relate to the absence of verifiable quantitative support for the central claims.

## Assessment against Nature-style criteria

- **Originality** The subdomain-resolved mechanistic decomposition and the wrapping mechanism appear potentially original, but the abstract does not provide enough detail to confirm novelty relative to prior simulation studies of Tau or other IDPs on microtubules.
- **Scientific importance** The question of how IDPs reconcile stable association with efficient one-dimensional search is of broad significance. If the mechanism is robustly established, it could inform understanding of Tau function and general principles of IDP-filament interactions.
- **Interdisciplinary readership** The topic bridges biophysics, cell biology, and computational chemistry. The abstract is written in a way that is largely accessible, though some terms could be clarified for nonspecialists.
- **Technical soundness** Not assessable from the abstract. The absence of simulation details, quantitative results, and validation prevents evaluation of technical rigor.
- **Readability for nonspecialists** The abstract is generally clear and well structured, but the mechanistic claims would benefit from more explicit definitions and contextualization.

## Recommendation posture

Currently not established from the provided evidence. The proposed mechanism is interesting and plausible, but the abstract alone does not provide the quantitative and methodological detail required to verify the central claims. A full review of the manuscript would be needed to assess whether the simulation evidence supports the conclusions. If the full manuscript provides robust quantitative support for the subdomain decomposition, local regulation, CTT charge and flexibility roles, and the wrapping mechanism, the work could be a valuable contribution to the field.

## Risk / unsupported claims

- The subdomain decomposition into persistent anchors and net displacement contributors is unsupported without quantitative per-subdomain dynamics.
- The claim of local regulation by electrostatic perturbation is unsupported without perturbation-response data.
- The essentiality of both CTT charge and flexibility is unsupported without quantitative effect sizes and comparator sets.
- The wrapping mechanism is unsupported without structural and dynamical characterization.
- The claim that the mechanism reconciles persistent association with efficient exploration is an interpretive conclusion that cannot be evaluated from the abstract.
- The generalizability to "multivalent intrinsically disordered proteins" is an extrapolation beyond the specific system studied and is not supported by the abstract.