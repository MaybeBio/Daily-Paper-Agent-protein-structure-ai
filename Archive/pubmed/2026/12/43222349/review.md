## Review setup
- **Input scope** Full manuscript text (abstract, introduction, methods, results, discussion, conclusion) as provided
- **Assessment boundary** Scientific soundness, methodological rigor, validity of claims relative to evidence, and suitability for publication in a general scientific journal
- **Shared manuscript claim summary** The authors present an integrated computational workflow to characterize 28 WH1 domain missense variants of WASP, predicting that several variants, particularly C43Y, L46P, C73Y, and Y107C, may disrupt the WASP-WIP interaction based on docking scores, MD simulations, and MM-PBSA binding free energy calculations
- **Visible evidence base** Methods descriptions, results narrative, Tables 1-4 (referenced), Figures 1-7 (referenced), supporting information files (S1-S3 Tables, S1-S3 Figures, referenced)
- **Missing materials affecting confidence** Figures and tables not provided in the submitted text; structural models not available for independent verification; no raw MD trajectory data or convergence metrics; no details on HADDOCK docking scores or cluster analysis; no information on software versions for some tools; no statistical analysis of MM-PBSA differences

## Reviewer
- **Overall assessment** The manuscript addresses a clinically relevant question with a reasonable computational strategy, but the evidence presented does not fully support several central claims. The workflow is described in adequate detail, yet the results rely heavily on qualitative comparisons and single trajectories without statistical rigor. The absence of actual figures and tables in the provided material prevents independent verification of key quantitative results. The discussion appropriately acknowledges limitations, but the conclusions overstate the mechanistic insight derived from the data. The manuscript would benefit from additional validation steps, clearer presentation of uncertainties, and a more cautious interpretation of computational predictions as hypothesis-generating rather than mechanistic findings.

- **Who would be interested in the results, and why** Researchers in the fields of primary immunodeficiencies, particularly Wiskott-Aldrich syndrome genetics and genotype-phenotype correlations, would find the variant prioritization useful. Computational biologists working on protein-protein interaction prediction and missense variant effect assessment may be interested in the integrated workflow. Clinicians involved in genetic diagnosis of WAS may appreciate the prioritization of variants for functional testing. The potential therapeutic angle regarding the WASP-WIP interface could interest drug discovery groups focused on protein-protein interaction modulation.

- **Major strengths** The manuscript addresses a clinically important gap by systematically evaluating WH1 domain missense variants for their potential to disrupt the WASP-WIP interaction. The integrated approach combining multiple prediction tools, evolutionary conservation, structural modeling, docking, and MD simulations is methodologically comprehensive. The inclusion of a variant with known experimental evidence of impaired WIP binding (Y107C) as a benchmark is a good practice. The authors appropriately acknowledge the limitations of computational predictions and emphasize the need for experimental validation. The discussion of genotype-phenotype correlations in WAS is well contextualized within the existing literature.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The manuscript claims that C43Y, L46P, C73Y, and Y107C are "potential disruptors of the WASP-WIP interaction" based on MD simulations and MM-PBSA calculations
- **Evidence pointer** Results section 6 and 7, Tables 3-4, Figures 6-7, location not provided
- **Concern** The central claim of identifying disruptors relies on MM-PBSA binding free energy differences that are not subjected to statistical testing. The reported values for C43Y and L46P are close to wild-type (-41.61 and -42.16 vs -40.35 kcal/mol), with standard deviations that likely overlap substantially. The manuscript does not report whether these differences are statistically significant or within the expected error of the MM-PBSA method. Additionally, each system is represented by a single MD trajectory, which is insufficient to assess sampling convergence or trajectory-to-trajectory variability. The claim that these variants are "disruptors" is therefore not established from the provided evidence.
- **Why it matters** The primary conclusion of the manuscript depends on distinguishing genuine binding destabilization from computational noise. Without statistical treatment or replicate simulations, the differences in binding free energy cannot be interpreted as meaningful biological signals. This undermines the validity of the variant prioritization that is the main contribution of the study.
- **Resolution test** Provide at least three independent MD replicates per system with convergence assessment, report mean and standard error for MM-PBSA values, and perform appropriate statistical tests (e.g., t-test or bootstrap) comparing mutant to wild-type. Alternatively, rephrase claims to indicate that these variants show "potentially altered binding profiles requiring experimental confirmation" rather than "disruptors."

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological validity
- **Claim pointer** The manuscript states that homology modeling was performed for the WASP WH1 domain using SWISS-MODEL with N-WASP EV1H domain (PDB 2IFS) as template, and that the refined model was used for subsequent docking and MD simulations
- **Evidence pointer** Methods section 5, Results section 5, Figure 5, location not provided
- **Concern** The manuscript does not report the sequence identity between the WASP WH1 domain and the N-WASP EV1H template, nor the model quality scores (e.g., QMEAN, GMQE) from SWISS-MODEL. More critically, the use of a homology model rather than an experimentally determined structure introduces uncertainty that propagates through docking and MD simulations. The manuscript does not discuss how model uncertainty might affect the conclusions. Additionally, the WIP C-terminal domain model was generated by three different servers, but the selection criteria for the "best" model beyond Ramachandran statistics are not described. The choice of the AlphaFold3 model over D-I-TASSER or Robetta models is not justified in terms of structural accuracy for the binding interface.
- **Why it matters** The reliability of all downstream predictions depends on the quality of the input structures. If the homology models contain errors in the binding interface, the docking poses and MD results may be artifacts of the model rather than genuine properties of the WASP-WIP complex. Without reporting model quality metrics and validation of the binding interface, the structural basis of the conclusions is not established.
- **Resolution test** Report sequence identity, model quality scores, and superimposition of the model onto the template. Validate the binding interface by comparing with known interaction data or performing cross-docking with alternative models. If possible, use experimentally determined structures of the WH1 domain or WIP C-terminus if available.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The manuscript claims that "PRODIGY predicted less favorable binding affinities for C43Y, L46P, C73Y, and Y107C" based on docking results
- **Evidence pointer** Results section 5, Table 3, Figure 6, location not provided
- **Concern** The PRODIGY predictions are based on a single docked pose per complex, selected from HADDOCK output. The manuscript does not report whether the docking results were consistent across multiple clusters or poses, nor whether the selected pose represents the most populated or most energetically favorable cluster. The differences in predicted binding affinity between wild-type and mutants are small (e.g., -11.7 vs -9.5 kcal/mol for C43Y), and the error of PRODIGY predictions is not reported. Without information on docking pose selection criteria and the variability of PRODIGY predictions across alternative poses, the claim of "less favorable binding affinities" is not robustly supported.
- **Why it matters** Docking scores and binding affinity predictions are highly sensitive to the input pose. If the selected poses are not representative or if alternative poses give different affinity predictions, the ranking of variants as disruptors may change. This directly affects the prioritization of variants for experimental validation, which is a stated goal of the study.
- **Resolution test** Report the HADDOCK clustering results, the number of poses in the selected cluster, and the PRODIGY predictions for the top several clusters. Provide confidence intervals or standard deviations for PRODIGY predictions if available. Alternatively, use consensus scoring from multiple docking tools to strengthen the affinity predictions.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Interpretive caution
- **Claim pointer** The manuscript states that "C43Y showed the largest deviations in RMSD, SASA, and Rg and the lowest hydrogen bond count among the simulated complexes" and interprets this as indicating structural destabilization
- **Evidence pointer** Results section 6, Figure 7, S3 Table, location not provided
- **Concern** The interpretation of RMSD, SASA, Rg, and hydrogen bond differences as evidence of "destabilization" is not straightforward. Higher RMSD could indicate a conformational change rather than destabilization, and the functional relevance of increased SASA or Rg depends on the specific region affected. The manuscript does not analyze which residues or secondary structure elements contribute to the observed differences, nor whether the changes occur at the binding interface or elsewhere in the protein. The hydrogen bond count is a global measure and may not reflect interface-specific interactions. The claim of "destabilization" is therefore an interpretation that goes beyond the descriptive statistics presented.
- **Why it matters** The mechanistic interpretation of the MD results is a key part of the manuscript's contribution. If the structural changes are not localized to the binding interface or are not clearly linked to functional impairment, the claim that these variants disrupt the WASP-WIP interaction is weakened. A more detailed analysis of the interface dynamics would strengthen the interpretation.
- **Resolution test** Perform per-residue RMSF analysis focused on the binding interface, calculate interface-specific hydrogen bonds and contacts, and analyze the distance between key interface residues over time. Compare the conformational ensembles of mutant and wild-type using principal component analysis or similar methods to identify distinct conformational states.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity and completeness
- **Affected element** Methods section 7, MD simulation parameters
- **Evidence pointer** Methods section 7, location not provided
- **Issue** The manuscript states that equilibration was performed under NPT conditions for 125 ps, but does not specify the temperature coupling method, pressure coupling method, or the target temperature. The production run is described as 200 ns, but the integration time step is not reported.
- **Required correction** Specify the temperature and pressure coupling algorithms (e.g., V-rescale, Parrinello-Rahman), the target temperature, and the integration time step. This information is essential for reproducibility.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Clarity and completeness
- **Affected element** Methods section 7, MD simulation parameters
- **Evidence pointer** Methods section 7, location not provided
- **Issue** The manuscript states that energy minimization was performed for 50000 steps with positional restraints on heavy atoms, but does not specify the force constant used for the restraints or whether the restraints were applied during equilibration.
- **Required correction** Report the force constant for positional restraints and clarify whether restraints were applied during equilibration and gradually released.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Clarity and completeness
- **Affected element** Methods section 6, Docking parameters
- **Evidence pointer** Methods section 6, location not provided
- **Issue** The manuscript states that HADDOCK v2.4 was used with default parameters, but does not specify the number of docking poses generated, the number of clusters analyzed, or the scoring function used for ranking.
- **Required correction** Report the number of models generated, the clustering criteria, and the ranking method for selecting the final docked complex.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Clarity and completeness
- **Affected element** Results section 2, Table 1
- **Evidence pointer** Results section 2, Table 1, location not provided
- **Issue** The manuscript states that "almost all of the selected variants were classified as deleterious by SIFT" but does not provide the specific SIFT scores for each variant in the main text. The exceptions (T111P and E133D) are mentioned but not discussed in terms of their potential implications.
- **Required correction** Provide the full list of SIFT scores in Table 1 or a supplementary table, and briefly discuss why T111P and E133D were retained despite not being predicted as deleterious.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Interpretive caution
- **Affected element** Discussion, paragraph on L46P
- **Evidence pointer** Discussion section, location not provided
- **Concern** The manuscript states that L46P "may affect the conformational behavior or regulation of the complex without producing a clear change in its average predicted binding energy" and cites previous experimental studies. However, the connection between the MD observations and the cited experimental findings is not explicitly drawn, and the reader is left to infer how the computational results support or refine the experimental data.
- **Required correction** Explicitly state which MD-derived parameters support the interpretation of altered conformational behavior and how they relate to the cited experimental observations.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Clarity and completeness
- **Affected element** Methods section 8, MM-PBSA equation
- **Evidence pointer** Methods section 8, location not provided
- **Issue** The manuscript states that MM-PBSA calculations were performed using the gmx_MMPBSA tool, but the equation for binding free energy is referenced without being shown. The decomposition into Van der Waals, electrostatic, polar solvation, and SASA contributions is mentioned, but the specific terms are not defined.
- **Required correction** Provide the full equation for the MM-PBSA binding free energy and define each term. This is standard practice for computational studies.

- **Concern ID** R1-m7
- **Severity** Minor
- **Axis** Clarity and completeness
- **Affected element** Results section 5, Table 3
- **Evidence pointer** Results section 5, Table 3, location not provided
- **Issue** The manuscript reports HADDOCK scores and PRODIGY binding affinities for all 28 variants in Table 3, but the criteria for selecting the five variants for MD simulation are only partially described. The text mentions "integrated screening results" but does not specify the exact thresholds or decision rules used.
- **Required correction** Clearly describe the selection criteria for the five variants chosen for MD simulation, including any score cutoffs or ranking rules applied.

## Risk / unsupported claims
- The claim that C43Y, L46P, C73Y, and Y107C are "potential disruptors of the WASP-WIP interaction" is not statistically supported due to lack of replicate simulations and significance testing
- The claim that "25 of the 28 variants occurred at highly conserved residues" is presented as supporting functional relevance, but conservation alone does not establish a role in WIP binding specifically
- The statement that "the convergence of predictions observed across used computational tools confirms that all selected mutations are strongly associated with protein damage and disease symptoms" overstates the certainty of computational predictions, which are hypothesis-generating rather than confirmatory
- The claim that the WASP-WIP interface is "a potential target for therapeutic strategies" is speculative and not supported by any functional or pharmacological data in this study
- The assertion that "C43Y showed the largest deviations in RMSD, SASA, and Rg and the lowest hydrogen bond count" is descriptive but the interpretation of these differences as "destabilization" is not directly supported by the data presented
- The manuscript states that "PRODIGY predicted less favorable binding affinities" for several variants, but the differences are small and no error estimates or statistical comparisons are provided, making the claim unverifiable from the provided evidence