## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no methods, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors present SMSTPred, a multi-label classifier using protein language model embeddings to predict SAM-dependent methyltransferase substrate type. They report cluster-disjoint MCC of 0.94, outperforming sequence-homology, structure-homology, and profile-HMM baselines. They apply the model to approximately 116,000 MTases across 1,249 reference proteomes, reporting taxonomic enrichment patterns for small-molecule methyltransferases in plants and Actinomycetota, and claim that about half of uncharacterized clusters receive substrate assignments, with approximately 11% of single-substrate enzymes lacking class-discriminative sequence motifs.
- **Visible evidence base** Abstract text only. No figures, tables, methods details, benchmark definitions, or validation statistics beyond the MCC values cited in the abstract
- **Missing materials affecting confidence** Full methods, model architecture details, training and test set construction, cluster definition and homology-disjoint splitting procedure, calibration methodology, baseline implementations and hyperparameters, proteome selection criteria, enrichment analysis details, reaction-retrieval method description, motif analysis approach, and all supporting figures and tables

## Reviewer
- **Overall assessment** The abstract describes a potentially valuable computational resource for functional annotation of SAM-dependent methyltransferases. The reported performance advantage over established homology-based methods is notable, and the large-scale application across proteomes could provide a useful community resource. However, the abstract alone does not permit evaluation of the methodological rigor, the validity of the benchmarking strategy, or the robustness of the biological claims. Several claims, particularly those regarding enrichment beyond proteome size and the absence of class-discriminative motifs, require careful statistical and methodological scrutiny that cannot be performed from the supplied material.
- **Who would be interested in the results, and why** Researchers in enzyme function prediction, protein language model applications in biology, methyltransferase biology, natural product biosynthesis, and comparative genomics. The resource could also interest those studying secondary metabolism in Actinomycetota and plant specialized metabolism, as well as developers of function annotation tools seeking benchmarks against homology-based approaches.
- **Major strengths** The problem addressed is important and timely, given the large fraction of uncharacterized methyltransferases in sequence databases. The use of protein language model embeddings is a current and relevant methodological choice. The multi-label formulation appropriately acknowledges that some MTases may act on multiple substrate types. The reported cluster-disjoint evaluation is a more rigorous standard than naive sequence-similarity splits. The large-scale application across 1,249 proteomes suggests a potentially useful community resource.
- **Major Concerns**  
  - **Concern ID** R1-M1  
  - **Severity** Major  
  - **Blocking** Yes  
  - **Axis** Technical soundness of benchmarking  
  - **Claim pointer** "SMSTPred reaches a cluster-disjoint Matthews correlation coefficient (MCC) of 0.94, significantly ahead of sequence-homology (MMseqs2, 0.85), structure-homology (Foldseek, 0.89) and profile-HMM (0.52) baselines"  
  - **Evidence pointer** Abstract only; no methods or benchmark details provided  
  - **Concern** The abstract reports MCC values for SMSTPred and three baselines but provides no information on how the cluster-disjoint split was constructed, how clusters were defined, whether baselines were optimized, or whether the comparison was performed on identical test sets. The profile-HMM baseline at 0.52 is substantially lower than the others, which raises questions about whether it was implemented comparably or whether the comparison is fair.  
  - **Why it matters** The central claim of the paper is that SMSTPred outperforms existing methods. Without details on the benchmarking protocol, including cluster construction, baseline optimization, and statistical significance testing, the reported advantage cannot be assessed. A poorly constructed baseline or an advantageous split could inflate the reported performance.  
  - **Resolution test** Provide full details of cluster construction, the exact split procedure, baseline implementations with hyperparameters, and statistical significance tests for the performance differences. Show that the performance advantage holds across multiple random splits and is robust to cluster definition parameters.
  - **Concern ID** R1-M2  
  - **Severity** Major  
  - **Blocking** Yes  
  - **Axis** Support for biological claims  
  - **Claim pointer** "small-molecule methyltransferases are enriched in plants and Actinomycetota; in Actinomycetota beyond what is expected for their proteome size, and in plants in proportion to their larger proteomes"  
  - **Evidence pointer** Abstract only; no enrichment analysis details provided  
  - **Concern** The abstract makes a specific quantitative distinction between enrichment in Actinomycetota beyond proteome size and enrichment in plants proportional to proteome size. This distinction implies a statistical test or normalization procedure, but no details are given on how enrichment was calculated, what background distribution was used, what statistical test was applied, or how multiple testing was handled across taxonomic groups.  
  - **Why it matters** The taxonomic enrichment claims are a major biological finding of the paper. If the enrichment analysis is not properly controlled for phylogenetic non-independence, proteome composition, or annotation biases, the conclusions could be artifacts. The specific claim about Actinomycetota exceeding proteome-size expectations requires a clear statistical framework.  
  - **Resolution test** Provide the full enrichment analysis methodology, including the statistical model, background distribution, multiple testing correction, and sensitivity analyses. Show that the enrichment patterns are robust to alternative normalization approaches and to potential confounding factors such as genome size, ecological niche, or database annotation bias.
  - **Concern ID** R1-M3  
  - **Severity** Major  
  - **Blocking** Yes  
  - **Axis** Support for mechanistic claim  
  - **Claim pointer** "approximately 11% of enzymes with a single substrate call lack any class-discriminative sequence motif, suggesting that substrate specificity is often encoded beyond short linear motifs"  
  - **Evidence pointer** Abstract only; no motif analysis details provided  
  - **Concern** The claim that 11% of single-substrate enzymes lack class-discriminative sequence motifs is used to support a broader conclusion about the encoding of substrate specificity. However, the abstract does not describe how motifs were defined, what motif discovery method was used, what constitutes a class-discriminative motif, or how the absence of such motifs was determined. The interpretation that specificity is encoded beyond short linear motifs is one possible explanation, but alternatives such as insufficient motif discovery power, structural determinants, or context-dependent motifs are not addressed.  
  - **Why it matters** This claim is used to justify the need for the embedding-based approach and to make a conceptual point about the nature of substrate specificity determinants. If the motif analysis is not rigorous, the conclusion could be overstated or incorrect.  
  - **Resolution test** Provide details of the motif discovery approach, including the method, parameters, and criteria for class-discriminative motifs. Show that the 11% figure is robust to motif discovery parameters and that alternative explanations for the absence of motifs were considered.
  - **Concern ID** R1-M4  
  - **Severity** Major  
  - **Blocking** No  
  - **Axis** Validation of predictions  
  - **Claim pointer** "The predictions identify thousands of uncharacterized methyltransferases with substrate type assignments (about half of those in uncharacterized clusters), many corroborated by an independent reaction-retrieval method"  
  - **Evidence pointer** Abstract only; no details on the reaction-retrieval method or corroboration rate provided  
  - **Concern** The abstract mentions an independent reaction-retrieval method that corroborates predictions but provides no information on what this method is, how many predictions were corroborated, what fraction of the total predictions this represents, or what the corroboration rate was. The phrase "many" is vague and does not allow assessment of the strength of this validation.  
  - **Why it matters** Independent validation of predictions is important for establishing the reliability of the model beyond the benchmark. Without quantitative details on the corroboration rate and the nature of the independent method, the strength of this validation cannot be assessed.  
  - **Resolution test** Provide a description of the reaction-retrieval method, the number of predictions tested, the corroboration rate, and a comparison of corroborated versus non-corroborated predictions to identify potential systematic biases.
- **Minor Comments**  
  - **Concern ID** R1-m1  
  - **Severity** Minor  
  - **Axis** Clarity  
  - **Affected element** Title  
  - **Evidence pointer** Abstract title  
  - **Issue** The title uses the term "Metabolite Methyltransferasome" which is not standard terminology and may be unclear to readers outside the immediate field.  
  - **Required correction** Consider defining or rephrasing this term for broader accessibility, or using more standard terminology such as "small-molecule methyltransferase repertoire."
  - **Concern ID** R1-m2  
  - **Severity** Minor  
  - **Axis** Reproducibility  
  - **Affected element** Model availability  
  - **Evidence pointer** Abstract only  
  - **Issue** The abstract does not state whether the model, code, or predictions will be made publicly available. For a resource paper, this is an important omission.  
  - **Required correction** State clearly in the abstract whether the model, code, and full prediction dataset will be released, and under what license.
  - **Concern ID** R1-m3  
  - **Severity** Minor  
  - **Axis** Statistical reporting  
  - **Affected element** Performance metrics  
  - **Evidence pointer** Abstract only  
  - **Issue** The abstract reports only MCC values. For a multi-label classification problem, additional metrics such as precision, recall, and F1 per substrate class would be informative, particularly given potential class imbalance.  
  - **Required correction** Report per-class precision, recall, and F1, or state that these are provided in the full manuscript.
  - **Concern ID** R1-m4  
  - **Severity** Minor  
  - **Axis** Scope clarity  
  - **Affected element** Substrate classes  
  - **Evidence pointer** Abstract only  
  - **Issue** The abstract mentions DNA, RNA, protein, and small-molecule substrates but does not specify how many substrate classes the model distinguishes or whether these are the only classes considered.  
  - **Required correction** Specify the number and identity of substrate classes in the model, and clarify whether any classes were excluded.
  - **Concern ID** R1-m5  
  - **Severity** Minor  
  - **Axis** Interpretability  
  - **Affected element** Calibration claim  
  - **Evidence pointer** Abstract only  
  - **Issue** The abstract states that the model provides "calibrated, per-substrate confidence" but does not describe how calibration was assessed or what calibration method was used.  
  - **Required correction** Briefly describe the calibration approach and the metric used to assess calibration quality.

## Technical failings that need to be addressed before the case is established
R1-M1 (benchmarking protocol not assessable), R1-M2 (enrichment analysis not assessable), R1-M3 (motif analysis not assessable). These three concerns are blocking because the central claims of the paper, both methodological and biological, cannot be evaluated from the abstract alone.

## Assessment against Nature-style criteria
- **Originality** The application of protein language model embeddings to methyltransferase substrate prediction appears novel, though the general approach of using embeddings for enzyme function prediction is established. The large-scale application across proteomes is a potentially original contribution.
- **Scientific importance** The problem of functional annotation for methyltransferases is important, and a reliable predictor with a proteome-wide resource would be valuable. The taxonomic enrichment findings, if robust, could be of broad interest.
- **Interdisciplinary readership** The work spans computational biology, enzymology, and comparative genomics, which could attract readers across these fields. The abstract is written in a way that is largely accessible to nonspecialists, though some terminology could be clarified.
- **Technical soundness** Cannot be assessed from the abstract. The benchmarking strategy, statistical analyses, and validation approaches are not described in sufficient detail.
- **Readability for nonspecialists** The abstract is generally readable, but terms such as "methyltransferasome" and the specific enrichment distinction could be explained more clearly.

## Recommendation posture
Currently not established from the provided evidence. The abstract presents potentially interesting results, but the absence of methodological details for the benchmarking, enrichment analysis, and motif analysis prevents evaluation of the validity of the central claims. The authors should be invited to submit the full manuscript for review, at which point the technical soundness of the approach and the robustness of the biological conclusions can be properly assessed.

## Risk / unsupported claims
- The claim that SMSTPred outperforms all three baselines cannot be evaluated without details on the benchmarking protocol and statistical significance testing.
- The claim that small-molecule methyltransferases are enriched in Actinomycetota beyond proteome-size expectations cannot be evaluated without the enrichment analysis methodology.
- The claim that approximately 11% of single-substrate enzymes lack class-discriminative sequence motifs cannot be evaluated without the motif analysis methodology.
- The claim that many predictions are corroborated by an independent reaction-retrieval method is unquantified and cannot be assessed.
- The overall claim of providing a "tree-of-life resource of testable functional hypotheses" is plausible but cannot be evaluated without knowing the scope, quality, and accessibility of the resource.