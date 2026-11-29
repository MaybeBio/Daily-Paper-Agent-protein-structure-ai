## Review setup
- **Input scope** Full manuscript text
- **Assessment boundary** Methods, results, and conclusions as presented in the manuscript
- **Shared manuscript claim summary** The authors present a comparative in silico analysis of structural compatibility between six HBGA-related glycans and VP1 P domains from human and animal noroviruses, using homology modeling, CB-Dock2/AutoDock Vina docking, Vina-Carb redocking, ligand-efficiency scoring, contact mapping, and replicated 100 ns molecular dynamics simulations. The study explicitly frames its findings as hypothesis-generating and does not claim experimental binding or affinity measurements.
- **Visible evidence base** Abstract, full Methods (Sections 2.1-2.10), Results (Sections 3.1-3.7), Discussion (Section 4), Conclusions (Section 5), references to Supplementary Table S1 and Figures 1-7
- **Missing materials affecting confidence** Supplementary Table S1 (referenced but not provided), Figures 1-7 (referenced but not provided), full sequence list with accession numbers (referenced but not fully listed in text), PDB structure details for modeled receptors, MD simulation input parameters and force field validation details, raw docking scores for all 150 complexes

## Reviewer
- **Overall assessment** This manuscript presents a carefully framed computational study that is notable for its explicit and repeated acknowledgment of methodological limitations. The authors do not overclaim: they distinguish between site-informed pose selection and blind docking, acknowledge that docking scores are not affinity measurements, and use replicated MD to show that the initial docking pose is not maintained. However, the study's scientific value is constrained by several factors. First, the central finding, that blind docking does not preferentially identify the P2 region and that the glycan is mobile in MD, is largely a negative or cautionary result. Second, the comparative analysis between human and animal genotypes is descriptive only, with no statistical framework, and the authors themselves note that multiple sequences from selected genotypes preclude treating observations as independent. Third, the pose selection procedure, which incorporates prior structural knowledge, means that the contact maps and structural characterizations are not independent predictions but rather confirmations of known binding regions under guided conditions. The MD simulations, while technically adequate in design, are limited to a single complex (GII.4-H type 1) and cannot support generalizable claims about the broader dataset. The manuscript is well-written and methodologically transparent, but the scientific advance over existing literature is modest, and the hypothesis-generating nature of the findings limits their immediate impact.

- **Who would be interested in the results, and why** Researchers studying norovirus-host interactions, particularly those focused on HBGA binding specificity and the structural basis of strain differences, may find the comparative framework useful for prioritizing experimental targets. Computational biologists working on carbohydrate-protein docking and MD simulations of glycan-receptor complexes may be interested in the benchmark results, particularly the Vina-Carb performance across different complexes. Veterinarians and virologists studying animal noroviruses and their potential for zoonotic transmission may appreciate the inclusion of animal-associated genotypes, though the study does not provide functional data. The cautionary findings regarding blind docking limitations for glycans could be of methodological interest to the docking community.

- **Major strengths** The manuscript is methodologically transparent and appropriately cautious in its interpretations. The authors explicitly distinguish between site-informed selection and blind docking, and they do not overinterpret docking scores as binding affinities. The inclusion of replicated MD simulations with three independent trajectories for a representative complex is a strength, as is the stochastic reproducibility analysis for a subset of docking runs. The comparative framework across human and animal genotypes, including multiple sequence representatives for selected genotypes, provides a useful descriptive resource. The benchmark against crystallographic complexes, with explicit reporting of rank positions, is honest and informative.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Scientific advance and novelty
- **Claim pointer** The study claims to provide a "comparative in silico analysis of the structural compatibility" of HBGA-related glycans with VP1 P domains across human and animal noroviruses, and the Discussion frames this as a framework for prioritizing experimental questions.
- **Evidence pointer** Abstract; Sections 3.2, 3.3, 3.6, 3.7; Discussion
- **Concern** The central comparative claim, that human and animal genotypes display overlapping structural and scoring patterns, is based on descriptive overlap of distributions and qualitative contact patterns. The authors explicitly state that no inferential statistics were applied, and they acknowledge that multiple sequences from selected genotypes preclude independence. However, without any quantitative comparison, the claim of "overlap" is not established beyond visual inspection. More importantly, the study's main positive finding, that site-informed selection can identify crystallographically similar poses, is expected given that the selection procedure uses prior structural knowledge. The negative finding, that blind docking does not preferentially identify P2, is useful but does not constitute a novel scientific advance. The MD result, that the glycan is mobile and does not maintain the initial pose, is limited to a single complex and cannot support broader claims about the dataset.
- **Why it matters** The manuscript's stated purpose is to provide a comparative framework, but the absence of any statistical or quantitative comparative metric means the framework is descriptive only. For a computational study, the lack of a clear quantitative advance, such as a predictive model, a new scoring approach, or a testable hypothesis with specific predictions, limits its impact. The findings are largely confirmatory of known limitations of docking for glycans and known P2 localization in human noroviruses.
- **Resolution test** The authors should either (a) provide a quantitative comparative analysis, such as statistical testing on independent genotype-level summaries or a clear predictive metric that distinguishes human from animal genotypes, or (b) reframe the manuscript as a methodological cautionary study with specific recommendations for future docking protocols, or (c) provide specific, testable hypotheses with distinct predictions that could be experimentally evaluated.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness of MD simulations
- **Claim pointer** Section 3.5 states that "the P domain remained globally stable, whereas H type 1 displayed substantial positional mobility, intermittent increases in protein-ligand distance, and variable hydrogen-bond formation, indicating that the initial docking pose was not continuously maintained."
- **Evidence pointer** Section 2.9; Section 3.5; Figure 5 (not provided)
- **Concern** The MD simulations are described as "three independent 100 ns molecular dynamics simulations," but critical technical details are missing. The manuscript does not report the equilibration protocol beyond a single sentence, does not specify the thermostat and barostat coupling constants, does not report the number of water molecules and ions in the final simulation box after equilibration, and does not provide any validation of the CHARMM36 glycan parameters for H type 1. More critically, the manuscript does not report whether the system reached equilibrium during the 100 ns production runs, and the reported ligand RMSD excursions and intermittent separation suggest that the simulation may not have converged. The choice of 100 ns for a glycan-protein complex, where conformational sampling of glycosidic linkages is known to be slow, may be insufficient. The manuscript also does not report replica-to-replica variability in a way that would allow assessment of convergence.
- **Why it matters** The MD simulations are the only dynamic assessment in the study and are used to support the claim that the initial docking pose is not maintained. If the simulations are not converged or if the force field parameters are not validated, this claim is not supported. The absence of technical details prevents assessment of the reliability of the MD results.
- **Resolution test** The authors should provide: (a) full equilibration and production protocol details, including coupling constants and any restraints applied; (b) time series of relevant observables (e.g., RMSD, radius of gyration, hydrogen bonds) for all three replicas, shown in the main text or supplement; (c) block-averaged or other convergence analysis; (d) validation of the glycan parameters or citation of prior validation studies; (e) justification for the 100 ns timescale or evidence that the system reached a stable regime.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Reproducibility and completeness of docking results
- **Claim pointer** Section 3.2 states that "A total of 150 receptor-ligand interactions were analyzed," and Section 2.5 describes the docking protocol using CB-Dock2 and Vina-Carb.
- **Evidence pointer** Section 2.5; Section 3.2; Figures 2 and 3 (not provided); Supplementary Table S1 (not provided)
- **Concern** The manuscript reports aggregate results for 150 docking interactions but does not provide the full results table. The reader cannot assess individual genotype-glycan combinations, the distribution of scores across genotypes, or the specific poses selected. The pose selection procedure, which combines docking score, cavity volume, and structural consistency with known P2 regions, is described qualitatively but not operationalized. The manuscript does not report how many poses were generated per complex, how the "representative pose" was chosen, or whether the selection criteria were applied consistently across all 150 complexes. The stochastic reproducibility analysis was performed on only seven genotype-glycan combinations, which is a small fraction of the dataset.
- **Why it matters** Without the full results, the comparative claims cannot be independently evaluated. The pose selection procedure is central to the structural characterization, and its lack of operationalization means the results are not reproducible. The limited stochastic analysis does not establish reproducibility across the full dataset.
- **Resolution test** The authors should provide: (a) a supplementary table with all 150 docking results, including scores, cavity identifiers, selected poses, and RMSD values where applicable; (b) a clear operational definition of the pose selection criteria, ideally with a decision tree or pseudocode; (c) stochastic reproducibility results for a larger, representative subset of the dataset, or a justification for why the current subset is sufficient.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Interpretation of MD contact occupancy
- **Claim pointer** Section 3.5 states that "a recurrent set of residues remained involved in protein-glycan contacts across the three independent trajectories," and lists ARG397, GLN401, GLN402, TRP403, ASN446, ASP448, and ASP450.
- **Evidence pointer** Section 3.5; Figure 6 (not provided)
- **Concern** The contact occupancy analysis reports mean ± standard deviation values across three replicas, but the manuscript does not report the threshold used to define a "contact" (e.g., distance cutoff, whether heavy atoms only, whether any atom pair or specific atom types). The occupancy values are reported as percentages, but the denominator (number of frames) is not specified. The manuscript states that "occupancy values were calculated independently for each replicate," but does not report the per-replicate values, only the mean and standard deviation. Given the high variability in hydrogen bonds and ligand RMSD reported, the occupancy values may be highly variable across replicas, and the mean may not be representative.
- **Why it matters** The contact occupancy analysis is used to support the claim of a "recurrent contact environment." Without clear definitions and per-replicate data, this claim is not fully supported. The high inter-replicate variability in other metrics suggests that the occupancy values may also be variable, and the mean may obscure important differences.
- **Resolution test** The authors should provide: (a) the exact definition of a contact (distance cutoff, atom types); (b) per-replicate occupancy values for the listed residues; (c) the number of frames used in the analysis; (d) a discussion of whether the occupancy values are stable across replicas or whether the mean is dominated by one replica.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of methods
- **Affected element** Section 2.5, docking protocol
- **Evidence pointer** Section 2.5
- **Issue** The manuscript states that "representative poses were selected using a combination of Vina docking score, cavity volume, and structural consistency with the experimentally characterized HBGA-binding region of the P2 subdomain," but does not specify the relative weighting of these criteria or how conflicts were resolved.
- **Required correction** Provide a clear operational definition of the selection procedure, including any thresholds or decision rules.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness of results
- **Affected element** Section 3.1, crystallographic benchmark
- **Evidence pointer** Section 3.1; Table 1 (not provided)
- **Issue** The manuscript reports RMSD values for the four crystallographic complexes but does not report the Vina scores for the selected poses or the scores for the top-ranked poses. This makes it difficult to assess the relationship between score and structural accuracy.
- **Required correction** Include Vina scores for both the selected and top-ranked poses in Table 1 or in the text.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Section 3.2, ligand efficiency distributions
- **Evidence pointer** Section 3.2; Figure 2 (not provided)
- **Issue** The manuscript describes distributions as "overlapping" but provides no quantitative measure of overlap or difference. The use of terms like "predominantly distributed between 0.15 and 0.24" is vague.
- **Required correction** Provide summary statistics (e.g., median, interquartile range) for each group and, if appropriate, a quantitative measure of distribution overlap.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Terminology
- **Affected element** Throughout
- **Evidence pointer** Abstract; Sections 3.3, 3.6
- **Issue** The phrase "guided by the literature" is used repeatedly to describe pose selection and interpretation. This is vague and could be interpreted as post hoc rationalization.
- **Required correction** Specify which literature findings were used to guide selection and how they were applied, or use more neutral terminology such as "site-informed" or "P2-targeted."

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Completeness of supplementary data
- **Affected element** Supplementary Table S1
- **Evidence pointer** Section 2.2; Section 3.6
- **Issue** Supplementary Table S1 is referenced for modeling details and backbone geometry but is not provided. The reader cannot assess the quality of the homology models or the backbone geometry results.
- **Required correction** Ensure Supplementary Table S1 is included with the manuscript and contains all referenced data.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Clarity of MD analysis
- **Affected element** Section 2.9, MD simulations
- **Evidence pointer** Section 2.9
- **Issue** The manuscript states that "the same analysis workflow was applied to all three trajectories" but does not specify what analyses were performed beyond those listed in the results.
- **Required correction** Provide a complete list of analyses performed on the MD trajectories, including any that are not reported in the results.

- **Concern ID** R1-m7
- **Severity** Minor
- **Axis** Interpretation of MD results
- **Affected element** Section 3.5, MD results
- **Evidence pointer** Section 3.5
- **Issue** The manuscript reports that "the P domain remained globally stable" based on Cα RMSD and radius of gyration, but does not report the actual values or the range of values across replicas.
- **Required correction** Report the mean and range of Cα RMSD and radius of gyration values for each replica.

- **Concern ID** R1-m8
- **Severity** Minor
- **Axis** Discussion of limitations
- **Affected element** Section 4, Discussion
- **Evidence pointer** Section 4
- **Issue** The Discussion mentions limitations of docking and MD but does not discuss the limitations of the homology models themselves, particularly for animal genotypes with low sequence identity to templates.
- **Required correction** Add a paragraph discussing the potential impact of model quality on the conclusions, particularly for animal genotypes.

## Risk / unsupported claims
- The claim that "human and animal genotypes display overlapping structural and scoring patterns" (Section 3.7) is not quantitatively supported; the analysis is descriptive only, and the authors acknowledge the lack of statistical testing.
- The claim that "recurrent contact environments" exist in animal P domains (Section 3.6) is based on selected poses that were chosen using literature-guided criteria, not independent prediction, and the contact analysis is qualitative.
- The MD-based claim that "the initial docking pose was not continuously maintained" (Section 3.5) is supported for the single GII.4-H type 1 complex but cannot be generalized to other complexes in the dataset.
- The statement in the Abstract that the study "support[s] a hypothesis-generating framework" is appropriate, but the specific hypotheses generated are not clearly articulated; the reader is left to infer what testable predictions follow from the findings.
- The benchmark results (Section 3.1) are reported descriptively, but the authors do not provide a clear interpretation of what the complex-dependent performance means for the validity of the comparative docking results.