## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as presented in the abstract; no access to methods, figures, tables, or supplementary data
- **Shared manuscript claim summary** The authors report systematic identification of previously unrecognized protein domains in Swiss-Prot proteins by combining DPAM-based low-confidence domain detection, structural similarity searches, and manual inspection of AlphaFold models. They present eight representative examples of novel or expanded domains and argue that expert-guided structural analysis reveals domain diversity invisible to sequence-based methods.
- **Visible evidence base** Abstract text only; no figures, tables, methods section, or supplementary materials provided
- **Missing materials affecting confidence** Full methods, all structural similarity search parameters and thresholds, complete list of identified domains, validation statistics, false discovery rate estimates, alignments or structural overlays for the representative examples, and any comparison against existing domain databases

## Reviewer
- **Overall assessment** The abstract presents a plausible and potentially valuable approach to domain discovery using AlphaFold structures, with an impressive set of representative examples. However, the evidence base available for review is limited to the abstract, which precludes verification of the central claims. The core assertion that these domains are genuinely "previously unrecognized" and functionally meaningful requires detailed structural and evolutionary evidence that is not visible here. The work is likely of interest to the protein evolution and annotation communities, but the case as presented is not fully established from the supplied material.
- **Who would be interested in the results, and why** Structural biologists, protein evolution researchers, and developers of protein annotation resources would be interested. The work directly addresses the challenge of completing domain annotation in well-curated databases, and the specific examples could inform functional studies of the affected proteins. Curators of ECOD, SCOP, and Pfam may also find the results relevant for updating classification schemes.
- **Major strengths** The study addresses a timely and important problem, namely the under-annotation of protein domains despite decades of curation. The use of AlphaFold predictions to revisit Swiss-Prot annotations is a logical and forward-looking approach. The representative examples span diverse protein families and suggest broad applicability. The emphasis on expert manual inspection as a complement to automated methods is scientifically sound and aligns with best practices in structural classification.
- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3  
  - R1-M4
- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3
- **Assessment against Nature-style criteria**  
  - Originality: The approach of using AlphaFold models to discover new domains is not entirely novel, as several groups have proposed structure-based domain discovery, but the systematic application to Swiss-Prot with DPAM is a distinctive angle. The specific domain examples appear new, though this cannot be fully verified from the abstract.  
  - Scientific importance: The claim that curated databases still harbor undiscovered domains is significant for the field, and if substantiated, the work would have broad implications for protein annotation. However, the importance is contingent on the robustness of the evidence.  
  - Interdisciplinary readership: The topic bridges structural biology, bioinformatics, and evolutionary biology, and the findings could appeal to a broad audience. The abstract is written in a way that is accessible to nonspecialists, though some domain-specific terminology is used without explanation.  
  - Technical soundness: Cannot be assessed from the abstract alone. The lack of methodological detail and validation statistics is a major limitation for this review.  
  - Readability for nonspecialists: The abstract is generally clear, but the list of eight domain examples is dense and may overwhelm readers unfamiliar with the specific protein families. A figure or table summarizing the examples would improve accessibility.
- **Recommendation posture** Currently not established from the provided evidence. The abstract is promising, but the central claims require full manuscript review. I would be supportive if the technical concerns regarding validation, novelty confirmation, and methodological transparency are resolved in the full paper.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Evidence sufficiency  
- **Claim pointer** The authors claim to have identified "multiple previously unrecognized protein domains in well-studied proteins" and present eight representative examples.  
- **Evidence pointer** Abstract only; no figures or tables provided  
- **Concern** The abstract provides no quantitative or visual evidence for any of the eight claimed domain discoveries. There are no structural overlays, sequence alignments, similarity scores, or statistical measures that would allow a reader to assess whether these domains are genuinely novel or merely divergent variants of known families. The term "previously unrecognized" is used without specifying the search strategy against existing databases (e.g., Pfam, SCOP, ECOD, CATH) or the thresholds used to define novelty.  
- **Why it matters** The central claim of the paper rests on the novelty of the identified domains. Without evidence that these regions were absent from all existing domain databases and that the structural similarity to known domains is statistically significant, the claim cannot be evaluated. Overclaiming novelty is a common pitfall in structure-based discovery, and the abstract does not preempt this concern.  
- **Resolution test** In the full manuscript, the authors should provide for each example: (1) the results of searches against all major domain databases with explicit thresholds, (2) structural alignments with RMSD and coverage statistics, (3) sequence identity and similarity values to the closest known domains, and (4) a clear statement of the criteria used to define "previously unrecognized."

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Methodological transparency  
- **Claim pointer** The authors state they used "a combination of automated filtering, structural similarity searches, and detailed manual inspection" to identify the domains.  
- **Evidence pointer** Abstract only; methods section not provided  
- **Concern** The abstract does not describe the automated filtering criteria, the structural similarity search tool and database used, the thresholds for significance, or the protocol for manual inspection. Without this information, the reproducibility of the approach is impossible to assess. The balance between automated and manual steps is also unclear, which matters for estimating the scalability and objectivity of the method.  
- **Why it matters** For a study that proposes a workflow for domain discovery, methodological transparency is essential. Readers need to know how many candidates were initially identified, how many survived each filtering step, and how the manual inspection was conducted to avoid confirmation bias. The lack of these details in the abstract is not fatal, but it is a blocking issue for the current assessment.  
- **Resolution test** The full methods should include a step-by-step description of the pipeline, including the number of DPAM low-confidence domains analyzed, the filtering criteria (e.g., length, confidence score thresholds), the structural search tool (e.g., Dali, Foldseek) and its parameters, and the manual inspection protocol. A flowchart or table summarizing the funnel from initial candidates to final confirmed domains would be helpful.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Validation and false discovery  
- **Claim pointer** The authors imply that the identified domains are biologically meaningful, suggesting "functional hypotheses" for the examples.  
- **Evidence pointer** Abstract only; no validation data provided  
- **Concern** The abstract does not report any validation of the predicted domains beyond structural similarity. There is no mention of experimental evidence, conservation analysis across species, co-evolution data, or functional assays. The claim that these domains "can uncover... functional hypotheses" is speculative without such validation. Additionally, the false discovery rate of the approach is not addressed; it is unclear how many candidate domains were examined and rejected, and whether the eight examples are representative of a larger set or a small fraction of a much larger candidate pool.  
- **Why it matters** Structural similarity alone does not establish biological relevance. Domains can be structurally similar but functionally unrelated, and the abstract does not provide evidence that the identified domains are conserved, functionally constrained, or likely to play a role in the host proteins. The lack of false discovery analysis also raises concerns about the reliability of the method.  
- **Resolution test** The full manuscript should include conservation analysis (e.g., multiple sequence alignments showing conserved residues), phylogenetic distribution of the predicted domains, and, where possible, experimental or literature-based support for functional hypotheses. The authors should also report the total number of candidates identified and the proportion that were confirmed, to allow assessment of the method's precision.

- **Concern ID** R1-M4  
- **Severity** Major  
- **Blocking** No  
- **Axis** Generalizability  
- **Claim pointer** The authors state that "even the most thoroughly curated protein datasets harbor undiscovered domain diversity."  
- **Evidence pointer** Abstract only; no systematic statistics provided  
- **Concern** The abstract presents eight examples but does not provide any estimate of how many new domains might exist in Swiss-Prot or what fraction of DPAM low-confidence domains yielded novel findings. The claim about "undiscovered domain diversity" is qualitative and may not be representative of the entire dataset. It is unclear whether the eight examples are the total number of discoveries or a selected subset of a larger set.  
- **Why it matters** The broader significance of the work depends on the scale of the discovery. If only eight new domains were found in the entire Swiss-Prot set, the impact is modest. If the authors identified dozens or hundreds, the claim of "undiscovered diversity" is more compelling. The abstract does not provide this context.  
- **Resolution test** The full manuscript should report the total number of novel domains identified, the number of protein families affected, and the proportion of DPAM low-confidence domains that led to new discoveries. A summary statistic, such as "X new domains identified across Y protein families," would strengthen the generalizability claim.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** List of representative examples  
- **Evidence pointer** Abstract, second paragraph  
- **Issue** The list of eight domain examples is dense and presented without context. Readers unfamiliar with the specific proteins (e.g., MdoB, ribonuclease Y, Neuferricin) may struggle to appreciate the significance of each discovery.  
- **Required correction** In the full manuscript, consider presenting the examples in a table with columns for protein name, organism, domain name, closest known domain, and the evidence supporting novelty. In the abstract, a figure or a more structured summary would improve readability.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Terminology  
- **Affected element** "low-confidence domains identified by DPAM"  
- **Evidence pointer** Abstract, first paragraph  
- **Issue** The term "low-confidence domains" is not defined. It is unclear whether this refers to low structural confidence (e.g., pLDDT scores) or low confidence in domain assignment.  
- **Required Correction** Define the term explicitly in the full manuscript, and in the abstract, add a brief parenthetical clarification, such as "low-confidence domains (i.e., regions with uncertain domain assignment or low model confidence)."

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Completeness  
- **Affected element** Functional hypotheses  
- **Evidence pointer** Abstract, second paragraph  
- **Issue** The abstract mentions "functional hypotheses" but does not provide any example of what these hypotheses are. This is a missed opportunity to illustrate the biological relevance of the findings.  
- **Required Correction** In the full manuscript, include a section or table describing the proposed functional hypotheses for each new domain, with supporting evidence. In the abstract, consider adding one concrete example of a functional hypothesis to strengthen the impact.

## Risk / unsupported claims
- The claim that the identified domains are "previously unrecognized" is unsupported without evidence of exhaustive searches against existing domain databases.
- The claim that the domains "can uncover... functional hypotheses" is unsupported without conservation or experimental data.
- The claim that "even the most thoroughly curated protein datasets harbor undiscovered domain diversity" is a generalization that cannot be evaluated without systematic statistics on the total number of discoveries.
- The representative examples are presented without any structural or sequence evidence, making them unverifiable from the abstract.
- The methodological approach is described only at a high level, and its reproducibility cannot be assessed.