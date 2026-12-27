## Review setup
- **Input scope** Full manuscript text (abstract, introduction, methods, results, discussion, conclusion, availability)
- **Assessment boundary** Technical soundness, scientific contribution, reproducibility, and suitability of the described workflow; no independent testing of the software was performed
- **Shared manuscript claim summary** The authors present AMIA, an automated modular workflow integrating existing structural bioinformatics tools (PyMOL, MAESTRO/DDMut, PASSer, AutoDock Vina, MDAnalysis) to introduce protein mutations into 3D structures, analyse static structural changes (contacts, stability), and process molecular dynamics trajectories, with the goal of prioritizing protein variants for experimental validation.
- **Visible evidence base** Abstract, implementation details, one application case study (HIV-1 Tat-TAR, referencing a prior publication), software comparison tables, runtime benchmarking table, limitations discussion
- **Missing materials affecting confidence** No direct output examples (figures, tables, or logs) from the workflow are shown; no validation metrics (e.g., accuracy against experimental data) are provided; the HIV-1 Tat-TAR results are referenced to a separate publication and not reproduced here; no code review or test dataset results are included

## Reviewer
- **Overall assessment** The manuscript describes a useful and timely bioinformatics workflow that addresses a real need for automating variant analysis. The modular design and integration of established tools are sensible. However, the evidence supporting the workflow's effectiveness is largely indirect, relying on a prior publication and qualitative descriptions. The lack of direct validation, benchmark metrics, or representative outputs weakens the case for the workflow's reliability and generalizability. The runtime comparison is a positive element but is presented without sufficient methodological detail to be fully assessed.
- **Who would be interested in the results, and why** Researchers in structural bioinformatics, computational biology, and precision medicine who routinely analyse protein variants and need to prioritize mutations for experimental studies. The workflow's automation and integration of static and dynamic analyses would appeal to groups lacking extensive bioinformatics expertise or those dealing with large variant datasets.
- **Major strengths**
  1. Addresses a clear bottleneck in variant prioritization by automating a multi-step, multi-tool process.
  2. Modular architecture with optional components (allostery, docking) provides flexibility for different research needs.
  3. Emphasis on reproducibility through standardized I/O, logging, and Conda environment management is commendable.
  4. The workflow is designed to be accessible on both local machines and HPC, broadening its potential user base.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Validation and evidence
  - **Claim pointer** The workflow "delivers reproducible and scalable insights into the impact of mutations on biological systems" and is effective for "prioritizing variants for experimental validation."
  - **Evidence pointer** Results section, Fig. 2, Discussion (case study)
  - **Concern** The central claim of effectiveness is not directly supported by data presented in this manuscript. The HIV-1 Tat-TAR case study is referenced to a separate publication, and no outputs from the AMIA workflow (e.g., contact maps, ΔΔG tables, trajectory plots) are shown. There are no validation metrics comparing AMIA predictions to experimental results or to other established tools beyond a feature comparison table.
  - **Why it matters** Without direct evidence that the workflow produces correct or useful results, readers cannot assess its reliability. A workflow that automates incorrect analyses would be counterproductive. The scientific contribution hinges on demonstrating that the integrated pipeline yields biologically meaningful and accurate outputs.
  - **Resolution test** Provide representative outputs from the workflow (e.g., for the Tat-TAR case or a test system), including contact difference tables, ΔΔG values, and trajectory analysis plots. Include a validation section comparing AMIA results to experimental data or to results from manual execution of the same tools, with quantitative agreement metrics.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness and benchmarking methodology
  - **Claim pointer** Table 3 reports substantial speedups (e.g., 360–420x for contact analysis) of AMIA over manual execution.
  - **Evidence pointer** Table 3, Discussion (runtime comparison)
  - **Concern** The benchmarking methodology is inadequately described. It is unclear what exactly was measured, how many systems were used, what the system sizes were, and whether the manual times represent expert-level performance. The "manual run execution times" appear to be estimates or single measurements without variance. The claim of a 360–420x speedup for contact analysis seems implausibly high and requires scrutiny.
  - **Why it matters** Runtime claims are a key selling point for the workflow. If the benchmarking is flawed or not reproducible, the practical advantage of AMIA is overstated. The scientific community needs reliable performance data to decide whether to adopt the tool.
  - **Resolution test** Provide a detailed benchmarking protocol: number of systems, protein sizes, mutation counts, hardware specifications, and how manual times were recorded (e.g., number of replicates, inter-operator variability). Report mean and standard deviation for both AMIA and manual times. Clarify whether the times are per-system or per-mutation.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** No
  - **Axis** Scope and generalizability
  - **Claim pointer** The workflow is applicable to "protein variants affecting protein folding and protein-macromolecular interactions" broadly.
  - **Evidence pointer** Introduction, Discussion (limitations)
  - **Concern** The workflow is demonstrated only on a globular protein (Tat) interacting with RNA. The authors acknowledge limitations for membrane and fibrous proteins, but the broader claim of general applicability is not supported by evidence. It is unclear how the workflow handles proteins with multiple chains, large conformational changes, or non-standard residues.
  - **Why it matters** Users may apply AMIA to systems beyond the demonstrated scope. If the workflow has hidden constraints or failure modes, this could lead to incorrect conclusions. The manuscript should clearly delineate the validated scope and provide guidance on potential pitfalls.
  - **Resolution test** Test the workflow on additional systems with different characteristics (e.g., a membrane protein, a protein with multiple domains, a large complex) and report successes and failures. Alternatively, temper the claims of general applicability and provide explicit warnings about unsupported cases.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity and documentation
  - **Affected element** Implementation section, Fig. 1
  - **Evidence pointer** Fig. 1, Implementation
  - **Issue** The description of the workflow's data flow is somewhat abstract. It is not clear how the user interacts with the configuration file, what the exact input/output formats are, and how errors are handled.
  - **Required correction** Provide a more detailed user guide or a step-by-step example, including sample configuration files and expected outputs. Clarify the role of each script in the pipeline.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Reproducibility
  - **Affected element** Reproducibility section
  - **Evidence pointer** Reproducibility, Availability
  - **Issue** While a Conda environment file is provided, it is not stated whether the workflow has been tested on a clean installation or whether there are known version conflicts.
  - **Required correction** Include a statement on the testing environment and any known issues. Consider providing a Docker container for easier deployment.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Interpretation of results
  - **Affected element** Fig. 2, Discussion
  - **Evidence pointer** Fig. 2
  - **Issue** The interpretation of the Tat-TAR results is brief and somewhat superficial. For example, the statement that "the presence of these variants stabilizes the interactions with the RNA element" based on lower TAR RMSD is not fully explained.
  - **Required correction** Expand the discussion of the case study results, explaining the biological implications of the observed differences and how they inform variant prioritization.
  - **Concern ID** R1-m4
  - **Severity** Minor
  - **Axis** Comparison with existing tools
  - **Affected element** Table 2
  - **Evidence pointer** Table 2
  - **Issue** The feature comparison table is useful but some entries are vague (e.g., "Likely" for SDM and mCSM on inter-residue contacts). This weakens the comparative analysis.
  - **Required correction** Replace uncertain entries with definitive answers based on the tools' documentation, or remove the feature from the comparison if it cannot be confirmed.
- **Technical failings that need to be addressed before the case is established**
  - R1-M1 (lack of direct validation) and R1-M2 (inadequate benchmarking methodology) are the primary technical failings. The manuscript currently does not provide sufficient evidence to establish that AMIA is a reliable and efficient tool for variant prioritization.
- **Assessment against Nature-style criteria**
  - **Originality** Moderate. The workflow combines existing tools in a novel way, but the individual components are well-established. The originality lies in the integration and automation, not in new algorithms or methods.
  - **Scientific importance** Potentially high. Automating variant analysis could accelerate research in many areas, including drug resistance and precision medicine. However, the importance is not fully realized in this manuscript due to the lack of demonstrated impact.
  - **Interdisciplinary readership** Moderate. The workflow would interest structural biologists, bioinformaticians, and clinical researchers. The writing is generally accessible, but some sections assume familiarity with specific tools and concepts.
  - **Technical soundness** Currently insufficient. The workflow's design is reasonable, but the lack of validation and incomplete benchmarking undermine confidence in its technical reliability.
  - **Readability for nonspecialists** Adequate. The abstract and introduction are clear, but the implementation and results sections may be challenging for readers without a bioinformatics background. The figures and tables help, but more explanatory text would improve accessibility.
- **Recommendation posture** Currently not established from the provided evidence. The manuscript describes a promising workflow, but the lack of direct validation and rigorous benchmarking prevents a positive recommendation. Major revisions are required to demonstrate the workflow's effectiveness and reliability.

## Risk / unsupported claims
- The claim that AMIA "delivers reproducible and scalable insights" is unsupported by direct evidence in this manuscript.
- The claim of substantial speedups (Table 3) is not adequately substantiated due to unclear benchmarking methodology.
- The general applicability of the workflow to diverse protein types is overstated given the limited demonstration.
- The statement that the workflow "can rapidly flag mutations likely to diminish drug efficacy" is speculative and not supported by data presented here.
- The assertion that AMIA "reduces the need for constant user input" is plausible but not quantified or demonstrated with user studies.