## Review setup
- **Input scope** Full manuscript text (abstract, introduction, results, discussion, methods) as provided
- **Assessment boundary** Scientific content, experimental design, data interpretation, and internal consistency of the reported findings
- **Shared manuscript claim summary** The intrinsically disordered N-terminal domain of Annexin A11 directly binds Ca2+, and this binding acts as a switch that enhances RNA and lipid vesicle binding while modulating liquid-liquid phase separation, with mechanistic insights proposed from limited proteolysis and molecular dynamics simulations
- **Visible evidence base** ITC, MST, pull-down assays, limited proteolysis, mass spectrometry, AlphaFold 3 predictions, MD simulations, turbidity-based LLPS assays, FE-SEM/EDS
- **Missing materials affecting confidence** Raw data files, full gel images, ITC thermograms, MD simulation trajectories, statistical analysis details, supplementary figures referenced but not provided, exact experimental replicates for several assays

## Reviewer
- **Overall assessment** The manuscript reports a potentially interesting finding that the intrinsically disordered N-terminal domain of Annexin A11 can directly bind Ca2+ and that this binding modulates RNA and lipid vesicle interactions. However, the evidence presented is incomplete in several critical areas. The ITC data are described but not shown in the main text, the pull-down assays lack quantitative loading controls, and the MD simulations are presented as supporting a specific mechanism without sufficient validation. The claim that Ca2+ acts as a "functional switch" is supported by the data but the mechanistic interpretation, particularly the role of Arg116, is speculative and not directly tested. The manuscript would benefit from additional experiments to confirm the proposed mechanism and to rule out artifacts.

- **Who would be interested in the results, and why** Researchers studying Annexin A11 biology, particularly in the context of ALS/FTD pathogenesis, RNA transport, and membrane trafficking. Also of interest to the broader community studying intrinsically disordered proteins, low-complexity domains, and calcium signaling. The finding that a disordered domain can directly bind Ca2+ and that this regulates multivalent interactions is conceptually novel and could have implications for understanding similar domains in other proteins.

- **Major strengths** The study addresses an important and under-explored question: whether the N-terminal domain of ANXA11, previously considered a passive tether, has intrinsic regulatory capacity. The combination of biophysical methods (ITC, MST) with structural predictions (AlphaFold 3) and simulations (MD) is appropriate. The use of multiple orthogonal assays for RNA and lipid binding strengthens the conclusions. The finding that Ca2+ reduces LLPS propensity while RNA partially restores it is interesting and potentially significant.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "ITC measurements revealed a single high-affinity binding site for the Nt domain, with an apparent 1:1 stoichiometry (N = 1) and a dissociation constant (Kd) of 2.4 ± 0.6 μM"
- **Evidence pointer** Results section "Quantification of Ca2+ interaction with ANXA11 Nt domain via ITC"; Figure 1 (location not provided)
- **Concern** The ITC data are described in the text but the actual thermogram, binding isotherm, and fit parameters are not shown in the main figures. The reader cannot assess the quality of the fit, the heat of dilution correction, or whether the single-site model is appropriate. Additionally, the stoichiometry is reported as exactly 1, which is unusual for a disordered domain with multiple potential low-affinity sites.
- **Why it matters** The ITC data are the primary quantitative evidence for direct Ca2+ binding to the Nt domain. Without seeing the raw data and fit, the claim of a single high-affinity site cannot be evaluated. This is the foundational claim of the paper.
- **Resolution test** Provide the full ITC thermogram and binding isotherm with fit residuals. Show that the single-site model is statistically justified compared to a two-site or cooperative model. Report the error on the stoichiometry.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "Limited proteolysis and molecular dynamics simulations suggest a working mechanism in which Ca2+ coordinates backbone carbonyl groups, increasing the solvent accessibility of residue Arg116"
- **Evidence pointer** Results section "Ca2+ influences proteolytic accessibility of the ANXA11 Nt domain"; Figures 2a, 2d, 2e; Figures S6-S8 (location not provided)
- **Concern** The mechanistic claim that Ca2+ binding to backbone carbonyls increases Arg116 solvent accessibility is based on MD simulations that are not described in sufficient detail. The force field, simulation length, number of replicates, and convergence criteria are not stated. The claim that Ca2+ "competes" for backbone carbonyl groups is not directly demonstrated. The proteolysis data show increased susceptibility in the presence of Ca2+, but this could be due to many factors, including a general loosening of the ensemble rather than a specific effect at Arg116.
- **Why it matters** The proposed mechanism is a central part of the paper's narrative. If the MD simulations are not robust or the interpretation is not unique, the mechanistic claim is not established. The link between increased proteolysis and a specific conformational change at Arg116 is not proven.
- **Resolution test** Provide full details of the MD simulations (force field, water model, simulation time, number of replicates, analysis methods). Show that the increased solvent accessibility of Arg116 is statistically significant across replicates and is specifically dependent on Ca2+ binding. Consider testing the role of Arg116 directly, for example by mutating it and measuring RNA/lipid binding.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "our results demonstrate that Nt is able to bind to LipoA in the presence of Ca2+... Notably, no binding was observed when the interaction between Nt and LipoA was tested in the presence of EGTA"
- **Evidence pointer** Results section "ANXA11 Nt binds to lipid vesicles and unexpectedly, it requires Ca2+"; Figure 3a (location not provided)
- **Concern** The pull-down assay for lipid vesicle binding is described but the data are not shown in the main text. The claim that binding is Ca2+-dependent is based on a comparison between "no added Ca2+" and "Ca2+ added" conditions, but the residual binding in the absence of added Ca2+ is attributed to Ca2+ bound during purification. This is plausible but not directly demonstrated. The MST data for lipid binding (Figure 3b) show a Kd of 100 ± 20 μM, which is relatively weak, and the control with EGTA shows complete loss of binding. However, the possibility of Ca2+-induced vesicle aggregation affecting the MST signal is not fully addressed.
- **Why it matters** The Ca2+-dependent lipid binding is a key novel finding. If the assay is not robust or the interpretation is confounded by aggregation artifacts, the conclusion is not secure.
- **Resolution test** Show the pull-down gel data with appropriate loading controls. Demonstrate that the residual binding in the absence of added Ca2+ is due to bound Ca2+ (e.g., by pre-treating the protein with EGTA and desalting, as described for the RNA binding assay). Address the possibility of vesicle aggregation in the MST experiments, for example by performing the titration at lower vesicle concentrations or using a different method such as sedimentation.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Scientific importance
- **Claim pointer** "These findings lead to the hypothesis that Ca2+ can modulate ANXA11 Nt conformational properties and multivalent interactions, providing biochemical insights into the molecular mechanisms underlying RNA transport."
- **Evidence pointer** Discussion section
- **Concern** The physiological relevance of the findings is not established. The Kd for Ca2+ binding to the Nt is 2.4 μM, which is within the range of local Ca2+ concentrations at release sites, but the authors do not discuss how this relates to the resting cytosolic Ca2+ concentration of ~100 nM. The claim that this is a "functional switch" implies a regulatory role, but no cellular or in vivo experiments are presented to support this. The connection to RNA transport is speculative.
- **Why it matters** The paper's significance depends on the claim that Ca2+ regulation of the Nt is physiologically relevant. Without cellular validation, the importance of the finding is limited.
- **Resolution test** Discuss the physiological context more thoroughly. If possible, perform experiments in cells or cell extracts to test whether Ca2+ regulates ANXA11 Nt-mediated RNA binding or phase separation in a cellular context.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity and reproducibility
- **Affected element** Methods section "ANXA11 Nt domain production"
- **Evidence pointer** Materials and Methods (location not provided)
- **Issue** The methods state that the Nt domain was produced "following previously published purification protocols" but do not provide sufficient detail for reproduction. The presence of the thioredoxin tag is mentioned but its exact position and the cleavage strategy (if any) are not described.
- **Required correction** Provide a full description of the expression construct, including the tag sequence, cleavage site, and purification steps. State the final purity and how it was assessed.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Data presentation
- **Affected element** Results section "Ca2+ enhances ANXA11 Nt interaction with RNA"
- **Evidence pointer** Figure 1b, 1c (location not provided)
- **Issue** The pull-down data in Figure 1b are described as showing "residual binding" in the absence of added Ca2+, but the quantitative densitometric analysis is not shown. The reverse pull-down data in Figure 1c are shown as bar graphs with error bars, but the number of replicates and the statistical test used are not stated in the figure legend or text.
- **Required correction** Show the densitometric analysis for Figure 1b. State the number of replicates and the statistical test used for Figure 1c.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Interpretation
- **Affected element** Results section "Ca2+ modulates the phase separation properties of the ANXA11 Nt domain"
- **Evidence pointer** Figure 2f (location not provided)
- **Issue** The turbidity data are described as showing that Ca2+ reduces LLPS propensity, but the data are only shown for one protein concentration and one set of conditions. The authors do not discuss whether the effect is specific to Ca2+ or could be a general salt effect.
- **Required correction** Include a control with a different divalent cation (e.g., Mg2+) in the LLPS assay. Discuss the salt dependence of the effect.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Discussion section
- **Evidence pointer** Discussion (location not provided)
- **Issue** The discussion states that "the Nt sequence presents an overwhelming abundance of proline residues, which constitute almost one-third of the domain residues (59 out of 191)." This is a key point for the proposed mechanism, but the sequence analysis is not shown in the main text.
- **Required correction** Include the sequence composition analysis (Figure S1) in the main text or refer to it more explicitly.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Data presentation
- **Affected element** Results section "ANXA11 Nt domain concurrent binding to RNA and lipid vesicle is Ca2+ dependent"
- **Evidence pointer** Figure 4a, 4b (location not provided)
- **Issue** The statistical analysis for the three-component binding assay is not described. The authors state that differences were statistically significant (p < 0.01 and p < 0.001) but do not specify which test was used or how many replicates were performed.
- **Required correction** State the statistical test and the number of replicates for the data in Figure 4.

## Risk / unsupported claims
- The claim that Ca2+ binding to the Nt domain is a "functional switch" is supported by the in vitro data but the physiological relevance is not established.
- The proposed mechanism involving Arg116 is speculative and not directly tested.
- The claim that the Nt domain can "simultaneously" bind RNA and lipid vesicles is based on a single assay and needs further validation.
- The statement that the thioredoxin tag does not interfere with Ca2+ binding is based on "previous thermodynamic validations" but no data are shown.
- The MD simulation results are not described in sufficient detail to assess their validity.
- The claim that Ca2+ binding reduces LLPS propensity is based on turbidity measurements alone, which can be affected by many factors.