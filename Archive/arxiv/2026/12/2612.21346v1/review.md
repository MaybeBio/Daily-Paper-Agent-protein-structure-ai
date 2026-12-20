## Review setup

- **Input scope** Abstract only (title, author list, and arXiv landing page metadata; no full text, figures, tables, or supplementary materials were provided)
- **Assessment boundary** Assessment is limited to the claims and evidence that can be inferred from the title and the arXiv listing. No methodological details, results, or data descriptions are available for evaluation.
- **Shared manuscript claim summary** The manuscript presents "BaGround," a benchmark for evaluating large language models (LLMs) on antibody binding prediction tasks. The title indicates a focus on benchmarking, suggesting the work introduces a new evaluation framework or dataset for this specific application.
- **Visible evidence base** Title, author list, submission date, arXiv identifier, and the abstract page text. No abstract text, figures, tables, or supplementary information were included in the provided material.
- **Missing materials affecting confidence** The full abstract text, main manuscript, all figures, tables, methods descriptions, dataset details, and any results or statistical analyses. The absence of these materials makes it impossible to assess the validity, novelty, or significance of the proposed benchmark.

## Reviewer

- **Overall assessment** The provided material is insufficient for a substantive scientific review. Only the title and bibliographic metadata are available, with no abstract or manuscript content. The title suggests a potentially useful contribution to the field of antibody bioinformatics, but without access to the actual claims, methodology, or results, no meaningful evaluation can be conducted. The review below is therefore limited to what can be inferred from the title and the stated scope, and all substantive assessments are marked as "not assessable" due to missing evidence.
- **Who would be interested in the results, and why** Based on the title, researchers in computational immunology, antibody engineering, and machine learning for drug discovery would likely be interested. The benchmarking of LLMs for antibody binding prediction addresses a growing need for standardized evaluation in this domain. However, the specific value proposition cannot be determined without the full text.
- **Major strengths** From the title alone, the work appears to address a timely and relevant topic, namely the systematic evaluation of LLMs for a biologically and therapeutically important prediction task. The introduction of a dedicated benchmark, "BaGround," could provide a useful community resource if it includes well-curated data and robust evaluation protocols. No further strengths can be identified from the available material.
- **Major Concerns** None can be substantively identified because the manuscript content is not available. The following concerns are raised based on the absence of evidence and the general nature of benchmarking studies.
- **Minor Comments** None can be substantively identified from the available material. The following comments are limited to procedural and reporting considerations that would apply to any benchmarking manuscript.
- **Technical failings that need to be addressed before the case is established** Not assessable. No technical content was provided. The case for the benchmark's validity, utility, and novelty cannot be established from the title alone.
- **Assessment against Nature-style criteria** Originality: Not assessable. The title suggests a new benchmark, but its novelty relative to existing antibody prediction benchmarks cannot be evaluated. Scientific importance: Not assessable. The potential importance of a standardized LLM benchmark for antibody binding is plausible, but the actual contribution cannot be judged. Interdisciplinary readership: Not assessable. The topic bridges machine learning and immunology, but the presentation and accessibility for both communities cannot be assessed. Technical soundness: Not assessable. No methods, data, or results are available. Readability for nonspecialists: Not assessable. No text is available to evaluate.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The manuscript claims to present a benchmark for LLM-based antibody binding prediction, as indicated by the title.
- **Evidence pointer** Title only; no abstract, figures, or tables were provided
- **Concern** The entire scientific content of the manuscript is unavailable. No abstract, methods, results, or data descriptions were provided for review. The title alone cannot support any assessment of the benchmark's design, implementation, or validity.
- **Why it matters** A scientific review requires access to the claims, evidence, and reasoning presented in the manuscript. Without this material, it is impossible to determine whether the benchmark is well-constructed, whether the evaluation is fair and comprehensive, or whether the conclusions are supported by the data.
- **Resolution test** Provide the full abstract and manuscript text, including all figures, tables, and supplementary materials, so that the benchmark design, dataset curation, evaluation metrics, and results can be independently assessed.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Claim substantiation
- **Claim pointer** The title implies that "BaGround" serves as a benchmark for antibody binding prediction, which carries an implicit claim of utility and validity for this purpose.
- **Evidence pointer** Location not provided
- **Concern** No evidence is presented to support the claim that BaGround is a valid or useful benchmark. There is no description of the dataset composition, the selection of LLMs, the evaluation metrics, or the comparison with existing benchmarks. The benchmark's scope, limitations, and intended use cases are entirely unknown.
- **Why it matters** A benchmark's value depends on its design quality, data curation, and evaluation rigor. Without any of these details, the claim that BaGround is a benchmark for antibody binding prediction is unsupported and cannot be evaluated for its contribution to the field.
- **Resolution test** Provide a detailed description of the benchmark, including dataset statistics, curation protocols, evaluation metrics, baseline comparisons, and a discussion of limitations and potential biases.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Reporting completeness
- **Affected element** Abstract and manuscript structure
- **Evidence pointer** Location not provided
- **Issue** The arXiv listing does not include an abstract, which is unusual and limits the initial accessibility of the work to potential readers.
- **Required correction** Ensure that the arXiv submission includes a complete abstract that summarizes the benchmark's purpose, design, key results, and conclusions.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Data and code availability
- **Evidence pointer** Location not provided
- **Issue** No information is provided about the availability of the benchmark data, evaluation code, or model implementations, which are essential for reproducibility and community adoption.
- **Required correction** Include a clear statement on data and code availability, with links to public repositories if applicable, in the manuscript and the arXiv listing.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Comparative context
- **Affected element** Related work
- **Evidence pointer** Location not provided
- **Issue** Without the full text, it is unclear how BaGround relates to existing antibody prediction benchmarks or LLM evaluation frameworks, which is important for positioning the contribution.
- **Required correction** Provide a thorough comparison with existing benchmarks and evaluation frameworks in the manuscript, highlighting the specific gaps that BaGround addresses.

## Risk / unsupported claims

- The claim that BaGround is a benchmark for antibody binding prediction is unsupported by the provided material, as no abstract or manuscript content was available.
- Any implied claim of novelty, utility, or superiority over existing benchmarks is not assessable from the title alone.
- Any claim regarding the performance of LLMs on antibody binding prediction, if present in the full manuscript, cannot be evaluated from the available evidence.