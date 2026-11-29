## Review setup
- **Input scope** Full manuscript text, including abstract, introduction, methods, results, conclusions, and figure/table references. Figures, schemes, and tables themselves were not provided.
- **Assessment boundary** Scientific soundness, methodological rigor, validity of claims relative to provided evidence, and alignment with Nature-style criteria. Editorial and formatting issues are noted only where they affect scientific clarity.
- **Shared manuscript claim summary** The authors report an in silico-guided screening strategy for identifying a high-affinity PD-L1 aptamer (Apt15917, Kd = 20.73 nM), and its use in a label-free electrochemical aptasensor on a reduced graphene oxide-modified screen-printed electrode, with a linear range of 0.01–100 nM, LOD of 0.0074 nM, good selectivity, reproducibility (RSD 1.4%), and storage stability (98.5% retention at 10 days).
- **Visible evidence base** Text descriptions of computational docking results (HDOCK scores, interface areas, binding energies), EIS-Langmuir affinity analysis, SEM characterization, CV and SWV electrochemical data, selectivity, reproducibility, stability, and spiked-serum recovery data. Figure and table numbers are cited but the actual figures and tables were not available for inspection.
- **Missing materials affecting confidence** Figures 1-7, Schemes 1-2, Tables 1-4, and Table S2 were not provided. Raw data, error bars, statistical analysis details, and experimental replicates beyond stated n values are not verifiable. The full sequences of the aptamer candidates and the random ssDNA control are not shown in the text.

## Reviewer

### Overall assessment
The manuscript presents a potentially useful integration of computational aptamer screening with electrochemical biosensing for PD-L1 detection. The authors are commendably transparent about a key limitation, the absence of a matched random-sequence control, which is essential for establishing sequence-specific binding. However, the current evidence base, as presented in text without the actual figures and tables, is insufficient to fully evaluate the robustness of the reported analytical performance and the validity of the computational screening claims. The work is of interest to the biosensor and aptamer communities, but several technical concerns must be resolved before the core claims are established.

### Who would be interested in the results, and why
Researchers in the fields of biosensor development, aptamer engineering, cancer diagnostics, and liquid biopsy would find this work relevant. The combination of in silico screening with electrochemical detection offers a workflow that could reduce the time and cost of aptamer-based sensor development. Clinicians and translational researchers interested in immune checkpoint monitoring may also find the PD-L1 detection platform of interest, provided the specificity and clinical validity are more rigorously demonstrated.

### Major strengths
- The integration of computational screening with experimental validation is a timely and potentially efficient approach to aptamer discovery.
- The use of EIS-Langmuir analysis to estimate Kd on the sensor surface is a practical and relevant method.
- The authors acknowledge a significant limitation (lack of a matched random ssDNA control) in the conclusions, which is scientifically honest.
- The analytical performance metrics, if fully supported by the data, are competitive with other reported PD-L1 biosensors.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Specificity and binding mechanism
- **Claim pointer** The manuscript claims that Apt15917 is a high-affinity PD-L1-binding aptamer and that the sensor response is due to specific aptamer-PD-L1 recognition.
- **Evidence pointer** Section 3.2, Figure 3, Table 2, Section 3.5, Figure 7B
- **Concern** The absence of a matched random ssDNA sequence control is a critical flaw. The authors note this in the conclusions, but the claim of specific binding is not established without it. The observed signal changes could be due to non-specific electrostatic interactions between the negatively charged DNA backbone and positively charged protein residues, or to surface adsorption effects. The comparison between Apt15917 and Apt518334, while useful, does not substitute for a control that is matched in length, base composition, and immobilization chemistry but lacks the presumed specific binding motif.
- **Why it matters** Without a matched control, the fundamental mechanism of the sensor is unproven. The core claim of the paper, that a computationally selected aptamer provides specific PD-L1 recognition, is not supported by the provided evidence. This is a blocking issue for establishing the scientific validity of the approach.
- **Resolution test** Provide data from a sensor fabricated with a scrambled or random ssDNA sequence of identical length and base composition, tested against PD-L1 under identical conditions. The response of this control sensor should be significantly lower than that of the Apt15917 sensor across the full dynamic range. Additionally, a binding assay (e.g., ITC, MST, or SPR) with the free aptamer in solution would strengthen the claim of intrinsic affinity.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Data verifiability and statistical rigor
- **Claim pointer** The manuscript reports specific values for Kd (20.73 nM), LOD (0.0074 nM), RSD (1.4%), and recovery (95.6-105.0%).
- **Evidence pointer** Section 3.2, Section 3.5, Figures 3 and 7, Tables 3 and 4
- **Concern** The actual figures and tables are not provided in the manuscript text. The text describes trends and final values, but the quality of the fits, the scatter of the data, the error bars, and the statistical significance of differences (e.g., selectivity vs. interferents) cannot be assessed. For the LOD calculation, the standard deviation of the blank (σ) and the slope (S) are not reported, making it impossible to verify the LOD. The number of replicates for the recovery experiments is stated (n=3), but the individual data points and standard deviations are not shown.
- **Why it matters** The analytical performance claims are the primary output of the sensor work. Without access to the primary data, the reliability and reproducibility of these claims cannot be evaluated. This is a blocking issue for assessing the technical soundness of the sensor.
- **Resolution test** Provide the actual figures and tables with clear error bars and statistical annotations. Report the values of σ and S used for the LOD calculation. Show the individual data points for the recovery experiments and the selectivity tests, with appropriate statistical tests (e.g., t-test or ANOVA) to support claims of significant differences.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Computational screening methodology
- **Claim pointer** The manuscript claims that the in silico screening strategy, using virtual library generation, molecular docking, and structural analysis, successfully identified a high-affinity aptamer.
- **Evidence pointer** Section 2.2, Section 3.1, Figures 1 and 2, Table 2
- **Concern** The description of the virtual library generation is vague. The text states a library of approximately 1 x 10^7 sequences was generated, but the rules for sequence generation, the length of the sequences, and the diversity constraints are not specified. The docking protocol is described, but the scoring function details and the criteria for selecting the top candidates are not fully quantitative. The statement that the library is "six orders of magnitude smaller" than a SELEX library is a point of concern, as it raises questions about the diversity and coverage of the initial sequence space.
- **Why it matters** The novelty of the work lies partly in the computational approach. If the methodology is not reproducible or the search space is too limited, the general applicability of the strategy is questionable. The claim that this approach is an efficient alternative to SELEX is not supported by a comparison with a SELEX-derived aptamer for the same target.
- **Resolution test** Provide a detailed description of the virtual library generation, including sequence length, randomization rules, and any filtering criteria. Justify the library size relative to the sequence space. Ideally, compare the performance of Apt15917 with a known PD-L1 aptamer from the literature under identical sensor conditions to demonstrate the advantage of the computational approach.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Sensor characterization and mechanistic evidence
- **Claim pointer** The manuscript claims that the sensor response is due to the formation of an insulating PD-L1-aptamer complex that impedes electron transfer.
- **Evidence pointer** Section 3.3, Figures 4 and 5
- **Concern** The text describes SEM images and CV/SWV data, but the actual figures are missing. The claim that the signal decrease is due to "steric hindrance" and "increased dielectric thickness" is a plausible hypothesis, but it is not directly tested. For example, no control experiments are described to rule out non-specific protein adsorption on the rGO or SA layers. The use of a label-free detection scheme is stated, but the mechanism of signal generation is inferred rather than proven.
- **Why it matters** A clear understanding of the sensing mechanism is important for optimizing the sensor and for claiming a general strategy. If non-specific adsorption is a major contributor, the selectivity claims are weakened.
- **Resolution test** Provide the SEM and electrochemical data. Include control experiments with a non-binding protein (e.g., a protein with a similar isoelectric point to PD-L1) and with a sensor lacking the aptamer to assess non-specific adsorption. Use techniques like EIS equivalent circuit fitting to quantify changes in charge-transfer resistance and capacitance, which would support the proposed mechanism.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity and reproducibility
- **Affected element** Section 2.3, Fabrication of the Electrochemical Aptasensor
- **Evidence pointer** Section 2.3
- **Issue** The text states that 3.5 μL of GO dispersion was drop-cast onto the electrode. The concentration of the GO dispersion is given (0.5 mg mL-1), but the volume of the dispersion and the resulting mass of GO on the electrode are not clearly linked to the electrode area. The drying conditions (temperature, time, atmosphere) are not specified.
- **Required correction** Specify the electrode area and the exact mass of GO deposited. Provide details on the drying process (e.g., 37 °C for 15 min in air). This is necessary for reproducibility.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Data presentation
- **Affected element** Section 3.5, Analytical Performance
- **Evidence pointer** Section 3.5, Figure 7A
- **Issue** The calibration curve is described as linear with log10(c/nM), but the text also mentions a linear fit for the low-concentration range on a linear scale. The rationale for using a semi-log plot for the full range and a linear plot for the low range is not explained. This could be confusing to the reader.
- **Required correction** Clarify the choice of data presentation. If the response is linear with log concentration, state this clearly and explain the physical basis. If there are two linear regions, discuss the potential reasons (e.g., different binding regimes).

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Literature context
- **Affected element** Section 1, Introduction
- **Evidence pointer** Section 1
- **Issue** The introduction mentions that computational aptamer screening is a promising alternative, but it does not critically compare the presented approach with other recent in silico methods, such as those using molecular dynamics simulations or machine learning.
- **Required correction** Add a brief discussion of the advantages and limitations of the presented docking-based approach compared to other computational methods, to better position the work in the current state of the art.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Terminology
- **Affected element** Section 3.2, Affinity Evaluation
- **Evidence pointer** Section 3.2
- **Issue** The term "EIS-Langmuir analysis" is used. The Langmuir model is an adsorption isotherm. It is not entirely clear if the authors are fitting the EIS data to a Langmuir isotherm to extract Kd, or if they are using a different model. The text should clarify the exact fitting procedure.
- **Required correction** Briefly describe the Langmuir adsorption model as applied to the EIS data, including the equation used and the parameters fitted.

### Technical failings that need to be addressed before the case is established
- R1-M1: Lack of a matched random-sequence control for specificity.
- R1-M2: Inability to verify analytical performance claims without primary data (figures, tables, raw values).
- R1-M3: Insufficient detail on the computational library generation and selection criteria.

## Risk / unsupported claims
- The claim that Apt15917 is a "high-affinity" PD-L1 aptamer is not fully supported without a matched control and a solution-based affinity measurement. The reported Kd of 20.73 nM is an apparent surface Kd, which may differ from the intrinsic affinity.
- The claim that the computational screening strategy is "efficient" and reduces workload is not supported by a quantitative comparison with SELEX or other methods.
- The claim of "excellent selectivity" is based on a limited set of interferents (PD-1, IgG, HSA, casein, BSA) and cannot be generalized without testing against a broader panel of serum proteins.
- The clinical utility for "liquid biopsy and cancer immunotherapy monitoring" is speculative, as only spiked buffer/serum samples were tested, not patient samples.
- The mechanism of signal generation (steric hindrance and dielectric thickness) is a hypothesis that is not directly tested with control experiments.