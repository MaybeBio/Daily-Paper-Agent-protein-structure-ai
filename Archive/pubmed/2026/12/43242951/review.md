## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no access to methods, figures, tables, or supplementary material
- **Shared manuscript claim summary** The authors propose a protocol that combines standard molecular modelling with quantitative STD NMR binding mode validation to generate experimentally validated 3D models of protein-glycomimetic complexes starting from AlphaFold2 protein structures. They apply this to alpha-glucosidase with two sp2-iminosugar derivatives. They report that their protocol identifies the catalytic site, whereas ligand docking on intact AlphaFold2 structures and Boltz-2 predictions fail to produce poses compatible with experimental STD NMR epitope maps.
- **Visible evidence base** Abstract text only; no quantitative data, figures, tables, or methodological details provided
- **Missing materials affecting confidence** Full methods, STD NMR spectra and epitope mapping data, docking parameters, Boltz-2 prediction details, structural coordinates, validation metrics, and any comparison with crystallographic or other experimental structures

## Reviewer
- **Overall assessment** The abstract presents a conceptually interesting and potentially useful protocol for addressing a recognized limitation in AI-based protein structure prediction, namely the poor definition of binding site architectures and the failure of co-folding models for protein-glycan complexes. The combination of STD NMR experimental validation with molecular modelling is a sound idea. However, the abstract provides insufficient detail to assess the technical robustness of the protocol, the quality of the experimental validation, or the generalizability of the findings. The central claim that the protocol outperforms docking on AlphaFold2 structures and Boltz-2 predictions rests on a single protein-ligand system with two compounds, which is a narrow evidence base. The abstract does not report quantitative metrics for model quality, STD NMR data interpretation, or the criteria used to judge pose compatibility. As such, the case is not fully established from the provided material.
- **Who would be interested in the results, and why** Researchers in glycoscience, structural biology, and computational drug design would be interested. Specifically, those working on protein-glycan interactions, glycosidase inhibitors, and the application of AI-based structure prediction to systems where experimental structures are unavailable would find the protocol relevant. The work also speaks to the broader community concerned with the limitations of AlphaFold and co-folding models for ligand binding site prediction.
- **Major strengths** The protocol addresses a real and timely problem, namely the poor performance of AlphaFold2 and co-folding models for protein-glycan complexes. The use of quantitative STD NMR as an experimental filter for modelling is a rigorous and appropriate validation strategy. The focus on sp2-iminosugar glycosidase inhibitors is of practical relevance for drug development. The explicit comparison with alternative approaches (docking on AlphaFold2, Boltz-2) is a useful benchmark.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** The abstract does not provide quantitative evidence for the claimed superiority of the protocol. No STD NMR data, epitope maps, docking scores, or model validation metrics are shown. The criteria for "compatible" poses are not defined. The generalizability of the protocol beyond a single enzyme and two ligands is not demonstrated. The abstract does not state how the AlphaFold2 structure was prepared or whether the active site was known a priori, which is critical for assessing potential bias.
- **Assessment against Nature-style criteria** 
  - Originality: The combination of STD NMR validation with AlphaFold2-based modelling for glycan complexes is a novel contribution, though the individual components are established.
  - Scientific importance: The problem addressed is important for the field of glycoscience and computational structural biology, but the significance of the specific findings is not yet clear from the abstract.
  - Interdisciplinary readership: The work bridges computational biology, NMR spectroscopy, and glycochemistry, which could attract a broad readership if the evidence is compelling.
  - Technical soundness: Cannot be assessed from the abstract alone. The lack of methodological detail and quantitative results prevents evaluation of the technical rigor.
  - Readability for nonspecialists: The abstract is reasonably clear but uses specialized terminology (e.g., STD NMR, sp2-iminosugar, epitope maps) without sufficient explanation for a general audience.
- **Recommendation posture** Currently not established from the provided evidence. The concept is promising and the approach is sensible, but the abstract does not provide enough data to support the central claims. A revised version with full methodological detail and quantitative validation would be needed to assess whether the protocol is robust and generalizable.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The protocol generates experimentally validated 3D models of protein-glycomimetic binding modes, and the active site identified corresponds to the catalytic site.
- **Evidence pointer** Abstract only; no figures or tables provided
- **Concern** The abstract claims that the protocol identifies the catalytic site and produces experimentally validated models, but no experimental data are shown. There is no presentation of STD NMR spectra, epitope maps, or any quantitative comparison between predicted and experimental data. The criteria for "validated" are not defined.
- **Why it matters** Without quantitative evidence, the reader cannot judge whether the models are genuinely accurate or whether the agreement with STD NMR is coincidental or forced. The central claim of the paper rests on this validation.
- **Resolution test** Provide STD NMR data with epitope mapping, show the final models with relevant side chain orientations, and report quantitative metrics (e.g., RMSD to any available reference, or agreement factors between predicted and experimental STD effects).

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Comparative claim support
- **Claim pointer** Neither ligand docking on the intact AlphaFold2 structure nor Boltz-2 predictions yielded poses compatible with the experimental STD NMR epitope maps.
- **Evidence pointer** Abstract only; no comparison data shown
- **Concern** The abstract makes a strong comparative claim that alternative methods fail, but no results from docking or Boltz-2 are presented. There is no description of how these alternative methods were applied, what parameters were used, or how "incompatibility" was determined.
- **Why it matters** The claim of superiority over existing methods is a key part of the paper's contribution. Without a fair and transparent comparison, the reader cannot assess whether the failure of the alternatives is due to inherent limitations or to suboptimal application.
- **Resolution test** Show docking poses and Boltz-2 predictions for the same ligands, with the same STD NMR data overlaid, and provide a clear scoring scheme for pose compatibility.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Generalizability
- **Claim pointer** The protocol allows the generation of experimentally validated 3D models of protein-glycomimetic binding modes in the absence of crystallographic structures.
- **Evidence pointer** Abstract only; single enzyme, two ligands
- **Concern** The protocol is demonstrated on a single enzyme (alpha-glucosidase) with two related compounds. The abstract does not discuss whether the protocol would work for other protein classes, glycan types, or binding site geometries. The claim of general applicability is therefore unsupported.
- **Why it matters** The value of the protocol depends on its transferability to other systems. A single case study, especially with closely related ligands, is insufficient to establish broad utility.
- **Resolution test** Apply the protocol to at least one additional protein-glycan system with different structural features, or provide a clear discussion of the expected scope and limitations based on the method's principles.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Terminology
- **Evidence pointer** Abstract
- **Issue** The term "quantitative STD NMR" is used without explanation of what "quantitative" means in this context. It is unclear whether this refers to integration of STD effects, competition experiments, or another approach.
- **Required correction** Define "quantitative STD NMR" and briefly describe the experimental setup and data analysis used.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Method description
- **Evidence pointer** Abstract
- **Issue** The abstract mentions "standard molecular modelling approaches" but does not specify which software, force fields, or sampling methods were used. This is insufficient for reproducibility.
- **Required correction** Provide details of the modelling pipeline, including software versions, force fields, and any docking or MD simulation parameters.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Context
- **Affected element** Related work
- **Evidence pointer** Abstract
- **Issue** The abstract does not cite or discuss previous attempts to combine NMR data with AlphaFold-based modelling, nor does it compare with other experimental validation approaches (e.g., mutagenesis, ITC).
- **Required correction** Add a brief discussion of prior work in this area and explain how the proposed protocol differs from or improves upon existing methods.

## Risk / unsupported claims
- The claim that the protocol produces "experimentally validated" models is unsupported without presentation of the STD NMR data and the validation criteria.
- The claim that docking on AlphaFold2 structures and Boltz-2 predictions "yielded poses incompatible" with experimental data is unsupported without showing the alternative results.
- The claim of general applicability of the protocol is unsupported by the single case study presented.
- The identification of the active site as the catalytic site is stated but not evidenced with any structural or functional data.