## Review setup
- **Input scope** Full manuscript text (Summary, Introduction, Workflows, Implementation, Benchmark validation, Discussion, and supplementary metadata)
- **Assessment boundary** Scientific and technical evaluation of the software described, the claims made about its functionality and performance, and the evidence provided to support those claims
- **Shared manuscript claim summary** The authors present CABS-flex standalone 3, an open-source Python 3 command-line platform that integrates three coarse-grained modeling workflows: protein flexibility simulation, de novo peptide structure modeling (linear and cyclic), and protein-peptide docking. The platform builds on the established CABS-flex and CABS-dock ecosystem, adds deep-learning-based cg2all reconstruction, and provides command-line control for reproducible and batch-oriented use.
- **Visible evidence base** Manuscript text, two tables (referenced but not shown in the provided material), one figure (referenced but not shown), and references to online documentation and supplementary materials
- **Missing materials affecting confidence** Tables 1 and 2, Figure 1, online documentation content, benchmark datasets, comparison protocols, and quantitative results referenced in the text are not provided. This substantially limits the ability to verify performance claims.

## Reviewer
- **Overall assessment** This manuscript describes a software update that consolidates and extends an established modeling ecosystem. The work is likely useful to the structural bioinformatics community, and the integration of cg2all reconstruction is a plausible technical improvement. However, the manuscript as provided is largely descriptive, with key quantitative evidence relegated to tables, figures, and online materials that were not made available for review. The central claims about performance, benchmarking, and usability cannot be independently assessed from the supplied text. The writing is clear and appropriately cautious in places, but the evidence base is insufficient to establish the case for a major software advance.
- **Who would be interested in the results, and why** Computational structural biologists, bioinformaticians, and researchers working on protein dynamics, peptide structure prediction, and protein-peptide interactions. The platform's command-line interface and open-source availability will appeal to users seeking reproducible, scriptable, and batch-oriented modeling workflows. The integration of deep-learning-based reconstruction may also interest researchers developing or applying coarse-grained modeling pipelines.
- **Major strengths** The manuscript is clearly written and places the software within a well-established methodological lineage. The authors are appropriately cautious about limitations, particularly regarding restraint dependence, membrane proteins, and the distinction between coarse-grained sampling and all-atom MD. The open-source, command-line design is a genuine strength for reproducibility and integration. The inclusion of cyclic peptide modeling and information-guided docking extends the platform's scope.
- **Major Concerns** The quantitative evidence for performance claims is not visible in the provided material. The manuscript relies heavily on references to previous studies and online materials, which is acceptable for a software note but weakens the case for novelty. The claim that cg2all shows "better or comparable" reconstruction is vague without the underlying comparison data. The benchmarking information is summarized in a table that was not provided, making the runtime and memory claims unverifiable. The discussion of limitations is good, but the manuscript does not clearly articulate what is genuinely new in this release beyond packaging existing functionality.
- **Minor Comments** The manuscript would benefit from a clearer statement of what specifically distinguishes this release from the previous standalone versions. The description of the three workflows is useful but somewhat repetitive. The authors should consider adding a brief note on software dependencies and installation requirements. The reference to "extended reporting and visualization" in the Summary is not elaborated in the main text.
- **Technical failings that need to be addressed before the case is established** The absence of the actual benchmark tables, figures, and comparison protocols means that the core performance claims cannot be evaluated. The claim about cg2all's superiority or comparability needs quantitative support. The runtime and memory figures are presented as facts but are not verifiable from the provided material.
- **Assessment against Nature-style criteria** Originality: Moderate. The work is an incremental update to an established platform, not a fundamentally new method. Scientific importance: Moderate. The software is likely useful, but the manuscript does not demonstrate a major advance in modeling capability. Interdisciplinary readership: Limited. The content is specific to structural bioinformatics and would not attract broad interdisciplinary attention. Technical soundness: Cannot be fully assessed from the provided material. The claims are plausible but unverified. Readability for nonspecialists: Good. The text is clear and accessible, though some domain expertise is assumed.
- **Recommendation posture** Currently not established from the provided evidence. The manuscript describes a potentially useful software tool, but the key quantitative claims are not visible in the supplied material. If the tables, figures, and online materials provide adequate support, the case could be made. As presented, the evidence base is insufficient.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The manuscript claims that cg2all reconstruction shows "better or comparable" backbone reconstruction relative to the previous MODELLER-based procedure, with side-chain accuracy being "more system-dependent."
- **Evidence pointer** Section 2, "Workflows and recent methodological updates"; details said to be in "online materials" (location not provided)
- **Concern** The central technical upgrade of this release is the integration of cg2all, yet the comparative evidence for its performance is not presented in the manuscript. The claim is qualitative and hedged, and the referenced online materials were not provided for review.
- **Why it matters** If the reconstruction improvement is not demonstrated, the main justification for this new release is weakened. Readers cannot assess whether the upgrade is beneficial or merely different.
- **Resolution test** Provide the comparison data, including metrics for backbone and side-chain accuracy across a defined test set, with appropriate statistical analysis. This could be in the main text or a clearly referenced supplement.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The manuscript states that benchmarking of the protein flexibility workflow across 32 CASP17 targets showed a consistent increase in runtime with system size, and provides specific runtime and memory figures for representative calculations.
- **Evidence pointer** Section 3, "Implementation and outputs"; benchmarking details said to be in "online materials" (location not provided)
- **Concern** The runtime and memory figures are presented as concrete numbers, but the underlying benchmarking data are not visible. The claim about a "consistent increase in runtime" is not supported by any shown data.
- **Why it matters** Performance claims are a key part of a software paper. Without the actual data, readers cannot verify the scalability or resource requirements, which are important for practical use.
- **Resolution test** Include the benchmarking table or figure in the main text or supplement, showing runtime and memory as a function of system size, with hardware specifications and timing details.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** Table 1 is said to summarize representative benchmark results for the three workflows, with performance reported using metrics from corresponding benchmark studies.
- **Evidence pointer** Section 4.1, "Published benchmark validation"; Table 1 (not provided)
- **Concern** The table that is supposed to provide quantitative validation for the three workflows is not included in the provided material. The text refers to "previous studies" but does not summarize their findings in a way that supports the current manuscript's claims.
- **Why it matters** The manuscript's case for the platform's utility rests on these benchmarks. Without them, the reader cannot judge whether the software performs adequately for its intended tasks.
- **Resolution test** Provide Table 1 with the benchmark results, including the metrics used, the datasets, and the comparison baselines. If the results are from previous publications, summarize them clearly and cite the sources.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Novelty and contribution
- **Claim pointer** The manuscript states that the new version "brings together previous standalone functionality with recent developments" and "extends the CABS ecosystem from separate web-server and standalone tools toward a more integrated, scriptable framework."
- **Evidence pointer** Section 1, "Introduction"; Section 5, "Discussion"
- **Concern** The manuscript does not clearly articulate what is genuinely new in this release beyond the integration of existing tools and the addition of cg2all. The novelty claim is vague.
- **Why it matters** For a software paper, the contribution must be clearly defined. If the release is primarily a repackaging, the scientific case is weaker.
- **Resolution test** Clearly state the specific new features, algorithms, or capabilities introduced in this version, and explain how they differ from the previous standalone versions.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Summary
- **Evidence pointer** Summary section
- **Issue** The Summary mentions "extended reporting and visualization" but this is not elaborated in the main text.
- **Required correction** Briefly describe what the extended reporting and visualization features are, or remove the claim if it is not substantive.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Section 3, "Implementation and outputs"
- **Evidence pointer** Section 3
- **Issue** The manuscript does not state the software dependencies, installation requirements, or supported operating systems.
- **Required correction** Add a brief note on installation and dependencies, or refer to the documentation for these details.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Readability
- **Affected element** Section 2, "Workflows and recent methodological updates"
- **Evidence pointer** Section 2
- **Issue** The description of the three workflows is somewhat repetitive, with similar phrasing used for each.
- **Required correction** Consider condensing the workflow descriptions and focusing on the differences between them.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Section 4.2, "Example workflows"
- **Evidence pointer** Section 4.2
- **Issue** The manuscript mentions Table 2 with example commands but does not show any example output or explain how to interpret the results.
- **Required correction** Provide a brief description of what the outputs look like and how users should interpret them, or refer to the documentation.

## Risk / unsupported claims
- The claim that cg2all shows "better or comparable" reconstruction performance is unsupported in the provided material.
- The runtime and memory figures for representative calculations are unverifiable without the benchmarking data.
- The benchmark results summarized in Table 1 are not visible and cannot be assessed.
- The claim that the platform is suitable for "reproducible studies, batch calculations, customized protocols, and downstream structural bioinformatics analyses" is plausible but not demonstrated with examples or evidence.
- The statement that the protein flexibility workflow can identify "flexible loops, termini, hinge-like regions, or alternative conformational states" is presented as a capability but is not validated with a case study in the provided text.