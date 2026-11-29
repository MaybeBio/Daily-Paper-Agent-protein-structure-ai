## Review setup
- **Input scope** Full manuscript text (abstract, main text, figure legends, tables, references)
- **Assessment boundary** Scientific content, methodological framing, evidence quality, internal consistency, and alignment with stated review aims
- **Shared manuscript claim summary** The manuscript argues that AI methods, particularly deep learning, are transforming GPCR research across structural biology, drug discovery, and systems pharmacology, and proposes a conceptual framework (DGIP) for integrating these approaches.
- **Visible evidence base** The manuscript text, including descriptions of figures and tables, and cited literature. No raw data, code, or supplementary materials were provided.
- **Missing materials affecting confidence** Figures, tables, and their legends were not provided. The full reference list was not available. No code, data, or detailed methodological protocols were provided.

## Reviewer
- **Overall assessment** This is a broad, ambitious review that attempts to synthesize a rapidly evolving field. The authors demonstrate familiarity with a wide range of AI applications in GPCR research. However, the manuscript suffers from significant structural and conceptual issues. The narrative is often descriptive rather than critical, with several claims lacking sufficient support or specificity. The proposed DGIP framework, while interesting, is presented at a level of abstraction that limits its practical utility. The manuscript would benefit from a sharper focus, more rigorous critical analysis, and clearer differentiation between established results, promising hypotheses, and speculative proposals.
- **Who would be interested in the results, and why** Computational biologists, structural biologists, and medicinal chemists working on GPCRs would find this review useful as a broad overview. Researchers entering the field of AI-driven drug discovery might use it as a starting point. However, specialists in any of the covered subfields (e.g., AlphaFold applications, virtual screening, MD simulation) are likely to find the treatment of their area too shallow to be of significant value.
- **Major strengths**
  - The manuscript covers a wide range of relevant topics, from static structure prediction to systems pharmacology, providing a useful map of the field.
  - The authors correctly identify key challenges, such as the black-box nature of deep learning, data bias, and the need for experimental validation.
  - The emphasis on dynamic conformations and biased signaling as key frontiers is appropriate and timely.
  - The proposed DGIP framework, while abstract, represents a reasonable attempt to integrate diverse computational and experimental approaches.
- **Major Concerns**
  - **R1-M1** (Major, Blocking: No)
  - **R1-M2** (Major, Blocking: No)
  - **R1-M3** (Major, Blocking: No)
  - **R1-M4** (Major, Blocking: No)
  - **R1-M5** (Major, Blocking: No)
- **Minor Comments**
  - **R1-m1** (Minor)
  - **R1-m2** (Minor)
  - **R1-m3** (Minor)
  - **R1-m4** (Minor)
  - **R1-m5** (Minor)
  - **R1-m6** (Minor)
  - **R1-m7** (Minor)
- **Technical failings that need to be addressed before the case is established** The manuscript's central thesis, that AI is fundamentally transforming GPCR research, is plausible but not critically examined. The review primarily catalogs applications rather than evaluating their impact. The lack of quantitative comparison of methods, the absence of a clear critical framework, and the presence of unsupported or vague claims (e.g., regarding digital twins) mean that the case for a "transformation" is asserted rather than demonstrated.
- **Assessment against Nature-style criteria**
  - **Originality** The review does not present a fundamentally new perspective or synthesis. The topics covered are well-trodden in recent literature. The DGIP framework is a novel proposal but is not developed in sufficient detail to be considered a significant original contribution.
  - **Scientific importance** The topic is of high importance. However, the review does not provide a sufficiently deep or critical analysis to serve as a definitive reference. Its value is primarily as a broad, introductory overview.
  - **Interdisciplinary readership** The manuscript is accessible to a broad scientific audience, but its lack of depth in any specific area may limit its appeal to specialists. The abstract and introduction are clear, but the main text could be more engaging.
  - **Technical soundness** The technical descriptions are generally accurate but often superficial. The manuscript does not critically evaluate the strengths and weaknesses of different methods, and some claims (e.g., about the capabilities of digital twins) are overstated relative to the cited evidence.
  - **Readability for nonspecialists** The manuscript is generally well-written and understandable. However, the sheer number of topics covered can be overwhelming, and the lack of a clear, critical thread makes it difficult for a nonspecialist to discern the most important takeaways.
- **Recommendation posture** Supportive if major revisions are made to address the concerns below. The manuscript has potential as a broad overview, but it requires significant restructuring, a more critical tone, and a clearer articulation of its unique contribution.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** No
- **Axis** Clarity and focus of the review's purpose
- **Claim pointer** The review aims to follow a "task-oriented path" and compare methods according to data requirements, computational cost, generalizability, physical consistency, and experimental validation.
- **Evidence pointer** Introduction, last paragraph; throughout the main text.
- **Concern** The stated aim of comparing methods along defined axes is not consistently fulfilled. The text often describes methods in isolation without a structured comparison. For example, the section on static structure prediction discusses AlphaFold2, ESMFold, and RoseTTAFold but does not provide a clear, side-by-side comparison of their performance, data requirements, or limitations in the context of GPCRs. The review would be significantly strengthened by including summary tables that explicitly compare methods along the stated axes (e.g., Table 1 could be expanded to include ESMFold and RoseTTAFold with columns for input features, speed, accuracy on GPCRs, and limitations). The narrative should then explicitly reference these comparisons to guide the reader.
- **Why it matters** Without a consistent comparative framework, the review risks becoming a list of AI tools rather than a critical guide for method selection, which is a stated goal. This reduces its practical value for researchers.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** No
- **Axis** Support for claims
- **Claim pointer** "AI-driven ultra-large-scale virtual screening has also contributed to ligand identification and receptor deorphanization, as illustrated by studies of GPR139." (Conclusion) and similar statements throughout.
- **Evidence pointer** Section "Structure-based virtual screening and drug repurposing"; Table 2.
- **Concern** The review presents several case studies (e.g., GPR139, A2A, V2R) as evidence of AI's transformative power. However, the level of detail is insufficient to critically evaluate these claims. For instance, for the GPR139 study, the text mentions a hit rate of ~7% but does not discuss the potency of the hits, their selectivity, or how they compare to hits from traditional screening campaigns. For the A2A study, the "88% binding hit rate" is mentioned, but the functional activity rate of 50% is a significant caveat that is not discussed. The review should provide a more critical analysis of these case studies, including their limitations and the factors that contributed to their success or failure.
- **Why it matters** A review should not just report results but also interpret them. Without critical analysis, the reader cannot assess the true potential and limitations of these AI-driven approaches, which is essential for guiding future research.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Conceptual clarity and support for the DGIP framework
- **Claim pointer** "We put forward a conceptual framework termed the Dynamic GPCRome Integrative Pipeline (DGIP), which functions as an iterative closed-loop system." (Conclusion)
- **Evidence pointer** Conclusion, "Dynamic GPCRome Integrative Pipeline (DGIP)" section.
- **Concern** The DGIP framework is introduced in the conclusion without sufficient detail or justification. It is unclear how this framework differs from standard iterative workflows in drug discovery or what specific new insights it provides. The description of the four modules is generic (e.g., "Structure Generation," "Physics-Based Refinement"). The authors should either develop this framework in much more detail, explaining its specific components, data flow, and how it addresses current bottlenecks, or remove it. As it stands, it appears as an afterthought rather than a substantive contribution.
- **Why it matters** A new conceptual framework should offer a clear advance over existing paradigms. In its current form, the DGIP is too abstract to be useful or to be considered a meaningful contribution to the field.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Accuracy and support for claims regarding digital twins
- **Claim pointer** "Systems pharmacology and precision medicine: Multi-omics integration and digital twins" section, and "GPCR digital twins that simulate patient-specific responses" (Abstract).
- **Evidence pointer** Section "Systems pharmacology and precision medicine: Multi-omics integration and digital twins".
- **Concern** The section on digital twins is speculative and overstates the current state of the field. The text mentions "prototype" models and "proposed" frameworks, which is appropriate, but the abstract and introduction claim that AI is "propelling personalized precision medicine" through digital twins. This is a significant overstatement. The manuscript itself notes that "prospective evidence demonstrating improved clinical outcomes remains insufficient." The authors should temper their claims throughout the manuscript to match the evidence they present. The section should more clearly distinguish between established QSP models, which have a long history, and the more speculative "digital twin" concept.
- **Why it matters** Overstated claims can mislead readers and undermine the credibility of the review. A clear distinction between what is established and what is aspirational is crucial for a balanced and accurate review.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Internal consistency and redundancy
- **Claim pointer** The manuscript's structure and the relationship between sections.
- **Evidence pointer** Throughout the manuscript.
- **Concern** There is significant redundancy and a lack of clear logical flow. For example, the limitations of AlphaFold3 (steric clashes, etc.) are discussed in the section on static structure prediction and again in the conclusion. The discussion of biased signaling appears in the section on functional mechanisms and is then revisited in the context of the DGIP. The "Translation barriers" section, while important, feels disconnected from the rest of the review. The authors should streamline the text, remove redundancies, and ensure that each section has a clear, distinct purpose that builds on the previous ones.
- **Why it matters** A well-structured review is easier to follow and more persuasive. Redundancy and a lack of flow weaken the overall impact of the manuscript.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of terminology
- **Affected element** Introduction, paragraph 2
- **Evidence pointer** "These models infer three-dimensional structures by learning sequence–structure relationships from large training datasets while incorporating sequence-derived evolutionary information, particularly co-evolutionary constraints extracted from multiple sequence alignments (MSAs)."
- **Issue** The distinction between "learning sequence-structure relationships" and "incorporating co-evolutionary constraints" is not entirely clear. Are these separate mechanisms or is the latter a subset of the former?
- **Required correction** Clarify the relationship between these two concepts. For example, "These models learn sequence-structure relationships by leveraging co-evolutionary information derived from multiple sequence alignments (MSAs) as a key input feature."

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Accuracy of a specific claim
- **Affected element** Section "Static GPCR structure prediction: AlphaFold2, ESMFold, and orphan receptors"
- **Evidence pointer** "AlphaFold2 builds a new neural network architecture by integrating multiple sequence alignment information and physical-biological prior knowledge, and realizes atomic-level precision structure prediction for the first time in CASP14 evaluation"
- **Issue** The claim "for the first time" is strong and potentially inaccurate. While AlphaFold2 was a dramatic leap, other methods had achieved atomic-level accuracy on specific targets before. It is more accurate to say it achieved "unprecedented accuracy" or "near-experimental accuracy for the first time."
- **Required correction** Rephrase to "achieved unprecedented atomic-level accuracy in CASP14."

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Completeness of method comparison
- **Affected element** Section "Static GPCR structure prediction: AlphaFold2, ESMFold, and orphan receptors"
- **Evidence pointer** The section discusses AlphaFold2, ESMFold, and RoseTTAFold.
- **Issue** The comparison between these methods is not systematic. For example, the text mentions that ESMFold bypasses MSA, but does not discuss the trade-offs in accuracy or speed for GPCR modeling.
- **Required correction** Add a brief, explicit comparison of the three methods, perhaps in a table or a few sentences, highlighting their key differences in input requirements, speed, and typical accuracy for GPCR targets.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Clarity of a specific claim
- **Affected element** Section "AI-accelerated GPCR drug discovery pipelines"
- **Evidence pointer** "Because most publicly available interaction datasets are heavily dominated by soluble protein-ligand complexes, conventional computational models trained on these data are frequently rendered entirely ineffective for GPCR-focused virtual screening campaigns."
- **Issue** The claim that models are "frequently rendered entirely ineffective" is too strong. It would be more accurate to say "often show reduced performance" or "can be suboptimal."
- **Required correction** Soften the language to "often exhibit significantly reduced performance."

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Support for a claim
- **Affected element** Section "AI-driven decoding of GPCR functional mechanisms and signaling"
- **Evidence pointer** "In contrast, β-arrestin recruitment shows a completely different conformational feature: it depends on the inward movement of transmembrane helix 7 and helix 8, and this change inhibits the typical TM6 outward expansion, resulting in an overall conformation of an inactive state."
- **Issue** The text correctly notes that "there is a lack of direct observational evidence for the specific conformational path of this β-arrestin." This caveat should be integrated into the main text where the claim is made, not just at the end of the paragraph.
- **Required correction** Move the caveat to immediately follow the description of the β-arrestin conformational feature.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Clarity of a proposal
- **Affected element** Section "AI-driven decoding of GPCR functional mechanisms and signaling"
- **Evidence pointer** "Such sequential methods can not only identify functional modules defined by characteristic dynamic modes such as 'core lock-peripheral release' (Zhang et al., 2026), but also enhance the prediction ability of long-range allosteric pathways with the help of multi-head self-attention mechanism, and significantly improve the accuracy and integrity of path inference (Sun et al., 2025)."
- **Issue** The sentence is dense and the connection between the "sequential methods" and the "multi-head self-attention mechanism" is unclear. Are these the same method or different ones?
- **Required correction** Rephrase for clarity. For example, "These sequential methods can identify functional modules defined by characteristic dynamic modes, such as 'core lock-peripheral release' (Zhang et al., 2026). Furthermore, the use of multi-head self-attention mechanisms has been shown to enhance the prediction of long-range allosteric pathways, improving the accuracy and integrity of path inference (Sun et al., 2025)."

- **Concern ID** R1-m7
- **Severity** Minor
- **Axis** Accuracy of a claim
- **Affected element** Section "Systems pharmacology and precision medicine: Multi-omics integration and digital twins"
- **Evidence pointer** "Digital twin technologies, originally developed in engineering, have fundamentally transformed precision medicine by creating virtual replicas of biological systems to simulate, predict, and optimize therapeutic outcomes."
- **Issue** The claim that digital twins have "fundamentally transformed precision medicine" is a significant overstatement, especially given the manuscript's own caveats about the lack of prospective validation. This is a field in its infancy.
- **Required correction** Rephrase to "hold the potential to transform precision medicine" or "are emerging as a promising approach in precision medicine."

## Risk / unsupported claims
- The claim that AI is "fundamentally transforming" GPCR research is asserted but not critically evaluated.
- The claim that digital twins are "propelling personalized precision medicine" is overstated relative to the evidence presented in the manuscript.
- The specific performance metrics of various AI tools (e.g., AlphaFold3's accuracy on GPCR-ligand complexes) are mentioned but not critically assessed.
- The claim that "over half of GPCRs" are in a "structural dark matter" state is presented without a specific citation or definition of the metric.
- The statement that "the results show that there is no significant difference between the two methods" (in the context of AI-driven dynamic protein design) is unclear and unsupported, as the "two methods" are not specified.
- The practical utility and novelty of the proposed DGIP framework are not established.