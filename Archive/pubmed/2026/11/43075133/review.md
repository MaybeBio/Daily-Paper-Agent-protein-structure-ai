## Review setup
- **Input scope** Full manuscript text (abstract, introduction, main sections, conclusions, author contributions, conflict of interest, generative AI statement, publisher's note)
- **Assessment boundary** Scientific content, technical soundness, clarity of claims, and alignment with stated scope as a mini-review in Frontiers in Plant Science
- **Shared manuscript claim summary** The manuscript reviews AI-driven strategies for Cas12 protein design and genome editing optimization, with a focus on applications in plants. It summarizes recent progress in target design, editing efficiency prediction, off-target risk assessment, variant discovery, and plant-specific validation, and discusses challenges and future directions.
- **Visible evidence base** Full text of the manuscript, including abstract, introduction, four main sections, conclusions, and author contributions. No figures, tables, or supplementary materials were provided.
- **Missing materials affecting confidence** Figures (including Figure 1 referenced in the Introduction), Table 1 (referenced throughout), and any supplementary data or references list. The absence of these materials limits verification of specific claims and comparisons.

## Reviewer
- **Overall assessment** This manuscript provides a broad and generally accurate overview of AI applications in Cas12 research, with a particular emphasis on plant genome editing. The authors correctly identify key challenges in transferring non-plant-trained models to plant systems, and the discussion of plant-specific constraints is thoughtful. However, the review lacks critical depth in several areas: the description of specific models is often superficial, quantitative comparisons are presented without sufficient methodological context, and the plant-specific section, while relevant, relies on a limited number of examples. The manuscript would benefit from a more critical evaluation of the limitations of the cited studies and a clearer articulation of what is uniquely known for Cas12 versus general CRISPR-Cas systems. The absence of figures and tables in the provided material makes it difficult to assess the completeness of the synthesis.
- **Who would be interested in the results, and why** Researchers in plant genome editing, computational biology, and CRISPR tool development would find this review useful as a concise entry point to the literature. Plant biotechnologists seeking an overview of AI-assisted Cas12 optimization may benefit from the summary of recent models and the discussion of plant-specific challenges. The manuscript may also be of interest to computational scientists looking for application areas in protein design and guide RNA prediction.
- **Major strengths** The manuscript is clearly written and well-organized, with a logical progression from general Cas12 properties to AI applications and plant-specific considerations. The authors make an explicit and useful distinction between structure-guided and sequence-level AI design strategies. The discussion of plant-specific constraints, including temperature, chromatin accessibility, and delivery methods, is a valuable contribution that is often missing in reviews focused on mammalian systems. The call for plant-specific datasets and iterative computational-experimental workflows is timely and appropriate.
- **Major Concerns** The review is largely descriptive rather than critical. Many cited models are mentioned with brief performance summaries, but the authors do not critically assess methodological weaknesses, reproducibility, or generalizability across studies. The plant-specific section, while relevant, is based on a small number of examples and does not systematically compare outcomes across species or delivery methods. The distinction between on-target efficiency prediction and off-target risk assessment is made, but the discussion of off-target models is thin and does not address the specific challenges of plant genomes beyond repetitive sequences. The manuscript also does not clearly delineate which claims are established, which are preliminary, and which are speculative, particularly in the discussion of protein language models and generative AI.
- **Minor Comments** The abstract is concise but could more explicitly state the scope and limitations of the review. The introduction provides useful background but could be shortened to focus more directly on the AI-specific aspects. The conclusions section is forward-looking but somewhat repetitive of earlier points. The author contributions and conflict of interest statements are standard and appropriate. The generative AI statement is noted but does not affect the scientific assessment.
- **Technical failings that need to be addressed before the case is established** The manuscript does not provide sufficient methodological detail for the reader to evaluate the comparative claims made about model performance. For example, the claim that the hybrid CNN-SVR model outperforms DeepCpf1 by approximately 40% is presented without discussion of the datasets, training procedures, or evaluation metrics beyond Spearman correlation. Similarly, the random-forest model results are reported as Pearson correlations without context on the variability or significance of these differences. The plant-specific examples, such as the en4Cas12j-8 variant, are described with qualitative statements about improved efficiency, but quantitative data are not provided in the text. These issues do not necessarily invalidate the review, but they limit the reader's ability to assess the strength of the evidence.
- **Assessment against Nature-style criteria** Originality: The manuscript offers a focused synthesis of AI and Cas12 in plants, which is a relatively niche but growing area. The explicit distinction between structure-guided and sequence-level approaches is a useful framing, though not entirely novel. Scientific importance: The topic is relevant and timely, but the review does not substantially advance conceptual understanding beyond what is available in the primary literature. Interdisciplinary readership: The manuscript is accessible to both computational and experimental biologists, though the depth of technical detail is limited. Technical soundness: The descriptions of AI models are generally accurate but lack critical depth and quantitative rigor. Readability for nonspecialists: The text is clear and jargon is mostly explained, though some AI-specific terms could be better defined for a plant science audience.
- **Recommendation posture** Supportive if technical concerns are resolved. The manuscript provides a useful overview and identifies important plant-specific challenges, but it would benefit from a more critical and quantitative treatment of the cited studies. The authors should clarify the basis for comparative performance claims and provide more detail on the plant-specific examples. If these issues are addressed, the review would be a valuable contribution to the plant genome editing literature.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness of comparative claims
- **Claim pointer** The manuscript states that the hybrid CNN-SVR model achieved a Spearman correlation of 0.748 for on-target indel-frequency prediction, outperforming DeepCpf1 (Spearman = 0.38) by approximately 40% (Section "Target design and editing efficiency prediction").
- **Evidence pointer** Section "Target design and editing efficiency prediction", location not provided
- **Concern** The comparative claim between the hybrid CNN-SVR model and DeepCpf1 is presented without sufficient methodological context. The authors do not specify whether the models were evaluated on the same datasets, the same target genes, or under the same experimental conditions. The Spearman correlation values are reported as point estimates without confidence intervals or statistical significance testing. This makes it difficult for the reader to assess whether the reported improvement is robust or an artifact of dataset differences.
- **Why it matters** The review's value depends on the reliability of the performance comparisons it reports. If the comparisons are not based on consistent evaluation protocols, the conclusions drawn about model superiority may be misleading. This is particularly important for readers who may use these models in their own research.
- **Resolution test** The authors should clarify the evaluation protocol, including whether the models were compared on identical datasets, and provide additional statistical details such as confidence intervals or significance tests. If such details are not available in the original studies, the authors should explicitly state this limitation.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Support for plant-specific claims
- **Claim pointer** The manuscript states that the en4Cas12j-8 variant significantly enhanced genome editing activity in soybean hairy roots, enabling editing of target sites that the unmodified system could not edit, and that its activity is comparable to SpCas9 at some target sites (Section "AI-guided Cas12 improvement in plants").
- **Evidence pointer** Section "AI-guided Cas12 improvement in plants", location not provided
- **Concern** The description of the en4Cas12j-8 variant is qualitative and lacks quantitative data. The authors do not report editing efficiencies, the number of target sites tested, the number of biological replicates, or the statistical significance of the improvements. The claim that activity is "comparable to SpCas9" is vague and could be interpreted in multiple ways. Without specific numbers, the reader cannot evaluate the strength of this claim.
- **Why it matters** The plant-specific section is a key contribution of the review, and the claims about improved editing efficiency are central to the argument that AI-driven design can benefit plant systems. If these claims are not supported by quantitative evidence, the review's conclusions about the potential of AI in plants are weakened.
- **Resolution test** The authors should provide specific editing efficiency values for the en4Cas12j-8 variant compared with the unmodified system and SpCas9, including the number of target sites and replicates. If these data are not available in the original study, the authors should state this and temper their claims accordingly.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Completeness of off-target discussion
- **Claim pointer** The manuscript states that AI and machine-learning methods can incorporate sequence similarity together with additional features, such as chromatin state and genomic context, to improve the prioritization and classification of potential off-target sites (Section "Off-target risk assessment").
- **Evidence pointer** Section "Off-target risk assessment", location not provided
- **Concern** The off-target section is brief and does not critically evaluate the performance of the described methods. The authors mention a machine learning framework for AsCpf1 and LbCpf1 but do not provide any quantitative results or comparisons with alternative approaches. The discussion of plant-specific off-target challenges is limited to repetitive sequences and does not address other factors such as DNA methylation, chromatin accessibility in plant tissues, or the impact of delivery methods on off-target profiles.
- **Why it matters** Off-target assessment is a critical aspect of genome editing, and the review's treatment of this topic is too superficial to be informative. A more detailed discussion of the strengths and limitations of current AI-based off-target prediction methods would strengthen the review.
- **Resolution test** The authors should expand the off-target section to include quantitative performance metrics for the described methods, a comparison with non-AI approaches, and a more detailed discussion of plant-specific off-target challenges.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of terminology
- **Affected element** Introduction, definition of "AI-driven design"
- **Evidence pointer** Section "Introduction", location not provided
- **Issue** The authors define "AI-driven design" as two distinguishable strategies, but this definition is introduced after the term has already been used in the abstract and earlier in the introduction. This may confuse readers who encounter the term before the definition.
- **Required correction** Move the definition of "AI-driven design" to the first mention of the term in the abstract or the beginning of the introduction.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Quantitative reporting
- **Affected element** Section "Target design and editing efficiency prediction", random forest model
- **Evidence pointer** Section "Target design and editing efficiency prediction", location not provided
- **Issue** The random forest model results are reported as Pearson correlations of 0.578, 0.404, and 0.409 on three validation sets, but the authors do not specify the number of target sites or the variability of these estimates.
- **Required correction** Provide the number of target sites in each validation set and, if available, confidence intervals or standard errors for the correlation estimates.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Referencing of figures and tables
- **Affected element** Figure 1 and Table 1
- **Evidence pointer** Figure 1 and Table 1, location not provided
- **Issue** The manuscript references Figure 1 and Table 1, but these are not provided in the submitted material. It is unclear what information they contain and how they support the text.
- **Required correction** Ensure that Figure 1 and Table 1 are included in the submission and that they are explicitly described in the text.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Scope clarity
- **Affected element** Abstract and Conclusions
- **Evidence pointer** Abstract and Section "Conclusions and perspectives", location not provided
- **Issue** The abstract states that the review covers "recent progress" but does not specify a time frame. The conclusions section mentions "recent comparisons" without dates. This makes it difficult for readers to assess the currency of the review.
- **Required correction** Specify the time frame covered by the review (e.g., "from 2020 to 2025") in the abstract and conclusions.

## Risk / unsupported claims
- The claim that the hybrid CNN-SVR model outperforms DeepCpf1 by approximately 40% is not fully supported without details on the evaluation protocol and statistical significance.
- The claim that en4Cas12j-8 enables editing of target sites that the unmodified system could not edit is not supported by quantitative data in the text.
- The claim that en4Cas12j-8 activity is comparable to SpCas9 is vague and not supported by specific efficiency values.
- The statement that "most predictive models discussed above were developed in human cell lines, E. coli, or yeast" is presented as a general observation but is not systematically documented for each model.
- The claim that "protein foundation models may complement conventional homology-based searches" is speculative and not supported by specific examples or data in the text.
- The off-target section does not provide quantitative evidence for the effectiveness of the described machine learning framework, making its utility unverifiable from the provided material.