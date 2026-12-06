## Review setup
- **Input scope** Full manuscript text including main text, appendices, and references
- **Assessment boundary** Scientific claims, methodology, experimental design, and reproducibility as presented in the manuscript
- **Shared manuscript claim summary** The authors introduce GlycoGen, a 50M-parameter Discrete Flow Matching model for glycan structure prediction from MS/MS spectra, paired with Crystallizing Flows, a deterministic sampler. They report state-of-the-art accuracy on the CandyCrunch v2 benchmark with substantial speedups over the prior autoregressive baseline GlycoBART.
- **Visible evidence base** Main text (Sections 1-7), Appendices A-H, Tables 1-10, Figures 1-6
- **Missing materials affecting confidence** Code repository and trained model checkpoints are referenced but not provided for inspection; dataset preprocessing scripts not included; detailed hyperparameter search results from the "Distillate" automated exploration not fully reported

## Reviewer

- **Overall assessment** This manuscript presents a technically sound and potentially impactful contribution to computational glycomics. The core idea of applying discrete flow matching with a deterministic sampler to glycan structure prediction is novel and well-motivated. The experimental design is thorough, with appropriate controls and ablations. However, several concerns regarding the evaluation protocol, the interpretation of the "Crystallizing Flows" mechanism, and the generalizability of the results need to be addressed before the claims are fully established.

- **Who would be interested in the results, and why** Researchers in computational mass spectrometry, glycobiology, and machine learning for structured prediction would find this work of high interest. The methodological contribution of Crystallizing Flows could have broader applicability beyond glycans to other discrete sequence generation tasks. The demonstrated speedups could enable real-time glycomics applications, which would be of interest to the clinical and biotech communities.

- **Major strengths** The problem is well-motivated and practically important. The methodological contribution is clear and the design of Crystallizing Flows is elegant. The experimental evaluation is comprehensive, including matched-architecture controls, cross-objective ablations, and multiple sampler comparisons. The authors are transparent about limitations and evaluation protocols.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Experimental validity
- **Claim pointer** The claim that GlycoGen surpasses GlycoBART by 11.7 percentage points on the CandyCrunch v2 benchmark
- **Evidence pointer** Section 5, Table 1
- **Concern** The comparison with GlycoBART is performed on a retrained version of the model using a new data split. The authors acknowledge that the published GlycoBART results used a random spectrum-level split, which they argue is leaky. However, the retrained GlycoBART achieves 80.92% accuracy, which is substantially lower than the published 89.1%. While the authors argue this is due to the stricter evaluation protocol, it is unclear whether the retrained model was given the same computational budget and hyperparameter tuning as the original. The comparison may not be apples-to-apples.
- **Why it matters** The headline claim of state-of-the-art performance depends critically on this comparison. If the retrained GlycoBART is undertrained or suboptimally tuned, the reported improvement could be inflated.
- **Resolution test** Provide evidence that the retrained GlycoBART received comparable or greater training resources than the original, or report results using the original published model weights on the new split. Additionally, report the training compute and wall-clock time for all models.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological clarity
- **Claim pointer** The claim that Crystallizing Flows "run out-of-the-box via mixture embeddings with no retraining" and that the mechanism of distribution propagation is responsible for the accuracy gains
- **Evidence pointer** Section 3.3, Appendix C
- **Concern** The mechanistic explanation for why Crystallizing Flows outperform CTMC Euler is somewhat hand-wavy. The authors state that distribution propagation "preserves information" and that "clean conditioning at decided positions sharpens remaining positions," but these are qualitative intuitions rather than rigorous analyses. More importantly, the claim that the method works "out-of-the-box" is not fully substantiated. The authors show that Crystallizing Flows work on MDLM without retraining, but the MDLM model was trained with a different objective. It is unclear whether the success of Crystallizing Flows depends on specific properties of the trained model (e.g., calibration of the softmax outputs) that may not hold for other discrete flow models.
- **Why it matters** The generalizability of Crystallizing Flows as a drop-in sampler is a key selling point. If the method only works well for models with certain characteristics, the claim of "no retraining" is misleading.
- **Resolution test** Provide a more rigorous analysis of why distribution propagation helps, perhaps through controlled experiments where the softmax calibration is artificially manipulated. Additionally, test Crystallizing Flows on a wider range of pretrained discrete diffusion models to demonstrate generalizability.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Evaluation completeness
- **Claim pointer** The claim that GlycoGen approaches the Bayes error ceiling of single-spectrum CID
- **Evidence pointer** Section 5, Table 5
- **Concern** The analysis of the "Bayes error ceiling" is based on a manual categorization of error types (linkage isomers, labile sugar losses). This categorization appears to be done by the authors and may be subjective. The claim that "four in five remaining errors reflect physical limits" is not backed by a rigorous statistical analysis or independent validation.
- **Why it matters** This claim is important for contextualizing the results and setting expectations for future work. If the error analysis is subjective, the claim of approaching a fundamental limit may be overstated.
- **Resolution test** Provide a more systematic and reproducible error analysis, possibly with inter-annotator agreement metrics or a predefined taxonomy of error types. Consider using additional experimental data (e.g., different collision energies) to validate the physical limits claim.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Reproducibility
- **Claim pointer** The claim that the method enables "real-time" glycan structure prediction
- **Evidence pointer** Section 5, Table 7
- **Concern** The speed benchmarks are performed on a single H200 GPU with specific batch sizes and precision settings. The claim of "real-time" prediction at 100 Hz is based on a specific hardware configuration. The authors acknowledge this limitation but do not provide sufficient detail on the variability of these timings or the sensitivity to input characteristics (e.g., spectrum complexity, number of peaks).
- **Why it matters** The practical impact of the method depends on its ability to operate within the scan acquisition window across a range of instruments and conditions. A single benchmark on one GPU type is insufficient to establish this.
- **Resolution test** Provide benchmarks across multiple GPU types and CPU-only configurations, and report the distribution of latencies across the test set rather than just the mean. Discuss the implications of input size and complexity on latency.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Section 3.3, Algorithm 1
- **Evidence pointer** Algorithm 1
- **Issue** The pseudocode for Crystallizing Flows is somewhat dense and the notation is not fully defined in the main text. The relationship between the "mixture embeddings" and the standard token embedding matrix could be clearer.
- **Required correction** Expand the pseudocode with more detailed comments and provide a clear definition of all variables. Consider adding a small worked example or a figure illustrating the process.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Section 4, Experimental Setup
- **Evidence pointer** Section 4
- **Issue** The description of the "Distillate" automated research exploration used for hyperparameter selection is vague. The authors mention it in passing but do not provide details on the search space, the number of runs, or the selection criteria.
- **Required correction** Provide more details on the hyperparameter search procedure, including the search space, the number of configurations evaluated, and the final selected hyperparameters. If the procedure is described elsewhere, provide a clear reference.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Presentation
- **Affected element** Figure 4
- **Evidence pointer** Figure 4
- **Issue** The Pareto curves in Figure 4 are informative but the figure is somewhat crowded. The labels for different models and samplers are not always easy to distinguish, especially in grayscale.
- **Required correction** Improve the figure readability by using distinct markers and line styles, and consider splitting into multiple panels if necessary. Ensure all elements are legible in grayscale.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Statistical rigor
- **Affected element** Section 5, Table 3
- **Evidence pointer** Table 3
- **Issue** The results on the 66 unseen-spelling spectra are based on a very small sample size. The reported accuracy differences between models may not be statistically significant.
- **Required correction** Report confidence intervals or perform a statistical test (e.g., McNemar's test) to assess the significance of the differences. Acknowledge the small sample size as a limitation.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Related work
- **Affected element** Section 2.2
- **Evidence pointer** Section 2.2
- **Issue** The related work section is brief and does not discuss recent advances in discrete diffusion models for structured prediction beyond those directly compared. There is a growing literature on flow matching for graphs and other discrete structures that could be relevant.
- **Required correction** Expand the related work to include a broader discussion of discrete flow matching and diffusion models for structured prediction, and clarify the novelty of Crystallizing Flows in this context.

- **Technical failings that need to be addressed before the case is established** The comparison with GlycoBART needs to be made more rigorous, either by using the original published model or by demonstrating that the retrained model is comparably optimized. The mechanistic explanation of Crystallizing Flows needs to be supported by more rigorous analysis or additional experiments. The generalizability of Crystallizing Flows to other models needs to be demonstrated.

- **Assessment against Nature-style criteria** 
  - Originality: The combination of discrete flow matching with a deterministic sampler for glycan structure prediction is novel. The Crystallizing Flows sampler is a creative contribution that could have broader applicability.
  - Scientific importance: Glycan structure prediction is a significant bottleneck in glycobiology, and the demonstrated speed and accuracy improvements could have substantial impact on the field.
  - Interdisciplinary readership: The work bridges machine learning, computational biology, and analytical chemistry. The writing is generally accessible, though some sections may be challenging for non-specialists.
  - Technical soundness: The experimental design is generally sound, with appropriate controls and ablations. However, the concerns raised above about the GlycoBART comparison and the mechanistic analysis need to be addressed.
  - Readability for nonspecialists: The introduction and motivation are clear and accessible. The methods sections are more technical but generally well-written. The figures are informative, though Figure 4 could be improved.

- **Recommendation posture** Supportive if technical concerns are resolved. The core contribution is promising and the experimental evaluation is thorough, but the concerns about the GlycoBART comparison and the mechanistic understanding of Crystallizing Flows need to be addressed before the claims are fully established.

## Risk / unsupported claims
- The claim that Crystallizing Flows "run out-of-the-box" is not fully supported, as the generalizability to other models is not demonstrated.
- The claim of approaching the "Bayes error ceiling" is based on a subjective error analysis and may be overstated.
- The claim of "real-time" prediction is based on a single hardware configuration and may not generalize.
- The comparison with GlycoBART may be unfair if the retrained model is not comparably optimized.
- The performance on unseen glycan topologies (505 spectra) is very low (0.2-3.6%), which is not prominently discussed in the abstract or conclusion.