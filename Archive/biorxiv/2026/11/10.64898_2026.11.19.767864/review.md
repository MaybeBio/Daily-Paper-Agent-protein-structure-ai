## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no methods, figures, tables, or supplementary material were provided
- **Shared manuscript claim summary** The authors report that a modified GROMACS build with GPU handling of OPC virtual sites (Optimized) matches the official release (Reference) in accuracy and physical behavior, while achieving a 1.57-1.66-fold speed-up in a membrane-protein system, with no observed changes in protein folding or water properties.
- **Visible evidence base** Abstract text only; no numerical data beyond those stated, no statistical details, no system setup descriptions, no benchmark methodology
- **Missing materials affecting confidence** Full methods, force field parameters, simulation protocols, error analysis, benchmark hardware and software configurations, statistical test details, and all figures/tables

## Reviewer
- **Overall assessment** The abstract presents a potentially useful technical validation of an experimental GPU feature for OPC water in GROMACS. The reported speed-up is substantial and the accuracy checks are appropriate in scope. However, the evidence as presented is insufficient to fully establish the claim that GPU handling produces no altered physical behavior, particularly given the small number of replicates, the lack of methodological detail, and the absence of any analysis of long-timescale or large-system behavior beyond a single membrane protein. The work is of interest to the MD simulation community but requires more rigorous validation and reporting before the case is fully made.
- **Who would be interested in the results, and why** Researchers using GROMACS for MD simulations of proteins and membranes, especially those employing the ff19SB force field with OPC water, would be interested because the reported speed-up directly addresses a known performance bottleneck. Developers of MD software and GPU-accelerated simulation tools would also find the validation relevant. The results could influence practical simulation choices in structural biology and drug discovery.
- **Major strengths** The study addresses a specific and well-defined technical problem (GPU handling of virtual sites for OPC water) that is of practical importance. The validation includes multiple physical properties (density, diffusion, dielectric constant, hydration shell) and a protein folding test, which is a reasonable first pass. The reported speed-up is quantified and attributed to the intended source (coordinate update on GPU). The use of matched simulation pairs and a membrane system of production size adds credibility.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
  - R1-M4
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
  - R1-m4
- **Technical failings that need to be addressed before the case is established** R1-M1 (statistical power), R1-M2 (lack of methodological detail), R1-M3 (limited system diversity), R1-M4 (incomplete error analysis)
- **Assessment against Nature-style criteria** Originality: moderate, as the work is a technical validation rather than a new conceptual advance. Scientific importance: moderate, as it addresses a practical bottleneck but does not open new biological or chemical questions. Interdisciplinary readership: limited, as the primary audience is computational biophysicists and MD practitioners. Technical soundness: not fully assessable from the abstract; the reported checks are reasonable but incomplete. Readability for nonspecialists: the abstract is clear and accessible, though some terms (e.g., virtual sites, hydration shell) assume familiarity with MD methods.
- **Recommendation posture** Supportive if technical concerns are resolved, particularly regarding statistical power, methodological transparency, and broader validation. Currently not established from the provided evidence.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Statistical rigor
- **Claim pointer** The claim that "the Trp-cage miniprotein folded with both builds" and that "the folded ensembles matched" is based on five matched pairs of 5-microsecond simulations.
- **Evidence pointer** Abstract, protein folding results; location not provided
- **Concern** The abstract reports that three of five Reference runs and five of five Optimized runs folded, with P = 0.44. This difference, while not statistically significant, is in the direction of the Optimized build appearing more favorable. With only five replicates, the power to detect a meaningful difference in folding probability is very low. The claim that the builds are equivalent is therefore not strongly supported.
- **Why it matters** The central claim of the paper is that GPU handling does not alter physical behavior. If the Optimized build subtly biases folding or other processes, a small sample size could mask this. The equivalence claim requires either a larger number of replicates or a formal equivalence test with pre-specified bounds.
- **Resolution test** Provide a power analysis or equivalence test for the folding comparison, or increase the number of replicate simulations to a level where a meaningful difference (e.g., 20% change in folding probability) could be detected with adequate power.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological transparency
- **Claim pointer** The abstract states that "a modified build that handles OPC sites within the GPU update (Optimized)" was compared with "the official release (Reference)".
- **Evidence pointer** Abstract, methods description; location not provided
- **Concern** No details are given on how the modified build was created, what specific code changes were made, how the GPU update was implemented, or whether the same force field parameters and integration settings were used in both builds. The statement that "the GROMACS developers have recently added GPU handling of virtual sites to the development version" suggests the modification may be based on an unreleased version, but this is not clarified.
- **Why it matters** Reproducibility is a core requirement for any technical validation. Without a clear description of the software modifications, simulation parameters, and hardware, other researchers cannot replicate the work or assess whether the comparison is fair.
- **Resolution test** Provide a detailed methods section describing the code changes, the exact GROMACS version and commit, all simulation parameters (e.g., integrator, time step, thermostat, barostat, constraints), and the hardware and software environment for both builds.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Generalizability
- **Claim pointer** The abstract claims that "GPU handling of OPC sites gave a substantial speed gain with no sign of altered physical behaviour" based on tests in a Trp-cage miniprotein and a single membrane-protein system.
- **Evidence pointer** Abstract, overall conclusion; location not provided
- **Concern** The validation is limited to one small soluble protein and one membrane protein. No other systems (e.g., larger soluble proteins, nucleic acids, or systems with different ionic conditions) are tested. The physical properties checked (density, diffusion, dielectric constant, hydration shell) are for bulk water, not for water in complex environments. The claim of "no sign of altered physical behaviour" is therefore overgeneralized.
- **Why it matters** The GPU implementation may behave differently in other contexts, such as systems with many virtual sites, different water models, or different protein environments. A broader validation would increase confidence in the general applicability of the approach.
- **Resolution test** Add simulations of at least one additional system type (e.g., a larger soluble protein or a nucleic acid system) and report at least one system-dependent property (e.g., protein-ligand binding free energy or conformational ensemble) to demonstrate broader equivalence.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Error analysis
- **Claim pointer** The abstract states that "the two builds placed the charge site with the same error (2.3 x 10^-7 nm) and gave relative force differences below 10^-6".
- **Evidence pointer** Abstract, accuracy comparison; location not provided
- **Concern** The reported error and force difference are single values, with no indication of how they were computed, over what time period, or with what statistical uncertainty. It is unclear whether these are maximum, mean, or root-mean-square values, and whether they are representative of the entire trajectory.
- **Why it matters** Without a clear definition and uncertainty estimate, the reader cannot judge whether these differences are truly negligible or whether they might accumulate over long simulations. The claim of "same error" is also ambiguous without a statistical comparison.
- **Resolution test** Report the definition of the error metric, the time window over which it was computed, and the standard deviation or confidence interval. Provide a comparison of the error distributions rather than a single value.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Reporting clarity
- **Affected element** Speed-up quantification
- **Evidence pointer** Abstract, performance results; location not provided
- **Issue** The abstract states a "1.57-1.66-fold" speed-up on two GPUs but does not specify which GPUs were used, how the speed was measured (e.g., ns/day), or whether the comparison was made under identical conditions.
- **Required correction** Specify the GPU models, the metric used for speed, and confirm that both builds were run with the same number of MPI ranks and OpenMP threads.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Folding comparison
- **Evidence pointer** Abstract, protein folding results; location not provided
- **Issue** The P value of 0.44 is reported without specifying the statistical test used (e.g., Fisher's exact test) or whether it was one- or two-tailed.
- **Required correction** State the statistical test and its assumptions, and report the exact P value with the test name.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Terminology
- **Affected element** "Optimized" and "Reference" build names
- **Evidence pointer** Abstract, methods description; location not provided
- **Issue** The terms "Optimized" and "Reference" are used without defining what "optimized" refers to (e.g., speed, accuracy, or both). This could be misleading.
- **Required correction** Define the build names clearly, e.g., "GPU-update build" and "CPU-update build", or provide a brief description of what each build does differently.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Water property validation
- **Evidence pointer** Abstract, water property results; location not provided
- **Issue** The abstract lists several water properties (density, diffusion, dielectric constant, hydration shell) but does not state how these were computed or compared (e.g., percent difference, statistical test).
- **Required correction** Provide a brief description of the methods used to compute each property and the criteria for agreement between builds.

## Risk / unsupported claims
- The claim that "no sign of altered physical behaviour" is unsupported beyond the specific systems and properties tested; the abstract does not provide evidence for broader generalizability.
- The claim that the two builds "placed the charge site with the same error" is not supported by a statistical comparison; the single value of 2.3 x 10^-7 nm is insufficient to establish equivalence.
- The claim of a "1.57-1.66-fold" speed-up is not fully assessable without details on hardware, software configuration, and measurement methodology.
- The statement that "the GROMACS developers have recently added GPU handling of virtual sites to the development version" is presented as context but is not verifiable from the abstract alone; the specific version and commit are not provided.
- The folding comparison with five replicates per build is underpowered, and the claim of matched folded ensembles is not supported by any quantitative measure of ensemble similarity.