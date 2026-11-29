## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the provided abstract text
- **Shared manuscript claim summary** The authors present a unified refinement pipeline for flexible protein structures in CryoEM and in situ CryoET, using a Gaussian mixture model-based focused alignment procedure. They claim improved resolution of small domains in highly dynamic proteins, correction of per-subunit motion in TRPV1, and capture of rotary dynamics of ATP synthase within mitochondria.
- **Visible evidence base** Abstract text only. No figures, tables, methods, or supplementary materials were provided.
- **Missing materials affecting confidence** Full manuscript, all figures and tables, methods description, validation metrics, and any statistical analyses. The abstract alone is insufficient to assess technical soundness, reproducibility, or the strength of the evidence supporting the claims.

## Reviewer
- **Overall assessment** The abstract describes a potentially valuable methodological advance in flexible structure determination for CryoEM and CryoET. The concept of a unified pipeline addressing both techniques is timely and of interest to the structural biology community. However, the abstract provides only high-level claims without quantitative results, validation metrics, or methodological detail. The core claims regarding resolution improvement and conformational capture cannot be evaluated from the supplied material. The work may be significant, but the evidence base is currently insufficient to establish the case.
- **Who would be interested in the results, and why** Structural biologists using CryoEM and CryoET, particularly those studying dynamic protein complexes and conformational heterogeneity. Researchers working on membrane proteins, molecular machines, and in situ structural biology would find a unified flexible refinement approach relevant. Method developers in computational structural biology would also be interested in the Gaussian mixture model-based alignment strategy.
- **Major strengths** The proposed unified approach spanning both CryoEM and in situ CryoET addresses a genuine need in the field. The application to TRPV1 and ATP synthase represents biologically important test cases. The Gaussian mixture model-based focused alignment is a conceptually reasonable strategy for handling flexible domains.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3. The absence of quantitative resolution metrics, validation against ground truth or existing methods, and methodological detail prevents assessment of technical soundness.
- **Assessment against Nature-style criteria** 
  - Originality: The Gaussian mixture model-based focused alignment approach appears novel, but the abstract does not provide sufficient context to distinguish it from existing flexible refinement methods. Cannot be fully assessed.
  - Scientific importance: The potential to improve flexible structure determination in both CryoEM and CryoET is scientifically important. The biological applications to TRPV1 and ATP synthase are significant. However, the magnitude of the advance is unclear without quantitative comparisons.
  - Interdisciplinary readership: The work bridges computational methodology and structural biology, with potential interest for biophysicists, biochemists, and cell biologists. The abstract is written accessibly for a broad audience.
  - Technical soundness: Cannot be assessed from the abstract alone. No validation metrics, benchmarks, or methodological details are provided.
  - Readability for nonspecialists: The abstract is concise and understandable, though terms such as "Gaussian mixture model-based focused alignment" may require some background. The biological significance is clearly stated.
- **Recommendation posture** Currently not established from the provided evidence. The abstract presents promising claims, but the absence of quantitative results and methodological detail means the case is not yet made. A supportive posture would require the full manuscript demonstrating rigorous validation.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "we improve resolution of small domains in highly dynamic proteins"
- **Evidence pointer** Abstract only, location not provided
- **Concern** The claim of improved resolution is made without any quantitative metric. No resolution values, Fourier shell correlation curves, or comparisons to existing methods are provided. The abstract does not state the magnitude of improvement or the resolution achieved for the test cases.
- **Why it matters** Resolution improvement is the central claim of the method. Without quantitative evidence, the reader cannot judge whether the improvement is meaningful, marginal, or within noise. This is the core technical claim and must be substantiated with data.
- **Resolution test** Provide resolution measurements before and after the proposed refinement for TRPV1 and ATP synthase, with appropriate validation metrics such as FSC curves, and comparisons to standard refinement approaches.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "The method corrects the per-subunit motion of TRPV1 and captures the rotary dynamics of ATP synthase within mitochondria"
- **Evidence pointer** Abstract only, location not provided
- **Concern** The abstract claims successful correction of per-subunit motion and capture of rotary dynamics, but provides no details on how these outcomes were validated. For TRPV1, what is the ground truth or reference structure? For ATP synthase, how was the rotary dynamics confirmed and what is the resolution of the captured states?
- **Why it matters** These are the two biological demonstrations of the method. Without validation details, the claims could represent overfitting, artifacts, or misinterpretation of conformational heterogeneity. The biological significance depends on the reliability of these reconstructions.
- **Resolution test** Provide validation of the TRPV1 correction against a known high-resolution structure or cross-validation approach. For ATP synthase, show distinct rotary states with clear density features and assess the resolution of each state.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Reproducibility
- **Claim pointer** "we present a unified refinement pipeline for flexible protein structures in both CryoEM and in situ CryoET"
- **Evidence pointer** Abstract only, location not provided
- **Concern** The abstract describes a "pipeline" but provides no information on its implementation, parameters, computational cost, or availability. No details on the Gaussian mixture model construction, the alignment procedure, or how the method handles the different data characteristics of CryoEM versus CryoET.
- **Why it matters** For a methodological paper, reproducibility is essential. The community must be able to implement and test the method. The lack of any methodological detail in the abstract is expected, but the full manuscript must provide complete descriptions. However, from the supplied material, the method cannot be evaluated or reproduced.
- **Resolution test** The full manuscript must include a complete description of the algorithm, parameter choices, computational requirements, and ideally availability of code or a software package.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract wording
- **Evidence pointer** Abstract, "unified refinement pipeline"
- **Issue** The term "unified" is used but it is unclear whether this means a single algorithm applied to both CryoEM and CryoET, or a common framework with technique-specific adaptations. The distinction matters for understanding the scope of the contribution.
- **Required correction** Clarify in the abstract or manuscript whether the pipeline is truly identical for both techniques or adapted per technique.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Abstract claims
- **Evidence pointer** Abstract, "reveal intricate conformational changes"
- **Issue** The abstract mentions revealing conformational changes but does not specify what these changes are or their biological relevance. This is vague and does not convey the significance of the findings.
- **Required correction** Provide a specific example of a conformational change revealed and its functional implication.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Context
- **Affected element** Abstract introduction
- **Evidence pointer** Abstract, "Dynamic conformational changes of proteins are crucial for their cellular functions"
- **Issue** The opening statement is generic and does not position the work within the current landscape of flexible refinement methods. No mention of existing approaches or the specific limitations being addressed.
- **Required correction** Briefly state the limitations of existing flexible refinement methods and how this approach differs.

## Risk / unsupported claims
- The claim of improved resolution is unsupported by quantitative data in the supplied material.
- The claim of correcting per-subunit motion in TRPV1 is unsupported by validation details.
- The claim of capturing rotary dynamics of ATP synthase is unsupported by evidence of distinct states or resolution.
- The general claim of a "unified" pipeline is not assessable without methodological detail.
- The biological significance of the revealed conformational changes is not specified and cannot be evaluated.