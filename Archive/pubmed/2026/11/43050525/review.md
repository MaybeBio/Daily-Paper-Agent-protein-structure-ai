## Review setup
- **Input scope** Full manuscript text (abstract, introduction, results, discussion, materials and methods, supplementary materials description)
- **Assessment boundary** Scientific claims, methodological soundness, evidence quality, and presentation as presented in the provided manuscript text. No external data, figures, or supplementary materials were available for inspection.
- **Shared manuscript claim summary** The authors present GenNA, a 3.6-billion-parameter autoregressive decoder-only transformer model pretrained on a multimodal nucleotide-text corpus spanning 2221 eukaryotic species (~416 billion characters). The model is claimed to: (1) internalize relationships between nucleotide sequence syntax and functional semantics via natural language annotations; (2) exhibit sensitivity to sequence-annotation mismatches, mutation types, and species-label perturbations without explicit supervision; (3) generate statistically plausible nucleotide sequences consistent with target semantics, structural constraints, and species contexts; and (4) outperform or match existing models (Evo2-7B, GENERator-v2, HyenaDNA) in sequence recovery under short nucleotide prefixes.
- **Visible evidence base** Main text only. Figures and tables are referenced but not provided. Supplementary materials (figs. S1–S10, tables S1–S4, data S1) are referenced but not provided.
- **Missing materials affecting confidence** All figures, tables, and supplementary materials. Statistical details (exact distributions, confidence intervals, full test results) are only partially reported in text. Baseline model configurations and hyperparameters for comparison experiments are not fully specified. The held-out evaluation pool composition and selection criteria are not described in sufficient detail.

## Reviewer

- **Overall assessment** The manuscript presents a technically ambitious and potentially valuable contribution to the field of nucleotide foundation models. The core idea of conditioning nucleotide sequence generation on natural language annotations is timely and addresses a genuine gap in current approaches. The scale of pretraining data (2221 species, ~416 billion characters) is substantial, and the reported results suggest the model has learned meaningful cross-modal associations. However, the evidence as presented in the text alone is insufficient to fully evaluate the strength of the claims. Key quantitative results are reported as point estimates without measures of variance or statistical significance in several cases. The absence of figures and supplementary materials prevents verification of the qualitative claims about attention patterns, sequence logos, and distributional comparisons. The sequence recovery benchmark, while cleverly designed, relies on alignment identity as the sole metric, which may not capture functional validity. The manuscript would benefit from clearer articulation of the novelty relative to existing multimodal genomic models, and from more rigorous statistical reporting throughout.

- **Who would be interested in the results, and why** Computational biologists and bioinformaticians working on foundation models for genomics will find this work directly relevant. Researchers in synthetic biology and genetic engineering may be interested in the controllable generation capabilities. The cross-modal approach (nucleotide-text) may also appeal to the broader machine learning community working on multimodal learning for scientific domains. The demonstrated sensitivity to mutation types and species labels could be of interest to those studying sequence-function relationships and evolutionary genomics.

- **Major strengths**
  1. The core concept of using natural language annotations as the primary conditioning signal for nucleotide generation is novel and addresses a real limitation of existing models that rely on structured labels or sequence context alone.
  2. The scale and diversity of the pretraining corpus (2221 eukaryotic species) is a significant asset, potentially enabling broad cross-species generalization.
  3. The multi-faceted evaluation strategy (mismatch detection, mutation sensitivity, species perturbation, sequence recovery, and generation tasks) is comprehensive and thoughtful.
  4. The authors are appropriately cautious in interpreting ΔPPL as a proxy rather than a direct measure of functional effect, and they acknowledge the limitation of computational validation.
  5. The release of model weights, training code, and inference code is commendable and will facilitate reproducibility and community adoption.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "GenNA yields distinguishable perplexity responses to sequence-annotation mismatches, mutational variants, and species-label perturbations" (Abstract; Results section "GenNA internalizes sequence-function relationships" and "Zero-shot prediction of mutation effects")
- **Evidence pointer** Figures 2A–2J; location not provided for exact statistical values
- **Concern** The text reports point estimates (e.g., median PPL increase from 6.68 to 331.24 for mismatches; median ΔPPL values for different mutation classes) but does not report measures of dispersion, confidence intervals, or effect sizes across the full distribution of test samples. The permutation test p-values are reported for two analyses, but the number of permutations, the test statistic distribution, and the stability of the p-value estimates are not described. For the mutation analysis, only median values are given; the spread of ΔPPL across genes and positions is not characterized. Without these details, it is difficult to assess whether the reported differences are robust and meaningful or driven by outliers.
- **Why it matters** The central claim of the paper is that GenNA has internalized sequence-function relationships. This claim rests on the statistical separation between matched and mismatched conditions. If the separation is only present in the median but with substantial overlap in the distributions, the practical utility of the model for distinguishing functional from non-functional sequences would be limited. The current reporting does not allow this assessment.
- **Resolution test** Provide full distributions (e.g., box plots or violin plots) of PPL and ΔPPL values for all conditions, with sample sizes, confidence intervals, and effect sizes. Report the permutation test procedure in detail, including the number of permutations and the null distribution. For the mutation analysis, report the proportion of genes for which the expected ordering of ΔPPL across mutation classes is observed, not just the median.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological clarity
- **Claim pointer** "GenNA with natural language annotation guidance achieved higher alignment identities than Evo2-7B and GENERator-v2 when provided with short nucleotide prefixes [10 or 50 nucleotides]" (Results section "Annotation supports sequence recovery under limited context")
- **Evidence pointer** Figure 3B; location not provided
- **Concern** The sequence recovery benchmark is described at a high level, but critical methodological details are missing. The text states that 2000 human mRNA and 1000 genomic DNA sequences were used, but does not specify: (a) how these sequences were selected to avoid redundancy with the pretraining corpus, (b) whether the same sequences were used for all models, (c) the exact prompting format for baseline models (which do not support natural language annotations), (d) the number of samples generated per sequence and how variance across samples was handled, (e) the alignment parameters and whether they were optimized per model, and (f) whether any post-processing or filtering was applied to generated sequences before alignment. The claim of superiority at 10-nt and 50-nt prefixes is based on mean alignment identity, but the text does not report whether these differences are statistically significant across the set of test sequences.
- **Why it matters** The benchmark is the primary quantitative evidence for the practical utility of natural language guidance. If the comparison is not carefully controlled, the reported advantage could be due to differences in prompting, decoding, or evaluation procedures rather than the model's intrinsic capability. The absence of statistical testing makes it impossible to determine whether the reported differences are reliable.
- **Resolution test** Provide a detailed description of the benchmark construction, including redundancy filtering, sequence selection criteria, and the exact prompts used for each model. Report the full distribution of alignment identities (not just means) for each model and condition, with appropriate statistical tests (e.g., paired tests across sequences). Describe how sampling stochasticity was handled (e.g., number of samples per sequence, aggregation method).

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** External validation
- **Claim pointer** "GenNA produces statistically plausible nucleotide sequences consistent with target semantics, structural constraints, and species contexts" (Abstract; Results sections "Unconditional generation" and "Controllable generation")
- **Evidence pointer** Figures 4A–4G, 5A–5H; location not provided
- **Concern** The generation tasks are evaluated using computational metrics (tRNAscan-SE scores, Rfam covariance model bit scores, physicochemical property distributions, ProGen2 PPL). While these are appropriate first-pass filters, they do not demonstrate that the generated sequences are functionally active in any biological sense. The manuscript does not report any experimental validation (e.g., in vitro or in vivo assays) of generated sequences. The authors acknowledge this limitation in the Discussion, but the claims in the Abstract and Results are stated more strongly than the evidence supports.
- **Why it matters** For a paper whose central contribution is a generative model, the ultimate test is whether generated sequences can perform the intended biological functions. Computational plausibility is necessary but not sufficient. The current evidence cannot distinguish between a model that generates genuinely functional sequences and one that generates sequences that merely resemble natural sequences in statistical properties.
- **Resolution test** Either temper the claims in the Abstract and Results to explicitly state that functional activity has not been experimentally verified, or include at least a small-scale experimental validation (e.g., expression assays, binding assays) for a subset of generated sequences. If experimental validation is not feasible, clearly frame the results as computational predictions requiring further validation.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Comparative analysis
- **Claim pointer** "GenNA provides a versatile framework for controllable nucleotide generation, establishing a practical route to integrate functional descriptions with sequence design" (Abstract; Discussion)
- **Evidence pointer** Results section "Annotation supports sequence recovery under limited context"; location not provided
- **Concern** The comparison with existing models is limited to three baselines (GENERator-v2, Evo2-7B, HyenaDNA) in a single task (sequence recovery). The manuscript does not compare against other multimodal or annotation-conditioned genomic models (e.g., Nucleotide Transformer, DNAGPT, or any model that supports text conditioning). The choice of baselines is not justified, and the comparison is restricted to a narrow task. The claim of "versatility" is not supported by systematic comparison across tasks.
- **Why it matters** The field of genomic foundation models is rapidly evolving, and several models claim similar capabilities. Without a broader comparative analysis, it is difficult to position GenNA's contribution relative to existing work. The "versatility" claim requires demonstration across multiple tasks and against multiple relevant baselines.
- **Resolution test** Expand the comparative analysis to include at least one additional multimodal or text-conditioned model, and evaluate all models on a broader set of tasks (e.g., promoter prediction, splice site prediction, variant effect prediction). Justify the choice of baselines and report the computational cost of each model.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract
- **Evidence pointer** Abstract, first sentence
- **Issue** The phrase "Deciphering the mapping between biomolecular sequences and complex biological functions is a central challenge in genomics" is generic and could apply to any paper in this field. The abstract would benefit from a more specific statement of the problem that GenNA addresses.
- **Required correction** Rephrase the opening to more specifically frame the gap in existing nucleotide foundation models (e.g., "Existing nucleotide foundation models lack explicit access to functional annotations, limiting their utility for semantics-guided sequence design").

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Results section "GenNA internalizes sequence-function relationships"
- **Evidence pointer** Figure 2A; location not provided
- **Concern** The text reports a permutation test p-value of 2.76×10⁻⁶ for the mismatch analysis, but the number of permutations is not stated. For a permutation test with 9 sequences, the minimum achievable p-value is 1/9! ≈ 2.76×10⁻⁶, which suggests that the reported p-value is the minimum possible for this sample size. This should be stated explicitly.
- **Required correction** State the number of permutations used and clarify that the reported p-value is the minimum achievable given the sample size.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Materials and Methods, "Pretraining corpus construction"
- **Evidence pointer** Materials and Methods section; location not provided
- **Concern** The description of the pretraining corpus construction states that "all available GenBank-formatted genomic DNA and RNA annotation files for eukaryotic species" were collected, but does not specify the exact date of data collection, the version of the RefSeq database used, or the criteria for including or excluding records beyond the general description.
- **Required correction** Specify the data collection date, database version, and any additional filtering criteria applied during corpus construction.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Results section "Controllable generation of nucleotide sequences"
- **Evidence pointer** Figure 5F; location not provided
- **Concern** The use of ProGen2 PPL as an evaluation metric for generated histone-coding sequences is mentioned, but the rationale for choosing ProGen2 specifically (rather than another external model) is not explained.
- **Required correction** Briefly justify the choice of ProGen2 as the external evaluation model.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Discussion
- **Evidence pointer** Discussion section; location not provided
- **Concern** The Discussion mentions plans for "parameter-efficient fine-tuning" and "low-rank adaptation" but does not discuss potential limitations of the cross-modal BPE tokenization approach in more depth, particularly regarding the trade-off between vocabulary size and sequence resolution.
- **Required correction** Add a brief discussion of the limitations of the 6000-token BPE vocabulary and potential alternative tokenization strategies.

- **Technical failings that need to be addressed before the case is established**
  - R1-M1: Insufficient statistical detail for the central claims of mismatch sensitivity and mutation-type discrimination.
  - R1-M2: Incomplete methodological description of the sequence recovery benchmark, preventing assessment of fairness and validity of the comparison.
  - R1-M3: Overstated claims of functional relevance without experimental validation.
  - R1-M4: Limited comparative analysis against relevant baselines.

- **Assessment against Nature-style criteria**
  - **Originality**: The concept of using natural language annotations as the primary conditioning signal for nucleotide sequence generation is genuinely novel and distinguishes GenNA from existing nucleotide foundation models. The cross-modal BPE tokenization approach is also a creative solution to the challenge of jointly modeling heterogeneous data types. This is a clear strength.
  - **Scientific importance**: The work addresses a significant gap in the field: the lack of semantics-guided sequence design. If the claims are substantiated, the approach could have broad implications for synthetic biology and functional genomics. However, the importance is somewhat tempered by the lack of experimental validation and the reliance on computational proxies.
  - **Interdisciplinary readership**: The work is likely to appeal to computational biologists, bioinformaticians, and machine learning researchers. The potential interest from experimental biologists is less clear, given the absence of experimental validation. The writing is generally accessible, but the heavy reliance on computational metrics may limit appeal to a broader biological audience.
  - **Technical soundness**: The architectural choices are reasonable and well-motivated. The pretraining corpus is large and diverse. However, the evaluation methodology has gaps (as detailed in R1-M1 and R1-M2) that prevent full assessment of technical soundness. The lack of statistical rigor in key comparisons is a concern.
  - **Readability for nonspecialists**: The manuscript is generally well-written and the logic is clear. The use of PPL as a central metric is explained, and the authors are careful to define terms. However, the Results section is dense and would benefit from more explicit connections between the methods and the implications of the findings. The abstract is accessible but could be more specific.

- **Recommendation posture** Supportive if technical concerns are resolved. The core idea is novel and potentially impactful, and the preliminary evidence is encouraging. However, the manuscript in its current form does not provide sufficient statistical detail or methodological transparency to fully substantiate the central claims. The authors should address the major concerns regarding statistical reporting, benchmark methodology, and claim calibration before the case is fully established.