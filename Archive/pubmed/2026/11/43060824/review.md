## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no methods, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors propose a theoretical framework equating generation of symmetric protein assemblies with group G to generation in a quotient space over G, and introduce ZeUS, a zero-shot framework that converts pretrained SE(3)-equivariant backbone generative models into symmetric assembly generators without retraining, claiming O(|G|) efficiency gains and the ability to generate complexes exceeding 10,000 residues with exact attention
- **Visible evidence base** Abstract text only; no quantitative results, benchmarks, or implementation details
- **Missing materials affecting confidence** Full manuscript, methods section, all figures and tables, benchmark datasets, baseline comparisons, runtime measurements, and model implementation code

## Reviewer
- **Overall assessment** The abstract presents a conceptually appealing idea with potentially significant implications for computational protein design. The theoretical framing linking symmetry groups to quotient spaces is elegant and could provide a principled basis for zero-shot symmetric generation. However, the abstract provides no quantitative evidence to support the central claims of efficiency, quality preservation, or scalability. The absence of any benchmark results, baseline comparisons, or implementation details makes it impossible to assess whether the proposed framework delivers on its stated promises. The claim of generating complexes over 10,000 residues with exact attention is striking but entirely unsubstantiated in the provided material.
- **Who would be interested in the results, and why** Computational protein designers, structural biologists working on symmetric assemblies, and researchers developing generative models for biomolecular structures. The potential to extend existing pretrained models to symmetric generation without retraining would be of broad interest to the protein design community, particularly for applications in vaccine design and nanomaterials engineering.
- **Major strengths** The theoretical insight connecting symmetry group generation to quotient space generation is conceptually novel and could provide a unifying framework for symmetric protein design. The proposed approach of operating on a canonical subunit with phantom subunits to preserve internal model operations is an elegant engineering solution that could offer substantial computational savings. The zero-shot nature of the framework, requiring no retraining, would make it immediately applicable to existing models.
- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3  
  - R1-M4
- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3, R1-M4
- **Assessment against Nature-style criteria**  
  **Originality** The quotient space formulation for symmetric generation appears conceptually original, though the abstract does not discuss prior work on symmetric protein design sufficiently to establish novelty definitively.  
  **Scientific importance** If the claims are substantiated, the work would be highly important for computational protein design, enabling symmetric assemblies at unprecedented scale.  
  **Interdisciplinary readership** The work bridges machine learning, structural biology, and protein engineering, with potential appeal across these communities.  
  **Technical soundness** Cannot be assessed from the abstract alone. The theoretical claims require formal proof, and the efficiency and quality claims require empirical validation.  
  **Readability for nonspecialists** The abstract is reasonably accessible, though the mathematical notation and model-specific terminology (IPA, FrameDiff, FoldFlow, RFdiffusion) may limit accessibility for readers outside the computational protein design field.
- **Recommendation posture** Currently not established from the provided evidence. The conceptual framework is promising, but the absence of any quantitative results or implementation details prevents assessment of whether the central claims are supported.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "showing high generation efficiency with minimal degradation to generation quality"
- **Evidence pointer** Abstract only; no figures or tables provided
- **Concern** The abstract claims high generation efficiency and minimal quality degradation for ZeUS applied to FrameDiff, FoldFlow, and RFdiffusion, but provides no quantitative metrics, no comparison to baseline full-complex generation, and no evaluation of generated structure quality.
- **Why it matters** The central value proposition of ZeUS depends on demonstrating that the efficiency gains do not come at the cost of generation quality. Without quantitative evidence, the claim of "minimal degradation" is unsupported and could be misleading.
- **Resolution test** Provide benchmark results comparing ZeUS-generated symmetric complexes to full-complex generation across standard metrics such as designability, self-consistency, and diversity, with appropriate baselines and statistical significance testing.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "reducing memory and runtime cost by O(|G|) for finite groups G, compared to a full-complex forward pass"
- **Evidence pointer** Abstract only; no runtime or memory measurements provided
- **Concern** The claimed O(|G|) reduction in memory and runtime cost is presented as a theoretical result, but no empirical measurements are shown. The actual scaling behavior may depend on implementation details, group structure, and model architecture in ways not captured by the asymptotic analysis.
- **Why it matters** The efficiency claim is a primary selling point of the framework. If the actual speedup or memory savings deviate substantially from O(|G|) in practice, the practical utility of ZeUS would be diminished.
- **Resolution test** Provide wall-clock runtime and memory usage measurements for ZeUS versus full-complex forward passes across a range of group sizes and complex sizes, demonstrating the claimed scaling behavior empirically.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "generate symmetric complexes of over 10,000 residues with exact, untruncated attention, a scale previously intractable with any model"
- **Evidence pointer** Abstract only; no example structures, runtime data, or memory measurements provided
- **Concern** The claim of generating complexes exceeding 10,000 residues with exact attention is extraordinary and would represent a significant advance. However, no evidence is provided that such generation was actually performed, nor are any details given about the specific complex, symmetry group, or computational resources required.
- **Why it matters** This is the most striking claim in the abstract and would be of significant interest to the community. Without demonstration, it remains an assertion rather than an established result.
- **Resolution test** Provide at least one concrete example of a generated complex exceeding 10,000 residues, including the symmetry group, the model used, computational resources, runtime, and structural quality assessment.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Theoretical validity
- **Claim pointer** "We establish a theoretical foundation equating generation of an assembly with underlying symmetry group G to generation within a quotient space over G"
- **Evidence pointer** Abstract only; no proof or formal statement provided
- **Concern** The theoretical foundation is stated but not demonstrated. No formal theorem, proof sketch, or mathematical derivation is provided to support the claimed equivalence between assembly generation and quotient space generation.
- **Why it matters** The theoretical framework is the conceptual basis for the entire approach. If the equivalence is not rigorously established, the validity of the ZeUS framework is called into question.
- **Resolution test** Provide a formal statement of the theorem with a complete proof, or at minimum a detailed proof sketch, in the main text or supplementary materials.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Terminology
- **Evidence pointer** Abstract
- **Issue** The term "phantom subunits" is introduced without definition or explanation of how they function mechanically within the model.
- **Required correction** Define phantom subunits clearly and explain how they interact with the canonical subunit during generation.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Model coverage
- **Evidence pointer** Abstract
- **Issue** The abstract mentions implementation for IPA-based models and axial-attention-based RFdiffusion but does not discuss limitations or which model architectures are not compatible with the framework.
- **Required correction** Briefly state the scope of applicability and any known limitations of the ZeUS framework.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Implementation details
- **Evidence pointer** Abstract
- **Issue** No information is provided about code availability, model checkpoints, or how to reproduce the reported results.
- **Required correction** Include a statement about code and model availability, or indicate where such information can be found.

## Risk / unsupported claims
- The claim of "high generation efficiency with minimal degradation to generation quality" is unsupported by any quantitative evidence in the provided material.
- The claim of O(|G|) reduction in memory and runtime cost is presented without empirical validation.
- The claim of generating complexes over 10,000 residues with exact attention is unsubstantiated in the abstract.
- The theoretical equivalence between assembly generation and quotient space generation is stated without proof.
- The applicability of ZeUS to "any pretrained SE(3)-equivariant backbone generative model" is asserted without discussion of potential architectural constraints or failure modes.