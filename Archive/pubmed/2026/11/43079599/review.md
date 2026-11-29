## Review setup
- **Input scope** Full manuscript text (abstract, introduction, methods, results, discussion, conclusion) with figure legends and tables
- **Assessment boundary** Scientific validity of claims based on the provided text; no assessment of editorial fit or journal policy
- **Shared manuscript claim summary** The authors report that naturally occurring polymorphisms in HIV-1 subtypes A1 and D do not substantially alter integrase structure or dolutegravir binding mechanism, and that major INSTI resistance mutations induce similar stability effects across subtypes A1, D, and B, supporting DTG-based regimens in these populations.
- **Visible evidence base** Methods descriptions, results narrative, two tables, four figure legends, supplementary figure reference
- **Missing materials affecting confidence** Actual figures and supplementary figures not provided; no sequence accession numbers; no raw data for docking scores or interaction distances; no statistical analysis details; no molecular dynamics simulations; no functional validation data

## Reviewer
- **Overall assessment** This manuscript addresses a clinically relevant question regarding whether naturally occurring polymorphisms in HIV-1 subtypes A1 and D affect integrase structure and dolutegravir binding. The study uses established computational methods including homology modeling, molecular docking, and stability prediction. The core finding that NOPs do not substantially alter DTG binding is plausible but rests entirely on in silico predictions without experimental validation. The manuscript is clearly written and the methods are generally reproducible, though several technical details are missing. The main weakness is that the conclusions extend beyond what the computational evidence can support, particularly the claim that these findings "support the use of DTG-based regimens" in these populations. The study is a modest incremental contribution to the existing literature on subtype-specific integrase polymorphisms and INSTI binding.

- **Who would be interested in the results, and why** HIV clinicians and researchers in East Africa and other regions where subtypes A1 and D predominate would be interested, as the findings bear on DTG-based first-line therapy decisions. Computational biologists studying integrase structure and drug binding would also find the structural predictions of interest. However, the lack of experimental validation limits the impact for clinical audiences.

- **Major strengths** The study addresses an understudied population-relevant question. The methods are standard and generally appropriate for the research question. The authors appropriately acknowledge the limitations of in silico predictions. The comparison across three subtypes (A1, D, B) provides a useful framework. The identification of a previously unresolved helical segment in the C-terminal domain is an interesting structural observation.

- **Major Concerns** The central claim that NOPs do not substantially alter DTG binding is based solely on docking and stability predictions without experimental validation. The conclusion that these findings support DTG-based regimens in these populations is an overreach from computational data. The study lacks molecular dynamics simulations that would strengthen confidence in the stability predictions. The functional significance of the identified helical segment is not explored. The clinical relevance of the findings is not established.

- **Minor Comments** Several methodological details are missing. The definition of "naturally occurring polymorphisms" is narrow and may conflate subtype-specific differences with true polymorphisms. The discussion of previous literature is somewhat selective. The manuscript would benefit from a more nuanced interpretation of the stability predictions.

- **Technical failings that need to be addressed before the case is established** R1-M1 (lack of experimental validation for the central claim), R1-M2 (overreach in clinical conclusions), R1-M3 (missing methodological details that affect reproducibility)

- **Assessment against Nature-style criteria** 
  - Originality: Moderate. The application of computational methods to subtypes A1 and D is somewhat novel, but the approach is standard and the findings are largely confirmatory of existing knowledge about integrase conservation.
  - Scientific importance: Moderate. The question is clinically relevant, but the computational-only approach limits the strength of conclusions that can be drawn.
  - Interdisciplinary readership: Limited. The manuscript is primarily of interest to HIV researchers and computational biologists; the clinical implications are not sufficiently developed to attract a broader audience.
  - Technical soundness: The methods are generally appropriate, but several technical details are missing and the lack of experimental validation is a significant limitation.
  - Readability for nonspecialists: The manuscript is clearly written and accessible, though some computational details may be challenging for clinical readers.

- **Recommendation posture** Currently not established from the provided evidence. The computational findings are interesting but the central claims require experimental validation or at minimum molecular dynamics simulations to be convincing. The clinical conclusions are not supported by the evidence presented.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence strength
- **Claim pointer** The authors claim that "naturally occurring polymorphisms in HIV-1 subtypes A1 and D did not substantially alter integrase structure or DTG binding mechanism" and that "major INSTI resistance mutations induced similar effects across all subtypes."
- **Evidence pointer** Results sections "Molecular docking and interaction analysis" and "Mutation induced stability changes and DTG binding energy"; Tables 1 and 2
- **Concern** The central claims rest entirely on computational predictions from homology modeling, docking, and mCSM stability predictions. No experimental validation is provided. The docking results are qualitative descriptions of interactions without quantitative binding affinity comparisons. The mCSM predictions are not validated by molecular dynamics simulations or experimental mutagenesis studies. The claim that NOPs do not "substantially alter" DTG binding is a negative result that requires stronger evidence to be convincing.
- **Why it matters** The clinical relevance of the findings depends on the accuracy of these predictions. Computational predictions of protein-ligand interactions are known to have significant error rates. Without experimental validation, the conclusions cannot be considered established.
- **Resolution test** Provide experimental validation such as integrase strand transfer assays comparing subtypes A1, D, and B with DTG, or at minimum molecular dynamics simulations to confirm the stability predictions. Alternatively, temper the claims to reflect the predictive nature of the findings.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Conclusion support
- **Claim pointer** The conclusion states "These findings indicate that the core determinants of HIV-1 integrase-DTG interactions are highly conserved, supporting DTG-based regimens in populations where subtypes A1 and D are dominant."
- **Evidence pointer** Conclusion section
- **Concern** The conclusion that these findings "support DTG-based regimens" in these populations is an overreach. The study provides no clinical data, no virological outcomes, and no pharmacokinetic or pharmacodynamic evidence. The computational predictions of structural conservation cannot directly support clinical recommendations. This claim goes beyond the scope of the evidence presented.
- **Why it matters** Clinical recommendations require evidence from clinical trials, observational studies, or at minimum virological data from patient samples. A computational modeling study cannot support clinical recommendations without such evidence.
- **Resolution test** Remove or substantially temper the clinical recommendation. The conclusion should be limited to stating that the structural predictions suggest no subtype-specific barrier to DTG efficacy, pending clinical validation.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Reproducibility
- **Claim pointer** The methods describe the use of SWISS-MODEL, AutoDock Vina, mCSM, and PRODIGY-LIG, but several parameters and details are missing.
- **Evidence pointer** Methods sections "Prediction of the three-dimensional structure and quality assessment," "Molecular docking," "Changes in Gibbs free energy and binding energy"
- **Concern** Several methodological details are missing that would affect reproducibility. The number of sequences used to generate consensus sequences is not stated. The criteria for selecting sequences from the Los Alamos database are not fully described. The docking grid dimensions and center coordinates are not provided. The mCSM analysis uses a specific mutation list, but the rationale for selecting these mutations is not given. The PRODIGY-LIG analysis does not specify which complex structures were used.
- **Why it matters** Reproducibility is a core requirement for computational studies. Missing parameters prevent other researchers from replicating the work and assessing its validity.
- **Resolution test** Provide complete methodological details including sequence counts, selection criteria, docking grid parameters, and analysis parameters for all tools used.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Terminology
- **Affected element** Definition of "naturally occurring polymorphisms"
- **Evidence pointer** Methods section "Identification of naturally occurring polymorphisms"
- **Issue** The definition of NOPs as "inter-subtype amino acid differences relative to subtype B" conflates fixed subtype differences with true polymorphisms. Some of the identified differences may be subtype-defining residues rather than polymorphisms within a population.
- **Required correction** Clarify the terminology. Consider distinguishing between subtype-specific residues and polymorphic positions within subtypes.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Interpretation
- **Affected element** Discussion of stabilizing mutations
- **Evidence pointer** Discussion section, Table 2
- **Issue** The authors note that mutations at positions 143, 147, 148, and 155 generally increase complex stability, but do not discuss the potential functional significance of this finding. Stabilizing mutations could theoretically increase or decrease drug resistance depending on the mechanism.
- **Required correction** Add a brief discussion of what increased stability might mean functionally, and whether this has implications for resistance pathways.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Data presentation
- **Affected element** Figure quality and accessibility
- **Evidence pointer** Figures 1-4 legends
- **Issue** The figures are described in the legends but not provided in the manuscript text. The quality of structural figures is critical for evaluating the claims about the helical segment and docking interactions.
- **Required correction** Ensure figures are high-resolution and clearly labeled. Consider providing a supplementary figure showing the full structural alignment with the helical segment highlighted.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Literature context
- **Affected element** Discussion of previous studies
- **Evidence pointer** Discussion section
- **Issue** The discussion of previous studies on subtype-specific integrase polymorphisms is somewhat selective. The authors cite studies on subtypes C and CRF02-AG but do not discuss the broader literature on integrase sequence diversity and its implications for INSTI susceptibility.
- **Required correction** Expand the discussion to include a broader range of relevant studies, particularly those examining integrase polymorphisms in other non-B subtypes.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Statistical analysis
- **Affected element** Prevalence data
- **Evidence pointer** Results section "Generation of consensus sequences and identification of polymorphisms"; Supplementary Figure 1
- **Issue** The prevalence data for the identified NOPs is mentioned but not analyzed statistically. It is unclear whether the prevalence differences between subtypes are significant.
- **Required correction** Provide statistical analysis of prevalence differences or state that the study is not powered for such comparisons.

## Risk / unsupported claims
- The claim that findings "support the use of DTG-based regimens in populations where subtypes A1 and D are dominant" is not supported by the computational evidence presented.
- The claim that NOPs "did not substantially alter integrase structure or DTG binding mechanism" is based solely on computational predictions without experimental validation.
- The functional significance of the helical segment (residues 229-235) is discussed but not explored, and the claim that it is "unlikely to directly influence DTG binding" is speculative.
- The stability predictions from mCSM are presented as meaningful without validation against experimental data or molecular dynamics simulations.
- The statement that "major INSTI resistance mutations induced similar effects across all subtypes" is based on mCSM predictions that have not been experimentally verified.