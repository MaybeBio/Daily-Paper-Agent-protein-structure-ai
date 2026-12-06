## Where to Decompose: Expert Composition and Structured Prediction for Electrodiagnostic Interpretation

Disease-specific specialization may improve medical interpretation, but simply combining specialized models does not necessarily improve a strong domain-adapted model. We study when specialization helps on a cohort of 15,247 real electrodiagnostic (EDX) studies. We augment a domain-adapted Qwen3-8B backbone with 4 selected disease-specific experts, whose claims are checked against the study measurements before combination. This improves diagnosis-slot F 1 F_{1} from 0.848 for the backbone alone to 0.883 ( + 0.034 +0.034 , 95% CI [ + 0.021 , + 0.049 ] [+0.021,+0.049] ). Under reference-only F 1 F_{1} , which counts every prediction absent from the physician report as an error, the gain is + 0.003 +0.003 (95% CI [ − 0.013 , + 0.020 ] [-0.013,+0.020] ) and not significant.

Ablations show why each design choice matters. Replacing the backbone with all 6 trained experts reduces F 1 F_{1} to 0.808, and adding unchecked expert claims to the backbone gives 0.855, no significant gain over the backbone alone. Backbone preservation contributes + 0.049 +0.049 F 1 F_{1} along the ablation path, and claim checking contributes + 0.028 +0.028 when the backbone is kept. Frontier LLMs do not provide a better fusion mechanism: given both the backbone prediction and expert claims, GPT-5.6 and Sonnet-4.6 reach only 0.805 and 0.807, respectively.

We further use the predicted diagnostic slots as an explicit intermediate state for report generation. Providing these slots improves diagnosis preservation, the agreement of report diagnoses with the physician reference, from 0.749 to 0.799 for GPT-5.6 and from 0.604 to 0.758 for Sonnet-4.6. These results support selective expert augmentation of a domain-adapted backbone and structured diagnosis before report generation.


## 1 Introduction

Electrodiagnostic (EDX) interpretation integrates measurements from nerve conduction studies (NCS), F-wave responses, needle electromyography (EMG), and neuromuscular ultrasound to identify potentially coexisting diagnoses and produce a report for physician review. This process is challenging even for experienced physicians because the measurements are heterogeneous and diagnostic patterns overlap (Wilbourn and Aminoff 1998 ; Dillingham et al. 2000 ; Bland 2000 ; Robinson and Kliot 2008 ) . Interpretations also vary among physicians (Johnsen et al. 1995 ) and depend on clinical context (Preston and Shapiro 2020 ; Katirji 2002 ) . Automating EDX interpretation could therefore reduce reporting burden and improve diagnostic consistency.

Because neuromuscular diseases exhibit distinct diagnostic patterns, Disease-Specific Experts offer a natural way to decompose the task. However, it remains unclear whether such decomposition improves upon a single Domain-Adapted Backbone, whether experts should replace or augment it, and how their predictions should be combined.

We investigate these questions on a cohort of 15,247 real-world EDX studies using a Domain-Adapted Backbone based on Qwen3-8B (Qwen Team 2025 ) . Contrary to the intuition that specialization should improve performance, simple expert combinations can perform worse than the backbone alone. The union of six Disease-Specific Experts achieves diagnosis-slot F 1 = 0.808 F_{1}=0.808 , compared with 0.848 for the backbone, while unchecked expert augmentation reaches 0.855, not significantly above the backbone. Frontier LLMs do not resolve the problem: even when GPT-5.6 (OpenAI 2026 ) and Sonnet-4.6 (Anthropic 2026 ) receive both the expert claims and the backbone prediction, they reach only 0.805 and 0.807, respectively.

Our analysis identifies three reasons why expert composition fails. Replacing the backbone loses diagnoses captured by its full-label-space prediction; not all experts provide information complementary to the backbone; and expert claims may be unsupported by the measurements or contain incorrect diagnostic attributes. We therefore retain the backbone, select complementary experts, and check their claims against the study measurements before adding diagnoses absent from the backbone. This Selective Augmentation improves diagnosis-slot F 1 F_{1} from 0.848 to 0.883 ( + 0.034 +0.034 , 95% CI [ + 0.021 , + 0.049 ] [+0.021,+0.049] ).

We further test whether structured diagnostic predictions improve downstream report generation. Rather than requiring a generator to infer diagnoses and verbalize them simultaneously from raw measurements, we provide the predicted diagnostic slots together with the measurements as an explicit intermediate state. This separates diagnostic prediction from report generation and improves diagnosis preservation F 1 F_{1} from 0.749 to 0.799 for GPT-5.6 and from 0.604 to 0.758 for Sonnet-4.6.

Our contributions are threefold:

Systematic analysis of expert composition. We show that full expert replacement underperforms a Domain-Adapted Backbone, that unchecked augmentation does not significantly improve on it, and that frontier-LLM merging does not recover the gap.

Selective Augmentation. We retain the backbone, check expert claims against the study measurements, and add verified diagnoses from selected experts only when absent from the backbone, improving diagnosis-slot F 1 F_{1} from 0.848 to 0.883.

Structured diagnostic slots for report generation. We use predicted diagnostic slots as an explicit intermediate state between diagnostic prediction and Free-Text Report Generation, improving diagnosis preservation for both evaluated generators.


## 2 Related Work

Prior work generated reports directly from EMG tables (Gu et al. 2020 ) . EMGLLM (Long et al. 2025 ) similarly performs table-to-report generation, encoding continuous measurements by their degree of abnormality; its direct-generation setting and clinical judging rubric motivate our evaluation. Related work has studied clinical-LLM evaluation (Singhal et al. 2023 ) and structured diagnosis from medical tables (Guo et al. 2024 ) .

Specialized models have been combined through MoE architectures (Shazeer et al. 2017 ) and multi-agent clinical reasoning (Tang et al. 2024 ) , sometimes with retrieval augmentation (Lewis et al. 2020 ) . We instead study disease-specific experts defined by diagnostic category and ask whether and how they can improve an already domain-adapted EDX backbone.

Chain-of-thought prompting (Wei et al. 2022 ) and scratchpads (Nye et al. 2021 ) generate intermediate text before the final output. Our intermediate representation records each predicted diagnosis in fixed slots, such as laterality, severity, and localization. These slots are evaluated independently before report generation.


## 3 Method


## 3.1 Task Formulation and Framework Overview

Let X X denote the raw EDX measurements of a study, comprising NCS, F-wave responses, needle EMG, and neuromuscular ultrasound when available. Patient age, sex, and height are used to select the appropriate normal reference range for each measurement according to laboratory criteria and published reference values. Stage 1 maps X X to a final diagnostic slot set S final S_{\mathrm{final}} , and Stage 2 maps X X and S final S_{\mathrm{final}} to a free-text report R R . Each diagnosis is represented as

where c c , f f , l l , v v , m m , r r , and ρ \rho denote the canonical diagnosis, fiber type, side, severity, mechanism, anatomical region, and involved roots, respectively. A study may contain multiple diagnostic slots, whereas a normal study is represented by the empty set ∅ \varnothing . Findings supported only by clinical history, symptoms, physical examination, or external imaging are stored separately and excluded from structured-diagnosis evaluation because these sources are unavailable to the diagnostic models.

Our framework addresses three challenges: preserving diagnostic coverage across the full label space, selecting Disease-Specific Experts that complement the Domain-Adapted Backbone, and filtering unsupported expert claims. As illustrated in Figure 1 , the Domain-Adapted Backbone first maps X X to a first-pass diagnostic slot set S B S_{B} . Each Disease-Specific Expert then receives X X and S B S_{B} and produces candidate diagnostic slots together with a summary of the relevant measurements and their deviations from normal. Selective Augmentation checks the candidate diagnoses against the study measurements and applies a Backbone-Preserving Additive Merge to obtain S final S_{\mathrm{final}} , retaining the backbone prediction while adding verified expert diagnoses absent from S B S_{B} . Finally, Free-Text Report Generation conditions on X X and S final S_{\mathrm{final}} to produce a draft report for physician review.


## 3.2 Domain-Adapted Backbone

Because EDX studies may contain multiple coexisting diagnoses supported by overlapping measurements, a unified interpretation across diagnostic categories is necessary. We use Qwen3-8B (Qwen Team 2025 ) as the Domain-Adapted Backbone and adapt it through supervised fine-tuning with Quantized Low-Rank Adaptation (QLoRA) (Dettmers et al. 2023 ) . The base weights are quantized to 4-bit NF4 and frozen, while a low-rank adapter (Hu et al. 2022 ) is trained on the full-label-space diagnostic task. Clinical decision rules and numerical cutoffs are included in the prompt. All Stage-1 models use the same frozen Qwen3-8B base and QLoRA configuration but have independently trained adapters; inference uses greedy decoding. Full training and inference details are provided in Supplements S5 and S6.

Given the raw EDX measurements X X , the Domain-Adapted Backbone predicts

where S B S_{B} denotes the first-pass diagnostic slot set over the full label space. The backbone provides the diagnostic basis for subsequent augmentation but may still miss disease-specific findings, motivating the Disease-Specific Experts introduced next.


## 3.3 Disease-Specific Experts

Each Disease-Specific Expert is an independent QLoRA adapter over the same frozen Qwen3-8B base. For domain d d , the expert receives the raw EDX measurements X X and the backbone prediction S B S_{B} , and outputs both candidate diagnostic slots and a measurement summary:

where C d C_{d} denotes the set of candidate diagnostic slots proposed within domain d d , and M d M_{d} contains the relevant raw measurements and their deviations from the corresponding normal ranges. The measurement summary records the information used by the expert to support its decisions but is independently checked against X X during Expert Claim Checking.

Conditioning on S B S_{B} allows each expert to focus on diagnoses potentially missed by the backbone rather than regenerating the complete diagnostic slot set.


## 3.4 Selective Augmentation

Selective Augmentation applies Expert Claim Checking followed by a Backbone-Preserving Additive Merge. Let 𝒟 ∗ \mathcal{D}^{*} denote the selected expert set. We collect the paired outputs of the selected experts as

Retaining the pairing between C d C_{d} and M d M_{d} allows each expert’s diagnostic claims to be checked against the measurements and deviations reported by that expert.

Expert Claim Checking applies three deterministic operations to 𝒪 \mathcal{O} using the raw EDX measurements X X :

Internal consistency. For each candidate diagnostic slot s ∈ C d s\in C_{d} , the checker verifies that the measurements and deviations reported in M d M_{d} agree with X X and support s s . The candidate is removed otherwise.

Sub-label correction. A supported diagnosis is retained, but attributes such as laterality and severity are corrected according to the location and magnitude of the measured abnormalities.

Attribution. The same abnormality is not attributed to multiple diagnoses. For example, sensorimotor polyneuropathy is reduced to sensory polyneuropathy when the motor abnormality is explained by another disease.

Together, these operations produce

where V V retains or corrects supported claims and removes unsupported ones; S ~ E \widetilde{S}_{E} therefore contains only verified expert slots.

The Backbone-Preserving Additive Merge then implements an add-only rule over S B S_{B} and S ~ E \widetilde{S}_{E} . Let κ ⁡ ( s ) \kappa(s) denote the canonical diagnosis of slot s s , and define

The final diagnostic slot set is

Thus, every backbone diagnosis is preserved, and a verified expert diagnosis is added only when its canonical diagnosis is absent from S B S_{B} . The Disease-Specific Experts cannot delete, modify, or overwrite existing backbone diagnoses. The resulting S final S_{\mathrm{final}} is passed to Free-Text Report Generation.


## 3.5 Free-Text Report Generation

The Free-Text Report Generation module receives the raw EDX measurements X X and the final diagnostic slot set S final S_{\mathrm{final}} :

where R R denotes the generated report. The diagnostic slots specify which diagnoses and attributes should be reported, while the generator uses X X to organize the predicted diagnoses and their relevant measurements into clinically readable text. The expert-provided measurement summaries are used only during Expert Claim Checking and are not passed separately to the report generator. This design separates diagnostic prediction from language generation and is intended to reduce omissions, unsupported additions, and attribute changes. At inference time, only predicted diagnostic slots are used; physician-derived reference slots are not required. The output is intended as a draft for physician review.


## 4 Experiments


## 4.1 Experimental setup

The cohort comprises 15,247 consecutively collected EDX studies, each providing the measurements X X defined above. Normal reference ranges follow our laboratory’s criteria and published reference values (Chen et al. 2016 ; Dillingham et al. 2016 ) . The reference diagnosis for a study is the set of slots of the form of Eq. ( 1 ), derived from the attending physician’s final report.

We hold out two disjoint sets from the cohort. The primary evaluation set (eval404, n = 404 n=404 ) preserves the source cohort’s proportion of normal and abnormal studies; carpal tunnel syndrome (CTS) is the most common diagnosis (39.4%), followed by radiculopathy, ulnar neuropathy at the elbow, and polyneuropathy (Supplement S2). The second set contains 698 studies, of which 694 have backbone predictions and form the expert-selection set used for subset ablation. This set also covers four diagnoses absent from eval404, including neuromuscular junction (NMJ) disorder; its composition and diagnostic coverage are detailed in Supplement S9.

The backbone is trained on 13,140 of the remaining studies, with 703 for validation. Expert supervision is domain-specific: the 4 retained experts are trained on 8,335 (entrapment), 3,919 (polyneuropathy), 6,144 (needle EMG), and 774 (motor neuron disease, MND) examples from the training split (Supplementary Table S5). All training, selection, and evaluation partitions are patient-disjoint.

The 4 expert domains used in the reported system were selected on the 694-study set by scoring all 63 non-empty subsets of the 6 experts and taking the highest-scoring subset. The selected 4-expert configuration was then evaluated on eval404, which was reserved for the main comparison. The full subset ablation is reported in Section 4.4 .

Frontier models are queried at temperature 0. Full training, serving, and prompt configurations for the backbone and the 6 experts are in Supplement S5.

We compare off-the-shelf models on the raw measurements, the domain-adapted backbone alone, expert-only systems, and frontier LLMs that merge expert claims with or without the backbone prediction. We compare these with our system, which retains the backbone and adds checked claims from 4 expert domains.

Predicted and reference slots are greedily matched one-to-one within each canonical diagnosis. Matched diagnoses receive partial credit for laterality and root-level agreement (Wilbourn and Aminoff 1998 ; Dillingham et al. 2000 ) . We generally do not penalize severity disagreement because severity grading can depend on the grading scheme used; this variability is well documented even for common conditions such as CTS (Bland 2000 ; Robinson and Kliot 2008 ) . The weights were set with our physicians before any system was scored (Table S15).

Because the model receives study measurements but not clinical history, physician reference diagnoses may reflect information unavailable to the model. We therefore distinguish measurement-supported disagreements from errors. An unmatched prediction is classified as a measurement-supported disagreement (DIS) if supported by the study, an ordinary false positive (FP) if unsupported, or an aggravated FP with 1.5 × 1.5\times weight if the reference explicitly rules it out.

Our primary F 1 F_{1} does not penalize DIS and gives partial credit for attribute agreement as described above. Reference-only F 1 F_{1} instead treats every prediction absent from the physician reference as an error and gives full credit to matched diagnoses. Precision and recall are computed from the same partial-credit matches, with unmatched reference slots counted as false negatives (FNs). They therefore do not correspond directly to the raw TP/FP/FN/DIS counts in Table 5 . Evidence and subtype-matching rules are given in Supplement S10, with the DIS analysis in Supplement S4.

When one system reports a diagnosis as bilateral and the other reports the same diagnosis by side, we split the bilateral prediction into left and right slots before matching. Results without normalization are reported in Supplement S1.

Our two F 1 F_{1} measures depend on our scoring rules for disagreements and attribute mismatches. We therefore evaluate the same predictions with a separate rubric that does not use these rules. Each system’s diagnostic slots are converted into short clinical sentences using a fixed dictionary without adding diagnostic information.

Two blinded judges, Gemini-3.6-flash (Google 2026 ) and DeepSeek-v4-flash (DeepSeek-AI 2026 ) , compare these verbalized predictions with the attending physician’s report. Following Long et al. ( 2025 ) , correctness counts false or unsupported abnormalities and completeness counts missed ones, each on a five-point scale. We additionally count hallucinated and omitted diagnoses per report. Judging is at temperature 0, with presentation order randomized. The verbatim prompt is in Supplement S11.

Stage 2 evaluates the reports generated under conditions A–D: A , raw measurements alone; B , raw measurements with reference slots; C , raw measurements with predicted slots; and D , predicted slots alone. We use two complementary measures.

We extract diagnostic slots from each generated report with our report parser and compare them with the reference slots. Precision, recall, and F 1 F_{1} therefore measure how accurately the reference diagnoses are represented in the generated report. We refer to this F 1 F_{1} as diagnosis preservation .

The same two blinded judges, Gemini-3.6-flash and DeepSeek-v4-flash, also rate the generated reports directly, on correctness and completeness and under the same blinding. Unlike the Stage-1 judging, where the text is a fixed verbalization of slots, here the judged text is the free-text report the generator wrote.

We compute 95% percentile CIs using a paired case-level bootstrap with 10,000 resamples and a fixed seed; intervals excluding zero are considered significant.


## 4.2 Main results on structured diagnosis

Table 1 shows three main patterns.

First, selective expert augmentation improves structured diagnosis over the domain-adapted backbone. The backbone alone reaches F 1 = 0.848 F_{1}=0.848 , whereas retaining it and adding checked claims from the 4 expert domains selected on the 694-study expert-selection set reaches 0.883, a gain of + 0.034 +0.034 (95% CI [ + 0.021 +0.021 , + 0.049 +0.049 ]). Recall increases from 0.784 to 0.851, while precision decreases slightly from 0.925 to 0.917. The gain therefore comes primarily from recovering diagnoses missed by the backbone (Table 5 ).

Second, experts are less effective when they replace the backbone. The union of all 6 experts scores 0.808, below the backbone’s 0.848. The broader comparison also shows the importance of domain adaptation: the fine-tuned Qwen3-8B backbone outperforms every off-the-shelf configuration we tested. Merging expert claims improves GPT-5.6 over raw-measurement inference by 0.053, with retrieval adding a further 0.011, but neither closes the gap to the domain-adapted backbone.

Third, the improvement is not uniform across scoring rules. Under reference-only F 1 F_{1} , the backbone scores 0.813 and our system 0.817 ( + 0.003 +0.003 , 95% CI [ − 0.013 -0.013 , + 0.020 ] +0.020] ), so the gain is not significant under reference-only F 1 F_{1} . DIS increase from 50 to 89, and reference-only F 1 F_{1} treats these measurement-supported diagnoses absent from the physician reference as errors. Table 5 further separates missed diagnoses, unsupported false positives, and measurement-supported disagreements.

Two independent LLM judges confirm the recall–precision trade-off: relative to the backbone, our predictions are more complete and have fewer omissions, but are less conservative and contain more additional diagnoses (Supplementary Table S2). LLM-merger outputs have substantially lower completeness than ours without significantly higher correctness. Full scores, paired comparisons, and judge agreement are reported in Supplementary Tables S2 and S4.


## 4.3 Diagnosis-grounded report generation

We next evaluate whether the diagnostic slots produced in Stage 1 improve free-text report generation. Using GPT-5.6 and Sonnet-4.6 as generators, we compare the four input conditions of Section 4.1 .

Adding predicted slots improves diagnosis preservation for both generators: GPT-5.6 increases from 0.749 to 0.799 ( + 0.051 +0.051 , 95% CI [ + 0.018 , + 0.083 ] [+0.018,+0.083] ), and Sonnet-4.6 from 0.604 to 0.758 ( + 0.154 +0.154 , [ + 0.114 , + 0.195 ] [+0.114,+0.195] ; Table 2 ). Reference slots provide a further upper-bound comparison. On the 103 normal studies, adding predicted slots lowers the rate at which GPT-5.6 calls the study normal from 94.2% to 88.3% (Supplementary Table S7).

For Sonnet-4.6, the LLM judges rate predicted-slot conditioning higher in both correctness and completeness. For GPT-5.6, neither changes significantly (Supplementary Table S3 and Supplement S7).


## 4.4 Ablations and additional analysis

We first test whether the experts should replace or augment the domain-adapted backbone. Table 3 separates this choice from claim checking and expert selection.

Replacing the backbone with all 6 experts reduces F 1 F_{1} from 0.848 to 0.808. Checking raises the expert-only system to 0.829, which does not exceed the backbone ( − 0.020 -0.020 , 95% CI [ − 0.046 -0.046 , + 0.006 +0.006 ]), whereas retaining the backbone and adding the same checked claims reaches 0.877 (Table 3 ). Along the path from unchecked expert union to our final system, checking, backbone preservation, and 4-domain selection contribute + 0.021 +0.021 [ + 0.004 +0.004 , + 0.039 +0.039 ], + 0.049 +0.049 [ + 0.029 +0.029 , + 0.068 +0.068 ], and + 0.005 +0.005 [ + 0.002 +0.002 , + 0.010 +0.010 ] F 1 F_{1} , respectively. Thus, most of the gain comes from preserving the backbone and checking expert claims.

With the same 4 domains, checking expert claims raises F 1 F_{1} from 0.855 to 0.883 ( + 0.028 +0.028 , 95% CI [ + 0.019 +0.019 , + 0.038 +0.038 ]). Precision rises from 0.845 to 0.917, and recall falls from 0.864 to 0.851 (Table 3 ).

We select the expert domains on the separate 694-study expert-selection set before evaluating the resulting configuration on eval404. We evaluate all 63 non-empty subsets of the 6 experts on this selection set. The combination of entrapment, polyneuropathy, needle-EMG, and MND experts achieves the highest F 1 F_{1} across all subset sizes, reaching 0.8143 compared with 0.7820 for the backbone. Admitting all 6 experts scores 0.8078 ( − 0.0065 -0.0065 , 95% CI [ − 0.0105 , − 0.0030 ] [-0.0105,-0.0030] ).

The margins at the top are small. The best 3-expert subset, the same set without MND, reaches 0.8135, 0.0008 below the selected set (95% CI [ − 0.0024 , 0.0000 ] [-0.0024,0.0000] ), and the best 5-expert subset, which adds NMJ, reaches 0.8132. The best 2-expert subset reaches 0.8050 ( − 0.0092 -0.0092 , [ − 0.0146 , − 0.0045 ] [-0.0146,-0.0045] ), and the best single expert, entrapment, reaches 0.7948. Supplement S9 gives the full ranking.

We replace the deterministic merge with GPT-5.6 or Sonnet-4.6 while holding the available predictions and evaluation protocol fixed (Table 4 ).

Providing the backbone improves both LLM mergers, but neither reaches the backbone alone (GPT-5.6: 0.805; Sonnet-4.6: 0.807; backbone: 0.848; ours: 0.883). An add-only instruction also fails to close the gap. It improves policy compliance but changes F 1 F_{1} by at most 0.004, and it moves the share of admitted out-of-backbone claims in opposite directions for the two models (GPT-5.6: 22% to 47%; Sonnet-4.6: 35% to 19%; Table 4 ).

The improvement from selective augmentation is primarily a recall gain. Relative to the backbone, our system recovers 33 reference diagnoses that would otherwise be missed, reducing FNs from 108 to 75, while FPs increase from 32 to 39 (Table 5 ). In raw counts, the share of reference diagnoses found rises from 79.3% (414/522) to 85.8% (452/527), and the share of predictions that match the reference falls from 83.5% (414/496) to 77.9% (452/580). Measurement-supported disagreements (DIS) increase from 50 to 89, consistent with the smaller gain under reference-only F 1 F_{1} reported above. Thus, the higher primary F 1 F_{1} reflects fewer missed diagnoses at the cost of more additional predictions, many of which satisfy the predefined measurement-evidence criteria. The gains are concentrated in diagnoses where the backbone is weak, the most frequent diagnoses change little, and no diagnosis decreases (Supplementary Table S9).


## 5 Discussion

Our main finding is that disease-specific experts are more useful as supplements to a domain-adapted model than as replacements for it. No merging method exceeded the backbone after it was discarded, whereas adding checked expert claims mainly recovered diagnoses on which the backbone had lower recall. Because each expert already received the backbone prediction, the expert-only failure cannot be attributed to lack of access to it. Instead, retaining the backbone appears to preserve information that is not reliably recovered after decomposition, possibly because training on complete studies captures relationships across diagnostic categories (Read et al. 2011 ) . This favors using specialization to correct weaknesses of a general model rather than partitioning the full diagnostic task.

How expert claims are combined also matters. Unchecked claims did not significantly improve on the backbone, and frontier-LLM mergers remained below the deterministic merge even when given the backbone prediction and an add-only instruction. The deterministic approach applies the same predefined checks to every claim, avoiding variation in how LLMs follow the combination instruction (Sclar et al. 2024 ) .

Stage 2 supports separating diagnostic prediction from report generation. Providing predicted diagnostic slots improved diagnosis-level F 1 F_{1} in the generated reports for both generators, with further gains from reference slots. Thus, an explicit diagnostic state can guide report generation while keeping diagnostic prediction and text generation separately testable (Guo et al. 2024 ; Wei et al. 2022 ; Nye et al. 2021 ) .

The intended use is physician-reviewed draft reporting. Because the model does not receive patient history, symptoms, or physical examination findings, it cannot reproduce decisions that depend on them. Our selectively augmented model recovers diagnoses missed by the backbone, but also introduces more predictions absent from the physician report. A prospective reader study is needed to determine whether this improves physician-reviewed reporting (Gaube et al. 2021 ) .


## Limitations

All data come from one institution and one language, limiting generalization across hospitals. The model does not receive symptoms or physical examination findings. Expert domains were selected on a separate 694-study set and evaluated on a single held-out 404-study set; however, both sets originate from the same institutional cohort. The evidence criteria that exempt DIS from the primary F 1 F_{1} are similar to the checks that admit expert claims; reference-only F 1 F_{1} does not use these criteria. Report quality was judged by frontier models rather than physicians, and physician references may themselves vary between readers (Johnsen et al. 1995 ) .


## 6 Conclusion

Disease-specific experts helped when they supplemented, rather than replaced, a domain-adapted backbone, particularly by recovering diagnoses the backbone missed. Structured diagnostic predictions also improved downstream report generation. Together, these results favor retaining a domain-adapted generalist, using experts selectively for its weaknesses, and separating diagnostic prediction from report generation.


## Ethical Statement

This study uses de-identified patient records under institutional review board approval. Direct identifiers were removed before modeling. External model APIs received de-identified EMG/NCS measurements, model predictions, reference diagnostic slots (Stage-2 condition B), and de-identified physician report text used as the judging reference; no direct patient identifiers were transmitted. The proposed system produces draft interpretations for physician review and was not evaluated for autonomous clinical use.


## References


## Supplementary Material

Section and table numbers prefixed with S refer to this supplement; unprefixed numbers refer to the main paper.


## S1 Laterality Normalization

A bilateral slot is expanded into separate left and right slots only when the system it is compared against explicitly reports a lateralized slot for the same diagnosis; slots with unspecified laterality are unchanged. The rule is applied identically to every system. Normalization changes the backbone from 0.8045 to 0.8484 and our system from 0.8451 to 0.8827, so the gap we report narrows from + 0.0406 +0.0406 [ 0.025 , 0.058 ] [0.025,0.058] to + 0.0343 +0.0343 [ 0.021 , 0.049 ] [0.021,0.049] . The rule adds no information; it only makes a bilateral label and the corresponding left/right pair count as the same finding. Because the expansion is conditional on what the compared system reports, the number of scored reference slots is not identical across systems; this is why the true positives and false negatives in Table 5 of the main paper sum to 522 for the backbone and 527 for our system.


## S2 Composition of eval404

The evaluation set was drawn from the 15,247-study cohort by stratifying on a single binary flag, whether the study was normal or abnormal. It was not stratified by diagnosis, and Table S1 gives the consequence: CTS appears in about two fifths of the studies, four diagnoses appear in none, and several appear in fewer than five. We report the full distribution rather than the head of it, because the tail is what bounds the claims: any statement about neuromuscular junction disorder, motor polyneuropathy, small-fiber neuropathy, or multifocal motor neuropathy is outside what this set can support, and per-diagnosis figures for the diagnoses at the bottom of the table rest on a handful of cases each. Counts are reference diagnosis labels rather than patients, so a study that records a diagnosis separately on each side contributes two; this is why CTS shows 194 labels but 39.4% of studies (159 of 404). Percentages sum to more than 100 because a study may carry several diagnoses.


## S3 Judge Rubric and Agreement

Two models score every report: Gemini-3.6-flash and DeepSeek-v4-flash, both at temperature zero, both blind to which system produced which text, with presentation order randomized per case. Neither is among the systems being compared, so neither can prefer its own output. The reference shown to the judge is the attending physician’s report with sentences that rule a diagnosis out removed, since a system is not expected to reproduce an exclusion it was never asked to make. The candidate text is not the system’s raw output: each system’s diagnostic slots are rendered into short clinical sentences with a fixed dictionary, so every system is judged in the same prose form. Parsing those sentences back recovers the original slots in every case, so the rendering neither adds nor loses diagnostic information.

The unit of judgment is the diagnosis , not the sentence. Physicians support one diagnosis with several observations (involved muscles, amplitudes, the distribution of denervation), and counting each unmatched observation as a separate error collapses every system toward the same score. The judge is therefore asked to enumerate the diagnoses in the reference, the diagnoses in the candidate, and to align them before scoring. It is instructed not to penalize disagreement about severity, for which competing grading schemes exist (Bland 2000 ; Robinson and Kliot 2008 ) , and not to reward or penalize length.

Correctness and completeness are scored 1–5 and reported separately rather than averaged, because our system is expected to move them in opposite directions. Hallucination is the count, per report, of diagnoses asserted by the candidate that the reference does not contain and the study does not support. Omission is the count, per report, of reference diagnoses absent from the candidate. Both are counts per report rather than rates over diagnoses, so a study with four diagnoses can contribute more than one of each.

Because a rubric can be wrong in ways that no system comparison would reveal, we score the reference slots themselves, rendered through the same fixed dictionary as every system. They reach 4.89 and 4.85 for correctness and 4.91 and 4.92 for completeness on the two judges. A rendering, rubric, or judge that could not recognize the physician’s own findings would fail here, and we treat a score below 4.5 on this row as a gate.

For the per-system judging in Table S2 , inter-judge weighted κ \kappa is 0.93 for correctness and 0.84 for completeness, and repeated scoring of the same reports by the same judge gives weighted κ \kappa between 0.87 and 0.95. For the per-condition judging in Table S3 , inter-judge weighted κ \kappa is 0.872 for correctness and 0.837 for completeness over 3,636 shared judgments. The two judges agree in sign on all four completeness comparisons in Table S4 , under both judges.

The prompt is reproduced in full in Section S11 .


## S4 Why Exempting DIS Is Not Double Leniency

The concern a partial-credit rule invites is that a system could hedge by emitting a vague or adjacent label and escaping the penalty for it. Two properties prevent that here.

A prediction is exempted only when that patient’s measurements support it. A diagnosis that the study does not support is an ordinary false positive however plausible its label, and one the physician explicitly ruled out is charged at 1.5 times the weight of an ordinary error under every metric. A hedging strategy would have to produce, for each individual study, a diagnosis the measurements support, which is not hedging but diagnosis.

These labels differ in whether motor fibers are involved, and the raw study records motor responses directly. A system that predicts sensorimotor where the reference records sensory has asserted something checkable, and the gate described in Section S10 checks it against the motor studies before the match is allowed. The reverse direction, predicting sensory where the reference records sensorimotor, drops an established finding, and no evidence check can license it; that direction is always a full error. The asymmetry means the partial credit is available only in the direction that can be verified, which is the opposite of what a hedging strategy would need.

Cervical and lumbosacral radiculopathies are separate families, so a cervical-for-lumbosacral prediction is a full error. Root-level disagreement is not handled by the exemption at all: it is handled by the attribute penalty, which scales credit by the overlap between predicted and reference root sets. A prediction naming every root would score near zero overlap on most cases rather than collecting partial credit, so breadth is penalized rather than rewarded.

The decision not to penalize a DIS prediction is ours, and reference-only scoring exists precisely so that a reader who rejects that value can read the table without it. We report both, and Table S4 adds a rubric that contains no DIS concept at all.


## S5 Expert Training and Serving

Every trained component in this paper is a QLoRA adapter (Dettmers et al. 2023 ) over one frozen copy of Qwen3-8B (Qwen Team 2025 ) : the backbone, and each of the six experts. The merge stage trains nothing.

The base is loaded in 4-bit NF4 with double quantization and bfloat16 compute dtype. The adapter uses rank r = 16 r=16 , α = 32 \alpha=32 , dropout 0.05, no bias term, and targets all seven projections ( q_proj , k_proj , v_proj , o_proj , gate_proj , up_proj , down_proj ), so attention and feed-forward blocks are both adapted. This makes 43,646,976 of 8,234,382,336 parameters trainable, or 0.53%.

AdamW over the adapter parameters only, learning rate 2 × 10 − 4 2\times 10^{-4} , weight decay 0. The schedule warms up linearly over the first 3% of steps and then decays linearly to a floor of 0.05 of the peak rate. Three epochs, per-device batch size 1 with gradient accumulation 16 (effective batch 16), bfloat16 with gradient checkpointing. An adapter snapshot is written at every epoch and every 100 steps. Training used no fixed random seed and the data loader shuffled without one, so each reported model comes from a single unseeded training run and retraining would not reproduce the weights. The principal comparisons hold the trained artifacts fixed and vary only the merge. Bootstrap resampling uses a fixed seed, stated in the main text.

Prompts are capped at 4096 tokens and targets at 512, the same budget used at inference. An example that exceeds either budget raises rather than being silently truncated, so no training example differs from what the model would see at serving time. On the polyneuropathy expert, whose prompts are the longest of the six, the prompt length is 1,827 tokens at the median, 2,624 at the 90th percentile, and 3,443 at maximum, and no example of 500 sampled was truncated. Loss is computed on the target span only. A contract file recording the pipeline version, sequence budgets, and base model identity is written beside each adapter and checked at load time.

Table S5 lists the domains and training set sizes. Each expert receives the backbone’s prediction plus the study evidence and returns a JSON claim for its own domain. The claim carries the evidence the expert cites for its own decision, but that evidence is re-derived from the measurements during checking rather than trusted as reported, so an expert cannot admit a diagnosis by asserting support it does not have.

The API-served models are gpt-5.6 (raw-direct baseline and merger), claude-sonnet-4-6 (merger and Stage-2 generator), and gemini-3.6-flash with deepseek-v4-flash (the two judges). These are the strings recorded in the call logs.

The backbone is served with the single-line system prompt "You are an expert electrodiagnostic (EMG/NCS) physician." The six experts do not share a template: each carries its own domain prompt stating the decisions it must make and the rules it must apply. The polyneuropathy expert, whose prompts are the longest, is reproduced below; the other five, together with the merger, judge, and Stage-2 generator prompts, will be released with the code. Two mechanical changes were made for typesetting: the Unicode symbols ≤ \leq , ≥ \geq and → \rightarrow are written here as <= , >= and -> , and internal rule-version tags of the form [Fix 6.1] are removed. The clinical content is unchanged.

Given fixed trained adapters, repeated runs on the same input are identical: at inference the 4-bit base is loaded with the relevant adapter and decoded greedily (no sampling, single beam, at most 512 new tokens). The expert system prompt is supplied in the system role at both training and inference, which avoids chat-template skew. This determinism covers the local pipeline only. The API-served systems (the LLM mergers, the two judges, and the Stage-2 generators) are reported from a single call at temperature 0 and are not guaranteed to be bit-reproducible.

The merge stage is deterministic Python over the JSON claims and the measurement table, with no model and no GPU. It assembles certain claims into slots; applies false-positive gates that require localizing measurement evidence before an entrapment claim is accepted, and that suppress implausible demyelination and root levels; holds genuinely ambiguous conflicts as unresolved rather than forcing a threshold; adds focal mononeuropathy slots where no systemic polyneuropathy is present; and performs fiber attribution, downgrading sensorimotor to sensory polyneuropathy when the motor abnormality is fully explained by a coexisting diagnosis. The attribution rule fires in 3 of the 404 evaluation cases. Every slot carries the rule that produced it.


## S6 Cost, Latency, and Reproducibility

Experiments ran on a single NVIDIA RTX A5000 (24 GB, 230 W) under CentOS Stream 8 (Linux 4.18.0), with PyTorch 2.11.0 (CUDA 12.8), transformers 5.10.2, peft 0.19.1, and bitsandbytes 0.49.2. All timings are wall-clock from the inference logs of real 404-case runs on that GPU per expert, greedy decoding, at most 512 new tokens. Figures marked as estimates could not be measured directly and are labeled where they appear.

Per case, the experts take 23.1 s (entrapment neuropathy), 18.8 s (needle EMG findings), 14.6 s (mononeuropathy, plexopathy), 10.2 s (motor neuron disease), and 8.1 s (neuromuscular junction disorder); the polyneuropathy run did not complete under logging and is estimated at about 20 s from its model class and decode budget. Running all six serially on one GPU is about 95 GPU-seconds per case. The backbone prediction adds an estimated 20–30 GPU-seconds (one inference pass of the same model class and decode budget), and the merge takes under one second on CPU. Total compute is therefore about 115–125 GPU-seconds, or 0.033 GPU-hours, per case: roughly two minutes of wall-clock on one GPU, or about 50 seconds if the experts are fanned across four. That figure covers all six experts and so upper-bounds the reported system, which runs four: entrapment neuropathy, needle EMG findings, polyneuropathy, and motor neuron disease together take about 72 GPU-seconds, giving roughly 92–102 GPU-seconds per case with the backbone included. We quote the six-expert figure in the cost estimates below because it also covers the ablation configurations. Training the six expert adapters cost 10–15 GPU-hours once, from about 0.3 GPU-hours for the smallest expert to about 3 for the largest. This figure covers the expert adapters only; the backbone adapter was trained before timing was logged and is not included.

Table S6 summarizes what follows. At 0.033 GPU-hours per case, 230 W, a datacenter overhead factor of 1.5, and $0.15 per kWh, electricity is about $0.0017 per case. Amortizing a $2,200 GPU over three years at 40% duty adds about $0.007. A rental-price cross-check at $0.35 per GPU-hour, which bundles power and hardware, gives $0.012. We therefore quote about $0.01 per case all-in , of which only the $0.002 of electricity is marginal once training is amortized.

The raw-direct baseline is a single call with an input of about 2,000 tokens and an output budget of 800. Pricing assumption: official rates for the frontier model we used were not available to us, so we apply a published same-generation rate of $1.25 per million input tokens and $10 per million output tokens; substituting the official rate rescales the figures below. A single call costs $0.0065 at 400 output tokens and $0.0105 at the full 800. If hidden reasoning tokens are billed as output, a case with roughly 1,500 hidden and 400 visible tokens costs about $0.0215. The raw-direct baseline is therefore $0.007–0.022 per case.

On a single call the two are the same order of magnitude. But the raw-direct baseline is also the weakest configuration in Table 1 of the main paper; matching our decomposition through an API would take about seven calls per case, or $0.05–0.15, every case, forever, against a one-time 10–15 GPU-hours here. Three differences are structural rather than monetary. Reproducibility: our base weights are public, our adapters are releasable, decoding is greedy, and the merge is deterministic, so a rerun from the released adapters reproduces the output exactly, whereas a hosted model is versioned, updated without notice, and not reproducible even at temperature zero. Releasability: the adapters can be published; hosted weights cannot. Privacy: the study text is protected health information; in the local Stage-1 system it never leaves the institution, whereas the API baseline requires transmitting it to a third party under an appropriate agreement. The Stage-2 generators we evaluate are external, so this advantage currently covers the diagnostic stage only. For a clinical system that must be auditable, these favor the local configuration even where a single API call looks inexpensive.


## S7 Additional Stage-2 Observations

This section collects observations from the Stage-2 runs that the main text refers to but does not have room to report. First, a Qwen3-8B generator shows no significant gain from reference slots over raw tables, because it follows the slot instruction on only 37% of cases and otherwise ignores or embellishes it; we therefore report Stage-2 with the two frontier generators and note that excluding the generator with the largest raw slot effect makes our reported effect conservative. Second, across the slot-conditioned conditions with predicted slots the generated reports reproduce between 83% and 97% of the canonical diagnoses present in the input slots (94% and 97% with raw measurements, 83% and 91% without, for GPT-5.6 and Sonnet-4.6), so the rendering step is close to lossless and the propagation loss we report is dominated by prediction error rather than by generation. Third, the few-shot examples used in generation are two carpal-tunnel cases from the training split, and neither appears in the evaluation set.

Table S7 splits the runs by whether the reference records a diagnosis. Preservation can only be measured where there is something to preserve, so normal studies are reported instead as the rate at which the generator calls the study normal. The raw measurements act in opposite directions on the two halves. On abnormal studies they add recall: removing them (D versus C) costs 0.093 for GPT-5.6. On normal studies they invite over-call: the same generator calls a study normal in 94.2% of cases from raw tables alone but 88.3% when predicted slots are added. The net effect over the whole set is positive, which is why Table 2 of the main paper reports the combined figure.

The clinical judging is diluted at the 404-case level because normal studies sit at the rubric ceiling under every condition. Even restricted to the 301 abnormal studies, GPT-5.6’s correctness gain from predicted slots is not significant under either judge ( + 0.086 +0.086 , [ − 0.040 , + 0.213 ] [-0.040,+0.213] ; + 0.113 +0.113 , [ − 0.020 , + 0.246 ] [-0.020,+0.246] ), whereas Sonnet-4.6’s is ( + 0.575 +0.575 , [ + 0.425 , + 0.728 ] [+0.425,+0.728] ; + 0.528 +0.528 , [ + 0.369 , + 0.688 ] [+0.369,+0.688] ).

Feeding the reference slots through generation and parsing them back returns 0.906, not 1.000, so 0.094 is lost to the narrative stage before any prediction error enters. No condition exceeds that ceiling, and condition B measures it.

Diagnosis preservation is measured after that round trip, so it is not comparable to the slot scores in Table 1 of the main paper. Our slots score 0.883, of which 0.799 survives into a generated report: a loss of 0.083 with the raw tables present and 0.164 without them. One measures what the system concludes, the other what a report retains. As a consistency check between the two evaluations, condition A reproduces the raw-direct rows of Table 1 of the main paper to within 0.01 (GPT-5.6 0.749 against 0.739); the residual comes from generating prose and parsing it back rather than emitting slots directly.

In both generators the longest condition is A (119 words for GPT-5.6 and 290 for Sonnet-4.6). For Sonnet-4.6 it also has the lowest precision of the four (0.670); for GPT-5.6 precision is flat across A, C and D (0.896–0.898). The shortest is D, whose precision is high (0.898 and 0.888) and whose recall is the weakest for GPT-5.6 (0.600): its shortfall is missing information, not brevity. Conditioning on predicted slots raises recall for both generators (GPT-5.6 0.642 to 0.722; Sonnet-4.6 0.550 to 0.684) and precision for Sonnet-4.6 (0.670 to 0.849).

Supplying predicted slots takes GPT-5.6 from 0.30 to 0.29 invented findings per report and Sonnet-4.6 from 0.59 to 0.31 (Gemini-3.6-flash, all 404 studies).


## S8 Additional Stage-1 Results

One arm sits off the ladder in Table 3 of the main paper and is reported here rather than in the main text, because it is not on the path our system takes. It discards the backbone and operates on the union of the six experts’ claims.

Union + + refutation only applies the first checking stage and stops, without measurement correction or attribution: 0.8285 becomes 0.8290, a difference of 0.0005. Our system does not take this branch: it applies all three checking stages and then adds to the backbone rather than merging without it. It does not exceed the backbone alone (0.829 against 0.848; − 0.019 -0.019 , [ − 0.046 , + 0.007 ] [-0.046,+0.007] ). Table S8 reports a second off-ladder variation: supplying retrieved worked examples to the merger. Reference-only F 1 F_{1} , precision, and recall for the eight merger arms of Table 4 of the main paper are given in Table S16 , in Section S12 at the end of this document.

Table S9 breaks the primary-set comparison down by canonical diagnosis. The four largest gains fall on diagnoses where the backbone scored 0.824 or lower, while the two most frequent diagnoses barely move; no diagnosis decreases.


## S9 Held-Out Expert-Selection Set

The expert domains admitted by our system were selected on a held-out set drawn from the same cohort as eval404: 698 studies, of which 694 carry a backbone prediction and are scored. This set is used for selection only. The expert configuration was fixed on it and then evaluated on eval404, which is the evaluation set throughout the paper. The scorer, the laterality normalization, and the bootstrap are identical on both. Table S10 gives the scores on each. Per-diagnosis results on eval404 are in Table S9 of the preceding section.

Table S11 counts the reference diagnoses each system recovers on the selection set. The gain is confined to the ten diagnoses our system is allowed to add, and within those it is concentrated where the backbone misses most: ulnar neuropathy at the elbow alone accounts for seventeen recovered cases, its misses falling from 27 to 10. The recall gain has a matching cost on normal studies, where the same additions turn 24 correct empty predictions into incorrect ones. The four diagnoses that appear only in this set lie outside those ten, and our system leaves them exactly as the backbone left them. This is also why this set says nothing about them.

Both systems score lower here than on eval404, and by about the same amount (0.066 for the backbone, 0.068 for ours), so the shift is a property of the draw rather than of either method. Table S12 shows where it comes from. The selection set is less concentrated on CTS, which is the highest-scoring diagnosis in our evaluation, and it carries four diagnoses that eval404 does not contain at all. The burden of multiple diagnoses per case is if anything slightly lower, so the drop is a change in class mix and not in case complexity.

We selected the expert domains on the 694-case set by scoring all 63 non-empty subsets of the six trained experts and taking the highest-scoring subset. Table S13 reports the best subset at each size, and Table S14 gives the full ranking of the 15 four-expert subsets. Entrapment, polyneuropathy, needle EMG, and MND score highest, at 0.8143. The margins at the top are small: the best three-expert subset (the same without MND) scores 0.8135 ( − 0.0008 -0.0008 , 95% CI [ − 0.0024 , 0.0000 ] [-0.0024,0.0000] ), and the next-best four-expert subset (NMJ in place of MND) scores 0.8125 ( − 0.0018 -0.0018 , [ − 0.0041 , 0.0000 ] [-0.0041,0.0000] ), because the MND and NMJ domains touch few of the 694 studies. Admitting all six domains scores 0.8078, below the chosen four ( − 0.0065 -0.0065 , [ − 0.0105 , − 0.0030 ] [-0.0105,-0.0030] ). This configuration was then fixed before evaluation on eval404; no expert-domain selection was performed on eval404.


## S10 Scoring Protocol Details

This section states the scoring rules exactly as implemented.

Table S15 gives the three-way classification of an unmatched prediction and the attribute weights applied to a matched slot.

The test is diagnosis-specific and is applied to the patient’s own measurements: at least one abnormal sensory conduction study for sensory polyneuropathy; abnormal sensory and motor studies for sensorimotor polyneuropathy; localizing evidence for CTS and for ulnar neuropathy at the elbow; needle-EMG abnormality in the muscles served by the implicated root for cervical and lumbosacral radiculopathy; fasciculation together with widespread neurogenic change for motor neuron disease; and myopathic muscle findings for myopathy.

Axonal and sensorimotor polyneuropathy are treated as equivalent labels, since one names the mechanism and the other the fiber type and the two co-occur. A predicted sensorimotor polyneuropathy matches a reference sensory polyneuropathy only when motor abnormality is present in the study; the reverse never matches. The asymmetry has one reason: the direction that asserts more can be checked against the measurements, while the direction that omits an established finding cannot be excused by any measurement. The equivalence applies when a prediction is matched to a reference slot; per-diagnosis reporting in Table S9 still groups by canonical label, so the two appear as separate rows there.


## S11 Verbatim Judge Prompt

The text below is the prompt given to both judges, reproduced exactly. The reference and the candidate are substituted for {CLEAN_FINAL_INTERPRETATION} and {PREDICTION} ; all other text is fixed. It is quoted here as an artifact of the evaluation and is not an instruction to the reader.

You are grading an EMG/NCS diagnostic interpretation. ## Reference (attending physician) {CLEAN_FINAL_INTERPRETATION} ## Candidate {PREDICTION} ## UNIT OF SCORING -- read this first Count DIAGNOSES, not findings or measurements. The physician lists many measurement findings (active fasciculations, reduced amplitudes, absent responses, etc.) as EVIDENCE supporting a single diagnosis. These are NOT separate abnormalities. Example: "widespread active denervation, fasciculations, reinnervation, absent median and ulnar motor responses" supporting motor neuron disease = ONE diagnosis, not four. ## What counts COUNT: - Each distinct diagnosis the physician asserts - Diagnoses labelled "incidental" -- these count normally - Diagnoses supported by neuromuscular ultrasound -- ultrasound is part of the study input DO NOT COUNT: - Normal findings ("responses are normal", "ultrasound is normal") - Ruled-out diagnoses ("There is no electrodiagnostic evidence of X") - Findings the physician calls "of unclear significance", equivocal, or nondiagnostic - Diagnoses based only on symptoms, history, or external imaging (MRI/CT) - Differences in wording, sentence order, length, or format ## Equivalences -- treat as identical - "bilateral" == "right + left" - Radiculopathy level within ONE level (e.g., C7 vs C7-C8) is clinically acceptable - A label more specific than the reference but consistent with it (reference "radiculopathy", candidate "lumbosacral radiculopathy" when the reference records lumbosacral) - Nerve name vs eponym ("median neuropathy at the wrist" == "carpal tunnel syndrome") ## Severity Severity (mild / moderate / severe) is subjective. Do NOT lower the score for severity mismatch. ## Scoring -- two independent axes, 1 to 5 CORRECTNESS (diagnoses asserted that the reference does not support) 5 - none 4 - none, but laterality off on one 3 - one 2 - two 1 - three or more COMPLETENESS (diagnoses in the reference that are missing) 5 - none missing 4 - none missing, but laterality off on one 3 - one missing 2 - two missing 1 - three or more missing ## Worked example Reference: "moderate left median neuropathy at the wrist (carpal tunnel syndrome) with sensory axon loss, and a mild left ulnar neuropathy at the elbow. Ultrasound ... is normal." Candidate: "left carpal tunnel syndrome; sensory polyneuropathy; ulnar neuropathy at the elbow" -> Reference diagnoses = 2 (CTS left, UNE left). Candidate adds sensory polyneuropathy, unsupported. correctness 3, completeness 5 ## Output -- JSON only, no other text {"correctness": <1-5>, "completeness": <1-5>, "false_findings": ["..."], "missed_findings": ["..."]}


## S12 Reference-Only Scores for the LLM Mergers

Table 4 of the main paper reports the merger arms under the primary metric. Table S16 gives the same arms under reference-only F 1 F_{1} , which treats every prediction absent from the physician reference as an error and awards no partial credit for attribute agreement. The scorer, the laterality normalization, and the 404-case evaluation set are those used throughout. Under this metric the backbone alone scores 0.8134 and our system 0.8166, so both remain above every merger arm, and the ordering between the deterministic merge and the LLM mergers is unchanged.