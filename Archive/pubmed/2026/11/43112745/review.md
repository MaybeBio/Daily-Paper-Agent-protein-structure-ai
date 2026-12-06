## Review setup
- **Input scope** Full manuscript text (abstract-level detail provided)
- **Assessment boundary** Claims, methodology, and conclusions as presented in the supplied text; no supplementary materials, figures, or tables were available for inspection
- **Shared manuscript claim summary** The authors report a computational audit of a 30,000-sequence de novo nanobody design campaign against KRAS G12D using the Boltz structure prediction pipeline. They find that top-ranked candidates, selected by composite confidence scores, do not contact the intended Switch-II pocket (S-IIP) epitope, instead docking on the alpha4-alpha5 face. Control predictions show no discrimination between G12D and other KRAS variants, and the scoring function is miscalibrated against a known crystallographic binder. The authors withdraw prior selectivity claims and offer three transferable lessons about computational design validation.
- **Visible evidence base** Abstract-level text only; no figures, tables, methods details, or numerical datasets were provided
- **Missing materials affecting confidence** Full methods, all structural coordinates, ipTM distributions, simulation parameters, control panel composition, and the submitted version's withdrawn values; without these, quantitative claims cannot be independently verified

## Reviewer
- **Overall assessment** This manuscript presents a candid and methodologically important negative result: a large-scale computational design campaign failed to produce candidates engaging the intended epitope, and the authors systematically document the failure modes. The self-audit is commendable in its transparency, particularly the withdrawal of prior claims and the explicit statement that no physical validation was performed. However, the current text, as supplied, is an abstract-level summary that lacks the methodological detail necessary to assess the robustness of the audit. The central claims are plausible and potentially valuable to the computational protein design community, but the evidence base provided is insufficient for full evaluation.
- **Who would be interested in the results, and why** Computational protein designers, structural biologists, and researchers developing or applying deep learning-based structure prediction tools (e.g., Boltz, AlphaFold) would find this work relevant. The demonstration that confidence scores are site-agnostic without epitope specification, and the miscalibration against a known binder, directly informs best practices for de novo binder design. The lessons on wild-type comparisons and equilibration verification are broadly applicable to the field.
- **Major strengths** The manuscript addresses a timely and important problem: the reliability of deep learning-based design pipelines. The authors' willingness to report a negative result and retract prior claims is scientifically exemplary. The control panel design, including a crystallographically validated binder as a calibration reference, is conceptually sound. The three transferable lessons are concise, actionable, and likely to influence future work.
- **Major Concerns** 
  - R1-M1: The evidence base is an abstract; no methods, figures, or data are available to verify the quantitative claims (e.g., ipTM ranges, distance measurements, simulation outcomes). This limits the ability to assess technical soundness.
  - R1-M2: The claim that "binding confidence is site-agnostic unless the epitope is specified" is presented as a general lesson, but it is derived from a single pipeline (Boltz) and a single target. The generality of this conclusion is not established.
  - R1-M3: The miscalibration of the scoring function against the 12D5 monobody is a key finding, but the text does not explain why this discrepancy occurs or whether it reflects a fundamental limitation of the scoring function or a specific implementation issue.
  - R1-M4: The statement that "replicate 100 ns all-atom simulations show that the predicted alpha4-alpha5 interfaces persist in the force field" is presented as evidence of force field behavior, not interface existence. This distinction is appropriate, but the text does not specify how persistence was quantified or whether equilibration was verified against the predicted pose, which is one of the authors' own lessons.
- **Minor Comments** 
  - R1-m1: The title uses "Site-agnostic binding confidence," which is a strong claim; consider softening to "epitope-agnostic" or "site-agnostic in the absence of epitope specification" to avoid overgeneralization.
  - R1-m2: The abstract mentions "several values reported in the submitted version proved irreproducible and have been withdrawn" without specifying which values; this is important context for readers and should be detailed in the full text.
  - R1-m3: The phrase "we withdraw the G12D-selectivity claim of the submitted version" is clear, but the manuscript should state whether any other claims from the submitted version were also withdrawn or revised.
  - R1-m4: The three transferable lessons are presented as bullet points in the abstract; in the full text, they should be contextualized with specific data from this study to support each lesson.
- **Technical failings that need to be addressed before the case is established** The lack of full methods and data prevents verification of the central quantitative claims. Specifically, the ipTM values, distance measurements, simulation protocols, and control panel composition must be provided. The miscalibration finding requires a detailed analysis of why the scoring function fails for the 12D5 monobody. The generality of the "site-agnostic" lesson requires either additional targets or a clear statement of scope.
- **Assessment against Nature-style criteria** 
  - Originality: High. Negative results from large-scale design campaigns are rarely reported, and the systematic audit approach is novel.
  - Scientific importance: Moderate to high. The findings have direct implications for the reliability of deep learning-based design tools, which are increasingly used in therapeutic development.
  - Interdisciplinary readership: Moderate. The work will appeal primarily to computational biologists and structural biologists; the clinical relevance (KRAS G12D) may attract a broader audience, but the focus is methodological.
  - Technical soundness: Not assessable from the supplied abstract; full methods and data are required.
  - Readability for nonspecialists: The abstract is clear and well-structured, but the technical terminology (ipTM, Boltz, S-IIP) may be challenging for nonspecialists; the lessons are stated accessibly.
- **Recommendation posture** Supportive if technical concerns are resolved. The manuscript addresses an important problem with a transparent and rigorous approach, but the current evidence base is insufficient to establish the case. Full methods, data, and a detailed analysis of the miscalibration finding are required before the conclusions can be fully evaluated.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The manuscript reports specific quantitative findings, including ipTM ranges (0.91-0.95 for candidates, 0.57-0.70 for 12D5), distance measurements (19-22 Å from Asp12, at least 9.7 Å from epitope), and simulation outcomes (100 ns persistence).
- **Evidence pointer** Abstract text; no figures, tables, or methods provided
- **Concern** The abstract-level text does not include the methods, data, or analysis necessary to verify these quantitative claims. Without access to the full manuscript, the structural audit methodology, the control panel composition, and the simulation protocols cannot be assessed.
- **Why it matters** The central conclusions depend entirely on the accuracy and reproducibility of these numbers. If the methods are flawed or the data are misreported, the lessons drawn would be invalid.
- **Resolution test** Provide the full methods section, all structural coordinates, ipTM distributions, and simulation parameters. Include a detailed description of the control panel and the criteria for selecting the ten candidates.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** No
- **Axis** Generalizability
- **Claim pointer** "Binding confidence is site-agnostic unless the epitope is specified" is presented as a transferable lesson.
- **Evidence pointer** Abstract text; single target (KRAS G12D) and single pipeline (Boltz)
- **Concern** This lesson is derived from a single case study. It is unclear whether the finding reflects a general property of Boltz or a specific issue with this target, epitope, or input structure.
- **Why it matters** If the lesson is overgeneralized, readers may incorrectly assume that all design pipelines behave similarly, leading to flawed experimental designs.
- **Resolution test** Either provide additional examples from other targets or pipelines, or explicitly limit the claim to the conditions tested in this study.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Mechanistic understanding
- **Claim pointer** The scoring function is miscalibrated against the 12D5 monobody, which scored below all candidates that never approach the pocket.
- **Evidence pointer** Abstract text; no analysis of the cause
- **Concern** The text reports the miscalibration but does not explain why it occurs. Possible explanations include a bias in the scoring function toward certain interface geometries, a failure of the input structure, or an artifact of the prediction pipeline.
- **Why it matters** Understanding the cause of the miscalibration is essential for improving the scoring function and for interpreting the results of other design campaigns.
- **Resolution test** Provide a detailed analysis of the 12D5 prediction, including the predicted structure, the ipTM components, and a comparison with the crystallographic structure. Discuss potential sources of the discrepancy.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Simulation validation
- **Claim pointer** "Replicate 100 ns all-atom simulations show that the predicted alpha4-alpha5 interfaces persist in the force field."
- **Evidence pointer** Abstract text; no simulation details
- **Concern** The text does not specify how persistence was quantified, whether equilibration was verified against the predicted pose, or how many replicates were performed. The authors' own lesson states that per-chain RMSD is not evidence of interface stability, but it is unclear whether this principle was applied here.
- **Why it matters** The simulation results are used to argue that the predicted interfaces are stable in a force field, but without proper validation, this claim is weak and could be misleading.
- **Resolution test** Provide simulation protocols, including the number of replicates, the equilibration procedure, and the metrics used to assess interface stability. Show that the predicted pose was used as the reference for equilibration verification.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Title
- **Evidence pointer** Title
- **Issue** The term "Site-agnostic" is broad and could be misinterpreted as a general property of all binding confidence scores.
- **Required correction** Consider revising to "Epitope-agnostic binding confidence in the absence of specified epitope residues" or similar.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Transparency
- **Affected element** Withdrawn values
- **Evidence pointer** Abstract text
- **Issue** The text mentions withdrawn values but does not specify which ones or why they were irreproducible.
- **Required correction** In the full text, list the specific values that were withdrawn and provide a brief explanation of the reproducibility failure.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Claim scope
- **Evidence pointer** Abstract text
- **Issue** The abstract does not state whether any other claims from the submitted version were revised or withdrawn.
- **Required correction** Add a sentence clarifying the full scope of revisions relative to the submitted version.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Presentation
- **Affected element** Lessons
- **Evidence pointer** Abstract text
- **Issue** The three transferable lessons are stated without direct linkage to the data presented in this study.
- **Required correction** In the full text, support each lesson with specific data from this audit, such as the epitope-free versus epitope-specified runs and the 12D5 calibration result.

## Risk / unsupported claims
- The claim that "binding confidence is site-agnostic unless the epitope is specified" is unsupported as a general principle; it is only demonstrated for one target and one pipeline.
- The miscalibration of the scoring function against 12D5 is reported but not explained; the underlying cause is not assessable from the supplied text.
- The simulation persistence claim is not verifiable without protocols and metrics.
- The statement that "no molecule reported here has been expressed, folded, or subjected to any physical measurement" is clear, but the implications for the validity of the design pipeline are not discussed in the abstract.
- The withdrawn values from the submitted version are not specified, making it impossible to assess the extent of the corrections.