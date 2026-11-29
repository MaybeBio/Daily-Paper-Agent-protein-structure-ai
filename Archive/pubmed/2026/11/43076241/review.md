## Review setup
- **Input scope** Full manuscript text (abstract, introduction, theory, methods, results, discussion) without figures, tables, or supplementary material
- **Assessment boundary** Scientific validity, methodological soundness, clarity of claims, and adequacy of evidence as presented in the text; no assessment of figures or supplementary data beyond what is described
- **Shared manuscript claim summary** The authors introduce Free Energy Landscape Perturbation (FELP), a reweighting method that estimates mutation-induced shifts in conformational state populations from a reference molecular dynamics ensemble without simulating the mutant. The method partitions the reference trajectory into microstates, computes state-local Zwanzig factors from restrained energy differences, and applies diagnostics (effective sample size, generalized Pareto tail shape, harmonic exposure) to flag unreliable predictions. Performance is demonstrated on dipeptides, chignolin, T4 lysozyme, and EGFR kinase domain.
- **Visible evidence base** Text descriptions of methods, results, and comparisons to independent simulations and experimental data; no actual numerical data, figures, or tables are visible
- **Missing materials affecting confidence** All figures, tables, and supplementary material are absent; quantitative results (e.g., KL divergences, population shifts, error values) are described but not shown; no code or data availability statement is visible

## Reviewer
- **Overall assessment** The manuscript presents a conceptually interesting and potentially useful approach to a real problem in computational biophysics, namely estimating the effect of mutations on conformational equilibria without full resampling. The theoretical framework is clearly described and the authors are appropriately cautious about limitations. However, the evidence base as presented is insufficient to fully evaluate the method's performance. Key quantitative results are only described qualitatively, and the absence of figures and tables makes it impossible to assess the quality of agreement between FELP predictions and reference data. The EGFR case, which is the most demanding test, lacks any independent validation beyond a literature ordering, and the authors' own probe of the tail truncation raises questions about bias that are not fully resolved. The manuscript is well written and the conceptual contribution is clear, but the case for practical utility is not fully established from the supplied material.
- **Who would be interested in the results, and why** Computational biophysicists and structural biologists working on protein mutations, allosteric regulation, and drug resistance would be interested. The method addresses a practical bottleneck in evaluating many mutations against a shared conformational baseline, which is relevant to protein engineering and variant effect prediction. The diagnostic framework for assessing reweighting reliability is also of general interest to the molecular simulation community.
- **Major strengths** The conceptual framing is clear and addresses a genuine need. The state-local reweighting approach with explicit diagnostics is a thoughtful extension of existing population-shift methods. The authors are honest about limitations, including the solvent model mismatch and the inability to discover unsampled states. The EGFR tail-truncation probe is a commendable attempt to validate a controversial step.
- **Major Concerns** See detailed items below.
- **Minor Comments** See detailed items below.
- **Technical failings that need to be addressed before the case is established** R1-M1 (quantitative evidence missing), R1-M2 (EGFR validation insufficient), R1-M3 (bias of tail truncation not resolved)
- **Assessment against Nature-style criteria** Originality: the approach is a novel combination of existing ideas (state decomposition, Zwiegig reweighting, diagnostics) applied to a specific problem; it is not a fundamentally new concept but is a useful methodological contribution. Scientific importance: moderate to high for the computational biophysics community, but the impact depends on demonstrated performance, which is not fully visible here. Interdisciplinary readership: limited; the method is specialized and would primarily appeal to simulation practitioners rather than a broad biological audience. Technical soundness: the theory is sound as described, but the evidence for practical performance is incomplete. Readability for nonspecialists: the manuscript is clearly written and the concepts are explained well, though the technical detail is dense; a nonspecialist could follow the main argument.
- **Recommendation posture** Supportive if technical concerns are resolved, specifically if the quantitative evidence is made visible and the EGFR validation is strengthened.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The manuscript claims that FELP "recovers the stabilizing direction" and "halves the total variation error" for chignolin, and that T4 lysozyme L858A→WT "removes 85% of the discrepancy" with independent MD. These are quantitative claims, but no actual numbers, figures, or tables are visible in the supplied material.
- **Evidence pointer** Results sections for chignolin and T4 lysozyme; location not provided
- **Concern** The performance claims are central to the paper's thesis, but the evidence base is entirely descriptive. Without seeing the actual population shifts, error values, or comparison plots, it is impossible to assess whether the agreement is meaningful or coincidental. The authors state that FELP "halves" the error, but the magnitude of the remaining error is unknown. Similarly, the claim that EGFR mutations reproduce the "literature ordering" is too weak to be convincing without quantitative population estimates.
- **Why it matters** The method's utility depends on its accuracy in realistic systems. If the quantitative results are not visible, the reader cannot judge whether the method is practically useful or merely a proof of concept.
- **Resolution test** Provide the actual numerical results, including population estimates, error metrics, and comparison plots, either in the main text or in a clearly referenced supplement. The claims should be verifiable from the presented data.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Validation strength
- **Claim pointer** The EGFR kinase domain case is presented as the most demanding test, with the claim that FELP "reproduces the literature ordering" for L858R and G719S. However, no independent mutant trajectories were simulated, and the only check is a qualitative comparison to published work.
- **Evidence pointer** Results section for EGFR kinase domain; location not provided
- **Concern** The EGFR case is the only protein-sized system with a functional readout, and it is also the system requiring the largest tail truncation. The validation is limited to a qualitative ordering of two mutants, which is a weak test. The authors' own probe of the excluded scores shows that the truncation removes scores that do not survive side chain sampling, but the retained scores themselves shift by 4 to 8 kcal/mol, indicating that the absolute accuracy of the predictions is uncertain. Without independent simulation or experimental population data, the EGFR result cannot be considered a strong validation.
- **Why it matters** The EGFR case is meant to demonstrate the method's practical utility on a system of biological relevance. If the validation is only qualitative and the bias from truncation is not quantified, the case for practical utility is weakened.
- **Resolution test** Provide quantitative population estimates for the EGFR mutants and compare them to available experimental or simulation data. If independent mutant simulations are not feasible, at least quantify the uncertainty in the predictions and discuss how the truncation bias affects the conclusions.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological bias
- **Claim pointer** The tail truncation rule removes scores until the generalized Pareto shape parameter falls below k < 0.5, and the authors acknowledge that this "trades bias for variance." The EGFR probe shows that excluded scores are likely artifacts, but the retained scores also shift by 4 to 8 kcal/mol.
- **Evidence pointer** Theory section, Diagnostics and Quality Control subsection, Results section for EGFR kinase domain; location not provided
- **Concern** The bias-variance tradeoff is acknowledged but not quantified. The EGFR probe suggests that the truncation removes problematic scores, but it also shows that the retained scores are not stable under more thorough sampling. This raises the question of whether the truncation is sufficient to produce unbiased estimates, or whether it merely masks the problem. The authors state that the truncated estimator "remains biased in the sense described in Theory," but they do not provide a way to estimate the magnitude of this bias in practice.
- **Why it matters** If the bias is large, the predicted population shifts could be systematically wrong, even if the diagnostics look acceptable. The method's reliability depends on the bias being small relative to the effect being measured.
- **Resolution test** Provide a quantitative analysis of the bias introduced by the truncation rule, either through a controlled test case where the true answer is known or through a sensitivity analysis that varies the truncation threshold and shows how the predictions change.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of scope
- **Affected element** Introduction and Discussion
- **Evidence pointer** Introduction, Discussion; location not provided
- **Issue** The manuscript positions FELP as a bridge between local alchemical evaluation and ensemble-level interpretation, but the scope of applicability is not clearly defined. For example, it is not stated whether the method is intended for mutations that preserve the overall fold, or whether it could handle large conformational changes.
- **Required correction** Add a brief statement in the Discussion clarifying the intended scope and the types of mutations for which FELP is expected to be reliable.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Methods
- **Evidence pointer** Methods, FELP Workflow; location not provided
- **Issue** The description of the neighbor pooling and the L-curve criterion for selecting tau is clear conceptually, but the implementation details are not fully specified. For example, how is the "corner" of the L-curve defined in practice, and what are the default values for the pooling neighborhood?
- **Required correction** Provide more specific implementation details, either in the main text or in the supplementary material, to allow others to reproduce the method.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Interpretation of diagnostics
- **Affected element** Results, Overlap Diagnostics section
- **Evidence pointer** Results, Overlap Diagnostics Quantify When Reweighting Fails; location not provided
- **Issue** The harmonic exposure H is described as a measure of sensitivity to unsampled states, but the interpretation of specific H values is not discussed. For example, what is a "high" H value, and how should a user interpret H = 5% versus H = 20%?
- **Required correction** Add a brief discussion of how to interpret H values in practice, perhaps with reference to the benchmark results.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Comparison to alternatives
- **Affected element** Discussion
- **Evidence pointer** Discussion; location not provided
- **Issue** The manuscript compares FELP to direct resimulation and to single-structure scoring, but does not discuss how it compares to other reweighting approaches, such as MBAR with multiple intermediates or nonequilibrium switching, in terms of accuracy and cost.
- **Required correction** Add a brief comparison to alternative reweighting strategies, even if only qualitatively, to help readers understand the relative advantages and disadvantages of FELP.

## Risk / unsupported claims
- The claim that FELP "halves the total variation error" for chignolin is unsupported because the actual error values are not visible.
- The claim that T4 lysozyme L858A→WT "removes 85% of the discrepancy" is unsupported for the same reason.
- The claim that EGFR mutations "reproduce the literature ordering" is weak and not quantitatively supported.
- The claim that the tail truncation rule is effective is only partially supported by the EGFR probe, which is limited to one system and does not quantify the bias in the retained scores.
- The claim that FELP is "a practical bridge" between local alchemical evaluation and ensemble-level interpretation is not fully established without a broader benchmark across diverse systems.