## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no access to full text, figures, tables, or supplementary material
- **Shared manuscript claim summary** The authors combine template-assisted AlphaFold2 structure prediction, atomistic molecular dynamics simulations, dynamic light scattering (DLS), and energy-dispersive X-ray spectroscopy (EDS) to investigate how ion-specific interactions modulate fibrinogen conformational dynamics and interfacial organisation, with implications for thrombin-independent self-assembly.
- **Visible evidence base** Abstract text only; no figures, tables, methods, or supplementary data provided
- **Missing materials affecting confidence** Full manuscript, all figures and tables, methods descriptions, simulation parameters, experimental protocols, statistical analyses, and supplementary information

## Reviewer

- **Overall assessment** The abstract presents a potentially interesting integration of computational and experimental approaches to address a relevant question in protein self-assembly. The central claim, that thrombin-independent fibrinogen self-assembly is regulated by the interplay between local conformational accessibility, ion-specific interfacial organisation, and cooperative intermolecular association, is plausible but cannot be adequately evaluated from the abstract alone. Several statements lack quantitative support, and one apparent typo ("physicochemically egulated") suggests the manuscript may not yet be fully polished. The work could be of interest to the biophysics and biomaterials communities, but the evidence base provided is insufficient to assess technical soundness or the strength of the conclusions.
- **Who would be interested in the results, and why** Researchers studying protein self-assembly, fibrinogen biophysics, biomaterial design, and ion-specific effects on protein behaviour. The full-length atomistic model of fibrinogen could serve as a resource for computational studies of fibrinogen interactions. The findings may also be relevant to those investigating thrombin-independent fibrin formation in pathological or biomimetic contexts.
- **Major strengths** The combination of computational prediction, atomistic simulation, and experimental characterisation is a commendable multi-scale approach. The explicit consideration of the αC region, which is often challenging to model due to its flexibility, is a notable strength. The authors also appear to address a subtle point, namely that local αC-domain dissociation does not necessarily equate to global molecular extension, which is a useful conceptual distinction.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** The abstract claims that "phosphate-containing environments exhibited pronounced, conformation-dependent ion adsorption at assembly-relevant regions without consistently inducing αC-domain dissociation."
  - **Evidence pointer** Location not provided
  - **Concern** This is a central mechanistic claim, but the abstract provides no quantitative data, no simulation trajectories, no binding affinities, no occupancy values, and no experimental validation of this specific point. The phrase "without consistently inducing" is vague and does not convey the magnitude or variability of the effect.
  - **Why it matters** The claim is central to the proposed regulatory mechanism. Without quantitative support, the reader cannot assess whether the effect is robust, statistically significant, or biologically meaningful.
  - **Resolution test** Provide quantitative measures of ion adsorption (for example, radial distribution functions, coordination numbers, or residence times) and αC-domain conformational metrics (for example, radius of gyration or end-to-end distance distributions) across multiple simulation replicates and ionic conditions, with statistical comparisons.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** The abstract claims that "calculated elemental ratios accounting for persistently associated ions and water reproduced the salt-dependent trends observed by EDS."
  - **Evidence pointer** Location not provided
  - **Concern** No numerical values, no comparison metrics, no error estimates, and no description of how the calculation was performed are provided. The term "reproduced" implies quantitative agreement, but the abstract does not state the degree of agreement or the statistical significance of the match.
  - **Why it matters** This is the key experimental validation of the computational model. Without quantitative comparison, the claim of agreement is unverifiable.
  - **Resolution test** Provide a figure or table comparing calculated and measured elemental ratios across all tested salt conditions, including error bars, correlation coefficients, or other goodness-of-fit metrics.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** The abstract claims that "hydrodynamic calculations demonstrated that local αC-domain dissociation is not necessarily accompanied by global molecular extension, suggesting that the experimentally observed salt-dependent changes in hydrodynamic radius may additionally reflect intermolecular association."
  - **Evidence pointer** Location not provided
  - **Concern** The abstract does not describe the hydrodynamic calculation method, the range of conformations sampled, or the comparison between calculated and experimental hydrodynamic radii. The suggestion that intermolecular association contributes to the experimental observations is presented as a possibility, but no direct evidence for association is provided in the abstract.
  - **Why it matters** This claim distinguishes between two competing interpretations of the experimental data. Without supporting evidence, the interpretation remains speculative.
  - **Resolution test** Provide a description of the hydrodynamic calculations, a comparison of calculated versus experimental hydrodynamic radii for multiple salt conditions, and direct evidence for intermolecular association (for example, concentration-dependent DLS measurements or sedimentation data).
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity and precision
  - **Affected element** Abstract, final sentence
  - **Evidence pointer** Location not provided
  - **Issue** The phrase "physicochemically egulated" appears to contain a typo, likely "regulated."
  - **Required correction** Correct the typo to "regulated."
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Clarity and precision
  - **Affected element** Abstract, claim regarding conformational states
  - **Evidence pointer** Location not provided
  - **Issue** The statement "Reconstruction of the complete six-chain fibrinogen molecule revealed compact, extended and asymmetric intermediate conformations" is descriptive but does not indicate the relative populations, the conditions under which each conformation was observed, or the criteria used to classify them.
  - **Required correction** Provide quantitative descriptors of the conformational ensemble, such as population fractions, free-energy differences, or representative structural metrics, and specify the ionic conditions under which each state was observed.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Clarity and precision
  - **Affected element** Abstract, methodological description
  - **Evidence pointer** Location not provided
  - **Issue** The abstract states that "template-assisted AlphaFold2 structure prediction" was used, but does not clarify what template was used or why template assistance was necessary given that AlphaFold2 typically operates without explicit templates.
  - **Required correction** Briefly clarify the role of the template in the prediction workflow, or rephrase to accurately describe the method used.
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3. The central mechanistic claims regarding ion adsorption, αC-domain dissociation, and the agreement between calculated and experimental elemental ratios are not quantitatively supported in the abstract. The hydrodynamic interpretation is presented without sufficient methodological detail or direct evidence for intermolecular association.
- **Assessment against Nature-style criteria** Originality: The combination of full-length fibrinogen modelling with ion-specific interfacial analysis appears novel, but the abstract does not clearly differentiate this work from prior computational studies of fibrinogen. Scientific importance: The question of how ionic environment regulates fibrinogen self-assembly is of interest, but the broader significance is not fully articulated. Interdisciplinary readership: The work spans computational biophysics, protein chemistry, and materials science, which could appeal to a broad audience, but the abstract is written in a way that may be dense for nonspecialists. Technical soundness: Cannot be assessed from the abstract alone; no methodological details, validation metrics, or statistical analyses are provided. Readability for nonspecialists: The abstract is generally readable but uses field-specific terminology without sufficient context, and the logical flow from simulation to experiment to conclusion is compressed.
- **Recommendation posture** Currently not established from the provided evidence. The abstract presents a plausible and potentially interesting story, but the central claims are not quantitatively supported in the visible material. A full assessment requires access to the complete manuscript, figures, and supplementary data.

## Risk / unsupported claims

- The claim that phosphate-containing environments exhibit "pronounced, conformation-dependent ion adsorption at assembly-relevant regions" is unsupported in the abstract, as no quantitative adsorption data are provided.
- The claim that calculated elemental ratios "reproduced" EDS trends is unsupported, as no numerical comparison is given.
- The suggestion that salt-dependent changes in hydrodynamic radius "may additionally reflect intermolecular association" is speculative and not directly evidenced in the abstract.
- The classification of fibrinogen conformations as "compact, extended and asymmetric intermediate" is descriptive only, with no quantitative criteria or population data provided.
- The overall conclusion that "thrombin-independent fibrinogen self-assembly is regulated by the interplay between local conformational accessibility, ion-specific interfacial organisation and cooperative intermolecular association" is a synthesis of the above claims and inherits their lack of quantitative support in the abstract.