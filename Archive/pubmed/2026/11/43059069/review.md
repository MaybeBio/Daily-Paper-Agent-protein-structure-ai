## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no full text, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors present a narrative review of AI-enhanced virtual screening (AI-VS), including multitarget screening, hybrid AI-docking workflows, and medical informatics integration, for antiviral drug discovery and pandemic preparedness. They report that molecular dynamics simulations validated binding stability, multi-target screening identified natural product inhibitors with favorable ADMET profiles, and a hybrid AI-docking platform (VirtuDockDL) achieved 99% accuracy and an AUC of 0.99 on benchmark datasets. They conclude that AI-VS can shorten computational screening timelines from years to weeks and provide scalable frameworks for pandemic preparedness, while noting limitations in external validation and clarifying that the acceleration concerns in silico screening only.
- **Visible evidence base** Abstract text only; no methods details, dataset descriptions, benchmark specifications, or statistical analyses are provided
- **Missing materials affecting confidence** Full manuscript text, figures, tables, supplementary information, search strategy details, inclusion criteria for the seven studies, benchmark dataset descriptions, and any code or data availability statements

## Reviewer

- **Overall assessment** The abstract addresses a timely and relevant topic, and the authors are appropriately cautious in several claims, particularly regarding the benchmark-specific nature of VirtuDockDL's performance and the distinction between in silico acceleration and full drug development. However, the evidence base as presented is insufficient to evaluate the rigor of the review methodology, the validity of the reported performance metrics, or the strength of the conclusions. The abstract lacks critical details on how the seven studies were selected, how data were extracted and synthesized, and whether any quality assessment was performed. The reported accuracy and AUC values for VirtuDockDL cannot be verified without benchmark specifications and comparison baselines. The conclusions, while measured, extend beyond what the abstract alone can support.
- **Who would be interested in the results, and why** Computational biologists, medicinal chemists, and researchers in drug discovery informatics would find the synthesis of AI-VS methods relevant. Those working on pandemic preparedness and antiviral development may also be interested in the proposed integration of medical informatics. However, the abstract does not provide sufficient methodological detail to serve as a practical guide, so the primary interest would be as a high-level overview rather than a technical reference.
- **Major strengths** The authors explicitly acknowledge the benchmark-specific nature of the reported performance metrics and caution against generalization. They also clarify that the acceleration applies to in silico screening, not the full experimental or clinical pathway, and that the methods did not directly lead to approval of specific antiviral drugs. These caveats demonstrate scientific restraint. The topic is timely and the scope, including multitarget screening and hybrid workflows, is relevant to current challenges in antiviral discovery.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Methodology transparency
  - **Claim pointer** The review identified seven representative studies published between 2020 and 2026, selected for relevance, methodological innovation, and clinical applicability.
  - **Evidence pointer** Methods section, abstract
  - **Concern** The abstract states that a nonsystematic search identified seven studies, but provides no details on search terms, databases queried beyond naming PubMed, Scopus, and Google Scholar, date of search, inclusion or exclusion criteria, or how relevance and methodological innovation were operationalized. The selection process is therefore not reproducible.
  - **Why it matters** For a narrative review, transparency in study selection is essential for readers to assess potential bias and the representativeness of the included evidence. Without this, the synthesis cannot be evaluated for completeness or objectivity.
  - **Resolution test** Provide a detailed search strategy, inclusion and exclusion criteria, a flow diagram of study selection, and a table summarizing the characteristics of the seven included studies in the full manuscript.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence validity
  - **Claim pointer** VirtuDockDL achieved 99% accuracy and an area under the receiver operating characteristic curve of 0.99 on benchmark datasets.
  - **Evidence pointer** Results section, abstract
  - **Concern** The abstract reports specific performance metrics for VirtuDockDL but provides no information on the benchmark datasets used, the number of targets or ligands, the comparison methods, or the statistical significance of the improvements. The authors correctly note that these values should not be generalized, but the abstract does not allow the reader to assess whether the metrics are meaningful even for the stated benchmark.
  - **Why it matters** Performance claims in computational drug discovery are highly dependent on benchmark composition and evaluation protocols. Without these details, the reported accuracy and AUC cannot be interpreted or compared with other methods, undermining the claim that the hybrid platform outperformed traditional docking.
  - **Resolution test** In the full manuscript, specify the benchmark datasets, provide baseline comparisons with traditional docking methods, report confidence intervals or error bars, and describe the evaluation protocol, including any cross-validation or external test sets.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Conclusion support
  - **Claim pointer** AI-VS has the potential to shorten computational screening timelines from years to weeks and provide scalable frameworks that may support pandemic preparedness.
  - **Evidence pointer** Conclusions section, abstract
  - **Concern** The abstract does not present any quantitative data on screening timelines before and after AI-VS implementation, nor any evidence that the described methods have been deployed in a pandemic context. The claim of shortening timelines from years to weeks appears to be an extrapolation without direct supporting data in the abstract.
  - **Why it matters** This is a central conclusion of the review. Without evidence of actual time savings or demonstrated scalability in a real pandemic scenario, the claim remains speculative and could mislead readers about the current readiness of these methods.
  - **Resolution test** Provide case studies or comparative data in the full manuscript that document screening timelines for traditional versus AI-VS approaches, and include any examples of deployment in pandemic-related drug discovery efforts.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity
  - **Affected element** Methods description
  - **Evidence pointer** Methods section, abstract
  - **Issue** The abstract lists graph neural networks, molecular dynamics simulations, ADMET profiling, and AlphaFold2 and AlphaFold3 as reviewed methods, but does not explain how these were integrated or compared across the seven studies.
  - **Required correction** Clarify in the full manuscript how each method category was assessed and whether any comparative framework was applied across studies.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Terminology precision
  - **Affected element** Conclusions
  - **Evidence pointer** Conclusions section, abstract
  - **Issue** The phrase "computational-first approaches" is vague and could be interpreted in multiple ways, including prioritization of computational methods over experimental ones or a sequential workflow.
  - **Required correction** Define the term explicitly in the full manuscript, for example, as a workflow where computational screening precedes and informs experimental validation.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Completeness
  - **Affected element** Future directions
  - **Evidence pointer** Conclusions section, abstract
  - **Issue** The future priorities listed, such as expanding chemical probe libraries and improving scoring functions, are generic and not tied to specific gaps identified in the reviewed studies.
  - **Required correction** In the full manuscript, link each future priority to a specific limitation or finding from the included studies to make the recommendations actionable.
- **Technical failings that need to be addressed before the case is established** R1-M1 (methodology transparency), R1-M2 (evidence validity), R1-M3 (conclusion support)
- **Assessment against Nature-style criteria** Originality: The topic is current but the abstract does not demonstrate a novel conceptual framework or new insights beyond existing reviews on AI in drug discovery. Scientific importance: The potential impact on pandemic preparedness is significant, but the abstract does not provide evidence that the reviewed methods have been applied in such contexts. Interdisciplinary readership: The abstract is accessible to a broad audience but lacks technical depth for specialists. Technical soundness: The reported metrics cannot be evaluated without benchmark details, and the review methodology is not reproducible. Readability for nonspecialists: The abstract is clearly written and appropriately cautious, but the lack of methodological detail limits its utility for informed readers.
- **Recommendation posture** Currently not established from the provided evidence. The abstract shows promise in topic selection and authorial caution, but the absence of methodological transparency, verifiable performance data, and direct evidence for the central timeline claim prevents a supportive recommendation. A revised manuscript with full methodological details and supporting data could change this assessment.

## Risk / unsupported claims

- The claim that AI-VS can shorten screening timelines from years to weeks is unsupported by any quantitative data in the abstract.
- The reported 99% accuracy and AUC of 0.99 for VirtuDockDL are unverifiable without benchmark dataset specifications and comparison baselines.
- The statement that molecular dynamics simulations validated binding stability is unsupported without specific examples or metrics from the reviewed studies.
- The claim that multi-target screening identified natural product inhibitors with favorable ADMET profiles is unsupported without naming the inhibitors or providing the relevant data.
- The assertion that the hybrid AI-docking platform outperformed traditional docking is unsupported without comparative results.
- The relevance and representativeness of the seven selected studies cannot be assessed due to the lack of selection criteria details.