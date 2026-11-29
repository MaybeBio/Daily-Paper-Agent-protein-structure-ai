## Review setup
- **Input scope** Full manuscript text (review article)
- **Assessment boundary** Scientific content, technical accuracy, completeness of coverage, and internal consistency of the provided manuscript
- **Shared manuscript claim summary** The authors present a narrative review of molecular docking applications in PET probe development, covering methodological foundations (algorithms, scoring functions, software), four application domains (virtual screening, structural optimization, binding mode analysis, systematic probe evaluation), and future prospects. They argue that molecular docking is an indispensable tool across the PET probe development pipeline, though current practice remains predominantly retrospective, and that emerging AI-driven and GPU-accelerated technologies will enable more prospective applications.
- **Visible evidence base** Full text including Background, Main text (four application sections), Conclusions, Figure 1 (classification of search algorithms), Figure 2 (docking workflow), Figure 3 (application roles), Table 1 (software classification), Table 2 (literature summary 2019-2026), Table 3 (tau tracer docking scores)
- **Missing materials affecting confidence** Reference list not provided; figure images not viewable; Table 2 contains incomplete entries (e.g., FAK and ABCG2 rows missing software names); no supplementary information; no competing interests statement; no author contribution statement

## Reviewer
- **Overall assessment** This review addresses a relevant and timely topic at the interface of computational chemistry and radiopharmaceutical science. The organizational framework, dividing docking applications into screening, optimization, binding mode interpretation, and systematic evaluation, is logical and provides a useful structure for readers. The inclusion of Table 2, summarizing recent literature across diverse targets, adds practical value. However, the manuscript suffers from several weaknesses that limit its impact. The treatment of methodological fundamentals is largely derivative and lacks critical depth. The distinction between "binding mode interpretation" and "prospective design" in Table 2 is presented as categorical but is applied inconsistently. The tau tracer evaluation section, while detailed, is heavily dependent on a single research group's work. The discussion of limitations, while present, does not adequately address validation standards or the risk of overinterpretation in docking-based claims. The future outlook section is speculative and does not engage with concrete technical roadmaps. The manuscript would benefit from a more critical stance toward the methods it reviews and a clearer articulation of what constitutes sufficient evidence for docking-guided decisions in probe development.
- **Who would be interested in the results, and why** Researchers in radiopharmaceutical chemistry and molecular imaging, particularly those involved in the rational design of new PET tracers, would find this review useful as an entry point to docking methodology. Computational chemists working on protein-ligand interactions may also be interested in the application-specific challenges highlighted, particularly regarding metal-chelator systems and radiolabeling site selection. The tau tracer comparison table may interest neuroscientists and clinicians working on Alzheimer's disease imaging. However, the depth of treatment is likely insufficient for expert computational chemists, and the lack of quantitative benchmarks limits its utility for practitioners seeking to adopt these methods.
- **Major strengths** 1) The four-part organizational framework (screening, optimization, binding mode analysis, systematic evaluation) provides a clear and practical structure for understanding docking's roles in probe development. 2) Table 2 offers a broad literature survey across diverse targets, which is valuable for readers seeking entry points to specific application areas. 3) The discussion of radiolabeling site design as a distinct application domain is a useful contribution, as this topic is often treated only tangentially in general docking reviews. 4) The tau tracer evaluation section, particularly Table 3, provides a concrete example of how docking can be used for systematic cross-tracer comparisons. 5) The authors acknowledge the retrospective dominance of current practice and articulate a plausible trajectory toward more prospective applications.
- **Major Concerns**
- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The manuscript claims that molecular docking is "an indispensable tool" for PET probe development and that it provides "comprehensive" coverage of the field.
- **Evidence pointer** Throughout; particularly Conclusions section
- **Concern** The manuscript does not provide a systematic or critical assessment of docking accuracy in the PET probe context. No benchmarks, validation statistics, or success rates are reported. The claim of indispensability is asserted rather than demonstrated. The review does not address known limitations of docking in predicting binding affinities for PET tracers, such as the poor correlation between docking scores and experimentally determined Ki or Kd values, which is a well-documented issue in the literature. The authors also do not discuss cases where docking predictions failed or misled probe development efforts.
- **Why it matters** For a review aimed at guiding practitioners, the absence of a critical assessment of method reliability is a significant omission. Readers may be led to overestimate the predictive power of docking and make inappropriate methodological choices. A balanced review should include both successes and failures, and should provide guidance on when docking results can be trusted and when they cannot.
- **Resolution test** The authors should add a section or subsection that critically evaluates docking accuracy in the context of PET probe development, including quantitative benchmarks where available, discussion of known failure modes, and explicit guidance on validation standards. Alternatively, they should temper the claim of indispensability to reflect the actual evidence presented.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** No
- **Axis** Scientific importance
- **Claim pointer** The manuscript claims that "molecular docking is poised to become a key enabler for the rational development of PET probes" and that AI-driven approaches will transform the field.
- **Evidence pointer** Conclusions section; Section on molecular docking as an efficient method for screening
- **Concern** The future-oriented claims are not supported by concrete evidence or a critical analysis of current trends. The discussion of AI-enabled docking is limited to a single example (AI-DD for ChAT) and does not engage with the broader literature on machine learning in drug discovery. The claim that GPU-accelerated ultra-large-scale screening will become routine is plausible but not substantiated with technical details or cost-benefit analysis. The authors do not discuss the significant challenges that remain, such as the need for better scoring functions, the treatment of protein flexibility, or the handling of solvation effects.
- **Why it matters** The review's forward-looking claims are a key part of its contribution. If these claims are not well-supported, the review's value as a guide for future research directions is diminished. Readers may be misled about the readiness of these technologies for routine application in probe development.
- **Resolution test** The authors should either provide a more detailed and critical analysis of the technical challenges and current state of AI-driven docking, or temper their claims about the near-term impact of these technologies. Specific examples of successful AI-guided probe development, beyond the ChAT case, would strengthen the argument.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Technical soundness
- **Claim pointer** Table 2 categorizes studies into "binding mode interpretation," "prospective design," and "precursor screening" and states that "target assessment" is the dominant mode.
- **Evidence pointer** Table 2 and its notes
- **Concern** The categorization scheme in Table 2 is applied inconsistently. The notes define "binding mode interpretation" as "experience-based structural optimization of lead compounds followed by molecular docking to evaluate the binding properties of the modified structures," which is a retrospective activity. However, the table also lists studies under "prospective design" that appear to use docking in a similar manner. The distinction between "binding mode interpretation" and "prospective design" is not clearly operationalized, and the reader cannot determine from the table alone which studies belong to which category. Additionally, the table has incomplete entries (FAK and ABCG2 rows lack software names), which undermines its utility as a reference.
- **Why it matters** Table 2 is a central element of the review's contribution, providing a survey of the field. If the categorization is not reliable, the table's conclusions about the dominance of retrospective approaches are weakened. Incomplete entries reduce the table's value as a practical reference.
- **Resolution test** The authors should clarify the operational criteria for each category and re-apply them consistently across all entries. Missing software names should be filled in or marked as not reported. A more transparent categorization would strengthen the table's contribution.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Scientific importance
- **Claim pointer** The manuscript states that "molecular docking has provided a unique structural perspective for the systematic evaluation of tau probes" and presents Table 3 as a comprehensive comparison.
- **Evidence pointer** Section on molecular docking in evaluation of PET probes targeting tau; Table 3
- **Concern** The tau evaluation section is heavily dependent on the work of a single research group (Murugan et al.), with multiple citations to the same group's publications. While this work is valuable, the review does not adequately contextualize it within the broader literature on tau PET tracer development. The claim of a "unique" perspective is overstated, as other computational approaches (e.g., molecular dynamics, pharmacophore modeling) have also contributed to tau tracer evaluation. Table 3 presents docking scores without error estimates or experimental validation, which may give readers a false sense of precision.
- **Why it matters** The tau section is presented as a case study of systematic evaluation, but its narrow focus on one group's work limits its generalizability. The review should either broaden its coverage or acknowledge the limited scope of the evidence base.
- **Resolution test** The authors should either expand the tau section to include work from other groups and other computational methods, or explicitly acknowledge that the section is focused on a specific research program and discuss the implications of this narrow focus for the generalizability of the conclusions.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Readability for nonspecialists
- **Claim pointer** The manuscript aims to provide "methodological and practical guidance to PET probe developers."
- **Evidence pointer** Throughout; particularly the section on molecular docking methods
- **Concern** The methodological sections assume significant prior knowledge of docking theory. Terms such as "scoring functions," "genetic algorithms," and "force fields" are used without adequate explanation for readers who may be primarily experimental radiochemists. The discussion of docking software in Table 1 is dense and may be difficult for nonspecialists to navigate. The workflow description in Figure 2 is referenced but not explained in the text.
- **Why it matters** The stated goal of the review is to provide guidance to PET probe developers, many of whom may not be computational experts. If the methodological content is not accessible to this audience, the review fails to achieve its stated purpose.
- **Resolution test** The authors should add a brief primer on docking concepts for nonspecialists, or restructure the methodological sections to provide more context and explanation. A glossary of key terms would also be helpful.

- **Minor Comments**
- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Readability for nonspecialists
- **Affected element** Figure 2
- **Evidence pointer** Figure 2
- **Issue** Figure 2 is reproduced from a previous publication (Torres et al. 2020) but is not described or explained in the text. The reader is left to interpret the workflow without guidance.
- **Required correction** Add a brief description of the workflow in the text, or remove the figure if it is not essential.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Table 2
- **Evidence pointer** Table 2
- **Issue** The table has incomplete entries: the FAK and ABCG2 rows do not list the molecular docking software used. This is inconsistent with the other entries.
- **Required correction** Fill in the missing software names or mark them as "not reported."

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Scientific importance
- **Affected element** Section on molecular docking in PET probe evaluation
- **Evidence pointer** Section on molecular docking in PET probe evaluation
- **Issue** The section on "other PET probes" is brief and does not provide the same level of detail as the tau section. The authors mention dopamine D3 receptor, VAChT, and CD44 examples but do not synthesize these into broader conclusions.
- **Required correction** Either expand this section to provide more balanced coverage or explicitly state that the tau case is presented as a representative example and that coverage of other targets is intentionally limited.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Readability for nonspecialists
- **Affected element** Table 1
- **Evidence pointer** Table 1
- **Issue** The table is very dense and may be difficult for nonspecialists to parse. The distinction between "core algorithm" and "search strategy" is not always clear.
- **Required correction** Consider simplifying the table or adding a brief explanatory paragraph in the text.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Section on molecular docking for reinforcing favorable interactions
- **Evidence pointer** Section on molecular docking for reinforcing favorable interactions
- **Issue** The section on reinforcing favorable interactions is relatively brief and does not provide concrete examples of how docking-guided optimization led to improved PET probes. The ABCG2 and TIM3 examples are mentioned but not described in sufficient detail.
- **Required correction** Expand this section with more detailed case studies, or acknowledge the limited number of published examples.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Scientific importance
- **Affected element** Conclusions section
- **Evidence pointer** Conclusions section
- **Issue** The conclusions section is largely a summary of the main text and does not offer a distinct forward-looking perspective. The final paragraph on theranostics feels tacked on and is not developed.
- **Required correction** Strengthen the conclusions with a more focused discussion of the most promising directions and the key challenges that need to be addressed.

## Risk / unsupported claims
- The claim that molecular docking is "indispensable" for PET probe development is not supported by quantitative evidence or a critical assessment of alternatives.
- The claim that AI-driven docking will "propel" the field toward prospective design is speculative and not supported by a detailed analysis of current capabilities and limitations.
- The assertion that docking-guided optimization "successfully closed the loop" in the GRP78 case is based on a single example and may not be generalizable.
- The statement that "current mainstream methods still struggle to accurately simulate the dynamic conformational changes of the target" is presented without supporting evidence or discussion of recent advances in this area.
- The claim that "molecular docking has provided a unique structural perspective" for tau tracer evaluation is overstated, as other computational methods have also contributed.
- The manuscript does not provide any quantitative assessment of docking accuracy or reliability in the PET probe context, making it impossible to evaluate the strength of the claims made.
- The future prospects section relies on general trends in computational chemistry without specific analysis of how these trends will apply to the unique challenges of PET probe development.