## Review setup

- **Input scope** Title, author list, journal/platform field, date, DOI/ID, URL, and the abstract page text as provided. No full manuscript text, figures, tables, or supplementary materials were supplied.
- **Assessment boundary** Assessment is limited to the title and the abstract page content. No methods, results, or discussion sections were available for evaluation.
- **Shared manuscript claim summary** The work proposes a machine learning approach for Poisson-Boltzmann solvation energy prediction, trained on sampled molecular conformations, with the goal of enabling solvation calculations in molecular dynamics simulations.
- **Visible evidence base** Title, author list, submission metadata, and the abstract page text. No quantitative results, methodological details, or validation data are present in the supplied material.
- **Missing materials affecting confidence** Full manuscript text, all figures and tables, methods description, training data details, benchmark results, comparison against existing solvation models, and any code or data availability statements. The absence of these materials severely limits the ability to assess the technical claims.

## Reviewer

- **Overall assessment** The manuscript addresses a relevant problem in computational biophysics, namely the integration of learned Poisson-Boltzmann solvation models into molecular dynamics simulations. The core idea of training on sampled conformations is potentially valuable, as it directly targets the distribution of structures encountered during simulation rather than relying on static or equilibrium structures. However, the supplied material contains only the title and abstract page, with no substantive scientific content. The claims cannot be evaluated for correctness, novelty, or impact. The assessment below is therefore provisional and based on the limited information available.
- **Who would be interested in the results, and why** Researchers in computational chemistry and biophysics, particularly those working on implicit solvent models, machine learning potentials, and molecular dynamics methodology. The work could also interest developers of solvation-aware force fields and those studying free energy calculations in biomolecular systems.
- **Major strengths** Based on the title and abstract page alone, the following potential strengths can be identified. First, the focus on sampled conformations is a conceptually sound approach to bridging the gap between static training data and dynamic simulation contexts. Second, the application of learned Poisson-Boltzmann solvation to molecular dynamics addresses a practical bottleneck in current simulation workflows. Third, the problem is of broad interest to the simulation community. These are potential strengths only, as no evidence is available to confirm their realization.
- **Major Concerns** The following concerns are raised based on the limited material. The absence of any methodological detail, results, or validation data makes it impossible to assess whether the approach works, how it compares to existing methods, or whether the training strategy is sound. The title suggests a significant technical contribution, but the supplied material provides no basis for evaluating this claim.
- **Minor Comments** None identified from the supplied material, as there is insufficient content to evaluate minor issues.
- **Technical failings that need to be addressed before the case is established** The core technical claims cannot be assessed from the provided material. The manuscript must provide details on the neural network architecture, training data generation, loss functions, validation against reference Poisson-Boltzmann solvers, and performance benchmarks in molecular dynamics simulations. Without these, the case is not established.
- **Assessment against Nature-style criteria** Originality cannot be assessed from the title alone, though the concept of training on sampled conformations appears potentially novel. Scientific importance is plausible given the relevance to solvation modeling and molecular dynamics, but cannot be confirmed. Interdisciplinary readership is likely, as the work bridges machine learning and biophysical simulation. Technical soundness is unassessable due to missing methods and results. Readability for nonspecialists cannot be evaluated from the abstract page alone, though the title is accessible.

## Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The manuscript claims to bring learned Poisson-Boltzmann solvation to molecular dynamics through training on sampled conformations.
- **Evidence pointer** Abstract page, location not provided
- **Concern** The supplied material contains no methodological description, no results, no figures, and no tables. The abstract page provides only the title and submission metadata. There is no evidence that the proposed approach has been implemented, tested, or validated.
- **Why it matters** The central claim of the work, that training on sampled conformations enables learned Poisson-Boltzmann solvation in molecular dynamics, requires demonstration through quantitative results. Without any evidence, the claim is unsupported and the scientific contribution cannot be evaluated.
- **Resolution test** Provide the full manuscript with methods, results, and validation data. The case will be established if the approach is shown to produce accurate solvation energies on relevant test systems and to perform reliably in molecular dynamics simulations.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The title implies a functional integration of learned solvation into molecular dynamics simulations.
- **Evidence pointer** Abstract page, location not provided
- **Concern** No information is provided on how the learned model is coupled to molecular dynamics, what the computational overhead is, how forces are derived from the solvation model, or whether the model remains stable over simulation timescales. These are critical technical aspects for any solvation model intended for molecular dynamics use.
- **Why it matters** A solvation model that cannot be efficiently and stably integrated into molecular dynamics is of limited practical value. The technical feasibility of the proposed approach is a core aspect of the claimed contribution.
- **Resolution test** Include details on the integration strategy, force computation, computational cost, and stability tests in molecular dynamics simulations. Provide benchmarks comparing simulation performance with and without the learned solvation model.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Comparative validation
- **Claim pointer** The work implies that the learned Poisson-Boltzmann solvation model is accurate enough for molecular dynamics applications.
- **Evidence pointer** Abstract page, location not provided
- **Concern** No comparison against reference Poisson-Boltzmann solvers or established solvation models is provided. The accuracy of the learned model relative to ground truth calculations is unknown.
- **Why it matters** Without validation against reference methods, the accuracy claims of the learned model cannot be established. The utility of the approach depends on its ability to reproduce or approximate accurate solvation energies.
- **Resolution test** Provide quantitative comparisons against reference Poisson-Boltzmann solvers on benchmark datasets, including error metrics and analysis of failure cases.

## Minor Comments

None identified from the supplied material.

## Risk / unsupported claims

- The claim that training on sampled conformations brings learned Poisson-Boltzmann solvation to molecular dynamics is unsupported, as no evidence is provided.
- Any implied claim of accuracy, efficiency, or practical utility of the proposed method is unassessable from the supplied material.
- The novelty of the approach cannot be evaluated without a literature comparison and methodological details.