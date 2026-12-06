## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the supplied abstract
- **Shared manuscript claim summary** The abstract argues that AlphaFold has had a smaller impact on intrinsic disorder prediction than on structure prediction, that recent improvements in disorder prediction are largely driven by protein language models (PLMs), and that adoption of PLM outputs, especially from ESM-2 and ProstT5, has led to significantly higher accuracy. It also states that over 130 disorder prediction methods have been published and that CAID participation is growing.
- **Visible evidence base** Abstract text only. No figures, tables, methods, or quantitative results are provided.
- **Missing materials affecting confidence** Full manuscript, all figures and tables, quantitative performance comparisons, method descriptions, statistical analyses, and any supporting data. The abstract contains no numerical results or methodological detail.

## Reviewer

- **Overall assessment** The abstract presents a plausible and timely perspective on the state of intrinsic disorder prediction, with a clear central thesis that PLMs, rather than AlphaFold, have driven recent accuracy gains. However, the claims are made without any quantitative evidence in the supplied material. The comparative assessment of AlphaFold versus PLM impact, the magnitude of accuracy improvements, and the specific advantages of ESM-2 and ProstT5 are all unverifiable from the abstract alone. The manuscript may be of interest to the computational biology community, but the case is not established from the provided evidence.
- **Who would be interested in the results, and why** Computational biologists and bioinformaticians working on protein function prediction, particularly those developing or using disorder predictors. Researchers in the protein language model community would also be interested in the demonstrated utility of PLM embeddings for downstream prediction tasks. The perspective may also appeal to experimentalists who use disorder predictions to guide functional studies, as it offers guidance on current best practices.
- **Major strengths** The abstract addresses a timely and important question, namely the relative impact of AlphaFold and PLMs on a specific prediction task. The framing is clear and the central claim is well articulated. The focus on a rapid methodological shift in the field is a useful contribution to the literature.
- **Major Concerns** The abstract provides no quantitative support for its central claims. The statement that AlphaFold had a smaller impact on disorder prediction than on structure prediction is presented as a finding, but no comparative data are shown. The claim that PLM adoption led to significantly higher accuracy is similarly unsupported by any numbers. The specific mention of ESM-2 and ProstT5 as yielding better performance is not backed by any reported metrics. Without access to the full manuscript, the strength of these claims cannot be assessed.
- **Minor Comments** The abstract would benefit from including at least one quantitative summary, such as a range of accuracy improvements or a benchmark comparison. The phrase "rapid shift" is vague and could be supported by a count of methods or a timeline. The concerns and suggestions mentioned in the final sentence are not previewed, which reduces the reader's ability to gauge the depth of the discussion.
- **Technical failings that need to be addressed before the case is established** The absence of any reported performance metrics or comparative analysis in the abstract means that the central claims are not verifiable from the supplied material. The full manuscript must provide quantitative evidence for the relative impact of AlphaFold versus PLMs and for the superiority of newer PLMs.
- **Assessment against Nature-style criteria** Originality: The question is not entirely new, but the specific comparative framing between AlphaFold and PLMs is a useful contribution. Scientific importance: The topic is relevant to a broad computational biology audience, and the conclusions could influence method selection. Interdisciplinary readership: The abstract is accessible to nonspecialists, though the lack of quantitative detail limits its impact. Technical soundness: Cannot be assessed from the abstract alone. Readability for nonspecialists: The abstract is clearly written and avoids jargon, which is a positive feature.
- **Recommendation posture** Currently not established from the provided evidence. The abstract is promising and the topic is relevant, but the absence of quantitative support means that the claims cannot be evaluated. A revised abstract with at least one key performance comparison would strengthen the case.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The abstract claims that AlphaFold had a smaller impact on intrinsic disorder prediction than on protein structure prediction.
- **Evidence pointer** Abstract text, location not provided
- **Concern** The claim is presented as a finding, but no comparative data are provided. The abstract does not report any metrics comparing disorder prediction performance before and after AlphaFold, nor does it compare AlphaFold-based methods to other approaches.
- **Why it matters** This is a central thesis of the manuscript. Without quantitative evidence, the claim is an assertion rather than a demonstrated result. Readers cannot judge the magnitude of the alleged smaller impact.
- **Resolution test** The full manuscript must include a quantitative comparison, such as benchmark scores for disorder predictors with and without AlphaFold inputs, or a statistical analysis of method performance over time.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The abstract claims that recent improvements in disorder prediction were largely driven by the adoption of PLMs, with significantly higher accuracy when using ESM-2 and ProstT5.
- **Evidence pointer** Abstract text, location not provided
- **Concern** No performance numbers are reported. The claim of "significantly higher accuracy" is not supported by any data in the abstract. The specific advantage of ESM-2 and ProstT5 over other PLMs is asserted but not quantified.
- **Why it matters** This is the main positive claim of the manuscript. Without reported metrics, the reader cannot assess the magnitude of the improvement or the basis for recommending specific PLMs.
- **Resolution test** The full manuscript must provide benchmark results, such as area under the curve or accuracy values, comparing PLM-based predictors to non-PLM methods and comparing different PLMs.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Scope justification
- **Claim pointer** The abstract states that over 130 methods have been published and that CAID participation is growing, implying a comprehensive analysis of recent developments.
- **Evidence pointer** Abstract text, location not provided
- **Concern** The abstract does not describe the criteria for selecting the methods analyzed. It is unclear whether the analysis covers all 130 methods or a subset, and how the "recent developments" were chosen.
- **Why it matters** Without a clear scope, the reader cannot determine whether the conclusions are based on a systematic review or a selective analysis, which affects the generalizability of the claims.
- **Resolution test** The full manuscript must describe the method selection process, including inclusion and exclusion criteria, and ideally provide a table of analyzed methods.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract wording
- **Evidence pointer** Abstract text, location not provided
- **Issue** The phrase "rapid shift" is vague and does not convey the pace or extent of the change.
- **Required correction** Provide a quantitative descriptor, such as the number of methods adopting PLM inputs per year, or a timeline of method releases.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Abstract content
- **Evidence pointer** Abstract text, location not provided
- **Issue** The final sentence mentions concerns and suggestions but does not preview any of them.
- **Required correction** Add a brief indication of the nature of these concerns, such as benchmark limitations or interpretability issues, to help the reader gauge the discussion.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Quantitative reporting
- **Affected element** Abstract content
- **Evidence pointer** Abstract text, location not provided
- **Issue** The abstract contains no numerical results, which weakens its impact.
- **Required correction** Include at least one key performance metric, such as a representative accuracy improvement or a comparison of top methods.

## Risk / unsupported claims

- The claim that AlphaFold had a smaller impact on disorder prediction than on structure prediction is unsupported in the abstract.
- The claim that PLM adoption led to significantly higher accuracy is unsupported in the abstract.
- The specific superiority of ESM-2 and ProstT5 over other PLMs is unsupported in the abstract.
- The statement that over 130 methods have been published is not verifiable from the abstract alone.
- The claim of growing CAID participation is not verifiable from the abstract alone.