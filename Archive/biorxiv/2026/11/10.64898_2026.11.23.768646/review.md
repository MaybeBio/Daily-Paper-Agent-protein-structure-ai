## Review setup
- **Input scope** Full manuscript text (Abstract, Introduction, Results, Discussion, Methods, Funding, Acknowledgements)
- **Assessment boundary** Scientific content, methodological soundness, and claims as presented in the provided text; no external data or figures were available for inspection
- **Shared manuscript claim summary** The authors present a systematic structural analysis of MHC class I α1–α2 domains across experimentally determined (PDB) and predicted (AlphaFold) structures, integrating analyses of structural diversity, ligand-binding cavity architecture, surface physicochemical properties, and the recognition modes of natural and engineered binding partners, to provide a comparative framework for understanding the versatility of the MHC fold.
- **Visible evidence base** Text descriptions of results and methods; figure and table references are cited but their content was not provided
- **Missing materials affecting confidence** All figures, supplementary figures, supplementary tables, and the full Results section (Section 2) were not provided; specific numerical results, statistical analyses, and data visualizations could not be independently assessed

## Reviewer
- **Overall assessment** This manuscript presents a potentially valuable systematic survey of MHC class I α1–α2 domain structures and their binding partners, addressing a gap in comparative structural analyses across the broader MHC fold. The methodological approach combining Foldseek-based mining of PDB and AlphaFold databases with multi-dimensional structural characterization is appropriate and timely. However, the absence of the Results section and all figures in the provided material prevents a full evaluation of the evidence supporting the central claims. The conceptual framing is sound, but the novelty relative to existing structural analyses of MHC proteins needs to be more clearly articulated, and several methodological details require clarification to establish the robustness of the conclusions.

- **Who would be interested in the results, and why** Structural biologists studying MHC and MHC-like proteins, immunologists interested in the diversity of immune recognition mechanisms, and protein engineers developing MHC-targeting binders would find this work relevant. The systematic comparison of structural features across classical MHC, non-classical MHC, and MHC-like proteins, together with the characterization of diverse binding partner recognition modes, provides a useful resource for understanding how a conserved fold supports functional diversity. The analysis of engineered binders in the context of natural recognition strategies may inform future protein design efforts.

- **Major strengths** The manuscript addresses a well-defined gap in the field by providing a systematic, structure-based comparison of the broader MHC fold family rather than focusing on individual proteins or complexes. The use of Foldseek for structure-based mining is appropriate for detecting remote homologs that might be missed by sequence-based approaches. The multi-dimensional characterization, including global structural similarity, cavity architecture, surface physicochemical properties, and interface properties, provides a comprehensive framework. The inclusion of both natural and engineered binding partners is a valuable perspective that connects basic structural biology with protein engineering applications.

- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** The manuscript claims to provide "an integrated structural landscape connecting the diversity of the MHC fold with the multiple modes of molecular recognition it supports" based on systematic comparative analyses.
  - **Evidence pointer** Section 2 (Results); Figures 1–5; Supplementary Figures S1–S12; location not provided
  - **Concern** The complete Results section and all figures were not provided for review. The central claims of the manuscript, including the identification of structural clusters, the characterization of cavity architecture, the analysis of surface physicochemical properties, and the classification of binding partner recognition modes, cannot be evaluated without access to the actual data, analyses, and visualizations. The abstract and introduction describe what was done, but the evidence base for the conclusions is not assessable.
  - **Why it matters** The scientific validity of the manuscript rests entirely on the results presented in Section 2 and the associated figures. Without these materials, it is impossible to determine whether the claims are supported by the data, whether the analyses are appropriately performed, or whether the interpretations are justified.
  - **Resolution test** Provide the full Results section and all figures with appropriate legends. The reviewer must be able to examine the UMAP embeddings, cavity volume distributions, surface composition analyses, interface property comparisons, and structural overlays to assess the validity of the claims.

  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** No
  - **Axis** Methodological rigor
  - **Claim pointer** The authors state that Foldseek searches with an E-value threshold of ≤ 0.01 and alignment length ≥ 90 residues were used to identify MHC-fold proteins, and that this threshold was "broadly consistent with the identification of structurally similar proteins" based on comparison with qTM-scores.
  - **Evidence pointer** Section 4.2; Supplementary Figure S12; location not provided
  - **Concern** The validation of the E-value threshold relies on a comparison with qTM-scores using a reference value of 0.5, but the details of this comparison are not described in the Methods. It is unclear how many structures were used for this validation, what the distribution of qTM-scores was relative to the E-value threshold, and whether the 0.5 qTM-score reference is appropriate for defining fold-level homology for this specific application. The statement that the threshold was "broadly consistent" is vague and does not provide quantitative evidence of the sensitivity and specificity of the filtering criteria.
  - **Why it matters** The composition of the final dataset depends critically on the filtering thresholds. If the thresholds are too permissive, unrelated structures may be included; if too stringent, genuine MHC-fold proteins may be excluded. The validity of all downstream analyses depends on the quality and completeness of the dataset.
  - **Resolution test** Provide a detailed description of the threshold validation, including the number of structures analyzed, the distribution of qTM-scores as a function of E-value, and a quantitative assessment of sensitivity and specificity. Consider reporting the number of true positive, false positive, and false negative identifications at the chosen threshold.

  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** No
  - **Axis** Methodological rigor
  - **Claim pointer** The authors state that "unresolved internal regions were reconstructed with Rosetta" and that "the lowest-energy model was selected for subsequent refinement" using a two-step protocol.
  - **Evidence pointer** Section 4.3; Section 4.5; location not provided
  - **Concern** The description of the Rosetta-based reconstruction of unresolved regions lacks critical details. The number of structures requiring reconstruction, the length distribution of the reconstructed regions, the convergence criteria for the modeling, and the quality assessment of the resulting models are not reported. The choice of 50 trajectories as the standard procedure is not justified, and it is unclear whether this number is sufficient for convergence across diverse structures. The potential impact of modeled regions on downstream cavity and interface analyses is not discussed.
  - **Why it matters** The reliability of structural analyses depends on the quality of the input structures. If unresolved regions are modeled with insufficient sampling or without adequate quality control, the resulting cavity volumes, surface properties, and interface characteristics could be inaccurate, potentially affecting the conclusions drawn from these analyses.
  - **Resolution test** Provide details on the number and length of reconstructed regions, the distribution of Rosetta scores for the modeled regions, and a comparison of key structural properties (e.g., cavity volumes, surface properties) between structures with and without modeled regions. Justify the choice of 50 trajectories and describe any convergence assessment.

  - **Concern ID** R1-M4
  - **Severity** Major
  - **Blocking** No
  - **Axis** Conceptual novelty
  - **Claim pointer** The authors state that "how this functional diversity relates to structural variation within the shared α1–α2 platform and to the diverse modes of recognition employed by natural and engineered binding partners has not been systematically examined across the broader MHC fold."
  - **Evidence pointer** Section 1 (Introduction); location not provided
  - **Concern** The introduction does not provide a sufficiently detailed comparison with prior structural analyses of MHC and MHC-like proteins to establish the novelty of the current study. While the authors cite individual examples of structural studies, they do not systematically discuss what is already known about structural variation within the MHC fold or what comparative analyses have been performed previously. The claim that this has "not been systematically examined" requires a more thorough literature review to support.
  - **Why it matters** The scientific contribution of the manuscript depends on the extent to which it provides new insights beyond what is already known. Without a clear articulation of the gaps in existing knowledge and how this study addresses them, the novelty and significance of the work are difficult to assess.
  - **Resolution test** Expand the introduction to include a more comprehensive review of prior structural analyses of MHC and MHC-like proteins, explicitly identifying what is known and what remains unexplored. Clearly state the specific new contributions of this study relative to existing literature.

- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity and presentation
  - **Affected element** Abstract
  - **Evidence pointer** Abstract; location not provided
  - **Issue** The abstract states that the study "compiled their natural and engineered binding partners" but does not provide any quantitative summary of the dataset size, such as the number of structures analyzed or the number of binding partners identified. This makes it difficult for readers to gauge the scope of the study from the abstract alone.
  - **Required correction** Consider including key quantitative details in the abstract, such as the number of MHC-fold structures identified in PDB and AlphaFold databases, and the number of distinct binding partners characterized.

  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Methodological clarity
  - **Affected element** Section 4.1
  - **Evidence pointer** Section 4.1; location not provided
  - **Issue** The description of the Foldseek search states that the query dataset consisted of "923 human MHC class I structures obtained from TCR3D, each containing only the α1-α2 domain." It is unclear how the α1-α2 domain was defined and extracted from these structures, and whether all 923 structures were used as individual queries or whether redundancy reduction was applied to the query set.
  - **Required correction** Clarify the definition and extraction of the α1-α2 domain from the TCR3D structures, and describe whether the query set was redundancy-reduced or used in its entirety.

  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Data availability
  - **Affected element** Section 4.6
  - **Evidence pointer** Section 4.6; location not provided
  - **Issue** The authors state that the dataset was filtered to retain "proteins from Homo sapiens and pathogen-derived MHC-fold proteins associated with human infections and interactions with human proteins." The criteria for determining "associated with human infections and interactions with human proteins" are not described, and it is unclear how this filtering was applied to the AlphaFold database entries.
  - **Required correction** Provide explicit criteria for the inclusion of pathogen-derived proteins, and describe how these criteria were applied to both PDB and AlphaFold entries.

  - **Concern ID** R1-m4
  - **Severity** Minor
  - **Axis** Statistical reporting
  - **Affected element** Section 2.4
  - **Evidence pointer** Section 2.4; location not provided
  - **Issue** The text reports a Pearson correlation coefficient of r = 0.03 between interface size and geometric complementarity, but no confidence interval or p-value is provided. Given the large number of structures analyzed, even a very small correlation could be statistically significant, and the interpretation of "little linear association" would benefit from a formal statistical assessment.
  - **Required correction** Report the p-value and confidence interval for the correlation coefficient, and consider whether the lack of association is meaningful given the sample size.

  - **Concern ID** R1-m5
  - **Severity** Minor
  - **Axis** Terminology
  - **Affected element** Section 2.1
  - **Evidence pointer** Section 2.1; location not provided
  - **Issue** The term "fold mining" is used in the title and throughout the manuscript, but it is not formally defined. While the meaning is reasonably clear in context, a brief definition or explanation of what constitutes "fold mining" as opposed to more conventional structure-based searching would improve clarity.
  - **Required correction** Provide a brief definition or explanation of "fold mining" in the introduction or methods section.

- **Technical failings that need to be addressed before the case is established**
  - R1-M1: The complete Results section and all figures are missing from the provided material, making the evidence base for the central claims inaccessible.
  - R1-M2: The validation of the Foldseek filtering thresholds is described only qualitatively, without quantitative assessment of sensitivity and specificity.
  - R1-M3: The Rosetta-based reconstruction of unresolved regions lacks details on sampling convergence, quality assessment, and potential impact on downstream analyses.

## Risk / unsupported claims
- The claim of providing "an integrated structural landscape" of the MHC fold cannot be evaluated without access to the Results section and figures.
- The claim that no additional human MHC-fold protein families were identified in the AlphaFold database beyond those in the PDB is presented as a result but cannot be verified without the corresponding data.
- The statement that "most ligand-free structures corresponded to MHC-fold proteins for which no natural groove-binding ligand is known" is presented without supporting data.
- The claim that engineered binders show "relatively high peptide-contact ratios, overlapping with rather than exceeding the distribution observed for conventional TCRαβ complexes" cannot be assessed without the underlying data.
- The assertion that glycosylation sites are "predominantly located along peripheral regions of the α1–α2 platform" is presented without quantitative support in the provided text.
- The conclusion that "geometric and physicochemical similarity of the α1–α2 platform does not necessarily imply equivalent recognition mechanisms" is reasonable but requires the supporting comparative data to be fully evaluated.