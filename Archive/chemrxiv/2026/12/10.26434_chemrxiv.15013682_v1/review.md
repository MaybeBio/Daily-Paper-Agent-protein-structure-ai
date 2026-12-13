## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no access to methods, figures, tables, or supplementary material
- **Shared manuscript claim summary** The authors present eqDAR, a unified framework combining equivariant graph neural networks, variational learning of slow dynamics, geometric attention, and committor-based transition-state analysis to extract kinetically relevant representations and molecular mechanisms from MD simulations. They report applications to WW-domain folding and AlkD translocation, including a 56 μs slowest relaxation timescale, identification of two previously overlooked protein–DNA interaction motifs, and transition-state ensemble analysis revealing hydrogen-bond disruption during the rate-limiting rotational step.
- **Visible evidence base** Abstract text only; no figures, tables, methods, or supplementary information provided
- **Missing materials affecting confidence** Full methods, model architecture details, training procedures, MD simulation protocols, validation metrics, committor calculation details, comparison baselines, and all quantitative results beyond those stated in the abstract

## Reviewer
- **Overall assessment** The abstract presents an ambitious and potentially valuable framework that integrates several advanced computational techniques. The reported results, particularly the identification of previously overlooked interaction motifs and the transition-state analysis, are scientifically interesting. However, the abstract alone provides insufficient detail to assess the technical soundness of the methods, the statistical robustness of the results, or the validity of the comparative claims. The 56 μs versus 16 μs comparison lacks context regarding what these timescales represent and why the difference is significant. The claim of "kinetic relevance" of attention-selected features is supported only by reference to an independently trained kinetic model, with no details provided. The manuscript cannot be evaluated for publication readiness from the supplied material.
- **Who would be interested in the results, and why** Computational biophysicists and chemists working on protein conformational dynamics, researchers developing geometric deep learning methods for molecular systems, and experimentalists studying protein-DNA interactions and folding mechanisms would find these results relevant. The framework's potential to automate discovery of molecular mechanisms from MD simulations addresses a long-standing bottleneck in the field.
- **Major strengths** The framework unifies multiple previously separate capabilities (representation learning, mechanistic interpretation, and transition-state analysis) into a single pipeline. The application to AlkD, a biologically important DNA repair enzyme, demonstrates potential for biological discovery. The identification of a residue (Y27) with prior experimental support provides a concrete anchor for validating the method's outputs.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
  - R1-M4
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
  - R1-m4
- **Technical failings that need to be addressed before the case is established** R1-M1 (comparative claim without context), R1-M2 (kinetic relevance claim without validation details), R1-M3 (transition-state analysis without methodological detail), R1-M4 (novelty claim without literature positioning)
- **Assessment against Nature-style criteria** Originality: the integration of equivariant networks with committor-based transition-state analysis appears novel, but this cannot be fully assessed without a literature review section. Scientific importance: the potential to automate mechanistic discovery from MD simulations is significant, and the AlkD application has biological relevance. Interdisciplinary readership: the work bridges machine learning, statistical mechanics, and molecular biology, which could appeal to a broad audience. Technical soundness: cannot be evaluated from the abstract alone; critical details on model architecture, training, and validation are missing. Readability for nonspecialists: the abstract is dense and assumes familiarity with equivariant networks, committor calculations, and MD terminology; it would benefit from clearer framing of the problem and the significance of the findings.
- **Recommendation posture** Currently not established from the provided evidence. The abstract describes promising work, but the technical claims and comparative results cannot be verified without access to the full manuscript. A supportive posture would require the methods and results to withstand scrutiny.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Comparative claim validity
- **Claim pointer** "eqDAR captures the slowest relaxation timescale of 56 μs, compared with 16 μs obtained using manually selected descriptors."
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract reports a 56 μs versus 16 μs comparison for the slowest relaxation timescale of AlkD, but provides no context for what these values represent, how they were computed, what the uncertainty is, or why the difference is meaningful. It is unclear whether the 16 μs value is a benchmark from prior work, a baseline computed by the authors, or a literature value. The factor of 3.5 difference could indicate improved kinetic resolution, but it could also reflect differences in simulation length, analysis protocol, or model assumptions.
- **Why it matters** This comparison appears to be a central quantitative claim supporting the advantage of eqDAR over manual descriptor selection. Without understanding the uncertainty, the statistical significance, and the methodological basis of both values, the claim cannot be evaluated. If the difference is within statistical noise or arises from different analysis protocols, the claim would be misleading.
- **Resolution test** Provide the full methods for both the eqDAR and manual descriptor approaches, including simulation lengths, number of replicates, uncertainty estimates (e.g., standard errors or confidence intervals), and a statistical test for the difference. Clarify whether the 16 μs value is from prior literature or computed in this work, and if from literature, specify the source and simulation conditions.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Validation of mechanistic claims
- **Claim pointer** "The kinetic relevance of the attention-selected molecular features is further supported by an independently trained kinetic model."
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract states that an independently trained kinetic model supports the kinetic relevance of attention-selected features, but provides no information about what this model is, how it was trained, what features it used, or what metric was used to assess "kinetic relevance." Without these details, it is impossible to determine whether this validation is meaningful or circular.
- **Why it matters** The claim that attention-selected features are kinetically relevant is central to the framework's utility for mechanistic discovery. If the independent kinetic model shares components or training data with eqDAR, the validation may be partially circular. If the model is truly independent, the details of its construction and the comparison metric are essential for assessing the strength of the claim.
- **Resolution test** Describe the independent kinetic model, its architecture, training data, and features. Specify the metric used to compare the kinetic relevance of attention-selected features against alternatives (e.g., all features, random features, or manually selected descriptors). Provide quantitative results showing the comparison.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Transition-state analysis validity
- **Claim pointer** "analysis of committor-selected transition-state ensembles reveals substantial disruption of protein–DNA hydrogen bonds during the rate-limiting rotational step of AlkD translocation, in contrast to their redistribution during translation."
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract reports a mechanistic finding about hydrogen-bond disruption versus redistribution during different steps of AlkD translocation, but provides no details on how the transition-state ensembles were selected, how committor values were computed, how the rate-limiting step was identified, or how the hydrogen-bond analysis was performed. The statistical significance of the "substantial disruption" versus "redistribution" contrast is not stated.
- **Why it matters** This is the key biological finding of the paper. If the transition-state ensemble selection is biased or the hydrogen-bond analysis is not statistically robust, the mechanistic conclusion could be an artifact. The contrast between rotational and translational steps is biologically interesting but requires rigorous validation.
- **Resolution test** Provide details on committor calculation (e.g., number of trajectories, definition of reactant and product states, convergence criteria), the criterion for selecting transition-state ensembles, the method for identifying the rate-limiting step, and the statistical analysis of hydrogen-bond populations (e.g., error bars, significance tests). Show representative structures or distributions supporting the disruption versus redistribution contrast.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Novelty and positioning
- **Claim pointer** "we develop eqDAR, a unified framework that integrates geometric representation learning, mechanistic interpretation, and transition-state analysis directly from molecular dynamics simulations."
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract claims a "unified framework" but does not position this work relative to existing methods for geometric deep learning on proteins, variational approaches to slow dynamics, or committor-based transition-state analysis. Without a clear statement of what is new relative to prior work, the novelty claim cannot be assessed.
- **Why it matters** The field of geometric deep learning for molecular dynamics is rapidly advancing, and several groups have developed equivariant networks for protein representation learning. The claim of unification may be incremental if the components are individually known. The manuscript needs to clearly articulate the specific novel contributions.
- **Resolution test** In the full manuscript, provide a comparative discussion of prior methods (e.g., VAMPnets, SRV, equivariant autoencoders, committor-based approaches) and explicitly state what eqDAR adds beyond the sum of its components. If possible, include benchmark comparisons against relevant baselines.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of terminology
- **Affected element** "eqDAR" acronym
- **Evidence pointer** Abstract; location not provided
- **Issue** The acronym eqDAR is introduced without expansion or explanation of its meaning.
- **Required correction** Expand the acronym at first use and briefly explain the name's significance, if any.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility of results
- **Affected element** WW-domain folding results
- **Evidence pointer** Abstract; location not provided
- **Issue** The abstract states that eqDAR "reveals distinct sequences of β-hairpin formation along parallel folding pathways of the WW-domain," but provides no quantitative detail or comparison to prior experimental or computational results for this system.
- **Required correction** Provide quantitative descriptors of the folding pathways (e.g., order parameters, populations, rates) and compare to known WW-domain folding behavior from the literature.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Timescale comparison
- **Evidence pointer** Abstract; location not provided
- **Issue** The 56 μs and 16 μs values are reported without uncertainty estimates or information on the number of independent simulations.
- **Required correction** Report standard errors or confidence intervals for both timescale estimates and state the number of replicates used.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Accessibility for nonspecialists
- **Affected element** Abstract readability
- **Evidence pointer** Abstract; location not provided
- **Issue** The abstract uses specialized terminology (equivariant graph neural networks, variational learning, committor calculations, hyperspherical representation) without brief explanations, which may limit accessibility for readers outside computational biophysics.
- **Required correction** Add brief parenthetical explanations for key technical terms or restructure the abstract to introduce concepts more gradually.

## Risk / unsupported claims
- The comparative claim of 56 μs versus 16 μs for the slowest relaxation timescale is unsupported without details on uncertainty, methodology, and the source of the 16 μs value.
- The claim that attention-selected features are kinetically relevant is unsupported without details on the independent kinetic model and the comparison metric.
- The mechanistic finding of hydrogen-bond disruption versus redistribution during rotational versus translational steps is unsupported without details on committor calculations, transition-state ensemble selection, and statistical analysis.
- The claim of "previously overlooked" protein–DNA interaction motifs cannot be verified without a literature search and comparison to prior structural and mutational studies.
- The general claim that eqDAR "learns kinetically relevant molecular representations without manually selected descriptors" is plausible but cannot be evaluated without details on the representation learning objective and its relationship to the slow dynamics.
- The WW-domain folding pathway results are reported without quantitative detail, making them unassessable from the abstract.