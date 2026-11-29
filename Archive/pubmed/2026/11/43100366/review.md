## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no access to full manuscript, figures, tables, or supplementary materials
- **Shared manuscript claim summary** The authors present StoiAgent, an LLM-powered AI agent that integrates sequence, structural, and literature evidence to predict protein complex stoichiometry with interpretable reasoning traces. On 56 CASP17 targets, it reports top-1 accuracy of 75.0%, outperforming PreStoi with AlphaFold3 ranking (51.8%) and matching StoPred, while exceeding StoPred on top-3 and top-5 accuracy. It also claims superiority over general-purpose frontier LLMs and provides case studies with recorded reasoning traces.
- **Visible evidence base** Abstract text only; no methodological details, benchmark definitions, statistical analyses, or case study descriptions are provided
- **Missing materials affecting confidence** Full manuscript, methods section, benchmark target list, baseline implementation details, statistical significance tests, case study figures, reasoning trace examples, and model configuration details

## Reviewer
- **Overall assessment** The abstract presents a potentially valuable contribution to protein complex stoichiometry prediction, addressing a recognized gap in structural biology. The reported performance improvements are notable, particularly the 23.2 percentage-point gain over PreStoi with AlphaFold3 ranking. However, the abstract alone provides insufficient evidence to evaluate the robustness of the claims. Key methodological details, such as how the LLM agent retrieves and integrates evidence, how stoichiometry candidates are generated and ranked, and how baselines were configured, are absent. The lack of statistical significance testing and the absence of any error analysis or failure case discussion further limit the current assessment. The interpretability claim, while interesting, cannot be verified without access to the reasoning traces.
- **Who would be interested in the results, and why** Structural biologists and computational biologists working on protein complex modeling would be the primary audience. Researchers developing AI-driven tools for biomolecular structure prediction, particularly those using LLM-based agents, would also find the approach relevant. The interpretability aspect may appeal to those seeking to understand and trust AI predictions in biological contexts.
- **Major strengths** The problem addressed is timely and important, as stoichiometry is a known bottleneck in protein complex structure prediction. The use of an open-weight LLM backbone (Qwen3.6-27B) is commendable for reproducibility and accessibility. The reported performance improvements over existing methods are substantial, and the emphasis on interpretable reasoning traces addresses a growing demand for explainable AI in biology.
- **Major Concerns** The following concerns are identified from the abstract.
- **Minor Comments** The following comments are identified from the abstract.
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3, R1-M4
- **Assessment against Nature-style criteria** Originality: The concept of using an LLM-powered agent for stoichiometry prediction appears novel, though the abstract does not clarify how it differs fundamentally from existing LLM-based approaches. Scientific importance: The problem is significant, and the reported gains are potentially impactful, but the evidence base is too thin to confirm. Interdisciplinary readership: The work bridges AI and structural biology, which could attract a broad audience, but the abstract assumes familiarity with both fields. Technical soundness: Cannot be assessed from the abstract alone; key methodological details and statistical rigor are missing. Readability for nonspecialists: The abstract is reasonably clear but uses field-specific terms (e.g., CASP17, AlphaFold3) without sufficient context for a general scientific audience.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "On 56 CASP17 protein complex targets, it achieves top-1 accuracy of 75.0%, which represents a 23.2 percentage-point improvement over PreStoi with AlphaFold3 ranking (51.8%) and matches the top-1 accuracy of StoPred."
- **Evidence pointer** Abstract, performance comparison section; location not provided
- **Concern** The abstract reports performance metrics without any indication of statistical significance, variance, or confidence intervals. The comparison to PreStoi and StoPred lacks details on whether the same targets, same evaluation protocol, and same computational resources were used. The 23.2 percentage-point improvement could be driven by a few favorable cases or by differences in baseline configuration.
- **Why it matters** Without statistical rigor, the reported improvements cannot be distinguished from random variation or methodological artifacts. This is critical for establishing that StoiAgent genuinely outperforms existing methods.
- **Resolution test** Provide per-target results, statistical tests (e.g., paired bootstrap or McNemar's test), and a detailed description of baseline configurations to confirm the improvement is robust and not due to evaluation differences.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "StoiAgent has a higher top-3 and top-5 accuracy than StoPred (85.7% versus 80.4% and 87.5% versus 85.7%, respectively)."
- **Evidence pointer** Abstract, performance comparison section; location not provided
- **Concern** The top-3 and top-5 accuracy differences are reported as absolute percentages, but the abstract does not indicate whether these differences are statistically significant. The margins are relatively small (5.3 and 1.8 percentage points), and without error bars or significance testing, these differences may not be meaningful.
- **Why it matters** Overstating small performance gaps could mislead readers about the practical advantage of StoiAgent over StoPred, particularly for top-5 accuracy where the difference is minimal.
- **Resolution test** Provide statistical significance tests for top-3 and top-5 comparisons, and report confidence intervals or per-target breakdowns to demonstrate the reliability of these differences.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Reproducibility
- **Claim pointer** "An open-weight LLM model, Qwen3.6-27B, is used by StoiAgent as the LLM backbone to combine sequences, structural templates, AlphaFold3 structure predictions, and literature evidence, and perform stoichiometry candidate generation and ranking."
- **Evidence pointer** Abstract, methods description; location not provided
- **Concern** The abstract does not describe how the LLM agent retrieves and integrates the various evidence types, how the candidate generation and ranking are implemented, or how the reasoning traces are produced. Without these details, the method cannot be reproduced or independently validated.
- **Why it matters** Reproducibility is a core requirement for scientific claims. The lack of methodological detail prevents other researchers from implementing or testing StoiAgent, undermining the contribution's utility.
- **Resolution test** Provide a detailed methods section, including prompt design, evidence retrieval mechanisms, candidate generation strategy, ranking algorithm, and the exact role of AlphaFold3 predictions.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Interpretability
- **Claim pointer** "Case studies further illustrate how StoiAgent evaluates competing assembly hypotheses by integrating complementary evidence, with recorded reasoning traces documenting its decision-making process."
- **Evidence pointer** Abstract, case studies section; location not provided
- **Concern** The claim of interpretability is central to the paper's value proposition, but the abstract provides no examples of reasoning traces or any analysis of their quality, correctness, or utility. It is unclear whether the reasoning traces are genuinely informative or merely post-hoc rationalizations.
- **Why it matters** If the interpretability claim is not substantiated, the paper's distinct advantage over black-box methods is weakened. Readers need to see concrete evidence that the reasoning traces are accurate and useful for guiding downstream modeling.
- **Resolution test** Include at least one detailed case study with the full reasoning trace, an analysis of how the evidence was weighted, and a comparison of the final prediction against experimental or structural validation.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract, performance comparison
- **Evidence pointer** Abstract, performance comparison section; location not provided
- **Issue** The abstract states that StoiAgent "matches the top-1 accuracy of StoPred" but does not specify the exact StoPred top-1 accuracy value. This makes the comparison incomplete.
- **Required correction** Provide the exact top-1 accuracy for StoPred to allow readers to assess the claim directly.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Scope
- **Affected element** Abstract, benchmark description
- **Evidence pointer** Abstract, performance comparison section; location not provided
- **Issue** The abstract mentions "56 CASP17 protein complex targets" but does not describe the diversity of these targets (e.g., size, complexity, number of subunits). This limits the generalizability assessment.
- **Required correction** Briefly describe the target set characteristics or refer to a supplementary table that lists them.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Abstract, comparison with frontier LLMs
- **Evidence pointer** Abstract, performance comparison section; location not provided
- **Issue** The claim that StoiAgent "outperforms general-purpose frontier LLMs, including ChatGPT and Gemini" lacks specific metrics or a description of how these LLMs were prompted or evaluated.
- **Required correction** Provide the comparison metrics and a brief description of the evaluation protocol for ChatGPT and Gemini.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Readability
- **Affected element** Abstract, terminology
- **Evidence pointer** Abstract, overall text; location not provided
- **Issue** Terms like "agentic AI" and "chain of thoughts" are used without definition, which may confuse nonspecialist readers.
- **Required correction** Add brief definitions or contextual explanations for these terms in the abstract.

## Risk / unsupported claims
- The claim of a 23.2 percentage-point improvement over PreStoi with AlphaFold3 ranking is unsupported without statistical significance testing and baseline configuration details.
- The claim of higher top-3 and top-5 accuracy than StoPred is unsupported without significance testing or confidence intervals.
- The claim of outperforming ChatGPT and Gemini is unsupported without specific metrics or evaluation details.
- The interpretability claim, including reasoning traces, is unverifiable from the abstract alone.
- The generalizability of the method beyond CASP17 targets is not assessable from the provided information.