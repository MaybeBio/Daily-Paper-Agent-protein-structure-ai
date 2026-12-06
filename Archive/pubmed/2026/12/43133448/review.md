## Review setup
- **Input scope** Full manuscript text (abstract, methods, results, discussion, conclusions) with graphical abstract description and table/figure captions. Supplementary tables and figures referenced but not provided.
- **Assessment boundary** Scientific validity, methodological soundness, reproducibility, and claims as supported by the provided text. No assessment of code functionality, web application performance, or supplementary material content beyond what is described.
- **Shared manuscript claim summary** The authors present RATAN-PBind, a supervised machine learning model (LightGBM on 470 features) that prioritizes de novo protein binder candidates for targets with existing labelled data. The model combines ESM-2 embeddings with handcrafted sequence and structural features, including a novel target-conditioned prototype-similarity feature. The authors characterize the model's applicability domain across four generalization axes, report in-distribution AUROC of 0.946 (nested cross-validated 0.895), 0.70–0.76 for new campaigns on known targets, near-chance performance for held-out targets, and a few-shot protocol requiring only a handful of labels to reach ~0.70 AUROC. They also describe integrated interpretation and generative design modules.
- **Visible evidence base** Main text with Tables 1–7, Figures 1–8 (captions and descriptions), and references to Supplementary Tables S1–S15 and Figures S1–S2. No raw data, code, or supplementary material were available for inspection.
- **Missing materials affecting confidence** Supplementary tables (S1–S15) and figures (S1–S2) are referenced throughout but not provided. The external validation dataset (Overath et al.) is described but not shown. No code, model weights, or reproducibility scripts were available. The graphical abstract contains quantitative claims (e.g., "4.65-fold top-decile enrichment") that are not fully traceable to specific tables in the main text.

## Reviewer
- **Overall assessment** This manuscript addresses a practically important problem: ranking de novo protein binder candidates for experimental testing. The authors are commendably honest about the model's limitations, particularly the stark drop in performance for held-out targets and the near-chance external transfer. The systematic characterization of the applicability domain, including leakage audits and negative controls, is a methodological strength that sets a good example for the field. However, the central scientific contribution is modest: the prototype-similarity feature is a simple mean-embedding retrieval mechanism, and the authors themselves show its advantage shrinks to within noise under leave-author-out splits. The few-shot results, while practically useful, are not benchmarked against simpler alternatives (e.g., fine-tuning a classifier on the support set). The external validation is presented as a failure case, which is honest but weakens the case for practical utility. The interpretation and generative modules are described with limited quantitative evaluation. Overall, the manuscript is technically sound but the novelty and impact are limited relative to the claims made.
- **Who would be interested in the results, and why** Computational protein designers and experimental groups running de novo binder campaigns would find the applicability domain characterization and few-shot protocol practically useful. Researchers working on protein language model representations for interaction prediction would be interested in the prototype-similarity feature analysis. The negative results on target transfer and external datasets are informative for the broader community working on generalization in protein ML. The paper may also interest methodologists concerned with evaluation practices in protein ML, given the careful leakage audits.
- **Major strengths**
  1. Systematic and honest characterization of the applicability domain across four axes, with appropriate controls (label permutation, sequence-similarity bins, expression confound check).
  2. Clear statement of the model's limitations, including near-chance zero-shot transfer and chance-level external performance, which is rare and valuable.
  3. The few-shot protocol is practically relevant and clearly described, with explicit reporting of variance across support draws.
  4. Reproducibility-oriented release (deterministic configuration, locked environments) is commendable.
  5. The prototype-similarity feature is simple, interpretable, and shown to be the most informative input by SHAP.
- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Scientific importance / novelty
- **Claim pointer** The authors claim the prototype-similarity feature "captures binding signal, is the single most informative input by SHAP, and is not reducible to nearest-neighbour retrieval."
- **Evidence pointer** Section "Controls and leakage audits", Table 4, Figure 3
- **Concern** The claim that the prototype feature is "not reducible to nearest-neighbour retrieval" is not convincingly supported. The authors compare against a nearest-centroid baseline (AUROC 0.750), but this is a different method (centroid classification) than the prototype feature itself, which is a similarity to a mean embedding. The comparison shows the full model beats the centroid baseline, but this does not demonstrate that the prototype feature is not simply performing a form of nearest-neighbour retrieval. A more direct test would be to compare against a k-nearest-neighbour classifier on ESM-2 embeddings, or to ablate the prototype feature while retaining all other features and measure the drop. The current evidence is insufficient to support the strong claim of non-reducibility.
- **Why it matters** The prototype feature is presented as a key novelty. If it is essentially a retrieval mechanism, the novelty claim is weakened, and the scientific contribution reduces to a well-engineered feature engineering exercise. The distinction matters for positioning the work relative to existing retrieval-augmented methods.
- **Resolution test** Provide a direct comparison against a k-NN classifier on ESM-2 embeddings (with appropriate hyperparameter tuning) and report the performance difference. Alternatively, demonstrate that the prototype feature captures binding-relevant information beyond what a simple similarity search would provide, e.g., by showing that the model's performance degrades substantially when the prototype feature is removed while all other features are retained, and that this degradation is larger than what would be expected from removing a feature that merely encodes retrieval.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness / external validity
- **Claim pointer** The authors state that on the external Overath benchmark, "a sequence model reaches AUROC 0.730 and AUPRC 0.352 on 3,760 of those designs (436 binders) on which the folding-based interface-confidence scores reported with that benchmark reach AUROC 0.733–0.788."
- **Evidence pointer** Section "Independent and external validation", Table S12 (referenced, not provided)
- **Concern** The external validation is presented in a way that is difficult to interpret. The sequence model is trained on the Overath labels in five-fold cross-validation, meaning it is supervised on the test distribution, whereas the folding scores are zero-shot. This is an unfair comparison that the authors acknowledge, but the presentation in the abstract and graphical abstract ("AUROC of 0.70 to 0.76 for fresh campaigns against known targets") conflates this external result with the more relevant leave-author-out result. The external result of 0.503 AUROC after de-duplication is buried in the text and not prominently displayed. The reader is left confused about what the model actually achieves on truly unseen data.
- **Why it matters** The central practical claim is that the model is useful for ranking candidates in real campaigns. The external validation is the most realistic test of this claim, and it fails. The authors' framing obscures this failure, which undermines trust in the overall assessment of the model's utility.
- **Resolution test** Restructure the presentation of external validation to clearly separate (a) supervised transfer (model trained on Overath labels) from (b) zero-shot transfer (model trained on Proteinbase, tested on Overath). Report both clearly, with the zero-shot result as the headline external metric. If the zero-shot result is indeed at chance, state this prominently and discuss implications for the claimed applicability domain.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Technical soundness / methodology
- **Claim pointer** The authors claim the few-shot protocol "extends the model to a new target from a handful of labels without retraining."
- **Evidence pointer** Section "Few-shot extension to new targets", Figure 5, Table 7
- **Concern** The few-shot protocol is essentially adding support examples to the prototype database and re-scoring. This is a reasonable approach, but the authors do not compare against simpler baselines, such as: (a) training a logistic regression or small classifier on the support set alone (using ESM-2 embeddings), or (b) using the support set to fine-tune a small head on top of frozen ESM-2 embeddings. The reported AUROC of 0.70 at k=2 may be competitive, but without these baselines, the reader cannot assess whether the prototype mechanism is actually the best use of the support data. The variance across support draws is large (SD 0.160 at k=2), which further complicates interpretation.
- **Why it matters** The few-shot capability is a key practical selling point. If a simpler method achieves similar or better performance, the contribution is diminished. The lack of baselines makes the claim of "extends the model" difficult to evaluate.
- **Resolution test** Add baseline comparisons for the few-shot setting: (a) a classifier trained only on the support set (e.g., logistic regression on ESM-2 embeddings), (b) a k-NN classifier on ESM-2 embeddings using the support set, and (c) the prototype similarity alone (already reported). Report AUROC and AUPRC for all methods at k=1, 2, 5, 10.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Scientific importance / interdisciplinary readership
- **Claim pointer** The authors state the model "is, to our knowledge, among the first binder predictors trained specifically on de novo designed sequences from standardized experimental campaigns with an explicit applicability domain and a few-shot deployment protocol."
- **Evidence pointer** Section "The generalization gap, comparison with related tools, and limitations"
- **Concern** The claim of being "among the first" is vague and not substantiated with a systematic comparison to prior work. The authors mention RFdiffusion, BindCraft, ESMFold, and ProteinMPNN as design tools, but do not discuss prior supervised predictors of binder likelihood (e.g., models trained on protein-protein interaction data, or on experimental binding screens). A more thorough literature review is needed to support the novelty claim. Additionally, the comparison to "related tools" is qualitative and does not include quantitative benchmarks against any existing predictor.
- **Why it matters** The novelty claim is central to the paper's contribution. Without a rigorous comparison to prior work, the reader cannot assess whether the model advances the state of the art or merely applies known methods to a new dataset.
- **Resolution test** Provide a table comparing RATAN-PBind against at least 2–3 existing supervised binder predictors (if available) on the same evaluation protocol, or clearly state why such comparison is not possible. At minimum, cite and discuss prior supervised approaches to binder prediction and explain the specific novelty relative to each.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Technical soundness / reproducibility
- **Claim pointer** The authors state that the model "reaches an AUROC of 0.946 on a random held-out split" and that this is the "released" model.
- **Evidence pointer** Table 2, Section "Staged model performance"
- **Concern** The reported AUROC of 0.946 is for a single random split, not averaged over multiple splits. The authors report a nested cross-validated estimate of 0.895, which is more reliable, but the headline number in the abstract and conclusions is the single-split 0.946. This is potentially misleading, as the single-split estimate is likely optimistic. The authors do report multi-seed stability for the deterministic configuration (SD < 0.001), but this is for the same split, not across splits. The variance across different random splits is not reported.
- **Why it matters** The headline performance metric should be the most robust estimate available. Reporting a single-split number as the primary result, while burying the more conservative nested estimate, overstates the model's performance.
- **Resolution test** Report the mean and standard deviation of the held-out test AUROC across at least 5–10 different random splits (with the same deterministic training configuration). Use the mean as the headline number, or clearly state that the nested cross-validated estimate is the primary result.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity / readability
- **Affected element** Abstract and graphical abstract
- **Evidence pointer** Graphical abstract description, Abstract
- **Issue** The graphical abstract reports "4.65-fold top-decile enrichment" and "AUROC of 0.70 to 0.76 for fresh campaigns against known targets" without specifying which table or figure these numbers come from. The abstract similarly mixes in-distribution, leave-author-out, and external results without clear labels.
- **Required correction** Add explicit references to the relevant tables/figures in the graphical abstract, and in the abstract clearly label each performance number with its evaluation setting (e.g., "in-distribution held-out test", "leave-author-out", "external after de-duplication").

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Technical soundness / methodology
- **Affected element** Section "Dataset", Table 1
- **Evidence pointer** Table 1, Section "Dataset"
- **Issue** The dataset description notes that "Nipah glycoprotein G has 1,030 protein-protein pairs; the larger figure sometimes quoted (5,980) counts evaluation records, not pairs." This is useful, but the relationship between "pairs" and "evaluation records" is not explained. It is unclear whether multiple evaluation records per pair exist (e.g., replicates) and how these were handled in the modelling.
- **Required correction** Clarify the distinction between pairs and evaluation records, and state whether any aggregation was performed on multiple records per pair before modelling.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Clarity / readability
- **Affected element** Section "Interpretation module"
- **Evidence pointer** Section "Interpretation module"
- **Issue** The evaluation of the language model interpretation is limited to a single qualitative example and a faithfulness metric (87% grounded citations). The sample size (n=24 predictions) is small, and the metric is not compared against any baseline (e.g., random citation, or a simpler extractive summarizer).
- **Required correction** Provide a baseline comparison for the faithfulness metric (e.g., random feature selection) and discuss the limitations of the small sample size.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Technical soundness / methodology
- **Affected element** Section "Generative design module"
- **Evidence pointer** Section "Generative design module"
- **Issue** The generative design module is described as producing sequences with "higher predicted binding probability" and "favourable independent structural confidence," but no quantitative results are shown in the main text. The single example (nipah glycoprotein G, ipTM 0.788) is anecdotal.
- **Required correction** Provide a quantitative summary of the generative module's performance across multiple seeds or targets, or clearly state that the module is a proof-of-concept with limited evaluation.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Clarity / readability
- **Affected element** Section "Applicability regime"
- **Evidence pointer** Section "Applicability regime"
- **Issue** The thresholds for the applicability regime (≥20 binders = in-domain, 2–19 = few-shot, <2 = extrapolation) are described as "conventions chosen for usability, not transitions found in the data." This is honest, but the choice of 20 is not justified. The smooth curve in Figure 5 suggests a gradual improvement, so the binary regime labels may be misleading.
- **Required correction** Consider reporting the continuous relationship between support size and expected performance (as in Figure 5) as the primary guidance, and present the regime labels as a simplified summary with the caveat that they are conventions.

## Risk / unsupported claims
- The claim that the prototype-similarity feature is "not reducible to nearest-neighbour retrieval" is not adequately supported by the provided evidence (R1-M1).
- The external validation result of 0.503 AUROC after de-duplication is presented in a way that obscures its significance; the claim of "0.70 to 0.76 for fresh campaigns against known targets" in the abstract may be misinterpreted as applying to external data (R1-M2).
- The claim of being "among the first binder predictors trained specifically on de novo designed sequences" is not substantiated with a systematic comparison to prior work (R1-M4).
- The headline AUROC of 0.946 is from a single split and may be optimistic; the more conservative nested cross-validated estimate (0.895) is not given equal prominence (R1-M5).
- The generative module's effectiveness is not quantitatively demonstrated beyond a single example.
- The language model interpretation faithfulness is evaluated on a small sample (n=24) without baseline comparison.
- The applicability regime thresholds (20 binders) are arbitrary conventions, not data-driven.
- The relationship between "pairs" and "evaluation records" in the dataset is unclear.
- All claims regarding supplementary tables (S1–S15) and figures (S1–S2) are not assessable from the provided material.

## Assessment against Nature-style criteria
- **Originality**: Moderate. The prototype-similarity feature is a simple and interpretable idea, but it is essentially a form of retrieval-augmented classification that has been explored in other domains. The systematic applicability domain characterization is a methodological contribution, but the underlying modelling approach (gradient-boosted trees on embeddings plus handcrafted features) is not novel. The honest reporting of negative results is commendable but does not in itself constitute originality.
- **Scientific importance**: Moderate. The problem of ranking de novo binder candidates is practically important, and the few-shot protocol could be useful. However, the model's failure to transfer to new targets or external datasets limits its scientific impact. The paper's main value may be as a cautionary tale about the limits of supervised binder prediction, rather than as a solution.
- **Interdisciplinary readership**: Limited. The paper is written for a specialized audience of computational protein designers and ML practitioners. The methods and evaluation are technical, and the applicability domain framework, while useful, is not framed in a way that would engage a broader biological or clinical audience.
- **Technical soundness**: Generally sound. The evaluation protocol is careful, with appropriate controls and leakage audits. The use of bootstrap confidence intervals and paired tests is appropriate. However, the lack of baseline comparisons in the few-shot setting and the single-split headline number are weaknesses. The external validation is methodologically problematic in its current framing.
- **Readability for nonspecialists**: Below average. The paper is dense and assumes significant background in both protein ML and experimental binder characterization. The abstract and graphical abstract mix multiple evaluation settings without clear labels, which would confuse a nonspecialist. The applicability domain concept is explained, but the practical implications are not made accessible.

## Recommendation posture
Supportive if technical concerns are resolved. The manuscript addresses a relevant problem with a careful evaluation framework, and the honest reporting of limitations is a strength. However, the novelty claim regarding the prototype feature needs to be substantiated with stronger evidence, the external validation needs to be reframed to avoid misleading impressions, and the few-shot results need baseline comparisons. The headline performance metric should be the more robust nested cross-validated estimate. If these issues are addressed, the paper could make a useful contribution to the field, particularly as a reference for evaluation practices in binder prediction.