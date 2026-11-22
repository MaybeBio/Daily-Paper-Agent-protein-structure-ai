## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no full manuscript, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors use mechanistic interpretability techniques on AlphaFold 3 to show that a small number of phylogenetically diverse homologues in the MSA provides sufficient comparative information for structure prediction, that the pairformer encodes residue-pair distances, contacts, fold similarity, and confidence in a compact latent space, and that MSA removal or replacement with evolutionarily unrelated sequences disrupts these representations while diverse subsampling restores them
- **Visible evidence base** Abstract text only; no quantitative results, methodological details, or validation data are available
- **Missing materials affecting confidence** Full text, all figures and tables, detailed methods for representational-geometry analysis, linear probing, activation patching, and MSA perturbation protocols, statistical analyses, and any control experiments

## Reviewer
- **Overall assessment** The abstract presents a compelling and potentially important hypothesis about the computational principles underlying AlphaFold 3's structure prediction. The proposed framework, that the model constrains geometric priors using MSA sequence variation, is plausible and aligns with prior observations on evolutionary coupling. However, the abstract alone provides insufficient evidence to evaluate the rigor of the analyses, the robustness of the conclusions, or the novelty relative to existing interpretability studies on AlphaFold 2. The claims are broad and would require substantial quantitative support to be established.
- **Who would be interested in the results, and why** Computational biologists studying protein structure prediction, machine learning researchers focused on model interpretability, and developers of protein design tools would find these results relevant. The findings could inform improvements in MSA subsampling strategies, confidence calibration, and out-of-distribution generalization, which are of practical interest to the structural biology community.
- **Major strengths** The study addresses a fundamental and timely question about how a state-of-the-art model processes evolutionary information. The combination of multiple interpretability techniques is methodologically ambitious. The proposed principle, that phylogenetic diversity rather than MSA depth drives structural inference, is a testable and potentially impactful claim.
- **Major Concerns** The abstract lacks quantitative evidence for the central claims. No effect sizes, statistical significance, or comparisons to baselines are provided. The claim that a "small number" of divergent homologues recovers structure is vague without specifying numbers or accuracy thresholds. The distinction between "evolutionarily similar" and "phylogenetically diverse" homologues is not operationally defined. The causal interpretation, that the model "constrains its geometric priors," is inferred from correlational analyses and may overstate the mechanistic understanding. The generalizability to diverse protein families and assemblies is not addressed.
- **Minor Comments** The abstract would benefit from specifying the number of model parameters and layers analyzed. The term "compact latent space" is used without defining its dimensionality or properties. The relationship between the identified principle and AlphaFold 3's known failure modes is asserted but not exemplified. The implications for protein design and conformational diversity are stated without concrete mechanisms.
- **Technical failings that need to be addressed before the case is established** The absence of any quantitative results in the abstract prevents assessment of statistical robustness. The lack of methodological detail on activation patching and linear probing makes it impossible to evaluate whether these analyses were performed correctly. The absence of control experiments, such as random MSA perturbations or scrambled sequence alignments, is a notable gap.
- **Assessment against Nature-style criteria** Originality: The hypothesis is novel in its specific focus on AlphaFold 3 and the proposed principle of geometric prior constraint, though similar ideas have been explored for AlphaFold 2. Scientific importance: The question is significant, and the findings could have broad implications for protein science. Interdisciplinary readership: The topic bridges machine learning and structural biology, appealing to both communities. Technical soundness: Cannot be evaluated from the abstract alone; the methods are described only at a high level. Readability for nonspecialists: The abstract is generally clear but uses jargon such as "representational-geometry analysis" and "activation patching" without sufficient explanation for a broad audience.
- **Recommendation posture** Currently not established from the provided evidence. The abstract presents a promising hypothesis, but the lack of quantitative support and methodological detail means the case is not yet made. A full manuscript with rigorous analyses would be required to assess the claims.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "a small number of sufficiently divergent homologues provides enough comparative information to largely recover the structure predicted using the full MSA"
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract provides no quantitative definition of "small number," "sufficiently divergent," or "largely recover." Without specific numbers, accuracy metrics, or comparisons to full-MSA predictions, this central claim cannot be evaluated.
- **Why it matters** This claim is foundational to the proposed principle. If the threshold for recovery is not rigorously defined, the conclusion that MSA depth is not the key driver is unsupported.
- **Resolution test** Provide a figure showing prediction accuracy (e.g., TM-score or pLDDT) as a function of MSA size and phylogenetic diversity, with statistical comparisons to full-MSA baselines and explicit thresholds for "recovery."

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Causal inference
- **Claim pointer** "AlphaFold 3 has learned to infer structure by constraining its geometric priors and structural hypotheses by the sequence variation of the MSA"
- **Evidence pointer** Abstract, location not provided
- **Concern** The causal language implies a mechanistic understanding, but the described analyses (representational geometry, linear probing, activation patching) are largely correlational or intervention-based without establishing a causal chain from MSA variation to structural output.
- **Why it matters** Overstating causal understanding could mislead downstream applications, such as protein design, where the mechanism matters for predicting failure modes.
- **Resolution test** Include activation patching experiments that directly manipulate MSA-derived representations and show a causal effect on output structure, with appropriate controls and statistical significance.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Generalizability
- **Claim pointer** "These results suggest that AlphaFold 3 has learned to infer structure by constraining its geometric priors"
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract does not specify the protein families, sequence diversity range, or assembly types tested. The claim may not generalize beyond the specific test set.
- **Why it matters** AlphaFold 3 is applied to a wide range of targets, and a principle that holds only for certain families would limit its utility.
- **Resolution test** Describe the benchmark dataset, including number of families, sequence identity ranges, and assembly types, and show that the findings hold across diverse subsets.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Terminology
- **Evidence pointer** Abstract, location not provided
- **Issue** The term "compact latent space" is used without defining its dimensionality or how "compactness" is measured.
- **Required correction** Specify the latent space dimensionality and provide a metric for compactness, such as intrinsic dimensionality or clustering quality.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Implications
- **Evidence pointer** Abstract, location not provided
- **Issue** The implications for protein design, conformational diversity, and out-of-distribution generalization are stated without concrete examples or mechanisms.
- **Required correction** Provide at least one specific example of how the identified principle could inform a design strategy or predict a failure mode.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Methods
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract does not mention whether the analyses were performed on a single model checkpoint or multiple, nor whether results are consistent across seeds.
- **Required correction** State the number of model runs and any variance measures across seeds or checkpoints.

## Risk / unsupported claims
- The claim that "a small number of sufficiently divergent homologues" recovers structure is unsupported without quantitative thresholds.
- The causal interpretation that the model "constrains its geometric priors" is not established from the described correlational analyses.
- The assertion that "phylogenetically diverse MSA subsampling largely restores both prediction accuracy and representational coherence" is unquantified.
- The generalizability of the findings to all AlphaFold 3 applications is not supported by the abstract.
- The claim that the framework "helps explain both the model's remarkable predictive power and its characteristic failure modes" is asserted without specific examples or evidence.