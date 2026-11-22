## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no figures, tables, methods, or supplementary materials were provided
- **Shared manuscript claim summary** The authors used molecular dynamics simulations and phylogenetic inference to study HIV-1 integrase variants carrying drug-resistance mutations. They report that drug-resistance mutations generally have marginal effects on folding stability and protein-DNA interactions, that some mutations alter catalytic site geometry and loop flexibility, that folding stability and DNA-binding affinity fluctuate over evolutionary timescales, and that integrase evolves under marginal stability that permits structural variation while preserving essential activity.
- **Visible evidence base** Abstract text only; no quantitative results, simulation details, phylogenetic data, or statistical analyses are visible
- **Missing materials affecting confidence** Full manuscript, methods, figures, tables, simulation parameters, phylogenetic trees, statistical tests, and any quantitative measures of stability or binding affinity

## Reviewer
- **Overall assessment** The abstract presents a plausible and potentially interesting hypothesis about the evolutionary constraints acting on HIV-1 integrase, but the evidence base visible in the abstract is insufficient to evaluate the strength of the claims. The central conclusions about marginal stability, the effects of drug-resistance mutations, and the evolutionary dynamics of biophysical properties are stated without quantitative support. The work may be of interest to the virology and evolutionary biology communities, but the case is not established from the supplied material.
- **Who would be interested in the results, and why** Researchers studying HIV-1 evolution and drug resistance, computational biophysicists interested in protein stability and fitness landscapes, and evolutionary biologists concerned with the interplay between structural constraints and adaptive evolution. The potential link between biophysical properties and the fixation of drug-resistance mutations could inform treatment strategy design.
- **Major strengths** The abstract addresses a clinically relevant problem with a multidisciplinary approach combining molecular dynamics and phylogenetics. The focus on marginal stability as a framework for understanding viral evolution is conceptually appealing. The authors acknowledge that drug-resistance mutations can have heterogeneous effects, which suggests a nuanced interpretation rather than a blanket statement.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** The absence of any quantitative data in the abstract means that the central claims about the magnitude of stability changes, the extent of binding affinity alterations, and the statistical significance of evolutionary fluctuations cannot be assessed. The simulation methodology and phylogenetic inference approach are not described, so the reliability of the results cannot be evaluated.
- **Assessment against Nature-style criteria** Originality: the concept of marginal stability in viral proteins is not entirely new, but its application to HIV-1 integrase with a combined simulation and phylogenetic approach has some novelty. Scientific importance: the topic is clinically relevant, but the abstract does not demonstrate that the findings change current understanding of drug resistance mechanisms. Interdisciplinary readership: the work could appeal to virologists, biophysicists, and evolutionary biologists, but the abstract is written at a level that assumes familiarity with both molecular dynamics and phylogenetics. Technical soundness: cannot be evaluated from the abstract alone. Readability for nonspecialists: the abstract is reasonably clear but uses field-specific terminology without sufficient context.
- **Recommendation posture** Currently not established from the provided evidence. The abstract suggests a potentially valuable study, but the claims require substantial quantitative and methodological support that is not visible in the supplied material.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The authors claim that drug-resistance mutations generally altered protein folding stability and protein-DNA interactions to a marginal extent.
- **Evidence pointer** Abstract text; location not provided
- **Concern** The abstract provides no quantitative measures of folding stability or binding affinity changes. Terms such as "marginal extent" are subjective without numerical values, confidence intervals, or comparisons to a control set of non-drug-resistance mutations.
- **Why it matters** The central conclusion that drug-resistance mutations are tolerated because they have small biophysical effects depends entirely on the magnitude of these effects. Without quantitative data, the reader cannot judge whether the effects are truly marginal or whether the interpretation is driven by arbitrary thresholds.
- **Resolution test** Provide numerical values for folding stability changes (for example, free energy differences) and binding affinity changes for each variant, with appropriate statistical comparisons to wild-type and to non-drug-resistance mutations.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological transparency
- **Claim pointer** The authors state that they used long molecular dynamics simulations combined with protein phylogenetic inference.
- **Evidence pointer** Abstract text; location not provided
- **Concern** No details are given about the simulation length, force field, system setup, number of replicas, convergence criteria, or the phylogenetic methods and sequence dataset used. The phrase "long molecular dynamics simulations" is undefined, and the reliability of the evolutionary inferences cannot be assessed.
- **Why it matters** Molecular dynamics results are highly sensitive to simulation parameters and convergence. Phylogenetic inference depends on alignment quality, substitution models, and sampling. Without these details, the technical soundness of the work cannot be evaluated, and the conclusions may not be reproducible.
- **Resolution test** Describe the simulation and phylogenetic protocols in sufficient detail in the methods section, including software versions, parameters, validation steps, and convergence assessments.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Claim support
- **Claim pointer** The authors claim that over long evolutionary timescales, temporal fluctuations in folding stability and DNA-binding affinity were observed, potentially driven by alternating diversification and selection regimes.
- **Evidence pointer** Abstract text; location not provided
- **Concern** The abstract does not present any data showing temporal fluctuations, nor any analysis linking these fluctuations to diversification and selection regimes. The word "potentially" indicates speculation, but the claim is presented as a finding.
- **Why it matters** This claim is central to the conclusion that integrase evolves under marginal stability. Without evidence of fluctuations and a statistical framework linking them to evolutionary processes, the claim remains unsupported speculation.
- **Resolution test** Show time-resolved measurements or ancestral reconstructions of stability and binding affinity across the phylogeny, with statistical tests demonstrating that fluctuations exceed what would be expected under neutral evolution.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Definition of drug-resistance mutations
- **Evidence pointer** Abstract text; location not provided
- **Issue** The abstract refers to "common DRMs" but does not specify which mutations were studied or how they were selected.
- **Required correction** List the specific mutations analyzed and justify their selection as common drug-resistance mutations.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Interpretive caution
- **Affected element** Statement about catalytic site geometry
- **Evidence pointer** Abstract text; location not provided
- **Issue** The claim that several drug-resistance mutations altered catalytic site geometry, including magnesium coordination and loop flexibility, is presented without indicating whether these changes are predicted to be functionally consequential.
- **Required correction** Clarify whether the observed geometric changes are associated with predicted or measured changes in enzymatic activity, and distinguish structural changes from functional effects.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Generalizability
- **Affected element** Conclusion about marginal stability
- **Evidence pointer** Abstract text; location not provided
- **Issue** The conclusion that HIV-1 integrase evolves under marginal stability is based on a limited set of variants and simulation conditions, but the abstract presents it as a general property.
- **Required correction** Qualify the conclusion by noting the scope of the analysis and the need for experimental validation across a broader range of variants.

## Risk / unsupported claims
- The claim that drug-resistance mutations generally have marginal effects on folding stability and protein-DNA interactions is unsupported without quantitative data.
- The claim that temporal fluctuations in stability and binding affinity occur over evolutionary timescales is unsupported without time-resolved data.
- The claim that integrase evolves under marginal stability is an interpretation that extends beyond the visible evidence.
- The claim that the combined approach provides a robust framework for understanding structural constraints on adaptive mutations is an assertion not demonstrated in the abstract.
- The statement that drug-resistance mutations can tolerate structural changes while maintaining stability and function is not directly supported by any visible quantitative result.