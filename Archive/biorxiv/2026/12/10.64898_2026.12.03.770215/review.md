## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no figures, tables, methods, or supplementary materials were provided
- **Shared manuscript claim summary** The authors present Aria, an instruction-tuned protein language model based on Llama-3.1-8B-Instruct, trained on 350k Swiss-Prot proteins with prompts containing random subsets of thirteen physicochemical, developability, structural, and functional descriptors. They claim improved adherence to directly computable properties on cluster-separated evaluation proteins, prompt-dependent gains, partial Pfam-domain recovery that scales with family exposure, and substantial but family-local improvements in domain recovery and predicted structural similarity after natural-sequence-anchored direct preference optimization (DPO) or step-matched continued supervised training.
- **Visible evidence base** Abstract text only. No quantitative results beyond selected point estimates (mean ESMFold pLDDT increase of 8.2 points in PF00416; domain recovery increases of 28.7-43.6 percentage points across three families after three DPO rounds; step-matched continued supervised training producing comparable improvements). No figures, tables, statistical tests, or methodological details are visible.
- **Missing materials affecting confidence** Full manuscript, all figures and tables, training and evaluation protocols, descriptor definitions, cluster-separation methodology, DPO implementation details, baseline comparisons, statistical significance testing, and any ablation or sensitivity analyses. The absence of these materials substantially limits the ability to verify the core claims.

## Reviewer
- **Overall assessment** The abstract describes a potentially useful contribution to protein language model controllability, with a sensible two-stage approach combining broad instruction tuning with family-targeted post-training. However, the evidence base provided is too thin to establish the central claims. Key quantitative results are presented without confidence intervals, statistical tests, or comparison to appropriate baselines. The claim that gains are "largely family-local" is presented as a limitation but is not contextualized against alternative approaches. The work may be of interest to the protein engineering and machine learning communities, but the current abstract does not provide sufficient evidence to assess technical soundness or generalizability.
- **Who would be interested in the results, and why** Researchers in protein engineering, computational biology, and machine learning for biology would be interested in the demonstrated ability to control multiple protein properties via instruction tuning and the family-targeted post-training approach. Those working on protein language models, directed evolution, and de novo protein design would find the domain recovery results relevant. The use of DPO on natural-sequence anchors may also interest the broader alignment and preference optimization community.
- **Major strengths** The two-stage design (broad instruction tuning followed by family-targeted post-training) is conceptually clear and addresses a recognized limitation in protein generation. The use of cluster-separated evaluation proteins suggests attention to generalization rather than memorization. The inclusion of prompt-mismatch controls to demonstrate that gains depend on the requested specification is a good experimental practice. The comparison between DPO and step-matched continued supervised training is a useful control for isolating the effect of the optimization objective.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
  - R1-M4
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1 (lack of statistical reporting), R1-M2 (insufficient baseline comparisons), R1-M3 (unclear evaluation of domain recovery), R1-M4 (limited generalizability evidence)
- **Assessment against Nature-style criteria** Originality: moderate. The combination of instruction tuning with family-targeted DPO is not entirely novel but the specific application to protein domain recovery may offer a new angle. Scientific importance: potentially high if the claims hold, as reliable multi-property control is a known bottleneck in protein generation. Interdisciplinary readership: the abstract is accessible to both machine learning and biology audiences, though some domain-specific terms (e.g., Pfam, ESMFold, pLDDT) are used without definition. Technical soundness: cannot be assessed from the abstract alone; the lack of statistical detail and baselines is a significant concern. Readability for nonspecialists: the abstract is reasonably clear but assumes familiarity with protein language models and structural prediction metrics.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Statistical rigor
- **Claim pointer** "One optimization stage raises mean ESMFold pLDDT by 8.2 points in PF00416" and "requested-domain recovery increases by 28.7-43.6 percentage points after three rounds, averaged across two training seeds"
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract reports point estimates without confidence intervals, standard deviations, or statistical significance tests. The "averaged across two training seeds" statement for the 28.7-43.6 percentage point range does not indicate the spread between seeds, which is critical for assessing reliability. The 8.2-point pLDDT increase is presented without any measure of variance or the number of proteins evaluated.
- **Why it matters** Without measures of uncertainty, the reader cannot determine whether the observed improvements are robust or could arise from noise, particularly given the small number of families tested (three optimized, six for generalization). Nature-style reporting requires effect sizes with appropriate uncertainty quantification.
- **Resolution test** Provide per-seed results, confidence intervals or standard deviations, and statistical tests (e.g., paired tests against the supervised baseline) for all reported improvements. Report the number of evaluation proteins per family.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Baseline adequacy
- **Claim pointer** "Aria improves adherence across directly measurable properties" and "family-targeted post-training provides substantial, but largely family-local, gains"
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract does not specify the baseline against which Aria's improvements are measured. It is unclear whether the comparison is against the base Llama-3.1-8B-Instruct model, a randomly initialized model, or an existing protein language model. Similarly, the family-targeted post-training gains are not compared to alternative post-training methods (e.g., standard fine-tuning on family sequences, or retrieval-augmented generation).
- **Why it matters** Without a clearly defined and appropriate baseline, the claimed improvements cannot be attributed to the proposed method. The "largely family-local" conclusion requires comparison to methods that might achieve more generalizable gains.
- **Resolution test** Clearly state the baseline model(s) used for all comparisons. Add comparisons to at least one established protein language model and one alternative post-training approach. Report performance of the base model on the same evaluation tasks.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Evaluation validity
- **Claim pointer** "Exact Pfam-domain recovery remains difficult and increases with family exposure" and "requested-domain recovery increases by 28.7-43.6 percentage points"
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract does not define how "exact Pfam-domain recovery" is measured. It is unclear whether this refers to full-length domain matches, partial overlaps, or HMM-based scoring. The relationship between "family exposure" and recovery is stated qualitatively without quantitative support. The domain recovery metric for the post-training results is also not defined, and it is unclear whether the same metric is used across all families.
- **Why it matters** Ambiguous evaluation metrics prevent replication and make it impossible to interpret the magnitude of the reported improvements. The claim that recovery "increases with family exposure" needs a quantitative demonstration to be meaningful.
- **Resolution test** Provide precise definitions of all evaluation metrics, including how domain recovery is computed (e.g., HMMER bit score thresholds, overlap criteria). Show a quantitative relationship between family exposure (e.g., number of training sequences) and recovery rate.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Generalizability
- **Claim pointer** "Applying the resulting family-specific adapters to six families not used for post-training does not consistently improve target-domain recovery over the supervised model"
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract reports a negative result for generalization to six held-out families but provides no details on which families were tested, how they were selected, or the magnitude and direction of the inconsistent results. The claim that gains are "largely family-local" is based on this single observation.
- **Why it matters** The generalizability of the post-training approach is a central claim of the paper. Without details on the held-out families and the variability of results, the reader cannot assess whether the approach has any utility beyond the trained families.
- **Resolution test** Report per-family results for all six held-out families, including the range of performance differences relative to the supervised model. Describe the selection criteria for these families and their relationship to the training families.

## Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Descriptor definition
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract states that thirteen descriptors are used but only lists six as "directly computable" and mentions "predictors of topology and domain identity" without specifying the remaining descriptors.
- **Required correction** List all thirteen descriptors explicitly and clarify which are directly computable versus predicted.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Training data description
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract states "350k Swiss-Prot proteins" but does not specify the version of Swiss-Prot, the date of access, or the filtering criteria used to select these proteins.
- **Required correction** Provide the Swiss-Prot release version and a description of any filtering steps applied.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Terminology
- **Affected element** "Natural-sequence-anchored direct preference optimization"
- **Evidence pointer** Abstract, location not provided
- **Issue** The term "natural-sequence-anchored" is not defined. It is unclear whether this refers to using natural sequences as preferred outputs in DPO, or some other anchoring mechanism.
- **Required correction** Define this term explicitly in the methods or abstract.

## Risk / unsupported claims
- The claim that Aria "can acquire broad protein-property control without protein-specific pretraining" is not fully supported by the abstract, as the comparison to protein-specific pretraining is not shown.
- The claim that "step-matched continued supervised training on the same preferred natural sequences produces comparable improvements" is presented without quantitative support or statistical comparison to the DPO results.
- The statement that "differences in specification adherence vary across families" is vague and not quantified.
- The overall conclusion that gains are "substantial, but largely family-local" is based on a single negative generalization result and lacks supporting detail.
- All quantitative claims (8.2-point pLDDT increase, 28.7-43.6 percentage point recovery increases) are unsupported by uncertainty measures or statistical tests in the provided material.