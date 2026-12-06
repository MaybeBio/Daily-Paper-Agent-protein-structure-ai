## Review setup
- **Input scope** Full manuscript text including abstract, main text, methods, and figure legends
- **Assessment boundary** Scientific claims, methodological soundness, and evidence quality as presented in the provided manuscript text
- **Shared manuscript claim summary** The authors present ProDiT, a multimodal diffusion model that jointly generates protein sequences and three-dimensional structures, conditioned on functional annotations (Gene Ontology terms) and structural motifs. They claim state-of-the-art unconditional generation quality, broad functional conditioning capability across 463 GO terms, and a novel coupled diffusion protocol for designing multistate proteins with predicted allosteric regulation.
- **Visible evidence base** Main text figures 1–5 (legends only), methods section, supplementary figure/table references
- **Missing materials affecting confidence** Actual figure images, supplementary figures and tables, training details (hyperparameters, optimizer, learning rate schedule), model architecture diagrams, benchmark implementation details, and any experimental validation data

## Reviewer
- **Overall assessment** This manuscript presents an ambitious and potentially significant contribution to protein design, unifying sequence and structure generation in a single multimodal diffusion framework. The scale of training data (128 million proteins) and the breadth of functional conditioning (463 GO terms with predicted success) are impressive. The coupled diffusion protocol for multistate design is conceptually novel and well-motivated by a probabilistic graphical model interpretation. However, the evidence as presented is entirely computational and in silico, with no experimental validation of any designed protein. The functional conditioning results rely on a single predictor (DeepFRI) whose reliability on synthetic proteins is acknowledged as uncertain. The multistate design results are based on computational predictions (Chai-1) and metadynamics simulations, with no biophysical or biochemical confirmation. While the methodological contributions are potentially valuable, the core claims of "generating proteins with computationally predicted functions" and "design of computationally predicted multistate allostery" rest on a chain of computational predictions that has not been experimentally closed. The manuscript would be substantially strengthened by at least one experimental validation, even of a single designed protein.

- **Who would be interested in the results, and why** Computational protein designers and machine learning researchers developing generative models for biomolecules would be the primary audience. The architectural choices (simple transformer without equivariant modules), the scaling strategy, and the coupled diffusion formalism are directly relevant to these communities. Structural biologists interested in allosteric regulation and enzyme design may also find the multistate protocol conceptually interesting, though they would likely demand experimental validation before adopting the approach.

- **Major strengths**
  1. The unification of sequence and structure generation in a single framework with asynchronous denoising is a genuine methodological advance over prior work that treats these modalities separately.
  2. The scale of training data and the use of AlphaFoldDB structures (rather than PDB alone) is a significant practical contribution.
  3. The coupled diffusion protocol for multistate design is theoretically well-motivated and represents a creative solution to the data scarcity problem for conformational ensembles.
  4. The structural alignment pipeline for assessing active-site recovery is a thoughtful evaluation approach.
  5. The model is relatively compact (321M–576M parameters) and fast, which is practically valuable.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency for functional claims
- **Claim pointer** "ProDiT generates diverse, novel proteins that are computationally predicted to preserve known active- and binding-site motifs and can be conditioned on a wide range of molecular functions, spanning 463 Gene Ontology terms."
- **Evidence pointer** Figure 2, Supplementary Figures 12–13, Supplementary Table 1
- **Concern** The entire functional conditioning evaluation relies on DeepFRI, a single computational predictor, to assess whether generated proteins possess the target function. The authors acknowledge DeepFRI "may have variable performance on natural versus synthetic proteins," yet this is the sole metric for the central claim of function-conditioned generation. No orthogonal computational validation (e.g., other function predictors, sequence motif analysis, or docking) is presented. More critically, no experimental validation of any designed protein is reported. For a claim of this magnitude, computational prediction alone is insufficient to establish that the model has learned to generate functional proteins.
- **Why it matters** The field of protein design has been repeatedly challenged by the gap between computational predictions and experimental reality. Without experimental validation, it is impossible to distinguish genuine functional design from predictor overfitting or exploitation of DeepFRI's blind spots. The claim of "generating proteins with computationally predicted functions" is technically accurate but scientifically incomplete.
- **Resolution test** Provide experimental validation of at least one designed protein per major functional class (e.g., one enzyme, one binding protein), demonstrating the predicted activity in vitro or in vivo. Alternatively, provide multiple orthogonal computational validations that collectively establish functional fidelity.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency for multistate design claims
- **Claim pointer** "We apply this capability to computationally scaffold active sites from carbonic anhydrase and lysozyme such that they are predicted to be modulated by calcium binding"
- **Evidence pointer** Figure 5, Supplementary Figures 16–20
- **Concern** The multistate design results are entirely based on computational predictions: Chai-1 structure prediction and metadynamics simulations. The metadynamics simulations are performed on the Chai-1 predicted structures, not on experimentally determined structures. This creates a circular validation problem: the simulation validates the predicted structure, not the actual designed protein. The claim of "allosteric regulation" is inferred from predicted conformational changes, not demonstrated experimentally. No binding assays, activity measurements, or biophysical characterization are presented.
- **Why it matters** Allosteric regulation is a complex, dynamic phenomenon that computational methods have historically struggled to predict reliably. The gap between predicted conformational changes and actual allosteric behavior is substantial. Without experimental evidence of calcium-dependent activity modulation, the claim of designing "multistate allostery" is not established.
- **Resolution test** Provide experimental demonstration that at least one designed protein exhibits calcium-dependent enzymatic activity, including measurements of activity in the presence and absence of calcium, and ideally structural characterization of both states.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Benchmark rigor and comparability
- **Claim pointer** "ProDiT performs diffusion directly in the native state spaces of both sequence and structure with a simple transformer architecture, enabling fast, scalable multimodal training on 128 million proteins with functional annotations" and "matches or exceeds that of specialized structure generative models, such as RFdiffusion, across all sequence lengths"
- **Evidence pointer** Figure 1, Supplementary Figures 1–11
- **Concern** The benchmark comparisons are described at a high level, but critical details are missing. For RFdiffusion, the comparison uses "default sampling scripts" but it is unclear whether the same evaluation pipeline is applied consistently. For ESM3, the authors state they "experimented with sampling hyperparameters" and selected the best, which raises concerns about fair comparison. The success criteria for structure generation (scRMSD < 2Å) and sequence generation (pLDDT > 70) are reasonable but may favor certain methods. The claim of "matching or exceeding" RFdiffusion is strong and requires careful, apples-to-apples benchmarking.
- **Why it matters** Benchmark claims in generative modeling are highly sensitive to evaluation protocols. Inconsistent or favorable-to-self evaluation can lead to misleading conclusions about relative performance. The community needs reliable comparisons to assess whether ProDiT genuinely advances the state of the art.
- **Resolution test** Provide a detailed benchmark protocol with all hyperparameters for all methods, use identical evaluation pipelines, and ideally include third-party or community-standard benchmarks. Report statistical significance across multiple random seeds.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Novelty of multistate design protocol
- **Claim pointer** "we also develop a principled protocol for the design of dynamic, multistate proteins, derived from a novel interpretation of the sequence–structure–function paradigm based on probabilistic graphical models"
- **Evidence pointer** Methods section "Multistate design"
- **Concern** The coupled diffusion protocol is presented as novel, but the manuscript does not clearly articulate how it differs from existing approaches to multistate design, such as multi-state design in Rosetta, or from concurrent work on multistate diffusion models. The probabilistic graphical model interpretation is elegant, but the practical implementation appears to be a heuristic combination of existing diffusion sampling techniques. The claim of novelty needs to be positioned more carefully against prior art.
- **Why it matters** The field values genuine methodological novelty. If the coupled diffusion approach is essentially a heuristic extension of existing techniques, the contribution is incremental rather than transformative. Clear differentiation from prior work is needed.
- **Resolution test** Provide a more thorough comparison with existing multistate design methods, both conceptually and empirically. Clearly state what is new and what is borrowed from existing techniques.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Evaluation of functional conditioning breadth
- **Claim pointer** "can be conditioned on a wide range of molecular functions, spanning 463 Gene Ontology terms"
- **Evidence pointer** Figure 2, Supplementary Table 1
- **Concern** The claim of 463 successful GO terms is presented as a headline result, but the distribution of success rates across terms is not analyzed in depth. Are there systematic patterns in which terms succeed or fail? How does success correlate with term specificity, training data frequency, or functional class? The authors note that success rates are higher for more prevalent terms, but this observation is not developed into a deeper analysis. The practical utility of the model for designing proteins with rare or novel functions is unclear.
- **Why it matters** Understanding the limitations of functional conditioning is essential for practical application. If the model only works well for common functions, its utility for designing novel or rare functions is limited. A deeper analysis would help users understand when to trust the model.
- **Resolution test** Provide a detailed analysis of success rates as a function of GO term properties (frequency, specificity, functional class). Discuss implications for designing proteins with rare or novel functions.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of methods
- **Affected element** Model architecture description
- **Evidence pointer** Methods section "Model architecture and training"
- **Issue** The description of the model architecture is brief. Key details such as the number of attention heads, feed-forward dimensions, activation functions, and positional encoding scheme are not specified. The relationship between the two model sizes (768 and 1024 dimensions) and their respective training setups is unclear.
- **Required correction** Provide a complete architecture specification, including all hyperparameters, in the methods or supplementary materials.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Training details
- **Evidence pointer** Methods section "Model architecture and training"
- **Issue** Training details such as optimizer, learning rate, warmup schedule, batch size dynamics, and total training time are only partially specified. The statement "approximately 500,000 steps" is vague. The hardware configuration (16–32 H200 GPUs) is mentioned but the effective batch size in tokens is not clearly stated.
- **Required correction** Provide complete training configuration details to enable reproduction.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Statistical rigor
- **Affected element** Benchmark comparisons
- **Evidence pointer** Figure 1
- **Issue** The benchmark results in Figure 1 do not appear to include error bars or statistical significance testing. It is unclear how many independent runs were performed for each method and whether the observed differences are statistically meaningful.
- **Required correction** Report results from multiple independent runs with appropriate statistical measures.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Terminology precision
- **Affected element** "Multistate" terminology
- **Evidence pointer** Throughout
- **Issue** The term "multistate" is used to describe proteins that adopt multiple conformations. This is potentially confusing with the established use of "multistate" in the protein design literature, which often refers to designing proteins that adopt multiple states with different functions. The authors should clarify their terminology.
- **Required correction** Define "multistate" clearly in the introduction and distinguish from prior uses of the term.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Data availability
- **Affected element** Training data description
- **Evidence pointer** Methods section "Data"
- **Issue** The description of the training data is brief. The exact version of AlphaFoldDB, the date of the UniProtKB snapshot, and the specific filtering criteria (beyond pLDDT > 80) are not specified. The handling of redundancy (e.g., clustering thresholds) is mentioned but not detailed.
- **Required correction** Provide a complete description of the training data, including version numbers, filtering criteria, and redundancy removal procedures.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Computational cost transparency
- **Affected element** Inference efficiency
- **Evidence pointer** Methods section
- **Issue** The computational cost of inference is not discussed. For practical use, it would be helpful to know the time and memory requirements for generating proteins of various lengths.
- **Required correction** Report inference time and memory usage for representative generation tasks.

- **Concern ID** R1-m7
- **Severity** Minor
- **Axis** Comparison with inverse folding
- **Affected element** Functional conditioning evaluation
- **Evidence pointer** Supplementary Figure 13
- **Issue** The comparison with ProteinMPNN inverse folding is mentioned, but the details are sparse. It is unclear whether the comparison is fair in terms of computational budget and whether the inverse folding baseline is given the same functional conditioning information.
- **Required correction** Provide a detailed description of the comparison protocol and ensure fair treatment of baselines.

## Risk / unsupported claims
1. The claim that ProDiT "generates diverse, novel proteins that are computationally predicted to preserve known active- and binding-site motifs" is supported only by in silico predictions from DeepFRI, with no experimental validation. The claim is technically accurate but scientifically incomplete.
2. The claim of "design of computationally predicted multistate allostery" is based entirely on computational predictions (Chai-1) and simulations (metadynamics). No experimental evidence of allosteric regulation is provided.
3. The claim that ProDiT "matches or exceeds" RFdiffusion across all sequence lengths is not fully supported by the evidence presented, as benchmark details are incomplete and statistical significance is not reported.
4. The claim of "novel interpretation of the sequence–structure–function paradigm based on probabilistic graphical models" is not clearly differentiated from existing theoretical frameworks in the manuscript.
5. The practical utility of the model for designing proteins with rare or novel functions is not established, as the analysis of functional conditioning success is not sufficiently detailed.