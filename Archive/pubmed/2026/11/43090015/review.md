## Review setup

- **Input scope** Full manuscript text (editorial for a Special Issue of *Biomolecules*), including references to five original research articles, but no figures, tables, or supplementary materials were provided.
- **Assessment boundary** The manuscript is an editorial introduction to a Special Issue, summarizing the historical evolution of computational intelligence in protein science and previewing five contributed research articles. The assessment is limited to the provided text; the five original articles themselves were not supplied.
- **Shared manuscript claim summary** The editorial claims that computational intelligence has driven a paradigm shift in protein structure and function prediction through four eras, culminating in protein language models (PLMs) that achieve near-experimental accuracy, and that the five included research articles represent the latest advances in specific subfields.
- **Visible evidence base** The text includes a four-era historical narrative, descriptions of representative tools and models (e.g., BLAST, AlphaFold2, ESMFold, PROTGOAT), a summary of five contributed articles, and references to 38 cited works. No figures, tables, or experimental data are visible in the provided material.
- **Missing materials affecting confidence** Figures 1A–D and Table 1 are referenced but not provided. The five original research articles are summarized but not available for verification. The absence of these materials limits the ability to assess the accuracy of the historical claims, the completeness of the model summaries, and the fidelity of the article descriptions.

## Reviewer

- **Overall assessment** This editorial provides a concise and readable historical overview of computational intelligence in protein science, with a clear four-era framework that will be accessible to a broad audience. The summaries of the five contributed articles are informative and highlight their key contributions. However, the manuscript has several weaknesses: the historical narrative contains oversimplifications and potential inaccuracies, the distinction between "structure-oriented" and "function-oriented" PLMs is not rigorously defined, and the claim that structure prediction is "largely solved" is presented without nuance. The editorial would benefit from more precise language, explicit criteria for era boundaries, and a clearer articulation of the relationship between the historical narrative and the five articles. The absence of figures and table in the provided material prevents full evaluation of their content.
- **Who would be interested in the results, and why** Researchers in computational biology, structural biology, and bioinformatics would find this editorial useful as a brief orientation to the field's evolution and current trends. Practitioners interested in protein language models, protein–protein interaction prediction, enzyme engineering, and antibody–antigen interaction would be drawn to the summaries of the five articles. The editorial may also serve as an accessible introduction for students or scientists entering the field, given its clear historical framing.
- **Major strengths** The four-era framework provides a clear and memorable structure for understanding the field's development. The editorial successfully situates recent PLM-based approaches within a longer historical context, which helps readers appreciate the significance of current advances. The summaries of the five contributed articles are concise and highlight practical outcomes, such as the Mu5 variant's improved thermostability and the AUKAT framework's performance under data scarcity. The writing is generally clear and accessible for nonspecialists.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Scientific accuracy
  - **Claim pointer** The editorial states that "The core problem of structure prediction, namely the lack of experimentally determined structures, is now regarded as largely solved."
  - **Evidence pointer** Main text, fourth era section; location not provided
  - **Concern** This claim is presented as a settled fact without qualification. While AlphaFold2 and related methods have achieved remarkable accuracy on many targets, the statement "largely solved" is contested in the field. Challenges remain for membrane proteins, conformational ensembles, intrinsically disordered regions, and complexes with post-translational modifications. The editorial does not acknowledge these limitations or cite evidence for the "largely solved" assertion.
  - **Why it matters** The claim is central to the editorial's narrative that the field has moved from structure to function as the "new frontier." If overstated, it misleads readers about the current state of the art and could influence research priorities. A more nuanced statement would strengthen the editorial's credibility.
  - **Resolution test** Revise the claim to acknowledge remaining challenges, e.g., "largely solved for many globular proteins with sufficient evolutionary information, though challenges remain for certain classes." Alternatively, provide specific citations that support the "largely solved" characterization.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Internal consistency
  - **Claim pointer** The editorial describes four eras, with the fourth era (2021–Present) characterized as the "protein language model (PLM) era." It then states that "structure-oriented PLMs such as AlphaFold2/3, RoseTTAFold, ESMFold, and OpenFold3 have advanced protein structure prediction."
  - **Evidence pointer** Main text, fourth era section; location not provided
  - **Concern** AlphaFold2 and RoseTTAFold are not typically classified as protein language models in the literature. They are structure prediction models that use multiple sequence alignments and Transformer-based architectures, but they do not primarily rely on language model pretraining on protein sequences. ESMFold is a language model-based approach, but grouping AlphaFold2 under the "PLM" umbrella is a category error that may confuse readers familiar with the field.
  - **Why it matters** The editorial's central organizing principle for the fourth era is the "PLM era." If the representative models do not fit this category, the framework loses coherence. This misclassification could mislead nonspecialist readers about what defines the current era.
  - **Resolution test** Either redefine the fourth era more broadly (e.g., "deep learning era" or "end-to-end modeling era") or reclassify the models, distinguishing between PLMs (e.g., ESMFold, ProtT5) and structure prediction models (e.g., AlphaFold2, RoseTTAFold).
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** No
  - **Axis** Completeness of evidence
  - **Claim pointer** The editorial states that "We summarize representative structure-oriented and function-oriented PLMs developed over the past five years and highlight their key characteristics in Table 1."
  - **Evidence pointer** Table 1 is referenced but not provided in the submitted material
  - **Concern** Table 1 is central to the editorial's claim of summarizing the current PLM landscape, but it is not available for review. Without it, the reader cannot verify the selection criteria, the completeness of the list, or the accuracy of the "key characteristics" described.
  - **Why it matters** The table is a primary evidence source for the editorial's characterization of the field. Its absence prevents assessment of whether the summary is representative or biased.
  - **Resolution test** Provide Table 1 for review, including the list of models, their key features, and the criteria for inclusion.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity
  - **Affected element** Historical narrative, first era
  - **Evidence pointer** Main text, first era section; location not provided
  - **Issue** The statement "the assumption that similar sequences imply similar functions" is presented as the basis of the first era, but the editorial does not acknowledge that this assumption remains a useful heuristic today, albeit with known exceptions. The phrasing implies a superseded idea.
  - **Required correction** Add a brief qualifier, e.g., "an assumption that, while still useful, was insufficient for remote homologs."
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Precision
  - **Affected element** Description of AlphaFold2
  - **Evidence pointer** Main text, fourth era section; location not provided
  - **Issue** The editorial states AlphaFold2 "achieves near-experimental accuracy on many benchmark targets." The phrase "near-experimental" is vague and could be misinterpreted. It would be clearer to specify the context, such as CASP14 or specific benchmark datasets.
  - **Required correction** Specify the benchmark context, e.g., "achieves accuracy approaching experimental resolution on many CASP14 targets."
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Consistency
  - **Affected element** Terminology for the fourth era
  - **Evidence pointer** Main text, fourth era section; location not provided
  - **Issue** The editorial uses "protein language model (PLM) era" as the label for the fourth era, but later refers to "structure-oriented PLMs" and "function-oriented PLMs." This dual use of "PLM" for both the era and a subset of models within it is potentially confusing.
  - **Required correction** Consider using a broader era label, such as "foundation model era," and reserve "PLM" for models that are explicitly language model-based.
  - **Concern ID** R1-m4
  - **Severity** Minor
  - **Axis** Completeness
  - **Affected element** Summary of the Special Issue articles
  - **Evidence pointer** Main text, Special Issue summary section; location not provided
  - **Issue** The editorial lists five articles but does not provide a unifying theme or explain how they collectively advance the field beyond the individual contributions. A brief synthesis would strengthen the editorial's purpose.
  - **Required correction** Add one or two sentences connecting the five articles to the broader trends described in the historical narrative.
  - **Concern ID** R1-m5
  - **Severity** Minor
  - **Axis** Readability
  - **Affected element** Reference to "funnel" fold in OsNHX1
  - **Evidence pointer** Main text, OsNHX1 summary; location not provided
  - **Issue** The term "funnel" fold is used without definition or context. Nonspecialist readers may not understand what this means structurally.
  - **Required correction** Briefly explain the term, e.g., "a funnel-shaped architecture with a wide extracellular opening narrowing toward the cytoplasmic side."
- **Technical failings that need to be addressed before the case is established** The primary technical failing is the misclassification of AlphaFold2 and RoseTTAFold as protein language models, which undermines the coherence of the fourth-era framework. Additionally, the unqualified claim that structure prediction is "largely solved" requires revision to reflect current limitations. The absence of Table 1 and Figures 1A–D in the provided material prevents full verification of the editorial's descriptive claims.
- **Assessment against Nature-style criteria**  
  *Originality*: The four-era framework is a reasonable organizational device but is not novel; similar historical narratives exist in the literature. The editorial does not introduce new concepts or data.  
  *Scientific importance*: The editorial addresses a topic of significant current interest, but its importance derives from the field itself rather than from the editorial's contribution. The summaries of the five articles are useful but do not constitute new scientific findings.  
  *Interdisciplinary readership*: The editorial is written in an accessible style and could appeal to researchers across computational biology, biochemistry, and structural biology. However, the misclassification of models and the unqualified "largely solved" claim may mislead readers outside the immediate field.  
  *Technical soundness*: The historical narrative contains simplifications that, while common in editorials, should be more carefully qualified. The categorization of models as "PLMs" is technically imprecise.  
  *Readability for nonspecialists*: The writing is generally clear and well-structured. The four-era framework aids comprehension. However, some terms (e.g., "funnel" fold) and the PLM categorization could confuse nonspecialists.

## Risk / unsupported claims
- The claim that structure prediction is "largely solved" is unsupported by evidence provided in the manuscript and is contested in the field.
- The classification of AlphaFold2 and RoseTuttaFold as "protein language models" is not supported by the standard usage of the term in the literature.
- The assertion that the five contributed articles "represent the latest development" in their respective areas is unverifiable without access to the original articles.
- The claim that "function prediction has therefore become the new frontier" is presented as a logical consequence of the "largely solved" claim, and is therefore weakened by the lack of support for that premise.
- The completeness and representativeness of Table 1 cannot be assessed because the table was not provided.