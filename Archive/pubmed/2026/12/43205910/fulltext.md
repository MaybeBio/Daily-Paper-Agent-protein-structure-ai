# DCAP-PROTAC: conformational landscape-aware and multi-resolution protein semantic modeling for PROTAC-induced degradation prediction


## Motivation
  Proteolysis-targeting chimeras (PROTACs) induce targeted protein degradation by bridging a protein of interest (POI) and an E3 ubiquitin ligase. Accurate degradation prediction remains challenging due to the dependence of PROTACs on cooperative ternary-complex formation, where linker conformational flexibility and protein contextual semantics are often insufficiently captured by existing static or single-scale computational representations.


## Results
  We present DCAP-PROTAC, a multimodal framework centered on Linker Conformational Landscape Profiling (LCLP) for PROTAC-induced degradation prediction. LCLP converts optimized linker conformer ensembles into compact statistics describing spatial span, energy distribution, compactness, and torsional flexibility. In addition, we present a multi-resolution protein sequence encoder, termed PRISM, which combines convolutional, recurrent, and Transformer-based branches to capture local motifs, sequential dependencies, and long-range POI/E3 contextual semantics, thereby enabling complementary multi-scale protein context modeling. Fragment-level EGNN encodings, whole-molecule ChemBERTa semantics, LCLP descriptors, and PRISM protein representations are integrated via a dual-stream bidirectional cross-attention module to predict degradation state. On both the ET-PROTACs and the larger PROTAC-STAN benchmarks, DCAP-PROTAC outperforms traditional machine-learning and deep-learning baselines, ranking first on all six evaluation metrics on PROTAC-STAN and on five of six on ET-PROTACs; on ET-PROTACs it achieves an AUROC of 0.9094, an AUPR of 0.9507, and an F1 score of 0.9147. Matched-pair case studies further show that LCLP reduces linker-induced false-positive predictions and captures activity boundaries consistent with experimental changes in degradation. DCAP-PROTAC therefore provides a conformationally informed bioinformatics framework for more reliable prediction of PROTACs activity.


## Availability and implementation
  The source code and datasets are available at https://codeocean.com/capsule/6887573/tree and https://github.com/tony-soochow/DCAP-PROTAC.


## 1 Introduction
  Targeted protein degradation (TPD) has emerged as a promising strategy for modulating disease-associated proteins beyond conventional inhibition (Cui et al. 2026, Lu et al. 2026). Proteolysis-targeting chimeras (PROTACs) are bifunctional molecules that recruit both a protein of interest (POI) and an E3 ubiquitin ligase, inducing POI ubiquitination and proteasomal degradation through formation of a POI–PROTAC–E3 ternary complex (Li and Song 2020, Fan et al. 2025). Unlike occupancy-driven inhibitors, PROTACs act through an event-driven mechanism, enabling selective protein clearance and offering opportunities to target proteins that are difficult to inhibit with traditional small molecules (Li and Crews 2022). On the other hand, this event-driven mode also introduces a severe optimization bottleneck that arises from the dependence of degradative competence on cooperative ternary complex assembly rather than conventional binary binding affinities, creating a critical need for computational models to accurately predict PROTAC-induced degradation and accelerate screening pipelines. However, building reliable prediction frameworks remains highly challenging because ternary complex geometry is governed by fine-grained determinants, including linker length, flexibility, and protein–protein interactions (Wang et al. 2025). Existing approaches typically combine standard molecular fingerprints or static topological descriptors with traditional machine learning algorithms (Ribes et al. 2024). Their limited representational capacity makes it difficult to capture the highly dynamic linker conformational landscapes and nonlinear multi-scale protein semantics that dictate degradation activity. To address these, recent studies have advanced PROTACs degradation prediction from handcrafted molecular fingerprints to deep component-level and interaction-aware models. DeepPROTACs introduced a deep learning framework using PROTACs substructures and protein information (Li et al. 2022). PROTAC-STAN incorporated structure-informed ternary attention to improve interpretability (Chen et al. 2025), whereas ET-PROTACs modeled ternary complex interactions through cross-modal learning and ternary attention (Cai et al. 2025). DegradeMaster and other studies further emphasized the importance of integrating molecular, target, and E3-ligase information for degradation prediction (Ribes et al. 2024, Liu et al. 2025).

  Despite these advances, two key limitations still remain. First, linkers are still generally represented by static SMILES, molecular fingerprints, 2D graphs, or single conformations, which cannot explicitly capture conformer-ensemble variability or torsional flexibility. Although docking and molecular dynamics can provide detailed structural insights, their computational cost limits their routine use in large-scale degradation prediction. Second, protein representations often insufficiently integrate local motifs, sequential dependencies, long-range context, and evolutionary semantics. These limitations motivate a framework that jointly models linker conformational landscapes and multi-resolution protein representations.

  To address these problems, we propose DCAP-PROTAC, a multimodal deep learning framework for PROTAC-induced degradation prediction. Given a POI–PROTAC–E3 triplet, the framework aggregates heterogeneous features across component-level graphs, multi-resolution sequences, 3D conformer ensembles, and pre-trained language representations. Specifically, functional fragments of PROTACs are encoded by equivariant graph neural networks. In addition, POI and E3 sequences are processed by PRISM, a complementary multi-resolution encoder that provides target- and ligase-specific protein context by harmonizing local motifs, sequential dependencies, and long-range semantics. To leverage large-scale biochemical priors, these task-specific architectures are augmented by two independent pre-trained modules: residue-level evolutionary semantics from protein language models are added as residuals to the PRISM encodings, while whole-molecule global semantics from ChemBERTa enrich the molecular description. In parallel, the LCLP module summarizes linker spatial span, energy distribution, compactness, and torsional flexibility from optimized conformer ensembles. These representations are ultimately integrated through dual-stream bidirectional cross-attention to model target-side and ligase-side contextual interactions for degradation prediction.

  The main contributions of this study are threefold. (1) We introduce LCLP, which incorporates linker conformer-ensemble statistics into supervised PROTACs degradation prediction. (2) We present PRISM, a multi-resolution protein encoder for capturing POI/E3 contextual semantics. (3) We integrate molecular, protein, and linker representations through a dual-stream cross-attention architecture for degradation prediction.


## 2 Materials and methods

### 2.1 Dataset
  We adopted the benchmark datasets from ET-PROTACs, which was curated from PROTAC-DB (Ge et al. 2025) and UniProt (The UniProt Consortium 2025), and from PROTAC-STAN (Chen et al. 2025). To ensure a fair comparison with existing PROTACs degradation prediction studies, we followed the original ET-PROTACs labeling protocol. Briefly, samples were annotated using a hierarchical rule based on available experimental endpoints: DC50 was prioritized with a 1000 nM threshold, followed by Dmax>70% when DC50 was unavailable, and IC50<1000 nM as a supplementary proxy when neither degradation endpoint was reported. The ET-PROTACs benchmark contained 1086 labeled PROTACs samples, including 784 active and 302 inactive records. For PROTAC-STAN, we used the PROTAC-fine subset released in its official repository, which contains 1503 POI–PROTAC–E3 records. Since the fragment-level EGNN and the LCLP module require an explicit warhead, linker, and E3 ligand, we excluded 246 records (16.4%) lacking a complete three-fragment annotation (244 missing all three and 2 missing only one), leaving 1257 records (478 active and 779 inactive). This exclusion is based only on annotation completeness and was applied before data partitioning, independent of activity labels.

  Using both benchmarks allows us to compare our model with previous PROTACs degradation predictors on ET-PROTACs and to further assess it on the larger PROTAC-STAN set, with training and evaluation performed independently on each dataset. Since the two benchmarks adopt different activity criteria, their results are reported separately.

  Further details of dataset construction and labeling are provided in Supplementary Section S1, available as supplementary data at Bioinformatics online.


### 2.2 Overview of DCAP-PROTAC
  DCAP-PROTAC is a multimodal framework that predicts PROTAC-induced degradation by integrating structural graphs, sequence features, dynamic conformations, and language priors (panel A of Fig. 1). Given a POI–PROTAC–E3 triplet, POI and E3 sequences are processed via independent parallel branches of pre-trained PLMs (panel D of Fig. 1) and multi-resolution PRISM encoders (featuring parallel CNN, BiLSTM, and Transformer tracks; panel B of Fig. 1), which are fused via element-wise addition (⊕). Concurrently, the PROTACs molecule is partitioned into warhead, linker, and E3 ligand fragments, each encoded by a 3D E(3)-equivariant GNN (EGNN) and aggregated into target-side (warhead ⊕ linker) and ligase-side (E3 ligand ⊕ linker) representations.

  To model ternary complex cooperativity, the protein and fragment embeddings are aligned into parallel “Target+PROTACs” and “PROTACs+Ligase” streams, which interact via a dual-stream bidirectional cross-attention module (Fig. 1A). Finally, the attended outputs are fused (⊕) with global dynamic descriptors from the Linker Conformational Landscape Profiling (LCLP) module (Fig. 1C) and whole-molecule ChemBERTa semantics (Fig. 1D). The combined representation is routed through an MLP head to predict the binary degradation state.


### 2.3 Problem definition
  Each sample in a PROTAC dataset S comprises a POI I, a PROTAC P, and an E3 ligase E, where P is decomposed into a warhead Gw, linker Glinker, and E3 ligand Ge. Each triplet (I,P,E)∈S is assigned a binary label p∈{0,1} according to experimental degradation criteria, such as DC50<1000 nM, where p=1 denotes an active degrader and p=0 otherwise. We learn a model fθ that outputs unnormalized two-class logits:

  which are used to predict the degradation status of unseen POI–PROTAC–E3 combinations.


### 2.4 Representation learning
  DCAP-PROTAC represents the PROTAC-induced degradation system from four complementary perspectives. Specifically, LCLP characterizes the conformational landscape of the linker, PRISM captures multi-resolution sequence patterns of the POI and E3 ligase, EGNN encodes the fragment-level topology and three-dimensional geometry of the PROTAC molecule, and pre-trained molecular and protein representations provide additional global chemical and residue-level semantic priors. These representations are subsequently integrated for dual-stream ternary interaction modeling.


#### 2.4.1 LCLP: Linker Conformational Landscape Profiling module
  The linker plays a critical role in PROTAC-induced ternary complex formation by regulating the distance, orientation, and conformational compatibility between the POI and E3 ligase. However, linkers are often represented as static SMILES strings, 2D graphs, or single conformations, which may overlook their flexible conformational ensembles. To address this limitation, we propose the Linker Conformational Landscape Profiling (LCLP) module, which characterizes the linker’s spatial span, energy distribution, compactness, and torsional flexibility via conformer sampling and statistical aggregation. The computational pipeline of the LCLP module comprises four sequential phases: conformer sampling and pruning, multidimensional property extraction, statistical aggregation, and latent-space projection.

  Initially, during the conformer sampling and pruning phase, given the SMILES string of a linker, LCLP parses the topology using RDKit (Landrum 2013) and adds explicit hydrogen atoms. A raw conformer ensemble C={c1,c2,…,cN} containing N=32 initial conformers by default is then generated using the ETKDGv3 (Wang et al. 2020) algorithm. To guarantee conformational specificity, redundant geometric states are pruned based on pairwise RMSD thresholds, followed by energetic minimization under the MMFF (Halgren 1996) force field for each retained conformer.

  Subsequently, in the multidimensional property extraction phase, LCLP extracts dynamic biophysical constraints from each optimized conformer ci across three dimensions: global spatial span, structural compactness, and local torsional flexibility. Formally, the global spatial span is monitored by the Euclidean distance di between the two terminal anchor atoms, and the structural compactness is evaluated by the radius of gyration Rg,i:

  where xa(i) and xb(i) denote the 3D coordinates of the warhead-side and E3-ligand-side anchor atoms, Na is the atom count, and x¯(i) represents the geometric centroid of the conformer. Symmetrically, the corresponding MMFF potential energy Ei is logged to reflect relative thermodynamic stability. Concurrently, to quantify local torsional flexibility, LCLP maps the dihedral angle distributions of valid rotatable bonds across the ensemble. For the m-th rotatable bond, dihedral angles are discretized into a normalized probability distribution p(m)={p1(m),…,pB(m)} over [−π,π], yielding the average torsional entropy Htorsion:

  where ϵ=1×10−7 is added for numerical stability. A higher Htorsion value indicates a broader distribution of accessible conformational states, directly capturing the linker’s dynamic conformational flexibility.

  To encapsulate these heterogeneous ensemble observations into a fixed-length vector, the pipeline enters the statistical aggregation phase. For the continuous properties (d, E, and Rg), LCLP computes five foundational quantiles (0.05, 0.25, 0.50, 0.75, 0.95), the mean μ, and the standard deviation σ. These ensemble statistics are then concatenated with discrete topological descriptors to form the unified linker descriptor Dlinker∈R25:

  where Q(·)∈R5 denotes the quantile vector, while Nrot, Nconf, and Ntorsion represent the numbers of rotatable bonds, valid retained conformers, and valid torsional angles (Guba et al. 2016), respectively.

  Finally, in the latent space projection phase, the aggregated vector Dlinker is zero-padded to a fixed length of 64 dimensions to maintain consistency across varying samples, providing a macro-conformational constraint complementary to the EGNN graph tokens. This vector is then routed through a lightweight feedforward encoder to map the physical features into a continuous hidden space:

  where W1∈R128×64 and W2∈R128×128 are learnable weight matrices. The resulting linker embedding vlinker∈R128 provides an ensemble-level conformational representation that complements the fragment-level molecular features introduced below. In addition to linker conformational properties, degradation outcomes also depend strongly on the sequence context of the POI and E3 ligase, which is modeled using the PRISM encoder.


#### 2.4.2 PRISM: a multi-resolution protein sequence encoder
  We propose PRISM as a complementary protein-context encoder in DCAP-PROTAC to model POI and E3 sequences at multiple scales through three lightweight parallel tracks: a CNN for local motifs, a BiLSTM for sequential dependencies, and a Transformer for long-range context (Kulmanov and Hoehndorf 2020, Jumper et al. 2021, Elnaggar et al. 2022).

  Given a padded amino-acid sequence S, amino-acid tokens and positional embeddings are first projected into a shared hidden space with padding masks applied. The embedded sequence is then processed by the three parallel branches:

  Their outputs are adaptively fused through a gating layer and refined by multi-head attention to generate the final protein representation:

  The same parameter-shared PRISM encoder is applied to the POI and E3 ligase sequences, producing the task-specific sequence representations HTPRISM and HEPRISM, respectively. These representations are subsequently enhanced with residue-level embeddings extracted from a pre-trained protein language model.


#### 2.4.3 EGNN molecular encoder
  In parallel with protein sequence encoding, the PROTAC molecule is represented at the fragment level to preserve its functional organization. Specifically, each PROTAC is decomposed into three fragments: the warhead, linker, and E3 ligand. Each fragment is represented as a three-dimensional molecular graph and independently encoded by a three-layer E(3)-equivariant graph neural network (EGNN) using 128-dimensional atom embeddings and zero-centered coordinates (Satorras et al. 2021, Igashov et al. 2024).

  The resulting fragment-level token representations are concatenated to construct the complete PROTAC representation:

  where HW, HL, and HE3L denote the EGNN representations of the warhead, linker, and E3-ligand fragments, respectively. Detailed graph definitions, atom features, and coordinate preprocessing are provided in Supplementary Section S2.1, available as supplementary data at Bioinformatics online.


#### 2.4.4 Pre-trained representation enhancement module
  To incorporate foundational biophysical and chemical priors, we leverage pre-trained ChemBERTa and protein language models (PLMs) as offline feature extractors to enhance task-specific encodings with whole-molecule global semantics and residue-level evolutionary constraints.

  On the molecular side, ChemBERTa encodes the complete SMILES string of the entire PROTACs molecule into a semantic vector zsmiles∈R384, which is mapped into the shared 128-dimensional latent space via a feed-forward projection layer:

  This representation provides valuable global chemical context that complements the local tokens derived from fragment-level 3D-EGNNs.

  On the protein side, residue-level evolutionary embeddings Hplm∈RLplm×1280 extracted for both the POI and E3 ligase sequences are first length-aligned to target length L and subsequently refined through an independent PLM Adapter branch:

  Finally, the pre-trained residue semantics are fused with their corresponding PRISM representations through additive residual connections:

  The resulting HT and HE serve as the final POI and E3-ligase representations used in the downstream interaction module. To improve computational efficiency, all ChemBERTa and PLM embeddings are pre-computed offline and dynamically indexed for each training batch.


### 2.5 Dual-stream interaction and prediction module
  After representation learning, the model obtains the contextualized POI representation HT, the contextualized E3-ligase representation HE, the fragment-level PROTAC representation HP, the linker conformational embedding vlinker, and the whole-molecule semantic representation vsmiles. These representations are integrated to model the cooperative interactions involved in POI–PROTAC–E3 ternary complex formation. The fragment-level PROTACs representation HP is integrated with the target protein HT and E3 ligase HE via sequence concatenation, forming two parallel and symmetrical interaction streams:

  A bidirectional multi-head cross-attention (MHA) mechanism is subsequently deployed to capture the reciprocal conditional dependencies and geometric compatibility between the two distinct microenvironments by treating each other as interacting key-value spaces:

  Following cross-attentive token enrichment, the sequential feature matrices are compressed into stream-level summary vectors hT and hE via temporal mean pooling. To extract fine-grained relational correlation profiles, the global collaborative representation hinter is constructed by concatenating the algebraic average, the Hadamard product (⊙), and the absolute difference of the paired streams:

  Finally, hinter is concatenated with the linker conformational embedding vlinker and the whole-molecule ChemBERTa semantic prior vsmiles to assemble the comprehensive joint vector hfinal∈R5d:

  This joint vector is routed through a multi-layer perceptron classification head to produce the dual-channel prediction logits y^∈R2 for binary degradation-state prediction. The trainable prediction modules were optimized using the standard cross-entropy loss. To reduce overfitting under the limited sample size, Dropout, LayerNorm, and residual connections were applied throughout the EGNN, PRISM, LCLP projection, and prediction modules. In addition, ChemBERTa and PLM embeddings were pre-computed offline and used as fixed semantic priors, reducing the number of parameters learned directly from the task-specific PROTACs dataset.


## 3 Results

### 3.1 Performance comparison with benchmark models
  To evaluate DCAP-PROTAC, we compared it against representative traditional machine-learning and deep-learning baselines under a unified and reproducible protocol. Each benchmark (ET-PROTACs and PROTAC-STAN) was split into training, validation, and test subsets in an 8:1:1 ratio. To reduce the influence of any single data split, the whole pipeline (data partitioning, weight initialization, and batch order) was repeated with four random seeds, giving four independent partitions per benchmark. Within each repetition, all models shared the same partition and preprocessing pipeline, so that performance differences between models are unlikely to be attributable to data splitting. Early stopping and model selection were performed exclusively on the validation subset of the corresponding repetition, and each test partition was used only once for the final evaluation, so no test information influenced training or hyperparameter tuning, preventing test-set leakage. All baseline models were retrained from scratch under this protocol, using identical data partitioning, preprocessing, and evaluation procedures, so that all methods were assessed under a consistent setting. Considering the imbalanced active/inactive distributions, we report all six metrics, namely AUROC, ACC, Precision, Recall, AUPR, and F1, for every model on both benchmarks in the main text, as summarized in Table 1. All results are reported as the mean over the four repetitions on each dataset. The main results are further summarized in Fig. 2.

  Across both benchmark datasets, DCAP-PROTAC achieved the best performance on all six metrics on PROTAC-STAN and on five of the six metrics on ET-PROTACs, with only Recall on ET-PROTACs lower than the strongest baseline. On ET-PROTACs, it obtained an AUROC of 0.9094, an ACC of 0.8795, a Precision of 0.8967, a Recall of 0.9346, an AUPR of 0.9507, and an F1 score of 0.9147, with the Recall of DeepPROTACs (0.9542) and ET-PROTACs (0.9517) being higher. On PROTAC-STAN, the corresponding six values were 0.8792, 0.8071, 0.7831, 0.7696, 0.8128, and 0.7730, respectively, all of which were the best among the compared methods. Relative to the strongest baseline for each metric within each dataset, DCAP-PROTAC improved AUROC by 0.0331 and 0.0184, ACC by 0.0636 and 0.0158, Precision by 0.0218 and 0.0090, AUPR by 0.0169 and 0.0195, and F1 by 0.0364 and 0.0276 on ET-PROTACs and PROTAC-STAN, respectively, while its Recall on PROTAC-STAN improved by 0.0068. In the average normalized score across the six metrics, DCAP-PROTAC ranked first with a score of 0.995 (Fig. 2), further supporting its overall advantage over the baseline models.


#### 3.1.1 Performance analysis against baselines
  Compared with fingerprint-based machine-learning models and recent deep-learning PROTAC predictors, DCAP-PROTAC achieved the best performance on all six metrics on PROTAC-STAN and on five of the six metrics on ET-PROTACs (Recall excluded), as reported in Table 1. Traditional baselines rely on static handcrafted descriptors, which cannot explicitly represent PROTAC modularity, POI/E3 sequence context, or ternary interaction effects. Existing deep-learning models improve interaction modeling over these baselines but still largely rely on static molecular representations and single conformations. In contrast, DCAP-PROTAC incorporates LCLP-derived linker conformational landscape statistics alongside complementary protein and molecular context, which jointly capture the flexible linker ensembles and multi-scale protein semantics that govern degradative competence. These results support LCLP as a complementary source of conformational information, which is further examined in the ablation and case studies.


### 3.2 Ablation studies
  To evaluate the individual contributions of key components in DCAP-PROTAC, we conducted ablation experiments on both the ET-PROTACs and PROTAC-STAN benchmarks by systematically removing specific modules under identical training and evaluation settings. The ablation variants cover feature-level modules (ChemBERTa, PLM Adapter, LCLP) and the internal sequence-encoding branches of PRISM (CNN, BiLSTM, Transformer):

  The complete six-metric quantitative experimental results and module contributions are presented in Table 2 and Fig. 3, respectively.

  The results indicate that the full DCAP-PROTAC model achieves the best performance on all six metrics on ET-PROTACs and on four of the six metrics on PROTAC-STAN (AUROC, ACC, AUPR, and F1). As explicitly quantified by the per-metric gain panels (Fig. 3A–F), each component plays a distinct role. On ET-PROTACs, the macroscopic chemical semantic prior provided by ChemBERTa contributes the most, as its removal causes the largest drops among the single-module ablations in ACC (0.059), AUROC (0.040), and F1 (0.039). On PROTAC-STAN, the dynamic conformational profiling module (LCLP) provides the largest gains, improving AUPR and AUROC by 0.046 and 0.040, respectively. ChemBERTa, the multi-resolution protein encoder (PRISM), and the PLM adapter also yield consistent positive gains on both datasets. For example, their F1 gains on ET-PROTACs and PROTAC-STAN are 0.039 and 0.015 (ChemBERTa), 0.020 and 0.005 (PRISM), and 0.024 and 0.006 (PLM), respectively. Among the three individual PRISM branch ablations (Table 2), removing the Transformer branch leads to the largest AUPR decrease on ET-PROTACs, whereas the CNN branch is most influential on PROTAC-STAN in AUROC and AUPR, indicating that different sequence scales contribute complementary, dataset-dependent information for feature alignment. These findings confirm that the heterogeneous components in the framework provide complementary information for PROTACs degradation prediction.


### 3.3 Analysis of LCLP descriptor distributions and feature-space effects
  To further examine the role of LCLP, we first compared representative linker conformational descriptors between active and inactive PROTACs on both benchmarks. As shown in Fig. 4, individual descriptors, including end-to-end distance, conformational variability, torsional entropy, rotatable bonds, and radius of gyration, show partially overlapping distributions between the two classes. This result is consistent with the mechanistic nature of PROTACs degradation, where activity is not determined by a single linker property alone, but by the joint compatibility among linker conformation, warhead binding, E3 recruitment, and protein context. We therefore interpret LCLP descriptors as ensemble-level structural priors rather than standalone classification rules. To inspect their effect after multimodal integration, we visualized the classifier feature space before and after introducing LCLP on both benchmarks. As shown in Fig. 5, LCLP reshapes the learned feature organization and changes the local neighborhood relationships among active and inactive samples. This observation supports the ablation results, suggesting that linker conformational descriptors provide additional structural context when integrated with fragment-level EGNN features, PRISM protein representations, and pretrained molecular/protein semantic features.


### 3.4 Case study: LCLP captures linker-dependent loss of PROTACs degradation activity
  PROTACs degradation activity is highly sensitive to the linker. Even when the target and E3 ligands remain identical, minor linker modifications can completely abolish degradation efficacy. To evaluate whether DCAP-PROTAC can accurately capture such conformation-dependent activity loss, we conducted a case study using three sets of Matched Molecular Pairs (MMPs).

  Experimental Setup and Molecular Pairs (Fig. 6). We selected MMPs from three representative target systems: KRAS G12C (Bond et al. 2020), HDAC1 (Smalley et al. 2022), and AR (Xiang et al. 2021). Within each pair, the active and inactive chimeras share the same warhead and E3 ligand; the linker is the only variable. 2D and 3D conformer analyses reveal that the inactive analogs generally feature longer linkers or linkers with more rotatable bonds. These structural variations are associated with a severe loss of experimental activity (e.g. in the C1 system, the DC50 of the inactive analog increases to >10 000 nM).

  Overcoming the False-Positive Trap (Fig. 7). Predicting such MMPs is a major challenge for conventional deep learning models. Deceived by the identical ligand features, models lacking dynamic linker representations suffer from severe “false-positive” predictions. As shown in Fig. 7, after removing the LCLP module, the ablated model erroneously predicts high degradation probabilities (Pactive>0.80) for all three inactive analogs. However, the integration of the LCLP module successfully identifies unfavorable linker conformations and substantially lowers the scores of the inactive analogs, thereby correcting the C1, C2, and C3 systems.

  Maintaining Discriminative Power for Active Molecules (Fig. 8). Importantly, LCLP does not apply a generic, indiscriminate score penalty across all samples. Figure 8 confirms that the full DCAP-PROTAC model retains high-confidence predictions for the true active molecules. Consequently, the prediction separation margins between active and inactive pairs are substantially widened to 0.987, 0.995, and 0.823 for C1, C2, and C3, respectively. These results suggest that LCLP acts as a spatial conformational discriminator.

  Correlation with Experimental Assays (Fig. 9). To further validate the biological plausibility of the model, we mapped the LCLP “rescue margin” (the score reduction for inactive molecules) against the actual experimental activity gap ( log 10(DC50,inactive/DC50,active)). As shown in Figure 9, the rescue margin varies across matched pairs and shows no simple monotonic relationship with the DC50 ratio in this small set. Instead, the comparison suggests that LCLP provides pair-specific conformational information that can help correct linker-induced false-positive predictions, including the C3 system. This observation supports the role of LCLP as a conformationally relevant auxiliary signal, while also indicating that degradation outcomes depend on multiple factors beyond DC50 changes alone.


## 4 Discussion and conclusion
  In this study, we developed DCAP-PROTAC, a multimodal framework centered on LCLP-based linker conformational landscape modeling to predict PROTAC-induced degradation. Unlike previous predictors that mainly rely on static linker representations, DCAP-PROTAC explicitly models linker conformational variability through ensemble-level statistics. PRISM, ChemBERTa, and fragment-level EGNN encodings provide complementary protein and molecular context for interpreting these linker-dependent effects. DCAP-PROTAC outperforms current baselines, ranking first on all six metrics on PROTAC-STAN and on five of the six metrics on ET-PROTACs; in particular, it achieves an AUROC of 0.9094, an AUPR of 0.9507, and an F1 score of 0.9147 on ET-PROTACs, and 0.8792, 0.8128, and 0.7730 on PROTAC-STAN, respectively. Ablation and case studies support that explicit dynamic linker conformational ensembles and multi-scale protein contexts effectively suppress false-positive predictions for structurally similar but inactive analogs. Nevertheless, the available experimentally labeled PROTACs degradation data remain limited, and larger external datasets will be required to evaluate further the generalization ability of DCAP-PROTAC across broader targets, E3 ligases, and linker chemotypes. Future work will explore incorporating 3D protein pockets and extending the framework to molecular glues.


## Supplementary Material

## Author contributions
  Ziheng Liu (Data curation [equal], Formal analysis [equal], Investigation [equal], Methodology [equal], Validation [equal], Visualization [equal], Writing—original draft [equal]), Fanbo Ju (Resources [equal], Visualization [equal]), Guang Hu (Conceptualization [equal], Funding acquisition [equal], Methodology [equal], Writing—original draft [equal]), and Fei Zhu (Conceptualization [equal], Funding acquisition [equal], Methodology [equal], Writing—review & editing [equal])


## Supplementary material
  Supplementary material is available at Bioinformatics online.


## Conflict of interests
  None declared.


## Funding
  This work was supported by National Natural Science Foundation of China [62576233] and Basic Research Program of Jiangsu [No. BK20255001].


## Data availability
  The source code and datasets are available at https://codeocean.com/capsule/6887573/tree and https://github.com/tony-soochow/DCAP-PROTAC.