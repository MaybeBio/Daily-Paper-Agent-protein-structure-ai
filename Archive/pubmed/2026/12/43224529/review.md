## Review setup
- **Input scope** Full manuscript text, including abstract, introduction, methodology, results, discussion, conclusion, and figure/table captions. No supplementary files were provided.
- **Assessment boundary** Assessment is limited to the claims and evidence presented in the supplied manuscript text. The GitHub repository, supplementary materials, and underlying datasets were not accessible for verification.
- **Shared manuscript claim summary** The authors present a computational analysis of structural errors in AlphaFold DB v4 and v6 predictions for Swiss-Prot proteins. They report a substantial decrease in total structural errors from v4 to v6, driven primarily by the complete disappearance of two histidine-specific error patterns. They further propose a PDB2PQR-based workflow for correcting side-chain errors and report success rates stratified by error type and pLDDT confidence interval.
- **Visible evidence base** Main text, Tables 1-3, Figures 1-3, and methodological descriptions. No supplementary data, code, or raw output files were available for inspection.
- **Missing materials affecting confidence** Supplementary files (detailed error lists, per-category correction rates, MSA depth and organism type analyses), the GitHub repository, and the full dataset of error annotations. These are referenced but not provided, limiting independent verification of several central claims.

## Reviewer
- **Overall assessment** The manuscript addresses a timely and practically relevant topic, namely the persistence of structural errors in successive releases of the AlphaFold Protein Structure Database. The observed reduction in histidine-specific errors between v4 and v6 is a clear and potentially valuable finding. However, the manuscript as presented has several weaknesses that prevent full confidence in the conclusions. The definition of "structural error" is operationalized through a specific bond-detection threshold, and the sensitivity of the results to this choice is not explored. The claim that v6 errors are "almost all new" is striking but the evidence is only stated, not shown. The correction workflow is pragmatic, but the success criteria are not fully defined, and the comparison between v4 and v6 correction rates is confounded by the different error-type distributions. The manuscript would benefit from a more rigorous treatment of uncertainty, a clearer presentation of the error-introduction analysis, and a more careful discussion of the limitations of the bond-detection approach.
- **Who would be interested in the results, and why** Researchers using AlphaFold predictions for structure-based drug design, protein engineering, or biophysical analysis would be directly interested, as the work quantifies the reliability of predicted structures and offers a practical correction strategy. Developers of structure-prediction pipelines and cheminformatics tools would also find the error taxonomy and the PDB2PQR-based repair workflow relevant. The finding that high-pLDDT regions can still contain errors is of general importance to the structural biology community.
- **Major Strengths** The manuscript addresses a clear and important question with direct practical implications. The comparison between two major database releases is well motivated. The error classification is systematic and the distinction between side-chain and backbone errors is useful. The proposed correction workflow is simple, computationally efficient, and potentially widely applicable. The observation that histidine-specific errors disappeared in v6 is a concrete and verifiable finding. The authors are transparent about the limitations of their correction approach for backbone errors.
- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The authors state that "almost all (3,898, 99.14%) [v6 errors] are new errors introduced specifically in v6."
- **Evidence pointer** Section "Structural errors detection", location not provided
- **Concern** This is a central and surprising claim, but the evidence is not presented in the manuscript. The authors do not describe how they determined whether a v6 error corresponds to a v4 error at the same residue position. Without a clear definition of "same error" (e.g., same residue, same error type, same structural context), the 99.14% figure is not interpretable. It is also unclear whether the comparison accounts for sequence differences between v4 and v6 entries, or whether the same protein can have different residue numbering in the two versions.
- **Why it matters** The claim that v6 errors are almost entirely new, rather than persistent from v4, is a key part of the manuscript's message. If this claim is not rigorously supported, the interpretation of the v4-to-v6 comparison changes substantially. It would also affect the practical guidance given to users of the database.
- **Resolution test** The authors should provide a detailed description of the error-matching procedure, including how corresponding residues are identified between v4 and v6, how error types are compared, and what constitutes a "new" versus a "persistent" error. Ideally, a confusion matrix or a Venn diagram showing the overlap of error-affected residues between versions should be provided.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The authors define a structural error as a "topological discrepancy between the expected chemical connectivity and the connectivity inferred from the atomic coordinates," with bond estimation performed by RDKit using a distance threshold of the sum of covalent radii plus 0.45 Å.
- **Evidence pointer** Section "Error detection", location not provided
- **Concern** The manuscript does not report the sensitivity of the results to the bond-detection threshold. The 0.45 Å tolerance is a critical parameter, and different values would likely change the number and type of detected errors. The authors also do not report how many errors are detected at the boundary of the threshold, or whether the v4-to-v6 reduction is robust to reasonable variations in this parameter. Furthermore, the use of a single bond-detection method (RDKit) without cross-validation against another tool or a reference set of experimentally determined structures limits confidence in the error calls.
- **Why it matters** The entire quantitative analysis depends on the reliability of the bond-detection step. If the threshold is too permissive, false positives will inflate error counts; if too strict, false negatives will miss real errors. Without a sensitivity analysis, the reader cannot assess the robustness of the reported numbers.
- **Resolution test** The authors should perform a sensitivity analysis by varying the bond-detection tolerance (e.g., 0.35, 0.40, 0.45, 0.50, 0.55 Å) and reporting how the total error counts and the v4-v6 comparison change. They should also validate their error calls against a small set of experimentally determined structures where the correct topology is known.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Scientific importance
- **Claim pointer** The authors state that "structural errors were significantly more prevalent in eukaryotes than in prokaryotes" and that "no link between MSA depth and error frequency" was found.
- **Evidence pointer** Section "Structural errors detection", location not provided
- **Concern** These analyses are mentioned in a single sentence and relegated to the supplementary files. Given that understanding the root causes of structural errors is a major motivation for the work, the lack of any quantitative detail in the main text is a significant omission. The reader cannot evaluate the strength of the claimed eukaryotic enrichment, nor the adequacy of the MSA depth analysis. It is also unclear how "organism type" was assigned and whether the analysis controlled for protein length, sequence composition, or other confounding factors.
- **Why it matters** The manuscript's contribution would be substantially strengthened if it could identify factors that predispose certain proteins or residues to structural errors. As presented, the claims are too vague to be useful or to guide future work.
- **Resolution test** The authors should present the key results of these analyses in the main text, including effect sizes, confidence intervals, and the statistical tests used. They should also describe the assignment of organism type and the definition of MSA depth, and discuss potential confounders.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Technical soundness
- **Claim pointer** The authors report that the PDB2PQR-based workflow successfully corrected 94.90% of side-chain errors in v4 and 69.01% in v6.
- **Evidence pointer** Section "Side-chain errors correction", Tables 2 and 3
- **Concern** The definition of "successful correction" is not fully specified. The authors state that errors are repaired by deleting erroneous atoms and rebuilding them with PDB2PQR, but it is not clear what criteria are used to determine that a correction is successful. Is it sufficient that the rebuilt structure no longer contains the specific error that was detected? Or is a more global validation performed, such as checking for new clashes or comparing the rebuilt structure to the original prediction? The manuscript also does not report the computational cost of the correction workflow in detail, beyond stating that it "solves side-chain errors in a matter of seconds."
- **Why it matters** The practical value of the proposed workflow depends on its reliability. If "success" is defined narrowly, the reported rates may overstate the usefulness of the method. A more rigorous evaluation would include checks for new errors introduced by the rebuilding process and a comparison of the corrected structure to the original prediction in terms of overall quality.
- **Resolution test** The authors should provide a precise definition of correction success, including the validation steps performed after rebuilding. They should also report the rate at which the correction workflow introduces new errors, and ideally compare the corrected structures to the original predictions using a global quality metric.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Interdisciplinary readership
- **Claim pointer** The authors state that "regions with pLDDT > 90 are implied to be suitable for any application requiring high accuracy according to the guidelines provided on the AlphaFold DB FAQ webpage."
- **Evidence pointer** Section "Structural errors detection", location not provided
- **Concern** The manuscript does not provide a citation or direct quote from the AlphaFold DB FAQ to support this characterization. The interpretation of pLDDT thresholds is a matter of ongoing discussion in the field, and the authors' framing may oversimplify the guidance. The finding that errors persist in high-pLDDT regions is important, but the framing would be more credible if the authors engaged with the broader literature on pLDDT interpretation.
- **Why it matters** The manuscript's message to users of AlphaFold predictions depends on the accuracy of this characterization. If the authors misrepresent the official guidance, their finding may be seen as more or less surprising than it actually is.
- **Resolution test** The authors should provide a direct citation to the AlphaFold DB FAQ or other official documentation, and ideally quote the relevant passage. They should also briefly discuss the ongoing debate about pLDDT thresholds and how their findings relate to it.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Readability for nonspecialists
- **Affected element** Introduction, Figure 1
- **Evidence pointer** Figure 1 caption
- **Issue** The figure caption is dense and uses technical language that may be difficult for nonspecialists to follow. The description of the histidine distortion patterns and the broken bond examples assumes familiarity with protein structure nomenclature.
- **Required correction** Consider simplifying the caption and adding a brief explanation of the structural features being shown. A schematic diagram of a protein backbone and side chain could help orient readers.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Methodology, Section "Error detection"
- **Evidence pointer** Section "Error detection", location not provided
- **Issue** The manuscript states that bond estimation is performed by RDKit, but does not specify the exact version of RDKit or the precise implementation details. The use of "2025.3.5" in the implementation section is helpful, but the bond-detection algorithm itself is not described in sufficient detail for reproduction.
- **Required correction** Provide a more detailed description of the bond-detection procedure, including the exact formula used for the distance threshold and any additional criteria (e.g., angle constraints) applied.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Scientific importance
- **Affected element** Results, Section "Structural errors detection"
- **Evidence pointer** Table 1
- **Concern** The table reports proportions of error types within each version, but the total number of proteins analyzed is not stated in the main text. The reader cannot assess the overall prevalence of errors without this context.
- **Required correction** Add the total number of proteins analyzed and the number of proteins affected by at least one error to the main text or table.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Readability for nonspecialists
- **Affected element** Results, Section "Side-chain errors correction"
- **Evidence pointer** Tables 2 and 3
- **Issue** The tables are clear, but the text does not explain why the correction success rate is lower for v6 than for v4 in a way that is accessible to nonspecialists. The explanation about the disappearance of histidine errors and the different error-type distribution is present but could be expanded.
- **Required correction** Add a brief explanatory paragraph that walks the reader through the key numbers in the tables and their implications.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Methodology, Section "Side-chain error correction"
- **Evidence pointer** Section "Side-chain error correction", location not provided
- **Issue** The manuscript states that PDB2PQR is used for rebuilding, but does not describe the specific parameters or settings used. The success of the rebuilding may depend on these choices.
- **Required correction** Provide the specific PDB2PQR settings used, or state that default parameters were employed.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Interdisciplinary readership
- **Affected element** Conclusion
- **Evidence pointer** Conclusion
- **Issue** The conclusion is concise but does not explicitly state the broader implications of the work for the field. The authors could briefly discuss how their findings might inform future development of structure-prediction tools or database curation practices.
- **Required correction** Add one or two sentences on the broader significance of the findings.

- **Technical failings that need to be addressed before the case is established** The central claim that v6 errors are almost entirely new (99.14%) is not supported by presented evidence. The sensitivity of the error-detection method to the bond-distance threshold is not assessed. The definition of correction success is not fully specified. The statistical basis for the eukaryotic enrichment claim is not presented in the main text.

- **Assessment against Nature-style criteria** Originality: The work is original in its specific focus on comparing structural errors across AlphaFold DB versions and in proposing a practical correction workflow. However, the concept of evaluating AlphaFold predictions for structural errors is not new, and the manuscript does not clearly position itself relative to prior work in this area. Scientific importance: The findings are of practical importance to the large community of AlphaFold users, and the observed reduction in histidine errors is a concrete and useful result. However, the lack of a robust error-matching analysis weakens the central comparative claim. Interdisciplinary readership: The topic is relevant to structural biology, cheminformatics, and bioinformatics, and the manuscript is generally accessible. However, some technical sections may be challenging for nonspecialists. Technical soundness: The methodology is clearly described at a high level, but key details are missing, particularly regarding the error-matching procedure and the sensitivity of the detection threshold. The correction workflow is pragmatic but its evaluation is incomplete. Readability for nonspecialists: The manuscript is generally well written, but the figure captions and some methodological sections are dense. Overall, the manuscript has the potential to be a useful contribution, but the technical concerns must be addressed before the central claims can be considered established.

- **Recommendation posture** Supportive if technical concerns are resolved. The manuscript addresses a relevant and timely question, and the core observation of a substantial reduction in histidine-specific errors between v4 and v6 is likely to be of interest. However, the central comparative claim regarding new versus persistent errors is not currently supported by the presented evidence, and the sensitivity of the detection method is not assessed. These issues must be resolved before the manuscript can be recommended for publication.

## Risk / unsupported claims
- The claim that 99.14% of v6 errors are new is unsupported without a detailed description of the error-matching methodology.
- The claim that structural errors are significantly more prevalent in eukaryotes is unsupported in the main text, as no statistical details are provided.
- The claim that no link exists between MSA depth and error frequency is unsupported in the main text.
- The overall prevalence of structural errors in the analyzed dataset cannot be assessed without the total number of proteins and residues analyzed.
- The generalizability of the correction success rates to the full AlphaFold DB is not established, as the analysis is limited to Swiss-Prot entries.