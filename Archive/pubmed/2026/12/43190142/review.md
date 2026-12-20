## Review setup
- **Input scope** Full manuscript text (review article), including abstract, main text, tables, and references as provided.
- **Assessment boundary** Scientific content, methodological rigor, evidence quality, internal consistency, and alignment with stated objectives. Editorial and stylistic issues are noted only where they affect scientific clarity.
- **Shared manuscript claim summary** The manuscript argues that AI has become central to drug discovery, that deep learning methods have evolved from and now complement classical CADD rather than replacing it, and that while AI has demonstrably compressed early discovery timelines and costs, evidence for improved clinical success remains limited and requires prospective validation.
- **Visible evidence base** Bibliometric analyses, regulatory documents (FDA, EMA), clinical trial registries, peer-reviewed case studies (DSP-1181, INS018_055/rentosertib, DSP-0038, EXS-21546), benchmark studies, and review articles cited in the reference list. Four tables summarizing comparative indicators.
- **Missing materials affecting confidence** Reference list not provided in full; specific numerical values for some claims (e.g., exact cost reduction percentages) are cited from secondary sources without primary data; no supplementary materials or search strategy documentation beyond the Methods description.

## Reviewer
- **Overall assessment** This is a well-structured, thoughtfully argued critical review that makes a useful distinction between algorithmic capability and demonstrated clinical impact. The manuscript is strongest when it applies critical scrutiny to its own evidence base, particularly in the discussion of publication bias, benchmark artifacts, and the limited clinical evidence. The central thesis, that AI complements rather than replaces classical CADD and that the bottleneck is evidential rather than algorithmic, is coherent and well supported by the assembled evidence. However, the manuscript has several weaknesses that need addressing: the Methods section lacks sufficient detail for reproducibility, some claims in the Introduction and Background are stated without adequate citation support, and the tables contain entries that are either unsupported or presented without sufficient nuance. The case study section is informative but would benefit from more balanced treatment of failures and limitations. Overall, the manuscript makes a valuable contribution to the critical literature on AI in drug discovery, but requires revisions to strengthen methodological transparency and evidence rigor.

- **Who would be interested in the results, and why** Computational chemists and cheminformaticians seeking a critical overview of AI methods in drug discovery; medicinal chemists and drug discovery scientists evaluating whether to adopt AI tools; researchers in machine learning applied to chemistry and biology; regulators and policymakers developing frameworks for AI in pharmaceutical development; and graduate students or early-career researchers seeking a balanced introduction to the field. The critical perspective on evidence quality and validation practices will be of particular interest to methodologists and those designing prospective benchmarking studies.

- **Major strengths** 1) The manuscript provides a genuinely critical assessment of AI in drug discovery, explicitly distinguishing between early-stage efficiency gains and clinical success, which is rare in this literature. 2) The conceptual framework of complementary rather than competing technologies is well articulated and provides a useful organizing principle. 3) The discussion of statistical evaluation, benchmark artifacts, and publication bias is rigorous and actionable. 4) The case studies are well chosen and include both successes and discontinuations, providing a balanced perspective. 5) The tables are informative and well organized, though they require some corrections as noted below.

- **Major Concerns** 
- **Minor Comments** 
- **Technical failings that need to be addressed before the case is established** The Methods section lacks sufficient detail on search strategy, inclusion criteria, and screening process to be reproducible. Several claims in the Introduction and Background lack citation support. Table 2 contains entries that are either unsupported or presented without sufficient nuance. The case study section would benefit from more balanced treatment of failures and limitations. The Discussion section on ethical considerations is somewhat generic and could be more tightly connected to the specific evidence reviewed.

- **Assessment against Nature-style criteria** **Originality:** The manuscript offers a distinctive critical perspective that distinguishes it from the many descriptive reviews in this space. The emphasis on evidence quality and the distinction between early-stage and clinical impact is a valuable contribution. **Scientific importance:** The topic is of high importance given the rapid adoption of AI in pharmaceutical R&D and the need for critical assessment of its actual impact. The manuscript addresses a significant gap in the literature by providing a balanced, evidence-focused review. **Interdisciplinary readership:** The manuscript is likely to appeal to a broad readership spanning computational chemistry, medicinal chemistry, machine learning, and pharmaceutical policy. The writing is accessible to nonspecialists, though some sections assume familiarity with cheminformatics concepts. **Technical soundness:** The manuscript is generally technically sound, but the Methods section lacks sufficient detail for reproducibility, and some claims are made without adequate citation support. The statistical evaluation section is a strength. **Readability for nonspecialists:** The manuscript is well written and largely accessible, with clear explanations of technical concepts. The tables are helpful, though some entries require clarification. The length is appropriate for the scope.

- **Recommendation posture** Supportive if technical concerns are resolved. The manuscript makes a valuable contribution to the critical literature on AI in drug discovery, but requires revisions to strengthen methodological transparency, citation support, and table accuracy before the case is fully established.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Methods transparency and reproducibility
- **Claim pointer** The Methods section states that "a structured narrative review drew on searches of PubMed and the Web of Science Core Collection (supplemented by Google Scholar), together with regulatory documents, trial registries, and industry case studies (1990–2025), using predefined search terms and inclusion criteria."
- **Evidence pointer** Methods section, location not provided
- **Concern** The Methods section lacks sufficient detail to be reproducible. The specific search strings are partially provided, but the inclusion and exclusion criteria are not described in detail. The screening process (title/abstract vs. full-text), the number of records identified and screened, and the process for selecting case studies are not described. The statement "using predefined search terms and inclusion criteria" is asserted but the criteria themselves are not enumerated.
- **Why it matters** For a review that explicitly emphasizes "rigorous prospective validation, transparent reporting," the Methods section must itself be transparent and reproducible. Without a detailed description of the search and selection process, readers cannot assess the completeness or potential bias of the evidence base. This is particularly important given the manuscript's critical stance on evidence quality in the field.
- **Resolution test** Provide a detailed description of the search strategy, including the full search strings, databases searched, date of searches, inclusion and exclusion criteria, the number of records identified, screened, and included, and the process for selecting case studies. A PRISMA-style flow diagram would be appropriate.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence support for claims
- **Claim pointer** The Introduction states: "estimated capitalized research and development (R&D) costs per approved medicine range from approximately US$1 billion to more than US$2.5 billion, timelines commonly run past a decade, and only 10–14% of candidates entering Phase I trials ultimately gain regulatory approval."
- **Evidence pointer** Introduction, location not provided
- **Concern** This claim is presented with citation markers (1–6) but the reference list is not provided in the manuscript text. More critically, the claim about R&D costs is presented as a settled range when the literature contains substantial debate about these estimates, with some studies suggesting figures well above US$2.5 billion and others questioning the methodology behind such estimates. The claim about Phase I to approval success rates also varies substantially across therapeutic areas and over time.
- **Why it matters** The manuscript's critical stance depends on accurate and nuanced presentation of baseline metrics. If the reader cannot verify the cited sources, and if the claims themselves are presented without acknowledging the range of estimates in the literature, the manuscript's credibility is undermined.
- **Resolution test** Provide the full reference list and ensure that the cited sources support the specific figures. Consider adding a brief acknowledgment of the range of estimates in the literature and the methodological challenges in calculating R&D costs.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Table accuracy and support
- **Claim pointer** Table 2 states: "Screening throughput: 10^3–10^6 compounds per campaign, constrained by assay and compute cost" for classical approaches and "10^9–10^12 virtual compounds can be screened via generative and ML-accelerated pipelines" for modern approaches.
- **Evidence pointer** Table 2, location not provided
- **Concern** The throughput figures in Table 2 are presented without citation support within the table itself, and the source column refers to the general reference list. The claim that classical approaches screen only 10^3–10^6 compounds per campaign is an oversimplification; high-throughput screening (HTS) campaigns have routinely screened millions of compounds for decades, and virtual screening campaigns with classical docking have screened libraries of 10^6–10^7 compounds. The upper bound of 10^12 for modern approaches is also presented without specific citation.
- **Why it matters** Tables in a review article should be accurate and well-supported. If the throughput figures are inaccurate or misleading, they undermine the manuscript's credibility and the comparative argument being made.
- **Resolution test** Revise the throughput figures to be more accurate, or provide specific citations for each figure. Consider adding a note to the table clarifying the basis for the estimates and the range of values reported in the literature.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Balance of case study presentation
- **Claim pointer** The case study section states: "DSP-1181... entered Phase 1 clinical studies in January 2020... Development of DSP-1181 has since been discontinued and the compound did not advance beyond Phase 1."
- **Evidence pointer** Case Studies section, DSP-1181 subsection, location not provided
- **Concern** The DSP-1181 case study is presented with appropriate acknowledgment of its discontinuation, which is commendable. However, the manuscript does not provide a similarly balanced treatment of the other case studies. The INS018_055/rentosertib case is presented with emphasis on the positive Phase 2a results, but the manuscript does not discuss the limitations of this single trial, such as sample size, duration, or the fact that the primary endpoint was safety and tolerability rather than efficacy. The EXS-21546 discontinuation is mentioned only in passing in Table 1.
- **Why it matters** The manuscript's critical stance is one of its main strengths. To maintain this stance consistently, all case studies should be presented with equal attention to both successes and limitations. Inconsistent treatment of case studies could be seen as selective reporting, which the manuscript itself criticizes in the field.
- **Resolution test** Expand the case study section to provide more balanced treatment of each case, including limitations and potential sources of bias. For INS018_055, discuss the limitations of the Phase 2a trial design and the need for larger, confirmatory trials.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Ethical discussion depth
- **Claim pointer** The Ethical, Governance, and Reproducibility Considerations section states: "Privacy concerns can arise when models incorporate sensitive biomedical information or proprietary datasets, while fairness concerns become relevant when training data reflect systematic gaps that may translate into uneven predictive performance across populations or disease contexts."
- **Evidence pointer** Ethical, Governance, and Reproducibility Considerations section, location not provided
- **Concern** The ethical discussion is largely generic and does not engage with the specific ethical challenges raised by AI in drug discovery. For example, the manuscript does not discuss the potential for AI to exacerbate health inequities through biased training data, the ethical implications of AI-generated intellectual property, the accountability for AI-driven decisions in clinical trials, or the potential for AI to concentrate drug development resources in wealthy countries. The discussion of reproducibility is also brief and does not address the specific challenges of reproducing AI models in drug discovery, such as the need for standardized benchmarks, the difficulty of comparing models across different datasets, and the lack of common evaluation protocols.
- **Why it matters** The manuscript's stated objective is to critically examine the evidence for AI's impact on drug discovery. A more substantive engagement with ethical and governance issues would strengthen the manuscript's contribution and distinguish it further from other reviews in the field.
- **Resolution test** Expand the ethical discussion to address specific challenges relevant to AI in drug discovery, such as data bias, health equity, accountability, and the need for standardized evaluation protocols. Consider adding a subsection on the specific reproducibility challenges of AI models in this domain.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Citation completeness
- **Affected element** Introduction and Background sections
- **Evidence pointer** Introduction, location not provided
- **Issue** Several claims in the Introduction and Background sections are presented without citation markers, including: "AI has become central to drug discovery, with publications, regulatory guidance, investment, and clinical validation accelerating sharply since 2020" and "These pressures have pushed computational techniques, and artificial intelligence (AI) in particular, to the center of modern pharmaceutical research."
- **Required correction** Add citation markers to all factual claims, particularly those in the Introduction and Background sections. If the claims are based on the authors' general knowledge rather than specific sources, consider rephrasing to indicate this.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Terminology consistency
- **Affected element** Throughout the manuscript
- **Evidence pointer** Multiple sections, location not provided
- **Issue** The manuscript uses "AI," "machine learning," and "deep learning" somewhat interchangeably in places. For example, the Background section states "Machine learning, deep learning, and natural language processing have since introduced a data-driven alternative" while the Conclusion refers to "AI-enabled discovery." This could be confusing for nonspecialist readers.
- **Required correction** Define the relationship between these terms early in the manuscript and use them consistently throughout. Consider adding a brief terminology note in the Introduction.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Table presentation
- **Affected element** Table 1
- **Evidence pointer** Table 1, location not provided
- **Issue** Table 1 is described as contrasting "complementary tools used at different funnel stages," but the table itself does not clearly indicate the funnel stage for each tool. The reader must infer this from the tool descriptions.
- **Required correction** Add a column to Table 1 indicating the typical funnel stage (e.g., target identification, hit finding, lead optimization) for each tool or approach.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Reference list
- **Affected element** Reference list
- **Evidence pointer** Reference list, location not provided
- **Issue** The reference list is not provided in the manuscript text. While this may be a formatting issue, it prevents the reviewer from verifying the accuracy and completeness of the cited sources.
- **Required correction** Ensure the full reference list is included in the final submission and that all citations in the text correspond to entries in the list.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Figure/table cross-referencing
- **Affected element** Table 2 and Table 3
- **Evidence pointer** Tables 2 and 3, location not provided
- **Issue** The manuscript text refers to "Table 1" and "Table 2" in the section on "The Rising Dominance of AI in Drug Discovery Research," but the text does not explicitly reference Table 3 in the body of the manuscript. The table appears to be referenced only in the Case Studies section.
- **Required correction** Ensure all tables are explicitly referenced in the text at the appropriate points and that the numbering is consistent.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Language and style
- **Affected element** Throughout the manuscript
- **Evidence pointer** Multiple sections, location not provided
- **Issue** The manuscript is generally well written, but there are occasional instances of informal language that could be tightened for a more formal academic tone. For example, "the field's most-cited contributors, institutions, and funders concentrated overwhelmingly in the post-2015 period" could be more precise.
- **Required correction** Review the manuscript for informal language and tighten phrasing where appropriate. Consider having a native English speaker review the final version.

## Risk / unsupported claims
- The claim that "AI could shorten the traditional 10–15-year development timeline by 30–50% and reduce typical development costs by 20–40%" is presented as a general finding but is based on review-level and industry sources rather than controlled comparisons. The manuscript acknowledges this limitation, but the claim is still presented in the Introduction without sufficient caveat.
- The claim that "AI-discovered drugs have reported Phase 1 success rates of 80–90%, well above the historical industry average of roughly 40–65%" is based on a small number of molecules and is susceptible to survivorship and reporting bias. The manuscript acknowledges this, but the claim is presented in the Case Studies section without immediate qualification.
- The claim that "AlphaFold2 achieved near-experimental backbone accuracy at CASP14 in 2020" is well-established, but the statement that this "removed a decades-old structural-coverage ceiling on structure-based screening" is an interpretation that goes beyond the cited evidence.
- The claim that "the first randomized, placebo-controlled Phase IIa trial of a drug candidate discovered and designed end-to-end using generative AI" was published in 2025 is presented as a definitive statement. The manuscript should acknowledge that this is based on the authors' assessment of the literature and that other candidates may have similar claims.
- The cost and timeline figures in Table 3 are described as "modeled projections" in the text, but the table itself does not clearly indicate this. The table should be revised to clearly distinguish between observed data and modeled projections.