## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no access to full text, figures, tables, or supplementary materials
- **Shared manuscript claim summary** The authors use single-molecule optical tweezers, intramolecular cross-linking, and molecular dynamics simulations to study the folding and mechanical stability of DHR14R, a de novo designed helical repeat protein. They report that unfolding proceeds from the N-terminus through discrete intermediates, refolding initiates via a three-helix seed rather than a complete two-helix repeat, preformed terminal interfaces accelerate folding, and stabilizing both termini eliminates low-force terminal fraying and more than doubles mechanical stability. They conclude that mechanical stability in modular repeat proteins is pathway-limited and that intramolecular cross-linking can rationally reshape folding landscapes.
- **Visible evidence base** Abstract text only; no figures, tables, methods details, simulation parameters, or statistical analyses provided
- **Missing materials affecting confidence** Full manuscript, all figures and tables, experimental protocols, cross-link positions and chemistries, optical tweezers force calibration details, MD simulation force fields and sampling times, replicate numbers, error bars, and statistical tests

## Reviewer
- **Overall assessment** The abstract presents a conceptually interesting and potentially significant finding that mechanical stability in designed repeat proteins is pathway-limited rather than purely structure-determined. The combination of experimental and computational approaches is appropriate and timely. However, the abstract alone provides insufficient quantitative detail to evaluate the robustness of the central claims. Several key assertions, particularly regarding the identity of the elementary folding unit and the mechanism of stability enhancement, require supporting data that are not visible in the supplied material. The work is likely to interest the protein design and single-molecule biophysics communities, but the case as presented is not fully established.
- **Who would be interested in the results, and why** Researchers in de novo protein design, single-molecule force spectroscopy, and protein folding biophysics would find these results relevant. The claim that mechanical stability can be rationally reshaped via cross-linking has potential implications for designing mechanically robust protein-based materials and for understanding how modular proteins respond to force in biological contexts.
- **Major strengths** The study addresses a fundamental question about the relationship between modular architecture and folding dynamics. The use of site-specific cross-linking to impose boundary conditions is an elegant experimental strategy. The combination of optical tweezers and MD simulations provides complementary perspectives. The finding that the structural repeat is not the elementary cooperative folding unit challenges a common assumption in the repeat protein field.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** "DHR14R unfolds reversibly from its mechanically weakest boundary, the N-terminus, through a series of discrete intermediates."
  - **Evidence pointer** Abstract only; location not provided
  - **Concern** The abstract states that unfolding proceeds through discrete intermediates but provides no information on the number of intermediates, their structural identities, or the force ranges over which they are populated. No representative force-extension curves, dwell-time distributions, or kinetic rate constants are shown.
  - **Why it matters** The existence and nature of discrete intermediates are central to the claim that folding is pathway-limited. Without quantitative characterization of these intermediates, the reader cannot assess whether the observed behavior is specific to DHR14R or generalizable.
  - **Resolution test** Provide representative force-extension traces, intermediate state populations as a function of force, and kinetic rate constants with error estimates. Show that the observed intermediates are reproducible across multiple molecules and loading rates.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** "Refolding begins with the formation of a three-helix seed rather than a complete two-helix repeat, showing that the structural repeat is not the elementary cooperative folding unit."
  - **Evidence pointer** Abstract only; location not provided
  - **Concern** The claim that a three-helix seed forms before a complete two-helix repeat is a strong structural statement. The abstract does not describe how this seed was identified, whether by MD simulation, by cross-linking patterns, or by kinetic modeling. No structural coordinates, contact maps, or free-energy profiles are provided.
  - **Why it matters** This claim directly challenges the prevailing view that repeat proteins fold repeat-by-repeat. If the evidence is primarily from MD simulations, the force field and sampling methodology must be described to assess reliability. If from experiments, the observable that reports on the three-helix seed must be specified.
  - **Resolution test** Show the experimental observable or simulation analysis that distinguishes a three-helix seed from a two-helix repeat. Provide free-energy surfaces or contact probability maps. Describe the MD force field, simulation length, and convergence criteria.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** "Stabilizing both termini eliminates the low-force terminal-fraying pathway and forces disruption of internal interfaces, increasing mechanical stability more than 2-fold."
  - **Evidence pointer** Abstract only; location not provided
  - **Concern** The abstract reports a greater than 2-fold increase in mechanical stability but does not provide the absolute rupture forces, the number of cross-links introduced, their positions, or the comparison to the unmodified protein. The phrase "more than 2-fold" is imprecise and cannot be evaluated without numerical values.
  - **Why it matters** The magnitude of the stability increase is a key quantitative result. Without absolute values and statistical comparisons, the reader cannot judge whether the effect is robust or within experimental noise.
  - **Resolution test** Report mean rupture forces with standard errors for the unmodified and cross-linked proteins, the number of independent measurements, and the statistical test used. Specify the cross-link positions and chemistries.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity
  - **Affected element** Terminology
  - **Evidence pointer** Abstract; location not provided
  - **Issue** The term "deep-learning-redesigned sequence" is used without specifying the design method or the extent of sequence redesign relative to the parent DHR14 sequence.
  - **Required correction** Briefly state the design method and the sequence identity between the redesigned and parent proteins.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Reproducibility
  - **Affected element** Methods description
  - **Evidence pointer** Abstract; location not provided
  - **Issue** The abstract mentions "intramolecular cross-linking" but does not specify the cross-linking chemistry, the residues targeted, or whether the cross-links are reversible.
  - **Required correction** Provide the cross-linking reagent, the target residue pair, and the reversibility of the linkage in the methods summary.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Generalizability
  - **Affected element** Scope of conclusions
  - **Evidence pointer** Abstract; location not provided
  - **Issue** The conclusion that "mechanical stability in a modular repeat protein is pathway-limited" is based on a single protein construct. The abstract does not discuss whether this principle is expected to hold for other repeat proteins with different architectures.
  - **Required correction** Add a sentence in the discussion acknowledging the limitation of a single construct and stating whether the authors expect the principle to generalize.
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3. The central claims regarding discrete intermediates, the three-helix seed, and the quantitative stability increase are not supported by the visible evidence. Without the full data, the case is not established.

## Assessment against Nature-style criteria
- **Originality** The claim that the structural repeat is not the elementary cooperative folding unit in a designed repeat protein is conceptually novel and challenges an existing assumption. The use of cross-linking to reroute folding pathways is an original experimental strategy.
- **Scientific importance** If fully supported, the findings would advance understanding of how modular proteins fold and respond to mechanical force, with implications for protein design and mechanobiology. The importance is moderate to high within the biophysics and protein design communities.
- **Interdisciplinary readership** The topic bridges protein design, single-molecule biophysics, and computational biology. The abstract is written in a way that is accessible to specialists in these fields, but the lack of quantitative detail limits broader accessibility.
- **Technical soundness** The combination of optical tweezers, cross-linking, and MD is appropriate. However, the abstract does not provide enough methodological detail to assess technical soundness. The absence of force values, statistical analyses, and simulation parameters is a significant gap.
- **Readability for nonspecialists** The abstract is clearly written and the logical flow is easy to follow. However, terms such as "three-helix seed" and "terminal-fraying pathway" are introduced without definition, which may hinder nonspecialist comprehension.

## Recommendation posture
Supportive if technical concerns are resolved. The conceptual framework is promising and the experimental strategy is elegant, but the abstract alone does not provide sufficient quantitative evidence to establish the central claims. Full data on intermediates, the refolding seed, and the stability increase are required before the case can be considered established.

## Risk / unsupported claims
- The claim that "the structural repeat is not the elementary cooperative folding unit" is unsupported in the abstract because the observable that distinguishes a three-helix seed from a two-helix repeat is not described.
- The claim that "mechanical stability is pathway-limited rather than simply determined by local structure stability" is a reasonable interpretation but is not directly testable from the abstract data.
- The claim that "intramolecular cross-linking is a strategy for rationally reshaping folding landscapes" is presented as a general conclusion but is based on a single protein system.
- The quantitative claim of "more than 2-fold" increase in mechanical stability is not evaluable without absolute force values and statistical comparisons.
- The reversibility of unfolding and refolding is stated but not supported by any kinetic or thermodynamic data in the abstract.