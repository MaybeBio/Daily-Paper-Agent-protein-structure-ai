# A reproducibility-audited, gate-based framework for early translational pharmacology: native-scale evidence, identifiability, and a 12-domain reporting checklist


## Background
  Early translational pharmacology often combines docking scores, machine-learning structure predictions, and physiologically based pharmacokinetic (PBPK) simulations as if they formed a single evidentiary scale. This can create precise-looking but uncalibrated biological and clinical claims.


## Methods
  We applied a four-class provenance framework to the deposited erinacine A package. Vina records were re-executed where complete inputs existed; DiffDock-L and Boltz-2 outputs were audited on their native scales; PBPK project identity, executable content, and exported profiles were inspected; and conditional free-CNS calculations were recomputed over joint fu × Kp,uu,brain assumptions. A prospective G0–G8 gate-based decision architecture was then specified, separating identity control, decoy topology, docking, replicated MD, direct biophysical binding to purified molecular targets under assay conditions, optional mechanistic QM/MM analysis, unbound exposure, and pharmacodynamics. Erinacine A serves as a worked example and stress test of the framework rather than as evidence of validated molecular efficacy.


## Results
  The archived 8TKL value of −3.221 was compatible with more than one scoring/receptor footing and therefore had no unique recoverable origin. The direct 31-heavy-atom RMSD between archived and re-executed poses was 3.974 Å. All three complete Vina re-executions failed the prespecified protocol-specific 5 Å geometric adequacy rule. DiffDock top poses retained steric conflicts, and Vina versus Boltz-2 showed no global rank concordance (ρ = 0.00, exact p = 1.00). The deposited PK-Sim files encoded a human individual, not porcine physiology, and lacked the observed calibration dataset and a populated compound-reaction block; their numerical exports were internally reproducible but were not qualified as a pig PBPK reconstruction. Conditional CNS-band attainment ranged from 0% to 80.2%, whereas lower-bound attainment ranged from 0% to 100% across versioned sensitivity anchors.


## Conclusion
  The transferable result is a gate-based governance protocol for translational computational evidence, combining provenance classification, native-scale constraints, structural-identifiability controls, and prespecified resource-allocation decisions. It preserves negative findings and missing provenance. The deposited outputs support prioritization and falsification tests, not proof of affinity, target engagement, porcine or human exposure, efficacy, formulation viability or clinical dosing. Progression through the prospective decision architecture requires a distinct evidentiary pass at each gate.


## Introduction
  Computational drug-development workflows combine quantities that may look numerically similar but do not support the same inference. AutoDock Vina scores are empirical scoring outputs; DiffDock confidence values are within-complex ranking logits; Boltz-2 metrics are learned structure predictions; and PBPK simulations are conditional on model identity, parameter provenance, and calibration data. None measure biochemical affinity or clinical outcomes (Corso et al., 2023; Passaro et al., 2025; Eberhardt et al., 2021; Open Systems Pharmacology Suite, 2026).

  Natural-product pharmacology is especially vulnerable to category errors because evidence from crude extracts, purified compounds, cellular phenotypes, animal exposure, target prediction, and docking is often narrated as a continuous chain. Erinacine A, a cyathane diterpenoid from Hericium erinaceus mycelium, is used here only as a worked example; the published computational, pharmacokinetic, and metabolic literature provides context rather than a validated efficacy claim (Hernández-Munguía et al., 2026; Chen et al., 2024; Tsai et al., 2021; Kuo et al., 2022). The objective is methodological: to classify computational evidence, re-execute it where possible, audit each output on its native scale, and translate unresolved uncertainty into explicit experimental decisions.

  The operating procedure first classifies provenance and then tests reproduction, identifiability, and plausibility before retaining any inferential claim (Figure 1).


## Methods

### Provenance classification
  Every output was assigned to one of the four classes in Table 1. Exact or tolerance-bounded numerical regeneration was distinguished from procedural re-execution of stochastic searches, native-scale or geometry auditing, and prospective experimental protocols. A numerical match was not accepted as proof of unique provenance when more than one computational footing produced a comparable value.


### Molecular docking and search-space audit
  Docking records covered iNOS (3E7G), NF-κB p50/DNA (8TKL), NF-κB p50/p65/DNA (1LE9), JNK1 (3ELJ), and MKK7 (2DYL). We deposited complete Vina 1.2.7 inputs, configurations, logs, and poses only for 8TKL, 3ELJ, and 2DYL; we retained 3E7G and 1LE9 as archived screening records (Eberhardt et al., 2021; Hernández-Munguía et al., 2026). The prespecified rule required every ligand heavy atom to remain at least 5.0 Å from every search-box wall.

  The archived 8TKL ensemble was rescored using Vina and Vinardo with full-assembly, DNA-free, and single-chain receptor footings. Pose comparison used 31 corresponding heavy atoms in receptor coordinates. Direct receptor-frame RMSD was the placement metric; Kabsch-fitted RMSD was retained only as a ligand-shape diagnostic. Empirical scores were not converted to Ki.


### Blind pose diffusion and receptor-context audit
  DiffDock-L outputs for 8TKL, 3E7G, and 1CX2 were examined in the as-submitted and cleaned receptor states (Corso et al., 2023). Confidence logits were not compared as a common scale across complexes or receptor preparations. The audit counted ligand–receptor clashes and overlap with groups deleted during cleaning.


### Deep-learning co-folding
  Deposited Boltz-2 outputs covered five targets with five samples per target (Passaro et al., 2025). Binding confidence, complex pLDDT, and ligand ipTM were retained as learned metrics rather than free energies. Exact YAML inputs, complete commands, random seeds, software identifiers, and accelerator environment details were incomplete; these records were therefore classified as deposited predictions, not fully executable recomputations. Passaro et al. (2025) identified the official bioRxiv v1 methodological preprint; the deposited record states only pip install boltz and preserves neither a pinned package release nor a commit, so the exact executable Boltz-2 revision cannot be assigned retrospectively.


### PBPK project qualification and CNS sensitivity
  The five PK-Sim 12.3 project files and their exports were inspected separately (Open Systems Pharmacology Suite, 2026). XML serialization identified the individual as Human, with an adult 73-kg parameter set, rather than a porcine organism. The compound reaction building block contained no reaction definitions. The observed concentration–time data, parameter-estimation history, objective function, and residual diagnostics were not deposited. Consequently, the files could be used to regenerate archived numerical profiles, but not to verify the asserted single-pig calibration or qualify a porcine PBPK model; the source pig experiment is therefore retained as external published context rather than as a redistributed calibration dataset (Chen et al., 2024).

  All exports were nevertheless recomputed over the common 0–1,440 min interval as an internal consistency check. AUC ratios were labeled relative truncated AUC, not bioavailability. Conditional free-CNS peak concentration was calculated as Cfree,CNS=60.19×fu×Kp,uu,brain.

  Because 60.19 μmol/L is an unqualified archived export and fu  and K  p,uu,brain  were not measured in the package, this equation is an arithmetic sensitivity screen only (Loryan et al., 2022). The interval 11.56–23.12 μmol/L is an in vitro comparison band, not a therapeutic or toxicological window.


### Prospective G0–G8 gate-based decision architecture
  The following protocol is a prospective decision architecture and was not executed as part of the deposited audit. It prevents a computational method from being used to “confirm” the preceding method. Each gate must produce its own prespecified evidence before the next, more resource-intensive stage is opened (Figure 2; Table 2).


#### G0—immutable identity and QC
  The compound object is fixed before decoy or receptor work. The record contains canonical and isomeric SMILES, InChI, InChIKey, stereochemistry, formula, exact mass, formal charge, protonation and tautomeric state, source, salt form, purity, batch, and preparation matrix where available. Structure files, identity.json, and SHA256SUMS form an immutable manifest. Every downstream record includes the SHA-256 of its direct input, command, software version, environment, timestamp, and seed.


#### G1—matched and topologically divergent decoys
  PubChem supplies a frozen candidate pool; deterministic local RDKit filtering defines the decoys. For candidate d and erinacine A reference e, MWd−MWe ≤0.05MWe,   log⁡Pd−log⁡Pe≤max 0.25,0.05log⁡Pe.

  H-bond donors, acceptors, and formal charge are matched; TPSA is within 10%, rotatable bonds are within one, heavy atoms are within two, and ring count is prespecified. Topological divergence is then required across Morgan/ECFP4 and MACCS fingerprints, Bemis–Murcko scaffolds, scaffold similarity, and, where tractable, maximum common substructure. A Morgan Tanimoto threshold below 0.40 is one declared rule, not a universal definition of chemical dissimilarity. This follows the matched-property logic of DUD and DUD-E while explicitly auditing decoy-selection bias (Huang et al., 2006; Mysinger et al., 2012).

  PubChem is therefore the source, not the screening engine: candidate identifiers and query time are frozen, then property, fingerprint, scaffold, duplicate, stereochemical, and valence filters are run locally. The manifest records CIDs, RDKit version, fingerprint parameters, tolerances, and seed. Reference binders and ligands for unrelated targets are included where available; erinacine A plus 100 decoys alone provides an empirical rank, not receptor specificity. The 100-decoy set is therefore a pilot empirical-outlier screen: its top 1% contains only one molecule and cannot support stable EF1%, ROC, or receptor-specificity estimates. Those analyses require a larger panel with genuine reference actives and unrelated-target controls.


#### Ligand preparation QC
  Protonation/3D generation at pH 7.4 and Gasteiger partial-charge assignment are separate Open Babel operations (O’Boyle et al., 2011). Atom count, formal charge, hydrogen count, valence, bond orders, rotatable bonds, PDBQT atom types, and the partial-charge sum are checked before docking.


#### G2—protocol-qualified Vina screening
  Prospective primary systems are 8TKL and 3ELJ; 2DYL, 3E7G, and 1LE9 are secondary structural controls because equivalent complete records are unavailable. Each run first passes the prespecified protocol-specific 5 Å geometric adequacy rule for wall clearance; this threshold is not proposed as a universal docking standard. A failing run remains a diagnostic result and cannot qualify the screen. Exhaustiveness values of 8, 16, 32, and 64 are tested on a prespecified subset; exhaustiveness 32 is retained only if native-score changes and dominant pose clusters converge.

  With one erinacine A score and N decoys, a two-sample Mann–Whitney claim is not used. For the convention that more negative Vina scores rank better, the empirical outranking fraction and descriptive standard score are REA=#Sd > SEAN, zEA=SEA−μdσd.

  Neither is a physical binding quantity. Enrichment factors are calculated only if a true reference-active class and an adequately sized evaluation panel exist. Passing G2 supports target-specific computational prioritization only; it does not establish biological specificity, binding, or target engagement. DiffDock confidence and Boltz-2 metrics remain separate native-scale controls and are not averaged with Vina.


#### G3—replicated MD ensemble and restart reproducibility
  Progression requires a qualified box, reproducible pose cluster, and reproducible, protocol-qualified docking signal. The design uses three independent 170–200 ns replicas rather than one 500 ns trajectory. Analyses include protein and ligand RMSD, RMSF, contact and H-bond occupancy, salt bridges, distance from the nominated pocket, and pose clustering. Representative conformations are drawn from the three to five dominant clusters, not a single minimum-energy frame. They support assay interpretation and, only when decision-relevant, the optional G5* mechanistic analysis.

  Preemptible compute targets environmental and restart reproducibility rather than guaranteed bitwise identity. The manifest freezes the versions of GROMACS, CUDA, the compiler, MPI, force fields, container digest, GPU, driver, and analysis packages, along with the hashes of MDP, topology, and TPR files. Checkpointing uses a 15-min interval and a runtime below the instance limit; restart uses the checkpoint with append/checksum validation (Abraham et al., 2015). Checkpoints, logs, energies, and state manifests are synchronized frequently from local NVMe to object storage, while trajectory chunks are transferred at controlled intervals.


#### G4—direct biophysical binding under assay conditions
  SPR or BLI is the first high-value experimental gate for binding to a purified molecular target under the stated assay conditions, but it is not by itself a demonstration of target engagement in cells or tissues. Under a qualified 1:1 model, KD  = koff /kon , but no universal 1 μM threshold defines confirmation. A pass requires reproducible receptor-specific binding, appropriate kinetics and concentration response, a reference surface, unrelated protein, vehicle, positive ligand, inactive/mutant receptor where available, independent protein preparations, and solubility/aggregation controls. Mass transport, nonspecific adsorption, immobilization, and bulk-response artefacts must be excluded. A mechanistic target claim additionally requires a context-appropriate cellular or tissue target-engagement assay, such as CETSA or a qualified live-cell BRET method where technically applicable (Myszka, 1999; Martinez Molina et al., 2013; Robers et al., 2015).


#### G5*—conditional mechanistic resolution
  This optional stage is activated after a G4 binding signal only when pose discrimination, local mechanism, or energy decomposition has sufficient decision value. It is not a prerequisite for G6 exposure work. Representative MD clusters define the QM/MM inputs. If a covalent boundary is crossed, an H-link saturates the QM valence: rH=rQM+λrMM−rQM.

  The selected software must generate the link atom consistently, project forces onto real atoms, exclude or redistribute the boundary MM charge to prevent overpolarization, and preserve the total charge. Boundary placement, charge conservation, and convergence are pass/fail criteria (Senn and Thiel, 2009; Suh et al., 2024). Electronic work proceeds from HF/DFT and higher-level classical references, through active-space and exact/tensor-network benchmarks, to a quantum simulator. Quantum hardware is an optional implementation test only when justified: it is never a gate requirement. Qiskit Nature may map a defined fermionic Hamiltonian and evaluate VQE/UCCSD, but the immediate result is EQM  or ΔEQM=Ecomplex−Ereceptor−Eligand, not automatically ΔGbind . A free-energy model additionally requires bound and unbound ensembles, solvation, standard-state, protonation, conformational and entropic terms, embedding, and corrections (Qiskit Nature developers, 2026).


#### G6–G8—exposure, contextual engagement, and pharmacodynamics
  G6 requires measurable unbound plasma exposure and a species-appropriate PK/PBPK reconstruction. G7 requires simultaneous unbound plasma and brain-ECF sampling in multiple animals to constrain fu  and K  p,uu,brain . G8 requires three non-interchangeable biological-context layers: molecular target engagement in cells or tissue, downstream pathway engagement, and functional pharmacology/PD with concentration response, viability, and safety margins. A G4 purified-target biophysical-binding pass under assay conditions, with or without optional G5* mechanistic analysis, cannot substitute for this biological-context evidence. The Weibull correction is retained as a versioned provenance event: C max = 0.006300 μmol/L, t max = 1,185 min, and AUC0−1,440 = 6.4819 μmol·min/L supersede, but do not erase, the earlier 0.0058/1240/6.12 record. S1–S5 remain versioned sensitivity anchors, not measurements.


## Results

### Results 1 docking reproducibility and structural audit
  The re-executed 8TKL search score was −8.877 kcal/mol, whereas rescoring the archived pose on full-assembly Vina yielded −9.203 kcal/mol. The historical value of −3.221 lay outside the full-assembly Vina range. It was close to both Vinardo pose 2 (−3.214, difference 0.007) and DNA-free Vina pose 8 (−3.240, difference 0.019). The archived value, therefore, cannot be uniquely assigned to one score/receptor footing (Figure 3; Table 3).

  Direct receptor-frame RMSD was 3.974 Å; median heavy-atom displacement was 2.993 Å, and maximum displacement was 9.202 Å. Kabsch-fitted shape RMSD was 1.578 Å. These coordinates do not support a sub-1.2 Å pose-reproduction claim.

  Minimum clearances were −0.125 Å for 2DYL, 4.814 Å for 3ELJ, and 3.384 Å for 8TKL (Figure 4; Table 4). None of the three complete re-executions passed the prespecified 5 Å rule. Comparable complete records were unavailable for 3E7G and 1LE9.

  All audited DiffDock top poses contained clashes with retained receptor atoms (Table 5). Cleaning changed available volume and could move a winning pose into space occupied by a deleted biological group. The results are, therefore, negative receptor-context controls rather than pocket validation. Separately, the reverse-pharmacology similarity scores nominate candidate targets for experimental testing but do not establish binding or inhibition (Figure 5).


### Results 2 PBPK qualification and target-site identifiability
  The joint conditional screen remained structurally non-identifiable. Depending on the fixed anchors, lower-bound attainment ranged from 0% to 100%, while within-band attainment ranged from 0% to 80.2% and fell again under high-exposure > assumptions. S1–S5 are versioned sensitivity anchors and must not be relabeled as measured parameter distributions (Figure 6; Table 6). Sensitivity to the assumed Cmax coefficient of variation is shown in Figure 7.

  The archived intravenous export yielded C max = 60.190 μmol/L and AUC0–1,440 = 18,189.37 μmol·min/L. The PLGA export yielded C max = 24.426 μmol/L and AUC0–1,440 = 17,897.43. Standard oral SLN and Weibull exports were nearly identical. These calculations reproduce the deposited CSV files but do not validate organism identity, clearance, calibration, or route/formulation predictions (Figure 8; Table 7). The Weibull values 0.006300 μmol/L, 1,185 min, and 6.4819 μmol·min/L are retained as a provenance correction to the earlier 0.0058/1240/6.12 record rather than an untracked numerical replacement.


### Results 3 cross-tool native-scale audit and decision value
  Vina and Boltz-2 did not show global ordinal concordance. For Boltz-2 binding confidence, Spearman ρ = 0.00 for n = 5 with exact p = 1.00. Excluding 1LE9 post hoc yielded ρ = 1.00 for n = 4, but the exact two-sided p = 0.0833, and the exclusion was not prespecified. Rankings are, therefore, reported separately (Figure 9; Table 8). DiffDock outputs do not rescue this result because they cover a different target subset and contain receptor-context conflicts.


## Discussion
  The audit separates internal reproducibility from external validity. Regenerating an archived number does not validate the biological model that produced it, and agreement between algorithms cannot substitute for an assay. Conversely, disagreement, failed search-space controls, missing calibration records, and an organism-identity mismatch are useful results because they identify which claims must be withdrawn and which experiments have the highest decision value.

  The methodological novelty is not a new docking, PBPK, QM/MM, or quantum-computing algorithm. It is a gate-based governance protocol for translational computational evidence: provenance classification, native-scale constraints, structural-identifiability controls, and prespecified resource-allocation decisions are coupled in one auditable sequence.

  Five findings govern interpretation. First, score provenance can remain non-unique even when a near numerical match is found. Second, pose-centroid proximity is not placement RMSD. Third, search-space and receptor preparation can dominate docking outcomes. Fourth, total plasma peak concentration does not determine unbound target-site exposure. Fifth, an executable project file is not a qualified PBPK model when the encoded organism, elimination mechanisms, and calibration evidence do not support the asserted use.

  Method-specific outputs must remain on their native scales. Empirical docking scores, DiffDock logits, and Boltz-2 confidence values can prioritize assays but cannot establish affinity. Approximate endpoint energies from other methods must not be numerically merged with Vina. Physics-based free-energy calculations would require a defined thermodynamic cycle, documented system preparation, adequate sampling, convergence diagnostics, restraints, standard-state corrections, and uncertainty estimates.

  The G0–G8 architecture converts these boundaries into resource-allocation rules. A docking outlier against matched decoys does not validate a target; it supports computational prioritization for replicated dynamics. MD stability does not establish affinity. Controlled SPR/BLI is therefore the first high-value gate that can retain a named binding hypothesis. Only after such a signal, and only when it can resolve a decision, does optional G5* QM/MM or VQE analysis provide a defined ΔEQM ; it cannot be called ΔGbind  without a thermodynamic cycle. This conditional stage does not delay progression to measured unbound plasma and brain-ECF exposure.

  This ordering also separates specificity from favorable scoring. The 100 matched decoys form a pilot empirical-outlier screen, not a receptor-specificity benchmark: at that size the top 1% is a single molecule. Robust enrichment or ROC analysis requires a larger set containing reference binders, topologically divergent matched decoys, and unrelated-target controls. An empirical percentile or z-score remains descriptive. Failure of decoy topology, the prespecified protocol-specific 5 Å geometric adequacy rule, replicate convergence, or receptor-specific binding is retained as a stopping result rather than tuned away.

  For a target-specific program, controlled SPR/BLI is the decisive binding gate before exposure escalation or optional mechanistic-energy refinement. The highest-value exposure study remains simultaneous unbound plasma and brain-extracellular-fluid sampling in multiple animals, accompanied by a rebuilt species-appropriate PBPK model. Concentration-matched human neuronal–glial assays address pathway engagement and functional pharmacodynamic relevance, while molecular target engagement requires a distinct orthogonal assay. Formulation mass balance, dissolution, and safety testing remain separate gates (Table 9).


## Limitations
  The observed single-pig concentration–time dataset and parameter-estimation record were not redistributed.The PK-Sim files encode a human individual; no qualified porcine or human translation model is present.No new wet-laboratory binding, pharmacokinetic, efficacy, formulation, or safety experiment was performed.Complete Vina re-execution records existed for only three of five targets.Boltz-2 execution metadata were incomplete, and DiffDock covered a different target subset.The in vitro comparison interval is not a therapeutic or toxicological window.The worked example is one compound and does not establish generalizability.The G0–G8 decision architecture is prospective: no new pilot decoy screen, replicated MD, SPR/BLI, conditional QM/MM, or quantum-hardware result was generated in this audit.


## Conclusion
  The integrated revision withdraws the historical or archived claims of score-derived affinity, uniquely identified 8TKL score origin, sub-1.2 Å pose reproduction, complete search-box adequacy, validated DiffDock pockets, globally concordant multi-tool ranking, verified porcine PBPK calibration, formulation viability, and human CNS exposure prediction (Table 10). What remains is a reproducibility-audit method that preserves negative findings and selects decisive experiments. The prospective G0–G8 implementation adds explicit stop, redesign, and reorientation criteria without converting computational agreement into experimental proof.

  The 12-domain checklist is the principal transferable contribution of this work and is presented on a dedicated final page for direct use as a reporting and decision standard.


## Data availability statement
  The original contributions presented in the study are included in the article/Supplementary Material; further inquiries can be directed to the corresponding author.


## Author contributions
  MT: Conceptualization, Data curation, Formal Analysis, Funding acquisition, Investigation, Methodology, Project administration, Resources, Software, Supervision, Validation, Visualization, Writing – original draft, Writing – review and editing.


## Conflict of interest
  The author(s) declared that this work was conducted in the absence of any commercial or financial relationships that could be construed as a potential conflict of interest.


## Generative AI statement
  The author(s) declared that generative AI was used in the creation of this manuscript. Artificial intelligence and machine-learning methods were used as methodological components of the computational workflow described in this study. In particular, DiffDock-L and Boltz-2 were used to generate and evaluate structure-based molecular hypotheses and their associated model-specific confidence metrics. These outputs were treated as computational predictions and were retained on their native scales; they were not interpreted as direct experimental measurements of binding affinity, target engagement, pharmacodynamic activity, or clinical efficacy. The study also used automated computational procedures for data processing, numerical recomputation, structural auditing, sensitivity analysis, and reproducibility assessment. AI- and machine-learning-derived outputs were independently inspected, cross-checked where possible, and interpreted within the predefined provenance and evidentiary framework described in the manuscript. Generative AI tools were additionally used during the research and documentation workflow for limited technical assistance, including computational workflow development, code review/debugging, organization of reproducibility documentation, and language editing. Such tools did not constitute an independent scientific author and were not used as a substitute for experimental validation, scientific judgment, data provenance assessment, or interpretation of the final results. All scientific claims, methodological decisions, computational configurations, data interpretation, and final manuscript content were reviewed and approved by the author. AI-generated or AI-assisted intermediate material was therefore treated as a tool output subject to human verification rather than as an authoritative scientific source. The deposited repository preserves the underlying computational records and model outputs required to inspect the analyses and their evidentiary limitations. The use of AI or machine-learning methods in this work does not alter the distinction between computational prediction and experimental evidence.

  Any alternative text (alt text) provided alongside figures in this article has been generated by Frontiers with the support of artificial intelligence and reasonable efforts have been made to ensure accuracy, including review by the authors wherever possible. If you identify any issues, please contact us.


## Publisher’s note
  All claims expressed in this article are solely those of the authors and do not necessarily represent those of their affiliated organizations, or those of the publisher, the editors and the reviewers. Any product that may be evaluated in this article, or claim that may be made by its manufacturer, is not guaranteed or endorsed by the publisher.


## Supplementary material
  The Supplementary Material for this article can be found online at: https://www.frontiersin.org/articles/10.3389/fphar.2026.1934514/full#supplementary-material