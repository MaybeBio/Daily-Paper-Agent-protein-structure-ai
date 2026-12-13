## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no methods, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors propose Graph-Residual, a framework that adds graph-derived context to pretrained protein language model embeddings via a bounded residual, and report improvements across variant-effect, protein-function, and relational benchmarks using ESM-2 and AMPLIFY-120M, while maintaining alignment with the original sequence representation.
- **Visible evidence base** Abstract text only; no quantitative results beyond a single median cosine similarity value and named benchmark settings
- **Missing materials affecting confidence** Full methods, model architecture details, training and evaluation protocols, dataset splits, baseline definitions, statistical significance tests, all figures and tables, and any code or reproducibility information

## Reviewer
- **Overall assessment** The abstract presents a conceptually interesting idea, namely the controlled adaptation of PLM embeddings with graph-derived context via a bounded residual. The framing is clear and the potential utility for relational prediction tasks is plausible. However, the abstract alone provides insufficient detail to assess technical soundness, reproducibility, or the robustness of the reported improvements. The single quantitative value reported is not contextualized with error bars, baselines, or statistical tests. The breadth of benchmarks is impressive in name but unverifiable from the supplied material. The core claim, that the residual interface effectively matches heterogeneous biological context to relational tasks, is not established from the evidence provided.
- **Who would be interested in the results, and why** Computational biologists and machine learning researchers working on protein function prediction, variant effect prediction, and biomedical knowledge graph applications would be interested. The approach addresses a recognized limitation of PLMs, namely their lack of explicit relational context, and offers a potentially lightweight adaptation strategy. Researchers in drug target discovery and protein interaction prediction may also find the framework relevant.
- **Major strengths** The conceptual framing is clear and addresses a genuine gap in current protein representation learning. The use of a bounded residual to preserve sequence-derived information while adding relational context is a sensible design choice. The evaluation spans multiple task families and two different PLMs, suggesting an attempt at generalizability. The inclusion of complementary relational settings, such as pathway hierarchy retrieval and disease-conditioned PPI prioritization, indicates a thoughtful evaluation strategy.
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
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3, R1-M4
- **Assessment against Nature-style criteria**  
  Originality: The idea of a bounded residual for relational adaptation of PLM embeddings is not entirely novel in the broader representation learning literature, but its specific application to protein embeddings with heterogeneous biological context has some originality.  
  Scientific importance: If the claims are substantiated, the approach could have practical value for relational prediction tasks in biology. However, the importance is not yet demonstrated from the abstract alone.  
  Interdisciplinary readership: The topic bridges machine learning and computational biology, and the writing is accessible to a broad audience.  
  Technical soundness: Cannot be assessed from the abstract. No methodological details, no statistical rigor, and no baseline comparisons are visible.  
  Readability for nonspecialists: The abstract is well written and understandable, though some benchmark names may be opaque to nonspecialists.
- **Recommendation posture** Currently not established from the provided evidence. The abstract is promising but lacks the detail required to evaluate the core claims. A full manuscript with methods, results, and statistical analyses would be needed to assess whether the case can be made.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical soundness  
- **Claim pointer** The authors claim that Graph-Residual improved performance across multiple benchmarks, including variant-effect classification, retrieval tasks, and PPI prediction.  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** The abstract reports improvements but provides no quantitative results, no baseline values, no error bars, and no statistical significance tests. The single reported value, a median per-protein cosine similarity of 0.8534, is not tied to any comparison or threshold.  
- **Why it matters** Without quantitative evidence, the claimed improvements cannot be evaluated. The reader cannot determine whether the gains are meaningful, consistent, or statistically robust.  
- **Resolution test** Provide a results section with tables or figures showing performance metrics for Graph-Residual versus all comparators, including confidence intervals and significance tests.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Reproducibility  
- **Claim pointer** The authors state that Graph-Residual is a controlled relational adaptation framework that adds graph-derived context through a bounded residual.  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** No methodological details are given. The nature of the graph, the construction of the residual, the bound, the training procedure, and the integration with ESM-2 and AMPLIFY-120M are all unspecified.  
- **Why it matters** Reproducibility is a core requirement for any methodological claim. Without a clear description of the architecture and training protocol, the work cannot be replicated or independently verified.  
- **Resolution test** Provide a methods section with full architectural details, hyperparameters, training data, and code availability.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Evaluation rigor  
- **Claim pointer** The authors claim that Graph-Residual improved performance on AMPLIFY-120M in strict pairwise interaction discrimination, competitive partner ranking, and top-ranked network recovery.  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** The evaluation protocol is not described. The nature of the matched splits, the candidate pools, the baselines, and the evaluation metrics are all unspecified. The phrase "strict" and "competitive" suggests particular settings, but their definition is absent.  
- **Why it matters** Without a clear evaluation protocol, the reported improvements could be artifacts of favorable splits, weak baselines, or metric choices. The claims cannot be assessed for fairness or generalizability.  
- **Resolution test** Describe the evaluation setup in detail, including dataset construction, split criteria, baseline selection, and metric definitions. Provide results for all settings.

- **Concern ID** R1-M4  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Claim support  
- **Claim pointer** The authors state that the adapted representation remained closely aligned with the sequence space while selectively remodelling local relational structure.  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** The claim of alignment is supported only by a single median cosine similarity value. No distribution, no comparison to the original embeddings, and no analysis of what "selectively remodelling" means in practice are provided.  
- **Why it matters** This claim is central to the conceptual contribution, namely that the residual preserves sequence information while adding relational context. Without supporting evidence, the mechanism of the method is not demonstrated.  
- **Resolution test** Provide an analysis of embedding similarity distributions, comparisons to the base PLM embeddings, and case studies or quantitative measures of relational structure changes.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** Benchmark naming  
- **Evidence pointer** Abstract only; location not provided  
- **Issue** The abstract refers to "strict R1, R2 and H3 relational settings" without defining these terms.  
- **Required correction** Define all benchmark settings and abbreviations at first use.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Completeness  
- **Affected element** Baseline description  
- **Evidence pointer** Abstract only; location not provided  
- **Issue** The abstract mentions "the strongest available non-Graph-Residual comparator" but does not identify what this comparator is.  
- **Required correction** Name the comparator and justify why it is considered the strongest.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Interpretability  
- **Affected element** Cosine similarity value  
- **Evidence pointer** Abstract only; location not provided  
- **Issue** The median cosine similarity of 0.8534 is reported without context, such as the range for the original PLM embeddings or a threshold for "close alignment."  
- **Required correction** Provide comparative values and a rationale for interpreting this number as evidence of alignment.

- **Concern ID** R1-m4  
- **Severity** Minor  
- **Axis** Scope  
- **Affected element** Generalizability statement  
- **Evidence pointer** Abstract only; location not provided  
- **Issue** The abstract claims the framework can "match heterogeneous biological context to relational prediction tasks," but the evidence is limited to the benchmarks listed.  
- **Required correction** Soften the generalizability claim or provide additional evidence across a wider range of tasks and contexts.

## Risk / unsupported claims
- The claim that Graph-Residual improved performance across all listed benchmarks is unsupported because no quantitative results are provided.
- The claim that the adapted representation remained closely aligned with the sequence space is supported only by a single uncontextualized value.
- The claim that the framework can match heterogeneous biological context to relational prediction tasks is not established from the abstract alone.
- The relative performance against "the strongest available non-Graph-Residual comparator" is unverifiable because the comparator is not named and no results are shown.
- The generalizability of the approach beyond the listed benchmarks is not assessable from the supplied material.