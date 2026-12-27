## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no access to full manuscript, figures, tables, or supplementary materials
- **Shared manuscript claim summary** The authors benchmark 3DRISM against the ML model SuperWater on Train, Test, and a new Query data set of 3,139 protein structures, report comparable hydration-site prediction accuracy, demonstrate computational efficiency via EPISOL software, validate against explicit-solvent MD for 20 proteins, and use SiaP as a case study to show 3DRISM captures mutation-induced solvent depletion and water positions in a hydrogen-bond network, providing mechanistic insight into water-mediated ligand recognition.
- **Visible evidence base** Abstract text only; no numerical results, statistical analyses, data set details, or methodological descriptions are provided
- **Missing materials affecting confidence** Full manuscript, all figures and tables, data set construction details, SuperWater comparison protocols, MD simulation parameters, EPISOL implementation specifics, and statistical significance measures

## Reviewer
- **Overall assessment** The abstract presents a potentially valuable systematic benchmark of 3DRISM for protein hydration prediction, addressing a gap in large-scale evaluation against ML approaches. The claims are ambitious and plausible, but the abstract alone provides insufficient evidence to assess technical soundness, statistical rigor, or the strength of the mechanistic case study. The work could be of interest to computational biophysicists and structural biologists, but the current evidence base does not establish the core claims.
- **Who would be interested in the results, and why** Computational chemists and biophysicists working on solvation theory and implicit/explicit solvent models; structural biologists studying water-mediated interactions in protein-ligand binding; developers of ML-based hydration prediction tools who need rigorous comparative benchmarks; researchers in drug discovery seeking efficient and interpretable hydration prediction methods.
- **Major strengths** The study addresses a timely and important question, namely systematic evaluation of a physics-based integral equation method against a state-of-the-art ML model on a large scale. The inclusion of an independent Query data set outside the training domain is a strong design choice for assessing generalization. The use of explicit-solvent MD as a reference and the SiaP case study for mechanistic interpretation add practical relevance. The claim of computational efficiency via EPISOL is relevant for large-scale applications.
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
- **Assessment against Nature-style criteria** Originality is moderate, as 3DRISM is an established method, but the large-scale systematic comparison with ML is a novel contribution. Scientific importance is potentially high for the solvation modeling community, but the abstract does not demonstrate broad interdisciplinary impact. Interdisciplinary readership is plausible given relevance to biophysics, chemistry, and drug discovery, but the abstract lacks accessible context for nonspecialists. Technical soundness cannot be assessed from the abstract alone, as no quantitative results or methodological details are provided. Readability for nonspecialists is adequate but the abstract assumes familiarity with 3DRISM and ML hydration models.
- **Recommendation posture** Currently not established from the provided evidence. The abstract outlines a promising study, but the absence of quantitative results, statistical validation, and methodological detail prevents any assessment of whether the claims are supported. A full manuscript with detailed evidence would be required to evaluate the case.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "3DRISM achieves hydration-site prediction accuracy comparable to SuperWater" across Train, Test, and Query data sets.
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract states comparable accuracy but provides no numerical metrics, such as precision, recall, F1 scores, or distance-based error measures, nor any statistical tests or confidence intervals. Without these, the claim of comparability is unverifiable.
- **Why it matters** The central claim of the study rests on a quantitative comparison. If the accuracy metrics are not reported or are not statistically robust, the conclusion that 3DRISM is competitive with SuperWater cannot be established.
- **Resolution test** Provide quantitative accuracy metrics for all data sets, including error bars or statistical significance tests, and specify the exact comparison protocol used.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological transparency
- **Claim pointer** "3DRISM calculations performed with our EPISOL software package remain computationally efficient for large-scale applications."
- **Evidence pointer** Abstract, location not provided
- **Concern** No computational cost data, such as runtime, memory usage, or scaling with system size, are provided. The claim of efficiency is qualitative and cannot be evaluated without benchmarks against alternative methods or absolute performance metrics.
- **Why it matters** Computational efficiency is a key selling point of 3DRISM relative to explicit-solvent MD and is central to the claim of suitability for large-scale applications. Without quantitative evidence, this claim is unsupported.
- **Resolution test** Report runtime and resource usage for representative proteins, compare with SuperWater and explicit-solvent MD, and discuss scaling behavior.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Validation rigor
- **Claim pointer** "3DRISM accurately reproduces equilibrium solvent density distributions across diverse local protein environments" based on comparison with explicit-solvent MD for 20 proteins.
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract does not specify the metrics used to compare solvent density distributions, the criteria for "accurate" reproduction, or the diversity of the 20 selected proteins. The sample size is small, and no statistical analysis is mentioned.
- **Why it matters** The validation against MD is a critical component of the study, as it supports the physical accuracy of 3DRISM. Without clear metrics and a justification of the protein selection, the claim of accuracy is not substantiated.
- **Resolution test** Define quantitative comparison metrics (e.g., spatial correlation, density error), report results for all 20 proteins, and justify the selection to ensure representativeness.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Mechanistic interpretation
- **Claim pointer** "3DRISM directly captures mutation-induced solvent depletion within a buried ligand-binding pocket and accurately reconstructs the corresponding water positions involved in the hydrogen-bond network" in the SiaP case study.
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract claims that 3DRISM provides mechanistic insight that is "difficult to capture using conventional explicit-solvent MD simulations, potentially due to the slow water exchange." However, no details are given on the mutation studied, the predicted versus observed water positions, or the comparison with MD results. The phrase "potentially due to" indicates speculation rather than demonstrated evidence.
- **Why it matters** The case study is presented as a demonstration of 3DRISM's unique value for mechanistic interpretation. If the evidence is not detailed or the comparison with MD is not rigorous, this claim remains anecdotal.
- **Resolution test** Provide structural details of the SiaP case, quantitative comparison of predicted and experimental or MD-derived water positions, and a clear analysis of why MD fails to capture the observed changes.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Data set description
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract mentions "Train and Test data sets" from SuperWater but does not describe their composition, size, or how the Query data set was constructed to be "outside its training domain."
- **Required correction** Provide brief descriptions of the data sets, including the number of proteins and criteria for inclusion, to allow readers to assess the scope of the benchmark.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Terminology
- **Affected element** "Hydration-site prediction accuracy"
- **Evidence pointer** Abstract, location not provided
- **Issue** The term "hydration-site prediction" is not defined, and it is unclear whether it refers to predicting positions of individual water molecules, occupancy maps, or something else.
- **Required correction** Define the term explicitly and specify the output format of 3DRISM and SuperWater predictions to avoid ambiguity.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Software availability
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract mentions EPISOL software but does not state whether it is open source, how to access it, or its version.
- **Required correction** Include a statement on software availability, such as a repository link or licensing information, to support reproducibility.

## Risk / unsupported claims
- The claim of "comparable accuracy" to SuperWater is unsupported without quantitative metrics and statistical analysis.
- The claim of "computational efficiency" is unsupported without runtime or resource data.
- The claim of "accurate reproduction" of solvent density distributions is unsupported without defined metrics or results for the 20 proteins.
- The mechanistic interpretation from the SiaP case study is speculative, particularly the statement about "slow water exchange," which is presented as a hypothesis rather than a demonstrated finding.
- The overall conclusion that 3DRISM is "an accurate, computationally efficient, and mechanistically informative framework" is not established from the abstract alone.