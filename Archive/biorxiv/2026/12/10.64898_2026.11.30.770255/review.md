## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as stated in the abstract; no methods, figures, or supplementary data were provided for verification
- **Shared manuscript claim summary** The authors present a population-aware computational framework that integrates HLA class I presentation prediction, self-tolerance adjustment, and deimmunization of high-risk peptide hotspots to quantify and reduce predicted immunogenicity in de novo protein binders. They report that predicted immunogenicity varies more between generative design models than between reference populations, that RFdiffusion/ProteinMPNN binders are the most immunogenic with self-similar peptides matching A*02:01, that targeted substitutions in PD-L1 binders reduce predicted immunogenicity by 39.6% with a binding-energy penalty of 1.03 kcal/mol, and that a deimmunized PD-L1 binder reduces T-cell activation by 3.2-fold in PBMC co-culture while preserving binding-dependent cytotoxic activity.
- **Visible evidence base** Abstract text only. No figures, tables, methods, or supplementary materials were provided.
- **Missing materials affecting confidence** Full manuscript, methods descriptions, all figures and tables, computational pipeline details, HLA prediction algorithms and versions, binder sequences, experimental protocols for PBMC co-culture and cytotoxicity assays, statistical analyses, and any validation datasets.

## Reviewer
- **Overall assessment** The abstract presents a potentially valuable contribution to the field of generative protein design by introducing immunogenicity as a design objective. The conceptual framing is timely and the reported results, if fully supported, would be of interest to both computational protein engineers and immunologists. However, the abstract alone provides insufficient evidence to evaluate the technical soundness of the framework, the validity of the computational predictions, or the robustness of the experimental validation. Several claims are stated without supporting detail, and the mechanistic interpretation linking A*02:01 anchor geometry to generative design bias requires substantially more evidence than is presented here. The work is promising but not yet established from the provided material.
- **Who would be interested in the results, and why** Computational protein designers developing generative workflows for therapeutic binders would be interested in the deimmunization strategy as an additional design objective. Immunologists studying HLA presentation and T-cell responses to engineered proteins would find the population-aware framework relevant. Researchers in protein therapeutics and vaccine design would value the demonstrated trade-off between immunogenicity reduction and binding affinity. The work also speaks to the broader community concerned with translational barriers in de novo protein therapeutics.
- **Major strengths** The abstract addresses a genuine gap in generative protein design by treating immunogenicity as a quantifiable and optimizable design objective. The integration of population-specific HLA presentation, self-tolerance, and deimmunization in a single framework is conceptually novel. The reported experimental validation in PBMC co-culture, including a 3.2-fold reduction in T-cell activation with preserved cytotoxic activity, provides a functional readout beyond computational prediction. The quantitative reporting of binding-energy penalty alongside immunogenicity reduction is commendable for transparency.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** The framework integrates population-specific HLA presentation prediction, self-tolerance adjustment, and deimmunization of high-risk peptide hotspots.
  - **Evidence pointer** Abstract only; methods not provided
  - **Concern** The abstract provides no description of the computational methods, training data, or validation of the HLA presentation prediction component. It is unclear whether the framework uses established tools such as NetMHCpan or MHCflurry, how population-specificity is encoded, how self-tolerance is quantified, and how deimmunization is performed at the sequence level. Without this information, the technical soundness of the framework cannot be assessed.
  - **Why it matters** The core contribution of the work is the framework itself. If the underlying prediction methods are not validated or are used inappropriately, all downstream claims about immunogenicity reduction are compromised. The field requires reproducibility and methodological transparency for computational tools.
  - **Resolution test** Provide a detailed methods section describing the prediction algorithms, training and validation datasets, population allele frequency sources, and the deimmunization optimization procedure. Include benchmarks against experimental HLA binding data or established prediction tools.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** One to three targeted substitutions in highly immunogenic PD-L1 binders reduce predicted immunogenicity scores by 39.6% for a binding-energy penalty of 1.03 kcal/mol.
  - **Evidence pointer** Abstract only; no figures or tables provided
  - **Concern** The abstract reports a single aggregate percentage reduction and a single energy penalty value without indicating the number of binders tested, the variance across binders, the number of substitutions per binder, or how binding energy was computed. It is unclear whether the 39.6% reduction is a mean, median, or best-case value, and whether the 1.03 kcal/mol penalty is acceptable in the context of functional binding.
  - **Why it matters** The central practical claim is that deimmunization can be achieved with modest binding penalties. Without distributional data and statistical context, the robustness of this trade-off cannot be evaluated. A single favorable example would not establish the general utility of the approach.
  - **Resolution test** Provide per-binder data showing immunogenicity scores before and after deimmunization, the number and positions of substitutions, computed binding energies, and appropriate statistical measures. Include a scatter plot or table showing the trade-off across all tested binders.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** In human PBMC co-culture, a deimmunized PD-L1 binder reduced T-cell activation by 3.2 folds relative to its wild-type while preserving binding-dependent cytotoxic activity.
  - **Evidence pointer** Abstract only; experimental details not provided
  - **Concern** The abstract reports a single experimental comparison with no information on the number of donors, the number of replicates, the assay conditions, the concentration of binders used, the time course of the co-culture, or the statistical significance of the 3.2-fold reduction. The claim of preserved binding-dependent cytotoxic activity is stated without any quantitative data.
  - **Why it matters** The experimental validation is the key translational evidence that computational deimmunization translates to reduced T-cell responses. Without adequate experimental detail and statistical support, the claim cannot be distinguished from a single anecdotal observation.
  - **Resolution test** Provide full experimental methods, including donor information, replicate numbers, statistical tests, dose-response data, and quantitative cytotoxicity measurements. Include representative flow cytometry plots and dose-response curves.
  - **Concern ID** R1-M4
  - **Severity** Major
  - **Blocking** No
  - **Axis** Interpretive validity
  - **Claim pointer** RFdiffusion/ProteinMPNN binders carry the most self-similar peptides and are the most immunogenic, largely through motifs matching A*02:01, whose P2 and P9 anchors lie on the same hydrophobic face of an amphipathic α-helix, linking a motif favored by generative design to immunogenicity risk.
  - **Evidence pointer** Abstract only; structural and sequence analyses not provided
  - **Concern** The mechanistic claim linking A*02:01 anchor geometry to generative design bias is presented as a causal explanation but is supported only by a correlational observation. The abstract does not explain how the structural geometry of the α-helix relates to the sequence preferences of RFdiffusion/ProteinMPNN, nor does it provide evidence that the motif enrichment is specific to these models rather than a general property of helical binders.
  - **Why it matters** This claim is presented as a mechanistic insight that could guide future design strategies. If the link is not rigorously established, the conclusion that generative models systematically favor immunogenic motifs may be overstated and could mislead subsequent design efforts.
  - **Resolution test** Provide sequence motif enrichment analyses with appropriate statistical controls, structural models showing the A*02:01 anchor geometry, and a comparison with non-generative or alternative design methods to establish specificity.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity
  - **Affected element** Abstract wording
  - **Evidence pointer** Abstract, first sentence
  - **Issue** The phrase "immunogenicity of designed binders is rarely treated as a design objective" is vague. It is unclear whether the authors mean that immunogenicity is never considered, rarely considered explicitly, or considered only in post-hoc filtering.
  - **Required correction** Clarify the current state of the field with specific references to prior work that did or did not consider immunogenicity in design.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Reporting completeness
  - **Affected element** Statistical reporting
  - **Evidence pointer** Abstract, results statements
  - **Issue** The abstract reports "varies more between design models than between reference populations" without any statistical measure. It is unclear whether this is a qualitative observation or a quantitatively tested hypothesis.
  - **Required correction** Report the relevant statistical test and effect size, or state clearly that this is a qualitative observation.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Terminology
  - **Affected element** "3.2 folds"
  - **Evidence pointer** Abstract, experimental result
  - **Issue** The phrase "reduced T-cell activation by 3.2 folds" is imprecise. It is unclear whether this is a 3.2-fold decrease, a 68.75% reduction, or a log-scale change.
  - **Required correction** Use a consistent and unambiguous format, such as "a 3.2-fold reduction" or "a 68% decrease," and specify the metric used to measure T-cell activation.
  - **Concern ID** R1-m4
  - **Severity** Minor
  - **Axis** Scope clarity
  - **Affected element** "345 binders from three generative workflows"
  - **Evidence pointer** Abstract, results
  - **Issue** The abstract does not specify which three generative workflows are included beyond RFdiffusion/ProteinMPNN. The identity of the third workflow is unclear.
  - **Required correction** Name all three generative workflows explicitly in the abstract or methods.
- **Technical failings that need to be addressed before the case is established** R1-M1 (framework methodology not described), R1-M2 (deimmunization trade-off lacks statistical context), R1-M3 (experimental validation lacks detail and statistical support). R1-M4 is a major interpretive concern but is not strictly a technical failing; it requires additional analysis rather than correction of methodology.
- **Assessment against Nature-style criteria**  
  *Originality*: The concept of treating immunogenicity as a design objective in generative protein design is original and addresses a real gap. The integration of population-aware HLA prediction with deimmunization is not previously described in the abstract's context.  
  *Scientific importance*: If the claims are fully supported, the work would have substantial importance for the therapeutic protein design field, potentially influencing how generative workflows are evaluated and optimized. The demonstrated trade-off between immunogenicity and binding is practically relevant.  
  *Interdisciplinary readership*: The work bridges computational protein design, immunology, and therapeutic development. The abstract is written in a way that is accessible to specialists in each field, though the mechanistic structural claim may require more context for non-structural biologists.  
  *Technical soundness*: Cannot be assessed from the abstract alone. The lack of methodological detail and statistical reporting prevents evaluation of the computational and experimental rigor.  
  *Readability for nonspecialists*: The abstract is generally readable, but terms such as "P2 and P9 anchors" and "amphipathic α-helix" assume structural immunology knowledge. The key results are stated clearly.
- **Recommendation posture** Supportive if technical concerns are resolved. The conceptual contribution is valuable and the reported results are promising, but the current abstract-level evidence is insufficient to establish the claims. Full methods, statistical analyses, and experimental details are required before the case can be considered established.

## Risk / unsupported claims
- The claim that "HLA presentation, self-similarity, and population coverage have never been simultaneously addressed for these binders" is a strong statement of novelty that cannot be verified from the abstract alone and may be difficult to substantiate.
- The mechanistic link between A*02:01 anchor geometry and generative design bias (R1-M4) is presented as causal but is supported only by correlation.
- The quantitative values (39.6% reduction, 1.03 kcal/mol penalty, 3.2-fold reduction) are reported without statistical context or variance, making them unverifiable.
- The claim that "HLA-I immunogenicity is therefore an actionable design objective" is a general conclusion drawn from a single experimental example and a computational analysis whose robustness is not established.
- The statement that "predicted immunogenicity varies more between design models than between reference populations" is presented without supporting data or statistical testing.