## Review setup
- **Input scope** Full manuscript text (preprint, bioRxiv)
- **Assessment boundary** Scientific claims, methodology, evidence quality, and reproducibility as presented in the supplied text
- **Shared manuscript claim summary** The authors report that Claude, an AI assistant, supervised by two scientists, optimized inference for 36 biomolecular model implementations in under four weeks. They claim speedups (Exact mode 1.6x, Fast mode 4.1x), negligible accuracy changes, a new GPU kernel (FlashPairformer v1, 2.7x faster), capability to run large complexes (>10,000 tokens) on a single 8-GPU node, and de novo protein binder design with comparable in silico scores to prior campaigns using ~100x fewer GPU hours.
- **Visible evidence base** Abstract only; no methods, figures, tables, or supplementary materials provided
- **Missing materials affecting confidence** Full methods, benchmark protocols, hardware specifications, statistical analyses, code repository, model lists, accuracy metrics, and all numerical data supporting the claims

## Reviewer
- **Overall assessment** The manuscript presents a potentially impactful demonstration of AI-driven inference optimization for biomolecular models. The scope is broad and the reported results are striking. However, the abstract alone provides insufficient detail to evaluate the rigor of the benchmarks, the validity of the accuracy assessments, or the reproducibility of the claimed outcomes. The central claims, while plausible, are not verifiable from the supplied material. The work could be of significant interest to the computational biology and AI communities if the underlying evidence is robust, but the current submission does not establish the case.
- **Who would be interested in the results, and why** Computational biologists, bioinformaticians, and machine learning researchers working on biomolecular structure prediction, protein design, and genomics. The potential for large speedups and reduced memory requirements would appeal to those running large-scale inference. The demonstration of AI-driven code optimization is also relevant to the broader AI-for-science community.
- **Major strengths** The reported scope is impressive, covering 36 model implementations and 30+ models. The three-mode design (Exact, Fast, Big) is a practical and thoughtful framework. The claim of bit-for-bit reproduction in Exact mode is a strong and testable standard. The reported speedups and the ability to handle very large complexes address real bottlenecks in the field. The release of optimized code is a valuable contribution if the code is functional and well-documented.
- **Major Concerns** See detailed items below.
- **Minor Comments** See detailed items below.
- **Technical failings that need to be addressed before the case is established** R1-M1 (benchmark methodology), R1-M2 (accuracy assessment), R1-M3 (large complex claims), R1-M4 (binder design claims), R1-M5 (reproducibility)
- **Assessment against Nature-style criteria** Originality: The concept of using an AI assistant to optimize inference across a broad suite of biomolecular models is novel and potentially high-impact. Scientific importance: If validated, the results could substantially lower the computational barrier for using these models, which is a significant practical advance. Interdisciplinary readership: The work bridges AI, computational biology, and software engineering, and would appeal to a broad audience. Technical soundness: Not assessable from the abstract; the lack of methodological detail is a critical gap. Readability for nonspecialists: The abstract is clear and accessible, but the technical claims require more context to be fully appreciated.
- **Recommendation posture** Currently not established from the provided evidence. The claims are intriguing but require full methodological transparency and rigorous validation. I would be supportive if the technical concerns are resolved in a full manuscript with complete data.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodology
- **Claim pointer** "Exact mode ran the forward pass of 14 structure prediction models on average 1.6× faster than the unmodified models on NVIDIA H100 GPUs, and Fast mode ran the forward pass of the 13 models that have one on average 4.1× faster."
- **Evidence pointer** Abstract; location not provided
- **Concern** The benchmark methodology is not described. It is unclear how the speedups were measured, including whether they represent end-to-end inference or isolated kernel times, what batch sizes and input lengths were used, whether warm-up and repeated runs were performed, and how variance was handled. The selection criteria for the 14 and 13 models are not stated.
- **Why it matters** Without a clear and standardized benchmark protocol, the reported speedups cannot be reproduced or compared across models. Inconsistent benchmarking is a common source of inflated performance claims.
- **Resolution test** Provide a detailed benchmark protocol, including hardware, software versions, input configurations, number of runs, and statistical treatment. Report per-model speedups and the aggregate metric with confidence intervals.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence quality
- **Claim pointer** "The share of acceptably predicted interfaces, pooled over 13 model configurations (1,925 model–target pairs), changed by less than one percentage point in every mode, and no pooled change was distinguishable from zero."
- **Evidence pointer** Abstract; location not provided
- **Concern** The accuracy assessment is described only in aggregate. The definition of "acceptably predicted interfaces" is not given, the specific models and targets are not listed, and the statistical test used to determine that changes are "not distinguishable from zero" is not described. The pooling of results across diverse model configurations may mask per-model degradations.
- **Why it matters** The claim that accuracy is preserved is central to the utility of the optimized models. An aggregate metric can hide significant failures in individual models, and the lack of a defined threshold and statistical framework undermines confidence.
- **Resolution test** Define the accuracy metric and threshold. Provide per-model and per-target results, a description of the statistical analysis, and a breakdown of any cases where accuracy changed by more than the pooled average.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence quality
- **Claim pointer** "Big mode enabled accurate predictions of complexes larger than 10,000 tokens (amino acids, nucleotides, and atoms from small molecules and ions) on a single 8-GPU node, and it ran inference on protein assemblies of up to 70,320 residues on a node of eight B300 GPUs, although these predictions were not accurate."
- **Evidence pointer** Abstract; location not provided
- **Concern** The claim of "accurate predictions" for complexes larger than 10,000 tokens is not supported by any metric or comparison. The statement that predictions on 70,320 residues were "not accurate" raises questions about the utility of the Big mode at scale. The hardware (B300 GPUs) is not a standard reference, and the memory savings mechanism is not described.
- **Why it matters** The ability to handle large complexes is a key claimed advantage. Without a clear definition of accuracy and a demonstration of its validity, the claim is unsubstantiated. The admission of inaccuracy at the largest scale weakens the practical value of the claim.
- **Resolution test** Provide accuracy metrics (e.g., TM-score, lDDT, DockQ) for the large complex predictions, compare to a reference method, and clarify the practical limits of Big mode. Describe the memory reduction technique and its trade-offs.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence quality
- **Claim pointer** "Finally, Claude designed protein binders with in silico scores comparable to those of earlier campaigns that could use about 100 times as many GPU hours."
- **Evidence pointer** Abstract; location not provided
- **Concern** The binder design claim is vague. The "in silico scores" are not defined, the comparison to "earlier campaigns" is not specified, and the number of designed binders and the success criteria are not stated. The use of a single GPU for 24 hours is mentioned, but the total compute and the design protocol are not described.
- **Why it matters** Protein binder design is a complex task, and in silico scores are not a substitute for experimental validation. The claim of comparable performance with far less compute is significant but requires a clear definition of the scoring metric and the baseline.
- **Resolution test** Define the in silico scoring metric, provide the distribution of scores for designed binders and for the comparison campaigns, and describe the design protocol and any experimental validation if available.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** Yes
- **Axis** Reproducibility
- **Claim pointer** "We release the optimized code for all models."
- **Evidence pointer** Abstract; location not provided
- **Concern** The code release is mentioned but no repository link, license, or documentation is provided. The claim that Claude produced the code "under the supervision of two scientists" raises questions about the review process and the reliability of the generated code.
- **Why it matters** Reproducibility is a core requirement for scientific claims. Without access to the code and a clear description of how it was validated, the results cannot be independently verified.
- **Resolution test** Provide a public repository with the code, a detailed README, and a description of the validation process, including any tests performed to ensure correctness.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Terminology
- **Evidence pointer** Abstract; location not provided
- **Issue** The term "field-standard kernels" is used without a specific reference or benchmark comparison.
- **Required correction** Specify which kernels are considered "field-standard" and provide a direct comparison with FlashPairformer v1.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Model coverage
- **Evidence pointer** Abstract; location not provided
- **Issue** The abstract mentions "36 model implementations" and "more than 30 open-source models" but does not list them.
- **Required correction** Provide a table listing all models, their versions, and the modes available for each.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Hardware specification
- **Evidence pointer** Abstract; location not provided
- **Issue** The use of "B300 GPUs" is not a standard reference and may confuse readers.
- **Required correction** Clarify the hardware specification, including the GPU model and memory configuration.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Statistical reporting
- **Evidence pointer** Abstract; location not provided
- **Issue** The claim that "no pooled change was distinguishable from zero" lacks a reported p-value or confidence interval.
- **Required correction** Report the statistical test used and the corresponding p-value or confidence interval.

## Risk / unsupported claims
- The claim of "accurate predictions" for complexes larger than 10,000 tokens is unsupported by any defined metric or comparison.
- The claim of "comparable in silico scores" for binder design is unsupported without a defined scoring metric and baseline.
- The speedup claims (1.6x and 4.1x) are not verifiable without a detailed benchmark protocol.
- The claim that "no pooled change was distinguishable from zero" is not verifiable without statistical details.
- The overall feasibility and reliability of the AI-generated code cannot be assessed without access to the code and validation results.