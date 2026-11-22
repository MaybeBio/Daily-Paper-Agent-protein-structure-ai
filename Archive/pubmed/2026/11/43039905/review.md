## Review setup
- **Input scope** Full manuscript text, including abstract, introduction, results, discussion, methods, and figure legends. Supplementary information referenced but not provided.
- **Assessment boundary** Scientific validity, technical soundness, clarity of claims, and alignment with stated conclusions. No assessment of grammatical style beyond readability for a general scientific audience.
- **Shared manuscript claim summary** The authors present RASSCCoL, a physics-based computational pipeline for designing ligand-binding sites in de novo α-helical bundle scaffolds. They claim rapid, interpretable design validated experimentally for five ligands, with micromolar to sub-micromolar affinities, structural confirmation by X-ray crystallography, and demonstration of modularity via a two-domain FRET construct and live-cell imaging applications.
- **Visible evidence base** Main text figures (Figs. 1–6), methods section, and figure legends. Supplementary figures, tables, and data files are referenced but not available for review.
- **Missing materials affecting confidence** Supplementary Information (all supplementary figures, tables, data files), source data files, PDB validation reports, and reporting summary. These are essential for full assessment of experimental replicates, computational parameters, and structural quality.

## Reviewer
- **Overall assessment** This manuscript describes a computationally efficient and experimentally validated approach to designing small-molecule binding sites in de novo protein scaffolds. The work is timely, given the current emphasis on deep-learning methods, and provides a useful physics-based complement. The key strengths are the speed of the pipeline, the small number of experimentally tested designs, and the clear demonstration of functional utility in cells. However, several technical concerns need to be addressed, particularly regarding the quantitative rigor of binding measurements, the absence of co-crystal structures, and the generalizability claims beyond the specific scaffold family used.
- **Who would be interested in the results, and why** Researchers in computational protein design, de novo protein engineering, and synthetic biology would find this work of direct interest. The demonstrated application to live-cell imaging of subcellular structures broadens the appeal to cell biologists and bioengineers seeking small, stable, genetically encodable fluorescent tags. The active learning component may also interest computational scientists working on sequence-structure-function optimization.
- **Major strengths** 1) The pipeline is genuinely fast and requires minimal user input, addressing a real bottleneck in current design methods. 2) Experimental validation with only 1–4 designs per target is impressive and suggests the computational filters are effective. 3) The structural confirmation of apo forms by X-ray crystallography, with side-chain RMSDs below 0.5 Å, provides strong evidence for design accuracy. 4) The modular two-domain FRET construct and live-cell imaging demonstrations are compelling and suggest practical utility. 5) The active learning benchmark on large sequence spaces (26 and 21 million sequences) addresses scalability.
- **Major Concerns** 
- **Minor Comments** 
- **Technical failings that need to be addressed before the case is established** R1-M1 (binding affinity quantification), R1-M2 (absence of co-crystal structures), R1-M3 (generality of the approach), R1-M4 (active learning validation).
- **Assessment against Nature-style criteria** **Originality:** Moderate to high. The combination of volume-based filtering with rigid-backbone repacking on de novo scaffolds is not entirely new, but the specific integration and the demonstrated speed are valuable. The active learning component adds a novel dimension. **Scientific importance:** High for the protein design community. The ability to generate functional small-molecule binders with minimal experimental screening is a significant step forward. The live-cell imaging application enhances importance beyond pure design methodology. **Interdisciplinary readership:** Moderate. The work will appeal primarily to protein engineers and computational biologists. The cell imaging application may attract a broader audience, but the technical depth of the methods section may limit accessibility. **Technical soundness:** Generally sound, but with concerns as detailed above. The computational pipeline is logical, and the experimental validation is appropriate in scope, though the binding affinity measurements need more rigorous treatment. **Readability for nonspecialists:** The abstract and introduction are clear and accessible. The results section is well-structured, but the methods section assumes significant domain expertise. Figure legends are informative.
- **Recommendation posture** Supportive if technical concerns are resolved, particularly the binding affinity quantification and the demonstration of generality beyond the specific scaffold family.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Experimental validation
- **Claim pointer** The manuscript claims micromolar or better affinities for all five designed binders, with specific KD values reported in Fig. 2d and the text.
- **Evidence pointer** Fig. 2d, Supplementary Figs. 17–21, Methods "Ligand binding"
- **Concern** The binding affinities are measured using fluorescence intensity or fluorescence polarization, but the manuscript does not provide sufficient detail on the fitting procedure, the concentration ranges used, or the validation of the binding model. The equation provided (Eq. 2) appears to be a quadratic binding isotherm, but it is unclear whether the total ligand concentration is held constant and whether the protein concentration range adequately samples the binding curve. For weak binders (KD > 50 μM), the upper concentration limit of 480 μM protein may not be sufficient to define the binding curve accurately. Additionally, the use of different readouts (FI vs FP) for different ligands may introduce systematic biases. The authors should provide full titration curves, residuals of the fits, and a discussion of the error analysis. Without this, the reported KD values, particularly the sub-micromolar claims, are not fully supported.
- **Why it matters** The quantitative binding affinity is the central experimental claim of the paper. If the KD values are not accurately determined, the effectiveness of the design pipeline is not convincingly demonstrated.
- **Resolution test** Provide full titration data for all binders, including the raw fluorescence signals, the fitted curves, and the residuals. Show that the protein concentration range extends well beyond the expected KD (e.g., at least 10-fold above and below). For weak binders, consider using a more sensitive assay or explicitly state the limitations of the measurement. Include error estimates from at least three independent replicates.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Structural validation
- **Claim pointer** The manuscript states that "modelling with Boltz2 produced high-confidence binding poses consistent with the design models and binding pockets observed in the ligand-free crystal structures."
- **Evidence pointer** Fig. 3b, Supplementary Fig. 45
- **Concern** The authors were unable to obtain co-crystal structures of any protein-ligand complex. While the apo structures confirm the designed pocket geometry, they do not directly validate that the ligands bind in the predicted orientation or that the designed hydrogen bonds are formed. The Boltz2 predictions are computational and not experimentally verified. The claim of "high-confidence binding poses" is based on model confidence metrics, not on experimental data. This is a significant gap in the validation of the design method, as the key claim is the creation of chemically complementary binding sites.
- **Why it matters** Without experimental evidence of the binding mode, it is possible that the ligands bind in a different orientation or that the observed affinity is due to non-specific hydrophobic effects rather than the designed specific interactions. This weakens the claim of "chemical complementarity."
- **Resolution test** Attempt to obtain co-crystal structures for at least one or two of the high-affinity complexes. If this is not feasible, provide alternative experimental evidence for the binding mode, such as mutagenesis of the designed polar residues showing a loss of affinity, or NMR-based structural information. At minimum, clearly state the limitation and temper the claims about the binding mode.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Generality
- **Claim pointer** The introduction and discussion imply that RASSCCoL is a general method applicable to "any protein scaffold" and a "broad range of architectures within this family."
- **Evidence pointer** Introduction, Discussion, Fig. 1
- **Concern** All experimental validation was performed on a single scaffold family (α-helical coiled-coil bundles, specifically sc-apCC-4 and sc-apCC-6). These scaffolds have highly regular, symmetric, and predictable core packing, which the method exploits. The claim of general applicability is not supported by the data. The method's reliance on layered core packing and the ability to segment the scaffold into discrete layers may not transfer to other folds such as β-barrels, α/β proteins, or irregular structures. The active learning component is demonstrated on the same scaffold family.
- **Why it matters** The broader impact of the method depends on its applicability beyond the specific scaffolds tested. If the method only works for coiled-coil-like architectures, its utility is significantly more limited than claimed.
- **Resolution test** Demonstrate the method on at least one structurally distinct scaffold family, or clearly revise the claims to specify that the method is currently validated for α-helical bundle scaffolds. Provide a discussion of the potential limitations and what features of a scaffold would be required for the method to be applicable.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Computational validation
- **Claim pointer** The active learning section claims that gradient-boosted trees recover 92% and 99% of the top 2500 sequences in the two datasets with a tenfold reduction in computational cost.
- **Evidence pointer** Supplementary Figs. 46–51, Methods "Computational design"
- **Concern** The active learning benchmark is performed on datasets of 26 and 21 million sequences, but these are described as "two datasets" without clear specification of what these datasets represent. Are these the full sequence spaces for sc-apCC-4 and sc-apCC-6? The validation set and test set construction are described, but the key metric (recovery of top 2500 sequences) is only meaningful if the "true" top sequences are known, which requires exhaustive docking. The manuscript states that the remaining sequences were docked to evaluate model performance, but this is only feasible if the dataset is small enough. For 26 million sequences, exhaustive docking would be computationally prohibitive. This needs clarification. Additionally, the comparison to "brute-force docking" as a baseline is not clearly defined in terms of computational cost.
- **Why it matters** The scalability claim is a key differentiator of this method. If the active learning benchmark is not rigorously defined, the claim of scalability is not well-supported.
- **Resolution test** Clearly describe the datasets used for benchmarking, including how the "true" top sequences were determined. Provide a detailed comparison of computational cost (CPU hours) between the active learning approach and brute-force docking. Show the learning curves and the convergence criteria in more detail.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Fig. 1b
- **Evidence pointer** Fig. 1b
- **Issue** The flow diagram in Fig. 1b shows the number of sequences at each step, but the numbers are not clearly legible in the figure as provided. The progression from 10 million to 3,200 sequences is a key selling point, and this should be clearly visible.
- **Required correction** Increase the font size of the numbers in the flow diagram or provide a table with the exact numbers at each step.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Experimental detail
- **Affected element** Methods "Ligand binding"
- **Evidence pointer** Methods "Ligand binding"
- **Issue** The methods state that binding was evaluated relative to a "non-specific control (sc-apCC-4-Ala)". It is unclear how this control was used in the data analysis. Was the signal from the control subtracted? Was the KD for the control also measured and compared?
- **Required correction** Clarify the role of the control in the binding analysis. If the control binds the ligand, report its KD and explain how it was accounted for in the analysis of the designed binders.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Data presentation
- **Affected element** Fig. 4d
- **Evidence pointer** Fig. 4d
- **Issue** The normalized emission spectra in Fig. 4d are informative, but the comparison to "organic solvents" is qualitative. It would be helpful to include a quantitative metric, such as the peak wavelength or the ratio of vibronic bands, to support the claim of a hydrophobic binding environment.
- **Required correction** Add a quantitative analysis of the emission spectra, such as the peak emission wavelength for each condition, and include this in the text or a table.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Methods "Computational design"
- **Evidence pointer** Methods "Computational design"
- **Issue** The methods state that the code is available on GitHub, but the specific version and dependencies are not listed. For reproducibility, it would be helpful to provide a versioned release or a container image.
- **Required correction** Provide a versioned release of the code with a list of dependencies and a test case to ensure reproducibility.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Statistical analysis
- **Affected element** Fig. 2d
- **Evidence pointer** Fig. 2d
- **Issue** The binding curves in Fig. 2d show error bars, but it is unclear how many independent replicates were performed and whether the error bars represent standard deviation or standard error. The figure legend states "mean of n = 3 independent replicates," but this is not mentioned in the main text.
- **Required correction** State the number of replicates and the error bar definition in the main text or figure legend.

## Risk / unsupported claims
- The claim that RASSCCoL is a "general" method applicable to "any protein scaffold" is not supported by the data, as only α-helical coiled-coil scaffolds were tested.
- The claim of "high-confidence binding poses" based on Boltz2 predictions is not experimentally validated, as no co-crystal structures were obtained.
- The reported KD values, particularly the sub-micromolar claims, are not fully supported without full titration data and error analysis.
- The active learning benchmark results (92% and 99% recovery) are difficult to evaluate without a clear description of the datasets and the method for determining the "true" top sequences.
- The claim that the pipeline "yields stable proteins with pre-organised binding sites" is supported by the apo crystal structures, but the functional significance of the pre-organization is inferred, not directly demonstrated.