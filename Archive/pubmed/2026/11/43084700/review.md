## Review setup
- **Input scope** Full manuscript text, including abstract, introduction, results, discussion, methods, and supporting information references.
- **Assessment boundary** Scientific content, methodological soundness, internal consistency, and validity of claims as presented in the provided text. No external data or code were accessed.
- **Shared manuscript claim summary** The authors introduce Contact-Network Responsiveness (CNR), a structure-derived framework that converts protein coordinates into response descriptors based on hydrophobic non-local contact networks. They apply CNR to 22,167 human AlphaFold models, define a topology correction ratio (Rtopo), and report associations with intrinsic disorder annotations from DisProt and UniProt/MobiDB-lite.
- **Visible evidence base** Text descriptions of methods and results, including reported statistics (e.g., Spearman correlations, medians), figure and table references, and descriptions of sensitivity analyses. No actual figures, tables, or supplementary data files were provided.
- **Missing materials affecting confidence** Figures 1-7, all supplementary tables (S1-S5), S1 Data, S1 Text, and the archived code are referenced but not available for inspection. This limits verification of all quantitative results, the nature of the distributions shown, and the robustness analyses.

## Reviewer
- **Overall assessment** The manuscript presents a conceptually interesting framework for converting static protein structures into response-oriented descriptors. The separation of a density-controlled baseline from a topology-dependent correction is a reasonable and potentially useful idea. However, the current evidence base is largely descriptive and correlational. The central claims about the framework's utility and biological relevance rest on associations with disorder annotations that are modest in magnitude and subject to confounding by the filtering steps inherent in the analysis. The manuscript would benefit from a clearer articulation of what specific, testable predictions CNR makes that other simpler descriptors do not.
- **Who would be interested in the results, and why** Researchers in computational structural biology, proteomics, and protein biophysics might find the CNR framework of interest as a scalable annotation tool. Those studying intrinsic disorder, protein stability, or the effects of mutations on contact networks could potentially use the atlas as a resource. The framework's structure-source agnosticism may appeal to those working with predicted structures at scale.
- **Major strengths**
  - The conceptual separation of density and topology effects on contact-network responsiveness is clear and provides a useful lens for analysis.
  - The framework is designed to be scalable and applicable to various structure sources, which is practically valuable.
  - The authors are appropriately cautious in several places, explicitly stating that CNR is not a disorder predictor and that the density-baseline is not a complete folding theory.
  - The inclusion of targeted robustness checks and a small experimental structure panel demonstrates an awareness of potential methodological pitfalls.
- **Major Concerns**
  - **R1-M1**: The biological validation is correlational and potentially confounded by the structural coverage filtering. The reported associations with disorder are modest, and the analysis shows they weaken substantially when restricting to high-retention models. This does not strongly establish that CNR captures a unique biological axis beyond what simpler measures (e.g., contact density alone) might capture.
  - **R1-M2**: The manuscript does not clearly demonstrate the added predictive or descriptive value of the topology correction (Rtopo) over the density baseline (ρHNC) for the biological annotations tested. The claim that CNR captures a "contact-network organization axis" requires evidence that Rtopo provides information independent of density.
  - **R1-M3**: The interpretation of the four representative protein cases is largely qualitative and descriptive. Without a quantitative framework for what constitutes a "significant" deviation or a benchmark against simpler models, these examples serve as illustrations rather than validations.
  - **R1-M4**: The manuscript's central claim of being a "responsiveness atlas" implies a dynamic or perturbation-based property, but the descriptors are derived from static coordinates. The link between the model's response to a generic coupling strength (λ) and any specific physical or biological perturbation is not established.
- **Minor Comments**
  - The abstract mentions "density-controlled and topology-corrected response descriptors" but the specific definitions of all descriptors are only fully introduced in the methods, making the abstract slightly hard to follow.
  - The term "responsiveness" is used throughout, but its precise operational meaning in terms of the model's mathematics could be stated more explicitly early on.
  - The choice of q=3 in the Bethe model is stated as a coarse-graining convention, but the sensitivity of the results to this choice is not discussed.
  - The description of the "historical" vs. "corrected" Rtopo values is somewhat confusing. Clarifying the timeline and reason for the correction would improve readability.
  - The statement that "the corrected frequencies are no longer exact 10/80/10 proportions" is presented without context on how much they deviate, which would be informative.
- **Technical failings that need to be addressed before the case is established**
  - R1-M1, R1-M2, R1-M4 (as detailed above). The core issue is that the unique contribution of the topology correction is not rigorously demonstrated against simpler baselines.
- **Assessment against Nature-style criteria**
  - **Originality**: The specific combination of a Bethe mean-field baseline with a graph-based correction for analyzing contact networks is somewhat novel, though it builds on established concepts in statistical physics and network analysis.
  - **Scientific importance**: The potential importance lies in providing a scalable structural annotation. However, the current evidence does not yet demonstrate that CNR offers insights that are not obtainable from simpler, existing descriptors. The importance is therefore potential, not yet established.
  - **Interdisciplinary readership**: The topic sits at the interface of structural biology, network science, and statistical physics. The writing is generally accessible, but the significance for a broad biology audience is not yet compelling given the modest external associations.
  - **Technical soundness**: The mathematical framework appears internally consistent, and the authors have performed useful robustness checks. However, the lack of access to the actual data and code prevents full verification. The main technical weakness is the lack of a strong benchmark against simpler models.
  - **Readability for nonspecialists**: The abstract and introduction are reasonably clear. The results section, however, is dense with notation and model-specific terms (e.g., λfGraph, mmaxGraph) that may be challenging for a reader not deeply familiar with such models. A more intuitive explanation of what the descriptors mean physically would help.
- **Recommendation posture** Currently not established from the provided evidence. The framework is interesting, but the manuscript needs to demonstrate the unique value of the topology correction more rigorously, ideally by benchmarking against simpler descriptors (e.g., ρHNC alone, contact order, or local density) in predicting the external annotations or in separating known structural classes.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Validity of biological interpretation
- **Claim pointer** The claim that "CNR descriptors were associated with curated DisProt disorder annotations and broad-coverage UniProt/MobiDB-lite disorder fractions, supporting the interpretation that CNR captures a structural organization axis related to non-local contact availability and responsiveness."
- **Evidence pointer** Results section "CNR captures a contact-network organization axis associated with intrinsic disorder"; Figures 5 and 6; S1 Table.
- **Concern** The reported associations are modest (e.g., ρ = -0.288 for density vs. disorder fraction). More critically, the analysis shows that these associations weaken dramatically when restricting to models with high structural coverage (ρ = -0.094 for density, and near zero for graph threshold). This suggests that the observed correlations may be largely driven by the inclusion of low-coverage, likely disordered, regions that are filtered out. The claim that CNR captures a meaningful biological axis is therefore not robust to the primary confounding factor of structural coverage.
- **Why it matters** The biological relevance is a central pillar of the manuscript's significance. If the associations with disorder are primarily an artifact of the filtering process, the framework's utility as a biological annotation tool is severely undermined.
- **Resolution test** Provide a clear analysis showing the association between CNR descriptors and disorder annotations is maintained, even if attenuated, when controlling for structural coverage (e.g., within strata of retained fraction). Alternatively, demonstrate that Rtopo or other CNR descriptors predict disorder status in a multivariate model that includes ρHNC and retained fraction, showing incremental value.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Added value of the topology correction
- **Claim pointer** The claim that the graph-aware layer defines a "topology correction beyond the density baseline" and that Rtopo provides a useful classification into topology-facilitated, density-dominated, and topology-suppressed regimes.
- **Evidence pointer** Results section "Graph-aware response defines a topology correction beyond the density baseline"; Figures 3 and 4.
- **Concern** The manuscript does not demonstrate that Rtopo provides information that is independent of, or adds value to, the density baseline ρHNC. The correlation between Rtopo and ρHNC is reported as 0.6813, indicating substantial redundancy. The biological associations shown are primarily with ρHNC and the other graph descriptors, but it is not shown that Rtopo itself correlates with disorder annotations after controlling for ρHNC. The classification into regimes may be a re-statement of density effects.
- **Why it matters** The central conceptual advance is the separation of density and topology. If the topology correction is largely a proxy for density, the framework's novelty is diminished.
- **Resolution test** Perform a formal analysis to show that Rtopo (or the graph-based descriptors) has significant predictive or descriptive power for the external disorder annotations, independent of ρHNC. This could be done via partial correlations, multiple regression, or by showing that the classification into topology regimes has distinct biological correlates within strata of similar density.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Strength of validation
- **Claim pointer** The use of four representative protein cases to "illustrate distinct CNR regimes" and the use of a seven-structure experimental panel to demonstrate "coordinate-source applicability and interpretable differences."
- **Evidence pointer** Results section "Representative protein cases illustrate distinct CNR regimes" and "Targeted robustness checks and experimental structures"; Figure 7; S2 and S5 Tables.
- **Concern** The case studies are purely illustrative and qualitative. They do not provide a quantitative test of the framework's predictions. The experimental panel is very small (n=7) and the interpretation is limited to noting that differences exist. This is insufficient to validate the framework's utility on experimental data or to show that it captures meaningful biophysical differences.
- **Why it matters** A framework like CNR needs to be tested against known cases or quantitative predictions to be convincing. The current evidence is too anecdotal to establish confidence in its general applicability.
- **Resolution test** Expand the experimental structure analysis to a larger, more diverse set of proteins with known biophysical properties (e.g., stability, folding rates, or mutational sensitivity). Show that CNR descriptors correlate with these properties in a meaningful way, or that the framework can classify proteins into known functional or structural categories with reasonable accuracy.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Conceptual link to "responsiveness"
- **Claim pointer** The title and framing of the manuscript as a "responsiveness atlas" and the description of CNR as converting coordinates into "response descriptors" when "effective stabilizing interactions are strengthened or weakened."
- **Evidence pointer** Abstract; Introduction; Methods section "Bethe baseline" and "Graph-aware model".
- **Concern** The framework models a generic response to a mean-field coupling parameter (λ). The manuscript does not establish a clear link between this abstract parameter and any specific physical or biological perturbation (e.g., temperature, denaturant, mutation, ligand binding). The term "responsiveness" implies a prediction about how a protein would respond to a real perturbation, but this is not tested or demonstrated.
- **Why it matters** The conceptual framing is a key part of the manuscript's appeal. Without a demonstrated link to a real perturbation, the framework remains a descriptive analysis of static structures, and the "responsiveness" claim is an overstatement.
- **Resolution test** Provide a concrete example or analysis connecting the model's response (e.g., the shape of the response curve or the value of Rtopo) to a known response to a specific perturbation. For example, show that proteins with high Rtopo are more or less sensitive to mutations in hydrophobic core residues, or that the model's predicted response correlates with experimental stability changes upon mutation.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of presentation
- **Affected element** Abstract
- **Evidence pointer** Abstract
- **Issue** The abstract introduces "density-controlled and topology-corrected response descriptors" without defining them, which may be opaque to a general reader.
- **Required correction** Briefly define the main descriptor types (e.g., density, threshold, topology correction) in plain language within the abstract.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Methodological transparency
- **Affected element** Methods section "Bethe baseline"
- **Evidence pointer** Methods section "Bethe baseline"
- **Issue** The choice of q=3 in the Bethe model is stated as a "coarse-graining convention," but the sensitivity of the results to this choice is not explored.
- **Required correction** Add a brief sensitivity analysis showing that the main conclusions are robust to reasonable variations in q (e.g., q=2 or q=4).

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Interpretability of results
- **Affected element** Results section "Atlas-level organization of topology correction in CNR space"
- **Evidence pointer** Results section "Atlas-level organization of topology correction in CNR space"; Figure 4
- **Issue** The statement that "the corrected frequencies are no longer exact 10/80/10 proportions" is vague. It is unclear how much the proportions changed.
- **Required correction** Report the actual percentages of models in each class after the correction.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Clarity of terminology
- **Affected element** Results section "Representative protein cases illustrate distinct CNR regimes"
- **Evidence pointer** Results section "Representative protein cases illustrate distinct CNR regimes"
- **Issue** The term "low-activation" is used to describe the trichohyalin case, but it is not immediately clear what "activation" refers to in this context.
- **Required correction** Briefly restate the definition of "activation" (e.g., maximum graph occupancy) when it is first used in the results.

## Risk / unsupported claims
- The claim that CNR captures a "structural organization axis related to non-local contact availability and responsiveness" is not fully supported, as the associations with disorder are modest and confounded by structural coverage.
- The claim that the topology correction provides information "beyond the density baseline" is not demonstrated, given the high correlation between Rtopo and ρHNC and the lack of a formal test of incremental value.
- The claim that the framework is a "responsiveness atlas" is an overstatement, as the link between the model's abstract response parameter and real physical or biological perturbations is not established.
- The generalizability of the framework to experimental structures is not established, given the very small validation panel (n=7).
- The specific numerical values of the descriptors and the exact proportions of the topology classes cannot be verified from the provided text alone.