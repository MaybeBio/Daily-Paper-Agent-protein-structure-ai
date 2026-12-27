## Review setup
- **Input scope** Full manuscript text, including abstract, introduction, results and discussion, conclusion, materials and methods, and supplementary figure/table references.
- **Assessment boundary** Scientific validity, methodological soundness, clarity of claims, and alignment with the stated conclusions. No assessment of editorial fit or publication policy.
- **Shared manuscript claim summary** The authors propose an integrated pipeline combining a denoising diffusion implicit model (DDIM) for peptide sequence generation with multiple sequence-based predictive models trained on high-throughput sequencing kinetics (HTSK) data to rank and prioritize novel high-affinity peptide binders against Bcl-xL. They report that the best-performing models accurately predicted binding free energies for experimentally observed and DDIM-generated peptides, with experimental validation confirming single-digit picomolar affinities for prioritized candidates.
- **Visible evidence base** Abstract, full text of introduction, results and discussion, conclusion, materials and methods, author contributions, conflict of interest, data availability, acknowledgments. References to Figures 1–3, Tables 2–3, and supplementary figures/tables (Figure S1–S3, Table S1, Data S1) are mentioned but not provided.
- **Missing materials affecting confidence** Figures 1–3, Tables 1–3, all supplementary materials (Figure S1–S3, Table S1, Data S1), and the GitHub repository contents. These are essential for evaluating model performance metrics, experimental binding data, sequence details, and reproducibility.

## Reviewer
- **Overall assessment** The manuscript presents a conceptually interesting integration of generative and predictive models applied to a well-established experimental platform (mRNA display with HTSK). The core idea, using target-specific quantitative datasets to train models that can rank novel generated sequences, is timely and potentially useful. However, the evidence provided in the text alone is insufficient to fully assess the validity of the claims. Key quantitative results, model details, and experimental validations are referenced but not shown. The authors acknowledge important limitations, particularly regarding out-of-distribution sequences and conserved motifs, which strengthens the credibility of the discussion. The writing is clear and logically structured, but the lack of visible data prevents a definitive assessment of technical soundness.
- **Who would be interested in the results, and why** Researchers in peptide and protein engineering, directed evolution, computational biology, and machine learning applied to molecular design. The work is relevant to those developing therapeutic peptide ligands or studying sequence-function relationships, as it offers a potential workflow for expanding sequence space exploration beyond experimental limits.
- **Major strengths** 1. The integration of generative (DDIM) and predictive models with a quantitative experimental dataset (HTSK) is a coherent and practical approach. 2. The use of multiple model architectures (CNN, GBDT, LSTM, CfC, compact Transformer) for comparison is thorough. 3. The authors explicitly address model limitations, including reduced reliability for out-of-distribution sequences and conserved motif disruptions, which is scientifically honest. 4. Experimental validation of prioritized candidates (DDIM-HTSK1-4) provides direct evidence for the pipeline's utility.
- **Major Concerns** 1. The manuscript text references all key figures and tables but does not include them, making it impossible to verify the reported performance metrics, binding data, or sequence details. 2. The claim that models "accurately predicted" binding free energies is supported only by summary statistics in the text (e.g., Spearman ρ values), without visible scatter plots, error distributions, or comparison to experimental noise. 3. The selection of only four candidates for experimental validation is a very small sample size, and the criteria for choosing these specific sequences beyond predicted affinity range are not fully detailed. 4. The authors note that predictions for sequences with mutations at conserved positions were inaccurate, but the extent of this problem across the broader generated sequence space is not quantified. 5. The novelty of the integrated framework is somewhat diminished by the reliance on previously published DDIM work (Qi et al., 2025) and HTSK datasets (Jalali-Yazdi et al., 2016), though the combination itself appears new.
- **Minor Comments** 1. The abstract states "single-digit picomolar affinities" but the text reports KD values of 4.5 and 5.0 pM for DDIM-HTSK1 and 2, which is consistent but could be stated more precisely. 2. The description of the CfC model as "liquid AI-based" is vague; a brief explanation of its architecture would help nonspecialists. 3. The conclusion mentions optimization of "other physical properties" but this is speculative and not demonstrated in the current work. 4. The methods section for HTSK is brief and refers to prior work; more detail on the experimental conditions for the new measurements would be helpful. 5. The data availability statement provides a GitHub link, but the repository contents are not described in the text.
- **Technical failings that need to be addressed before the case is established** 1. All figures and tables must be provided for verification of quantitative claims. 2. The performance metrics (MSE, RMSE, MAE, R², Pearson, Spearman) should be presented with confidence intervals or error bars across the three trials, not just as means ± SD. 3. The experimental validation section should include raw binding curves or at least the full kinetic parameters (kon, koff) for all tested peptides, not just KD values. 4. The authors should quantify the distribution of predicted affinities for the 20,000 generated sequences to contextualize the selection of the four candidates. 5. The impact of the conserved motif on model performance should be systematically analyzed, e.g., by ablating positions or testing additional variants.
- **Assessment against Nature-style criteria** Originality: Moderate. The combination of DDIM and predictive models with HTSK data is a reasonable extension of prior work, but the individual components are established. Scientific importance: Moderate. The approach could be broadly applicable to other targets and properties, but the current demonstration is limited to one target. Interdisciplinary readership: The work bridges experimental biochemistry and machine learning, which could appeal to a broad audience, but the technical details may be challenging for nonspecialists. Technical soundness: Cannot be fully assessed without the missing figures, tables, and supplementary materials. The described methodology appears sound, but the evidence is incomplete. Readability for nonspecialists: The writing is generally clear, but the model descriptions and evaluation metrics assume familiarity with machine learning concepts. Overall, the manuscript has potential but does not currently meet the standard of evidence required for a high-impact general journal.
- **Recommendation posture** Supportive if technical concerns are resolved. The core idea is promising, and the authors have provided a clear framework. However, the missing data and small validation set prevent a definitive endorsement. The manuscript would benefit from a revised version with full data presentation and additional validation.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence completeness
- **Claim pointer** The authors claim that the predictive models "accurately predicted the rank order and binding free energies (ΔG°) for both experimentally identified and DDIM-generated peptides."
- **Evidence pointer** Figures 2 and 3, Tables 2 and 3, location not provided
- **Concern** The manuscript text references all key figures and tables but does not include them. Without these, it is impossible to verify the reported performance metrics, the distribution of predicted versus experimental values, or the specific sequences and binding data for the validated peptides. The summary statistics in the text (e.g., Spearman ρ values) are insufficient to assess accuracy, especially given the acknowledged compression of predicted values.
- **Why it matters** The central claim of the paper depends on the quantitative performance of the models. If the figures and tables are not available, the reader cannot evaluate whether the models truly capture sequence-affinity relationships or whether the reported correlations are driven by a few outliers or artifacts.
- **Resolution test** Provide all figures and tables with full data. Include scatter plots of predicted versus experimental ΔG° for test sets, error metrics with confidence intervals, and the complete list of sequences with their experimental and predicted values.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Experimental validation scope
- **Claim pointer** The authors state that "the best-performing model successfully predicted multiple DDIM-generated peptides that were experimentally confirmed to have single-digit picomolar affinities."
- **Evidence pointer** Figure 3, Table 2, location not provided
- **Concern** Only four novel DDIM-generated peptides (DDIM-HTSK1-4) were experimentally characterized. This is a very small sample size to support the claim of successful prioritization. Additionally, the selection criteria for these four candidates are described as sampling a range of predicted affinities, but the rationale for choosing these specific sequences over others is not fully detailed. The authors also note that DDIM-HTSK4 was a weaker binder, which is consistent with predictions, but the overall success rate (e.g., how many of the 20,000 generated sequences were predicted to be high-affinity and how many were tested) is not reported.
- **Why it matters** The practical utility of the pipeline depends on its ability to reliably prioritize high-affinity candidates from a large pool. A validation set of four sequences is insufficient to establish this, especially given the acknowledged limitations for out-of-distribution sequences.
- **Resolution test** Expand the experimental validation to include more candidates, ideally with a range of predicted affinities and sequence distances from the training set. Report the full distribution of predicted affinities for the 20,000 generated sequences and the criteria for candidate selection.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Model generalization
- **Claim pointer** The authors claim that the models "showed reduced reliability for sequences incorporating mutations which never appeared in the training set."
- **Evidence pointer** Figure 3e, Table 2, location not provided
- **Concern** The authors acknowledge that predictions for out-of-distribution sequences are less reliable, and they demonstrate this with DDIM-HTSK5-8, which showed little to no binding despite predictions within the high-affinity range. This is an important limitation, but it is not systematically characterized. The manuscript does not quantify how often such failures occur or whether there are detectable features (e.g., sequence distance, position-specific conservation) that could flag unreliable predictions.
- **Why it matters** If the pipeline is to be used for novel sequence discovery, understanding the boundaries of reliable prediction is critical. Without a systematic analysis, users cannot know when to trust the model's output.
- **Resolution test** Perform a more detailed analysis of prediction reliability as a function of sequence distance from the training set, position-specific conservation, or other relevant features. Provide guidance on how to identify low-confidence predictions.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Methodological detail
- **Claim pointer** The authors state that "the neural network models were optimized using Huber loss" and that "detailed model architectures, initialization procedures, optimization settings, and hyperparameter-selection ranges are provided in Data S1."
- **Evidence pointer** Materials and Methods, Data S1, location not provided
- **Concern** The manuscript text provides only a high-level description of the models. The details are relegated to supplementary materials, which are not provided. For a machine learning application, the reproducibility of the results depends on the availability of these details, including hyperparameter tuning procedures, data preprocessing, and the exact architecture of each model.
- **Why it matters** Without these details, other researchers cannot reproduce the training and evaluation procedures, which is essential for validating the claims and building on the work.
- **Resolution test** Provide Data S1 with full model specifications, or include the essential details in the main text. Ensure the GitHub repository contains all code and data needed for reproduction.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract states "single-digit picomolar affinities" but the text reports KD values of 4.5 and 5.0 pM for DDIM-HTSK1 and 2. This is consistent but could be more precise.
- **Required correction** Specify the exact KD values or state "4-5 pM" in the abstract.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Terminology
- **Affected element** Introduction
- **Evidence pointer** Introduction, location not provided
- **Issue** The term "liquid AI-based" for CfC models is vague and may confuse readers unfamiliar with the term.
- **Required correction** Provide a brief explanation of what CfC models are and why they are relevant, or use a more standard description.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Results and Discussion
- **Evidence pointer** Results and Discussion, location not provided
- **Issue** The text reports Spearman correlations and MSE values but does not provide confidence intervals or statistical significance tests. Given the small sample sizes, this is important.
- **Required correction** Add confidence intervals or bootstrap estimates for the reported metrics.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Data availability
- **Affected element** Data Availability Statement
- **Evidence pointer** Data Availability Statement, location not provided
- **Issue** The GitHub repository is mentioned, but its contents are not described. It is unclear whether all data, code, and trained models are included.
- **Required correction** Describe the repository contents in the text or provide a README file.

## Risk / unsupported claims
- The claim that the integrated framework "provides a method to address some of the other physiochemical criteria that a ligand often needs" is speculative and not demonstrated in this work.
- The claim that the framework "could be applied to make predictions of any quantifiable physiochemical property" is overly broad and unsupported by the data.
- The statement that "the best-performing model successfully predicted multiple DDIM-generated peptides" is based on only four experimentally tested candidates, which is insufficient to establish general success.
- The claim that the models "accurately predicted" binding free energies cannot be fully assessed without the missing figures and tables.