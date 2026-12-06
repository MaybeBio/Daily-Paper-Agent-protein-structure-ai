## Abstract

Background About a quarter of blood samples need manual smear review, and leukemia is a key finding. Our LeukoAI model classifies each microscope field and combines field results, whereas a DinoBloom-based model describes each white cell, allowing patient-level classification without cell labels. Few studies have compared the two approaches on the same patients or at another site.

Methods We analyzed 15,164 fields at 1,000× from 184 patients (48,035 white-cell images). Our center provided 137 (ALL 11, AML 41, CLL 14, CML 10, no leukemia 61; 17,285 white cells). Model A, a whole-field DenseNet-121, used the published LeukoAI counting rule. Model B described each white cell with frozen DinoBloom and combined a patient’s cells with attention-based multiple-instance learning (MIL). Both were compared on identical 5-fold cross-validation, then tested unchanged on public LeukemiaAttri (47 leukemia patients, four microscope–camera settings).

Results Model B outperformed Model A in 5-class macro-F1 (0.821 vs 0.636; difference 0.185, 95% CI 0.074–0.301) and 3-class (acute, chronic or no leukemia) accuracy (0.95 vs 0.81; p = 0.001). Model B called all 52 acute leukemias acute; Model A called 14 chronic. Specificity was 0.95 vs 0.85; sensitivity 0.95 vs 0.99 (not significant). On LeukemiaAttri, the unchanged models were correct for 19–49% of patients; running Model A then Model B gave 36–60%, and retraining only Model B’s MIL step gave 81–87%.

Conclusions Cell-level foundation-model features classified leukemia more accurately than whole fields, without labeling cells. Retraining only the MIL step on local cases adapted the model to a new site.


## 1 Introduction

Peripheral blood smear review, the microscopic examination of a stained blood film, is often the first morphological assessment of a blood sample 1 . Hematology analyzers give accurate blood counts but cannot fully characterize abnormal cells, so flagged samples, or those with suspected leukemia, are reviewed manually 2 ; smaller laboratories refer them to larger centers. In a College of American Pathologists study of 263 institutions, 26.7% of specimens were reviewed manually, and 35.7% of these reviews added information beyond the analyzer report 3 . Hematopathologists share this work with bone marrow, flow cytometry and other duties, so review is slow where they are few.

Leukemia diagnosis now relies on bone marrow exam, flow cytometry, and molecular testing, but the smear still guides urgent triage and test selection. In acute promyelocytic leukemia (APL), smear findings prompt targeted gene fusion testing and immediate treatment 4 . Leukemia is a small share of smears reviewed, but too serious to miss, and many smaller centers lack flow cytometry or bone marrow services. Automated image analysis that flags likely leukemia could speed this first step where expert review is not available on site.

Deep learning on smear images has mostly classified pre-cut single cells 5 , or used whole-slide scanners that many laboratories lack; a method for fields photographed with a standard microscope camera would suit them better. Our published LeukoAI gives each photographed field an answer and combines the answers with a fixed counting rule 6 , learning from fields labelled with the patient’s diagnosis. Foundation models such as DinoBloom 7 instead have already learned, from hundreds of thousands of cell images, to describe any white cell as a numeric “fingerprint” (embedding). Attention-based multiple-instance learning (MIL) 8 can then learn a patient’s diagnosis from all of their cell fingerprints, weighting the cells that matter, without labels on individual cells. This approach has been applied to scanned slides in large cohorts 9 , 10 .

Three questions remain open. Do cell-level foundation-model features outperform whole-field features when both are trained and tested on the same patients? How much of any gain comes from the features, and how much from how the many fields or cells are combined into one diagnosis? And how does each approach perform at another site, with different microscopes, cameras and staining?

We therefore compared a LeukoAI-style whole-field model (Model A) with a DinoBloom-plus-MIL cell model (Model B) on identical patient-grouped cross-validation folds. We then tested both models frozen (unchanged) on the public LeukemiaAttri dataset 11 , where the same patients were imaged with two microscopes and two cameras, and tested whether retraining only the MIL step on local cases restores performance ( Figure 1 ).


## 2 Methods


## 2.1 Study design and data

This was a retrospective, single-center study. We built two models on our own blood smears, tested them by 5-fold cross-validation, and then tested them on a public dataset from another center. Reporting follows TRIPOD+AI 12 . The study extends our published LeukoAI model 6 . Informed consent was waived because only de-identified archived smear images were used. All data decisions, model settings and analyses were fixed in a study plan before any model was trained (2 November 2026). The plan is kept in the code repository.

A field is one microscope image. A patient is one blood sample. Model A reads whole fields; Model B reads individual white cells. Both models first score fields or cells, then combine them into one diagnosis per patient. There are five diagnostic classes: acute lymphoblastic leukemia (ALL), acute myeloid leukemia (AML), chronic lymphocytic leukemia (CLL), chronic myeloid leukemia (CML) and no leukemia.


## 2.2 Patients

We collected peripheral blood smears from consecutive cases between January 2021 and June 2026 (65 samples before August 2023 and 73 afterwards). Smears with poor staining or age damage were excluded. Diagnoses followed the WHO/ICC 2022 classifications and were confirmed by flow cytometry, bone marrow examination, and cytogenetics or BCR-ABL1 testing as appropriate. The no-leukemia class included normal and reactive blood films. Each sample came from a different patient, with one exception: one patient gave two samples on different dates. The de-identified data could not link these two samples, so they were treated as two patients. From here on, “patient” means one sample.


## 2.3 Image capture

Smears were stained with May-Grünwald-Giemsa on a Sysmex DI-60. Trained pathologists and the first author photographed fields at 1,000× (oil immersion) on an Olympus BX53 microscope. They moved the slide in a zig-zag pattern and used no other rule to choose fields. The person capturing the images knew the diagnosis.

Three cameras were used (1,600 × 1,200, 1,920 × 1,200 and 4,104 × 2,174 pixels). The images had been gathered in two earlier collections: an original training collection (3,715 fields), all taken with camera 1, and a later validation collection (3,408 fields from 87 patients), taken with camera 2 or 3. In this study, the two collections were pooled and used together in cross-validation. An inventory script recorded the patient, diagnosis and digital fingerprint of every image. Images never left the study computer.


## 2.4 Images included

We started with 7,123 fields. Of these, 5,781 came from 138 patients with a laboratory number, 249 came from five teaching slides, and 1,093 had no laboratory number. The following data rules were fixed in advance. Only fields from patients with a laboratory number were used for testing; teaching-slide fields and fields with no laboratory number were used for training only. Every field took its patient’s diagnosis, so 23 fields from eight patients that had been filed under another class were relabeled. Eight fields were removed: five exact duplicates, and three labeled “possible ALL”, which were the only fields of one patient. Removing that patient left 137 patients. No formal sample-size calculation was done; all eligible patients were used.


## 2.5 Cross validation

The 137 patients were split into five folds (groups). All fields of a patient stayed in the same fold. The folds were balanced for diagnosis and camera (random seed 2026). Each model was trained on four folds and tested on the fifth, and this was repeated five times ( Figure 1D ). Both models used the same folds.

In this way, every patient was tested once, by a model that had never seen that patient. The test set was 137 patients and 5,776 fields: ALL 11, AML 41, CLL 14, CML 10 and no leukemia 61. Study design and model settings are summarized in Supplementary Figure S1.


## 2.6 Color and size correction

Different cameras give different colors and image scales. Each field was therefore white-balanced using the empty slide background. To put all cameras on the same physical scale, we estimated each camera’s pixel size from the median diameter of single red cells in 40 fields. Each model then resized cells to its own working size.


## 2.7 Model A: whole-field classifier

Model A follows the published LeukoAI approach 6 but as one network instead of three. It is a DenseNet-121 13 pretrained on ImageNet, with a new five-class output layer; all layers were fine-tuned. It gives a diagnosis for each whole field ( Figure 1B ). Fields were resized so that a red cell is about 28 pixels wide, the scale of the published model. Training used random 448 × 448 crops, flips, 90° rotations and mild color jitter for 10 epochs (batch size 8; AdamW; learning rate 1 × 10⁻ weight decay 1 × 10⁻ one-cycle schedule; class-weighted loss). No validation set or early stopping was used, and the final weights were kept. Because training on a CPU is slow, one seed was trained per fold. At test time, the model scored 448-pixel crops covering the whole field and averaged them. Training ran on a laptop CPU (AMD Ryzen AI 7 350, 32 GB RAM).


## 2.8 Model B: cell-based classifier

Model B looks at the white cells one by one and then combines all cells of a patient ( Figure 1C ). It works in three steps; only the last step was trained on our data.

Find the white cells: After white balance, white cells were detected with a color threshold (blue minus red > 35, on a 0–255 scale). Touching cells were separated, and the lobes of one nucleus were merged. Cells touching the edge of the field were left out.

Describe each cell: Each cell was cut out in a square three red-cell diameters wide and resized to 224 pixels. The pretrained DinoBloom-B model 7 then turned each cell into 768 numbers (features). DinoBloom was used as it is (frozen), without retraining.

Combine the cells into a diagnosis: A gated-attention multiple-instance learning (MIL) network 8 (layer normalization; 768 → 256; attention dimension 128; dropout 0.25) read all cells of a patient and gave one five-class prediction. It also gave each cell an attention weight, which shows how much that cell counted.

In each training step, a patient was represented by a random 50–100% of their fields and at most 512 cells. Fields with no laboratory number were grouped into pseudo-patients of 10 fields from the same class. Training ran for 40 epochs (AdamW; learning rate 2 × 10⁻; weight decay 1 × 10⁻; one-cycle schedule; class-balanced loss). Three seeds were trained, and their predictions were averaged. A patient in whom no usable cells were found received no prediction and was counted as an error. To apply the field-counting rules to Model B as well, each field was also scored on its own, as if it were a patient with one field.


## 2.9 From field results to one diagnosis per patient

For each field, both models give five probabilities, one per class. These field results were combined into one diagnosis per patient in the ways described below.

The original LeukoAI used three separate networks. Here, each model’s five field probabilities were turned into the same three decisions:

Leukemic field: 1 − P(no leukemia) > 0.5.

Chronic field: P(CLL) + P(CML) > P(ALL) + P(AML); otherwise the field is acute.

Field subtype: the class with the highest probability.

A patient is called leukemic when more than three fields are leukemic, and chronic when at least two fields are chronic. The subtype is the one most fields show; ties go to ALL (acute) or CLL (chronic).

The primary comparison set each model in the form it was designed for. For Model B, the MIL network read all cells of the patient (B-MIL). For Model A, the field results were combined with the published LeukoAI rule (A-published).

The like-for-like analysis passed both models’ field results through the same four rules. This shows whether a difference comes from the model itself or from the rule that combines its fields. The four rules were: the published rule; a majority variant, in which a patient is chronic when chronic fields outnumber acute fields; a mean-share variant, in which a patient is chronic when, across leukemic fields, the mean chronic probability exceeds the mean acute probability; and the mean of the five probabilities over all fields. A-published gives a label but no probability, so Model A’s mean-probability result (A-meanprob) was used wherever probabilities were needed (AUROC, calibration and the combinations). Results for every model and rule are given in Supplementary Table S1 .


## 2.10 External test: LeukemiaAttri

The external validation used the public LeukemiaAttri dataset¹¹. It contains 47 patients: ALL 19, AML 22 (including 2 APL, counted as AML), CLL 2 and CML 4. Each patient was imaged at 1000× on two microscopes (high-cost and low-cost), each fitted with two cameras. This gives four imaging conditions, with about 50 fields per patient in each: 9,388 fields in total, all of which were used. Experts had drawn a box around each white cell( Figure 1D ).

Two corrections were needed. First, the stored images are 640 × 640 squares squeezed from wider photographs: red cells were 1.7–1.8 times taller than wide on the high-cost microscope and 1.3 times on the low-cost one. We restored the widths to 16:9 and 4:3. Second, red cells look bluish in this dataset, so red-cell size was measured without color rules.

Both models were locked before any LeukemiaAttri image was processed. Model B was the average of its 15 cross-validation MIL models (5 folds × 3 seeds), and Model A the average of its 5-fold models. Model B used the expert cell boxes instead of our own cell detector; this favors Model B over a fully automatic pipeline. Each of the four imaging conditions was analyzed separately.


## 2.11 Post hoc and exploratory analyses

The analyses in this section were added after the external results were known, so they are exploratory.

Only Model B’s MIL step was retrained from scratch on the LeukemiaAttri DinoBloom features, with the same settings. Two schemes were used: (1) 5-fold cross-validation, keeping all fields of a patient, from all four conditions, in the same fold; and (2) training on the high-cost microscope and testing on the low-cost one.

Three combination rules were fixed before any combined result was computed:

Sequence: Model A decides acute, chronic or no leukemia; Model B then chooses the subtype. This mirrors how hematopathologists first look at the whole field and then at individual cells.

Average: the B-MIL and A-meanprob probabilities are averaged.

Agreement: a diagnosis is given only when both models agree; otherwise the patient is referred for expert review.


## 2.12 Statistical analysis

All results are per patient. The primary metrics were five-class macro-F1, five-class balanced accuracy, and three-class accuracy (acute, chronic or no leukemia). Leukemia sensitivity and specificity used a threshold of P(leukemia) ≥ 0.5, set in advance, with Wilson 95% confidence intervals.

Secondary analyses were: one-versus-rest AUROC; Brier score and calibration; accuracy after referring the least confident patients (confidence = the highest class probability); accuracy when only 1, 3, 5, 10 or 20 fields per patient are used (random draws, repeated 200 times). Other 95% confidence intervals came from 2,000 bootstrap resamples of patients (seed 2026) 14 . Differences between the models used the same resamples (paired). An exact McNemar test compared correct and incorrect calls per patient. Only the primary comparison (B-MIL against A-published) was confirmatory, and no adjustment was made for multiple comparisons.


## 2.13 Cell review

For each patient, we displayed the 24 cells with the highest and the 6 with the lowest attention weights in Model B. For every misclassified patient, a hematopathologist reviewed these cells and recorded the cell types and whether the specimen was adequate. This review was post hoc and did not change any model.


## 2.14 Software and availability

Analyses were run in Python 3.12.8 with PyTorch 2.15.0 and torchvision 0.29.2 (CPU builds), timm 1.0.30 (DinoBloom-B from hf-hub:1aurent/vit_base_patch14_224. dinobloom), NumPy 2.5.4, pandas 3.1.0, SciPy 1.18.1 and scikit-image 0.26.0. Code to reproduce all analyses is available at github.com/synav/LeukoBloom (release v1.0-submission; doi:10.5281/zenodo.24172217). A subset of de-identified images is available at doi:10.5281/zenodo.17814776.


## 3 Results


## 3.1 Study population

Of the 138 samples, 137 were tested in cross-validation ( Table 1 ). AML and no-leukemia were the largest classes; ALL, CLL and CML had 10–14 patients each. The 4,104 × 2,174 camera was used for 22 patients, including only two with CLL and none with ALL or CML. Patients had a median of 34 fields (range 1–160), and five had three fields or fewer. No patient was without usable cells for Model B.


## 3.2 Primary comparison

Model B was better on every primary metric, and all accuracy-based differences excluded zero ( Table 2 , Figure 2 ). These results are also summarized in Figure 1D .Model A was slightly more sensitive for leukemia (difference −0.039, 95% CI −0.097 to 0.014), while Model B was more specific. Model B was right on 29 patients where Model A was wrong, against 10 the other way (5-class McNemar p = 0.003; 3-class 25 vs 6, p = 0.001).

Model B classed all 52 acute leukemias as acute, while Model A called 14 of them chronic ( Figure 3 ) . Model B’s four missed leukemias were chronic: three CLL and one CML. ALL was the hardest class for both models (Model B 6/11 correct, Model A 2/11), mostly confused with AML.

Results differed by camera ( Supplementary Table S2 ). Model B was better on the two cameras used for 115 patients. On the 4,104 × 2,174 camera (22 patients), Model A had higher macro-F1 (0.79 vs 0.65) and 3-class balanced accuracy (0.88 vs 0.67), although Model B’s overall accuracy was higher (0.91 vs 0.82). Model B called both CLL patients on this camera no leukemia.

Model B misclassified 16 of 137 patients: five ALL as AML, four AML as ALL, three CLL and one CML as no leukemia, two no-leukemia patients as CLL, and one CLL as ALL ( Figure 3 ). A hematologist reviewed the highest-attention cells of each. ALL → AML errors occurred in samples with few cells (1.3–1.7 white cells per field vs 8.2 in correctly classified ALL on the same camera, n = 2; 1.1 vs 2.1 on the 1,600 × 1,200 camera). One of them had only seven cells in total. The AML → ALL errors were morphological look-alikes. The two no-leukemia → CLL patients had two fields each, too few for anyone to judge. The CLL → ALL patient, labelled CLL/SLL, was in a transforming leukemic phase at imaging. In two of the three CLL → no-leukemia errors, the attention-ranked cells showed typical CLL features (smudge cells, clumped chromatin), yet the patient was called no leukemia. These were the only CLL patients imaged with the 4,104 × 2,174 camera. Every acute leukemia error stayed within acute leukemia.


## 3.3 Discrimination

AUROC was equal or higher for Model B in every task ( Table 3 , Figure 4 ; per-class sensitivity, specificity and F1 in Supplementary Table S3) . The paired difference excluded zero for CLL and for acute leukemia. Both models detected leukemia of any type almost perfectly.


## 3.4 Where the gain comes from

With the same aggregation (mean of field probabilities), Model B’s features gave a macro-F1 of 0.803 against 0.719 for Model A (descriptive; Supplementary Table S1 ). MIL pooling added a little more (0.821) and raised 3-class balanced accuracy from 0.852 to 0.920.

The published LeukoAI rule did not suit cell-level field predictions: with it, Model B’s macro-F1 fell to 0.493 and its specificity to 26/61 (0.43). For Model A, too, the published rule was worse than both variants (macro-F1 0.636 vs 0.719 and 0.728). Its “two chronic fields” step turned acute cases into chronic ones. All rule combinations are shown in Supplementary Table S1.


## 3.5 Number of fields, calibration and referral

By construction, the published rule cannot call leukemia with three or fewer fields, so with one to three fields every patient was called “no leukemia” ( Supplementary Figure S2 ). In the full data, this affected one CML patient with a single field, Model A’s only missed leukemia; Model B classified this patient correctly. With mean field probabilities,

Model B kept improving up to 20 fields, while Model A levelled off at about five. With only one to three fields, Model A’s mean field probabilities were better (3-class balanced accuracy 0.82 vs 0.75 with one field)..

Model B had a lower Brier score than Model A’s mean field probabilities (0.180, 95% CI 0.101–0.257, vs 0.281, 0.207–0.361), although Model A’s expected calibration error was lower (0.052 vs 0.078; Supplementary Figure S3 ), an estimate that depends on the choice of bins with 137 patients.. Referring the least confident 15% of patients raised 5-class balanced accuracy from 0.806 to 0.871 for Model B and from 0.712 to 0.759 for Model A’s s mean field probabilities.


## 3.6 Combining the models (exploratory)

For these combinations, Model A entered as the mean of its field probabilities (the average of its field results; 5-class accuracy 0.80; Supplementary Table S4a ). On the 137 patients, the sequence rule (Model A for the group, Model B for the subtype) was worse than Model B alone (accuracy 0.82 vs 0.88; McNemar 3 vs 11, p = 0.057). Averaging the probabilities gave 0.91, a non-significant gain (4 vs 1, p = 0.375). The two models agreed on 110 patients (80%), and 103 of these diagnoses were correct (94%, Wilson 87–97%). Of the 27 patients referred, Model B was right on 18 and Model A on 7.


## 3.7 External test on LeukemiaAttri

Both frozen models failed on LeukemiaAttri ( Table 4 , Figure 5 ). They were correct for 19–49% of patients across the four conditions. Model A kept acute versus chronic better (77–83% on three conditions) but gave nearly every acute patient the same subtype within a condition, and which subtype depended on the camera. The same patient got the same diagnosis in all four conditions for 6% of patients with Model A and 17% with Model B. The published rule on Model B’s field predictions called 23–40 of 47 patients CLL (49–85%). LeukemiaAttri has no non-leukemic patients, so specificity could not be assessed. Frozen Model B called 62–100% of patients leukemic across conditions; Model A, with the published rule, called all of them leukemic.

Applying Model A first and Model B second beat frozen Model B in all four conditions (36–60% correct; acute versus chronic 77–91%), significantly so on the low-cost microscope with camera 1 (p = 0.021). It beat frozen Model A in three conditions. Averaging the two models’ probabilities beat or equalled frozen Model B in all four conditions (low-cost microscope, camera 1: p = 0.004; Supplementary Table S4b ).

Retraining only the MIL step on LeukemiaAttri, with DinoBloom unchanged, restored performance to 81–87% correct and 96–100% acute versus chronic. Trained on the high-cost microscope alone, the model reached 53% and 77% correct and 96–98% acute versus chronic on the two low-cost conditions.


## 4 Discussion

Does a model that reads individual white cells diagnose leukemia better than one that reads whole microscope fields? LeukoAI 6 classifies each field and combines the field results into one diagnosis. Since it was published, foundation models such as DinoBloom 7 have made it possible to describe each white cell without cell-level labels. We therefore rebuilt a LeukoAI-style model ( Figure 1B ) and built a cell-level model that combines all of a patient’s cells with attention-based MIL ( Figure 1C ). We compared them head-to-head on the same patients, then tested both on an external dataset. To our knowledge, this comparison has not been reported before. In short, the answer was yes at our site, mainly because of the cell features, but neither model worked unchanged at another site until its final step was retrained on local cases.


## 4.1 Principal findings

On the same 137 patients and the same folds, the cell-level model (Model B: frozen DinoBloom features with attention-based MIL) classified leukemia more accurately than a whole-field network built the LeukoAI way (Model A). Model B was better on every primary metric as summarized in Figure 2 . Model A was slightly more sensitive for leukemia (0.99 vs 0.95), a difference compatible with chance. The gain was largest where morphology matters most 15 : acute versus chronic, CLL and AML. Model B called no acute leukemia chronic, whereas Model A with its published rule called 14 of 52 chronic. Model B’s advantage was not uniform. On the camera with the fewest CLL training cases, Model A had higher macro-F1 and balanced accuracy.

Model B’s errors were largely explainable on review. Some patients had too little material: two fields, or very few white cells. Most errors between ALL and AML involved blasts that look alike on Romanowsky stains, which hematopathologists also find difficult 16 . These errors stayed within acute leukemia, so they would not delay the flow cytometry and bone marrow examination that confirm the diagnosis. One patient labelled CLL/SLL was in a transforming leukemic phase at imaging 17 ; calling such a case acute is arguably the safer error 18 .

Part of the gain came from the cell features and part from how the answers were combined. The published LeukoAI counting rule was a weak link for both models. It cannot call leukemia with three or fewer fields, its “two chronic fields” step labels acute leukemias as chronic, and it has no way to say that a case is uncertain, because it was designed not to miss leukemia.

A probability-based summary, such as MIL or the average of field results, avoids these problems, improves as more fields are added, and gives a confidence score that can be used to refer uncertain patients 19 . Referring the least confident 15% raised Model B’s balanced accuracy from 0.81 to 0.87, and when both models had to agree, 80% of patients were accepted with 94% accuracy.


## 4.2 Comparison with other work

Foundation-model features with attention-based MIL have been applied to scanned blood smears in large laboratory cohorts 9 , 10 and single-cell MIL can classify AML subtypes without labelling individual cells 19 . CAREMIL 10 also argued that whole-slide tiling methods suit blood smears poorly because diagnosis depends on single-cell morphology; our head-to-head comparison supports this with direct evidence. Our study differs in four ways: it uses manually captured microscope fields, as in many smaller laboratories; it compares a whole-field and a cell-level model on identical patient splits; it separates ALL, AML, CLL and CML alongside non-leukemic samples; and its external test images the same patients under four microscope and camera conditions ( Figure 1 ).

Loss of accuracy across microscopes, cameras and stains is well recognized for single-cell classifiers 20 , and LeukemiaAttri was released as a domain-adaptation benchmark for white-cell detection 11 , 21 . To our knowledge, this is the first external test on it of patient-level leukemia classifiers trained at another centre, and the first to report how often a patient receives the same diagnosis under every imaging condition.


## 4.3 Behaviour at a new site

Neither frozen model transferred to LeukemiaAttri. The failure was not a lack of information in the images. When only the MIL step was retrained on local cases as seen in Figure 5 , accuracy returned to the level of our own cross-validation on every microscope and camera. What failed was the classifier learned at our site, faced with a different stain, slide preparation, optics and population 22 .

The two models failed differently. The whole-field model (frozen Model A) kept a coarse acute-versus-chronic signal but could not separate ALL from AML, and its subtype choice followed the camera. The cell model (frozen Model B) lost more, presumably because it relies on fine nuclear detail that changes most between microscopes and cameras 23 .

Combining them (frozen Model A followed by frozen Model B) in the order a hematopathologist reads a smear helped off-site. With the whole field first and individual cells second 1 , the sequence beat frozen Model B in all four conditions and frozen Model A in three ( Figure 5 ). It did not reach the performance seen at our own site, and at our site it was slightly worse than Model B alone. Its value may therefore lie mainly in unfamiliar imaging conditions. Averaging the two models’ probabilities helped similarly ( Table S4b ). Retraining the MIL step, which takes minutes, recovered almost all of the loss. The practical message is that a cell-level model should be recalibrated on local cases before use at a new site; the foundation model itself does not need retraining.


## 4.4 Implications

Two kinds of case need explicit handling in future work. The first is cases in transition, such as a chronic leukemia transforming to an acute phase: CML progressing to blast phase 24 , or CLL transforming to an aggressive lymphoma (Richter transformation) 25 .

The second is smears with mixed features, which hematopathologists classify by the dominant pattern; at the extreme, a minority of acute leukemias show both myeloid and lymphoid differentiation and are classified as mixed-phenotype acute leukemia only after immunophenotyping 24 , 26 . Whether these cases belong to a separate class or to the dominant one is a labelling decision that should be fixed in advance.

Three practical lessons follow. First, a cell-level model built on a frozen foundation model can be adapted to a new site cheaply: retraining only the MIL step needs local cases but no new cell labels, consistent with few-shot adaptation of frozen foundation models in pathology 27 . Second, a model should be able to decline: patients with too few fields or cells should be reported as “insufficient material”, and uncertain cases referred to an expert, which improves the accuracy of the remaining automated decisions 28 and can outperform either the AI or the clinician alone 29 . Third, image capture should be standardized, or the model recalibrated locally, before clinical use.


## 4.5 Limitations

Data came from one centre. Samples rather than patients were identified, and two samples from one patient could not be linked. The class distribution (AML 54% of leukemias) reflects the cases available at one adult centre rather than population incidence. AML predominance is consistent with regional data from the Gulf, where a young population makes CLL less common than in Western countries 30 , 31 . Age and sex were not available. ALL (11), CLL (14) and CML (10) were small classes, so their confidence intervals are wide. One camera (4,104 × 2,174) held only two CLL patients. Model B’s CLL errors clustered there, and Model A performed better on that camera. Model A had higher macro-F1 and balanced accuracy, although Model B’s overall accuracy was higher. Fields were captured by staff who knew the diagnosis, without fixed selection criteria. Model A was trained with one seed per fold, and Model B with three. LeukemiaAttri has no non-leukemic patients, so specificity could not be tested externally. Its CLL (2) and CML (4) results are descriptive.

The retraining and model-combination analyses were defined after the frozen external results were known and are exploratory. On LeukemiaAttri, Model B used expert cell boxes; at our site it used our own detector. A peripheral smear is one part of a leukemia work-up. These models are research tools, not diagnostic devices.


## 5 Conclusion

On manually captured blood smear fields from one centre, a cell-level model combining frozen DinoBloom features with attention-based MIL classified leukemia more accurately than a whole-field network. It also avoided the weaknesses of a fixed field-counting rule, and it never called an acute leukemia chronic. Its errors were concentrated in samples with too few fields or cells, and among ALL–AML look-alikes. Neither model transferred unchanged to another site. Reading the whole field first and individual cells second recovered part of the loss, and retraining only the small MIL step on local cases restored performance. Cell-level foundation-model features could support smear triage where expert review is scarce, provided each site recalibrates the model on local cases before use.


## 6 Ethics Statement

This study extends our previously published LeukoAI work (Naveed S et al., J Med Artif Intell 2025; doi:10.21037/jmai-24-74). It was approved by the Sheikh Shakhbout Medical City Institutional Review Board, Abu Dhabi, United Arab Emirates (IRB No. SSMCREC-444; approved on 30 November 2022), and the approval was extended to cover the present study. All methods were performed in accordance with the relevant institutional guidelines and regulations. Only de-identified images and final diagnoses from Sheikh Shakhbout Medical City were used. Because the study was retrospective and involved no patient contact, the requirement for individual informed consent was waived. To support transparency and reproducibility, part of the de-identified training dataset (2,832 images) has been made publicly available on Zenodo ( https://doi.org/10.5281/zenodo.17814776 ).


## 7 Author contributions

Naveed Syed: Conceptualization, Methodology, Software, Formal analysis, Investigation, Data curation, Validation, Visualization, Writing – original draft, Writing – review & editing, Project administration.

Imran Mirza: Validation, Writing – review & editing.

Imrana Afrooz: Resources, Data curation, Investigation, Writing – review & editing. Yaser Alkhatib: Validation, Writing – review & editing.

Stephen Grobmyer: Supervision, Funding acquisition, Writing – review & editing. Ahmad Raza: Supervision, Resources, Writing – review & editing.

Shailendra Rathod: Writing – review & editing. Mohamed O. Ali: Resources, Writing – review & editing.

Eiman Ahmed Al Zaabi: Resources, Supervision, Writing – review & editing. Shahrukh Hashmi: Resources, Supervision, Writing – review & editing.

Shakir Hussain: Resources, Data curation, Supervision, Writing – review & editing.

All authors read and approved the final manuscript and agree to be accountable for the work.


## 8 Data availability

Patient images cannot be shared. LeukemiaAttri is public 11 . Code is available at: https://github.com/synav/LeukoBloom (release v1.0-submission; doi: 10.5281/zenodo.24172217). A subset of the study images (2,832, from training folders) is publicly available (doi:10.5281/zenodo.17814776); these images were part of the study data.


## 9 Declaration of generative AI and AI-assisted technologies in the manuscript preparation process

During the preparation of this work the authors used Claude (Anthropic) to assist with code development, checking of analyses and language editing. The authors reviewed and edited all output and take full responsibility for the content.


## Declaration of interests

The authors have no competing interests to declare that are relevant to the content of this article.


## Funding Statement

This research received no specific grant; Cleveland Clinic Abu Dhabi Cancer Center funded the article processing charge.


## 10 References