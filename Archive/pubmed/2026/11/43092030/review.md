## Review setup
- **Input scope** Full manuscript text (abstract, introduction, results, discussion, methods) and metadata (title, authors, journal, DOI, URL)
- **Assessment boundary** Scientific content, methodological soundness, internal consistency, and support for claims as presented in the provided text. No external literature verification or replication of analyses performed.
- **Shared manuscript claim summary** The authors report a computational prioritization of four nonsynonymous SNPs in SLC15A4 (G179R, L364H, I466S, G516R) as potentially deleterious based on six pathogenicity predictors, three stability tools, conservation analysis, and structural modeling. They propose these variants may affect SLC15A4 function and contribute to SLE pathogenesis.
- **Visible evidence base** Abstract; Introduction; Results sections 2.1–2.8; Discussion; Methods sections 4.1–4.8; Tables 1–4 referenced; Figures 1–9 referenced; Supplementary Tables S1–S3 referenced
- **Missing materials affecting confidence** Figures 1–9 and Tables 1–4 not provided; Supplementary Tables S1–S3 not provided; no raw data files; no accession numbers for variant queries beyond dbSNP identifiers; no code or analysis scripts; no molecular dynamics simulation data (only RMSF on static models)

## Reviewer
- **Overall assessment** This manuscript presents a purely computational variant prioritization study for SLC15A4 in the context of SLE. The analytical pipeline is conventional and the tools are appropriate for the stated purpose. However, the study is entirely in silico with no experimental validation, no case-control association data, and no functional assays. The structural analyses are based on static AlphaFold models with no molecular dynamics simulation, limiting the interpretability of flexibility claims. The manuscript contains internal inconsistencies (e.g., variant counts in Discussion vs. Results; contradictory statements about conservation scores) and overstates conclusions relative to the evidence. The work may be of interest as a hypothesis-generating screen, but the current presentation does not establish a robust case for the stated implications in SLE.
- **Who would be interested in the results, and why** Researchers studying SLC15A4 biology, TLR7/9 signaling, or genetic susceptibility to SLE may find the prioritized variant list useful as a starting point for targeted genotyping or functional studies. Computational biologists working on variant prioritization pipelines may also have methodological interest. However, the audience is narrow and the impact is limited by the absence of any experimental or clinical validation.
- **Major strengths** 1) Use of multiple complementary pathogenicity prediction tools with a stepwise filtering strategy is methodologically sound. 2) Integration of population frequency data from gnomAD adds a practical dimension for future screening. 3) The authors acknowledge some limitations of the structural analysis in section 2.6.1, showing awareness of interpretive boundaries. 4) The manuscript is clearly written and the methods are reproducible in principle.
- **Major Concerns** See detailed items below.
- **Minor Comments** See detailed items below.
- **Technical failings that need to be addressed before the case is established** R1-M1 (internal inconsistency in variant counts), R1-M2 (overstated conclusions from static structural models), R1-M3 (contradictory conservation statements), R1-M4 (unsupported causal claims linking variants to SLE)
- **Assessment against Nature-style criteria** Originality: Low to moderate. Computational variant prioritization is a well-established approach; no novel methodology is introduced. Scientific importance: Limited. The study is hypothesis-generating only, with no experimental or clinical validation. The potential link to SLE is speculative. Interdisciplinary readership: Narrow. The work is primarily relevant to computational geneticists and SLC15A4 researchers; it does not offer insights that would attract a broad biological or clinical audience. Technical soundness: Moderate. The tool selection is appropriate, but the structural analysis lacks molecular dynamics simulation, and the interpretation of per-residue displacement as indicative of functional impact is not justified. Readability for nonspecialists: Adequate. The writing is clear, but the significance of the findings for SLE pathogenesis is not convincingly articulated.
- **Recommendation posture** Currently not established from the provided evidence. The manuscript may be suitable for a specialized computational biology journal after major revision, but it does not meet the standards for a high-impact general journal. The core claims about SLE relevance require experimental or clinical support that is absent.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Internal consistency
- **Claim pointer** The manuscript states in the Results (section 2.2) that 14 variants were highlighted by SIFT, which narrowed to 5 consistently damaging variants, and then 4 final variants. However, the Discussion states "Twenty-five nsSNPs have been predicted as deleterious by the SIFT tool (Table S1)."
- **Evidence pointer** Section 2.2; Section 3 (Discussion); Table S1
- **Concern** The number of SIFT-predicted deleterious variants is reported as 14 in the Results and 25 in the Discussion. This is a direct numerical contradiction that undermines confidence in the accuracy of the reported screening pipeline. One of these numbers must be incorrect, and the discrepancy is not explained.
- **Why it matters** The entire prioritization workflow depends on accurate reporting of the number of variants at each filtering step. A contradiction of this magnitude suggests either a typographical error or a more serious issue with the analysis. Readers cannot assess the validity of the filtering process without consistent numbers.
- **Resolution test** The authors must correct the discrepancy and verify the actual number of SIFT-predicted deleterious variants. The corrected number should be consistent across Results, Discussion, and any supplementary tables.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Overinterpretation of structural data
- **Claim pointer** The manuscript claims that the four variants "affect the protein stability and conformation with increased flexibility in the regions of interest" (Abstract) and that "the detected destabilizing effect appears to be biologically sound for the predicted disease-causing nsSNPs" (Discussion).
- **Evidence pointer** Section 2.3; Section 2.6; Section 3 (Discussion); Figures 2, 5, 6
- **Concern** The structural analyses are based on static AlphaFold models. Per-residue Cα displacement between mutant and wild-type models reflects differences in predicted static structures, not dynamic flexibility. The RMSF analysis in section 2.6.3 appears to be calculated across the set of aligned structures (wild-type plus mutants), which is not a standard approach for assessing flexibility of a single protein. The claim of "increased flexibility" is not supported by molecular dynamics simulations or any ensemble-based method. The authors themselves acknowledge in section 2.6.1 that the results "describe the differences between static mutant and wild-type models but do not establish a ranking of variant severity or demonstrate altered molecular flexibility or protein function," yet the Abstract and Discussion make claims that contradict this caveat.
- **Why it matters** The central conclusion that these variants affect protein function rests substantially on the structural analysis. If the structural evidence does not support claims of altered flexibility or dynamics, the functional significance of the variants is unsubstantiated. Overstating structural findings misleads readers about the strength of the evidence.
- **Resolution test** The authors must either (a) perform molecular dynamics simulations to genuinely assess flexibility and dynamics, or (b) revise all claims throughout the manuscript to be consistent with the acknowledged limitations of static structural comparison. The Abstract and Discussion must not claim "increased flexibility" without appropriate dynamic simulations.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Internal consistency
- **Claim pointer** Section 2.4 states "G179R has the highest conservation score (score 9); L364H (score 6) and I466S were well conserved (score 8); and G516R fell in a comparatively variable region (score 4)." The Discussion states "two out of four nsSNPs (G179R, I466S) occurred at conserved positions, while the remaining variants appeared to be located in slightly weakly conserved regions."
- **Evidence pointer** Section 2.4; Section 3 (Discussion); Table 4
- **Concern** The Results report conservation scores of 9, 6, 8, and 4 for G179R, L364H, I466S, and G516R, respectively. The Discussion claims only two variants are at conserved positions, but the Results show L364H with a score of 6, which is not clearly "weakly conserved." The threshold for what constitutes "conserved" versus "weakly conserved" is not defined. Additionally, the Discussion's characterization of L364H as "slightly weakly conserved" contradicts the Results, which describe it as having a score of 6 without such qualification.
- **Why it matters** Conservation analysis is a key component of the prioritization rationale. Inconsistent interpretation of conservation scores between Results and Discussion creates confusion about which variants are considered most likely to be pathogenic and why.
- **Resolution test** The authors must define explicit thresholds for conservation categories and apply them consistently. The Discussion should accurately reflect the scores reported in the Results.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Unsupported causal claims
- **Claim pointer** The Abstract concludes: "These mutations may affect the structure and function of SLC15A4 with the potential to impair immune regulation and contribute to the aberrant innate and adaptive immune activation characteristic of SLE." The Discussion states: "our data indicate that SLC15A4 variants may play a role in SLE disease and that SLC15A4 may act as a mechanistic candidate gene for SLE disease susceptibility."
- **Evidence pointer** Abstract; Section 3 (Discussion); Section 3.1 (Conclusions)
- **Concern** The study contains no SLE patient data, no genotyping, no functional assays, and no direct evidence linking any of the four variants to immune dysregulation or SLE. The leap from computational prediction of deleteriousness to implications for SLE pathogenesis is not supported by the data presented. The authors themselves acknowledge in Limitations (section 3.2) that "no SLE case-control cohort, genotyping analysis, or functional validation was included" and that "the findings do not establish disease association, causality, or experimentally confirmed effects." Yet the Abstract and Conclusions frame the findings as having direct relevance to SLE.
- **Why it matters** Overstating the implications of computational predictions as having disease relevance can mislead readers and potentially influence future research directions based on unvalidated assumptions. The distinction between hypothesis-generating and hypothesis-testing must be clear.
- **Resolution test** The authors must temper all claims about SLE relevance to clearly indicate that these are hypotheses requiring validation. The Abstract and Conclusions should state that the variants are candidates for future investigation, not that they "may play a role in SLE disease" based on the current evidence.

## Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Methodological clarity
- **Affected element** Section 4.6.2
- **Evidence pointer** Section 4.6.2
- **Issue** The description of the per-residue structural variability analysis states that structures were superimposed using fit.xyz() before calculating Euclidean distances. However, the choice of superposition reference (e.g., all atoms vs. specific domains) and whether the superposition included the entire structure or only stable regions is not specified. This affects the interpretation of displacement values.
- **Required correction** Specify the superposition protocol in detail, including which atoms were used for fitting and whether any regions were excluded from the fit.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Data availability
- **Affected element** Section 4.1
- **Evidence pointer** Section 4.1
- **Issue** The manuscript states that SNP data were retrieved from NCBI dbSNP, but no dbSNP build version or retrieval date for the specific variant set is provided beyond the general access date. This limits reproducibility.
- **Required correction** Provide the dbSNP build version and the exact query parameters used to retrieve the 14,927 SNPs.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Figure quality
- **Affected element** Figure 5
- **Evidence pointer** Section 2.6.1
- **Issue** The text states that "the four profiles showed closely similar overall shapes and peak locations, with no clearly distinguishable variant-specific pattern at the resolution of the figure." This suggests the figure may not be informative at the resolution provided.
- **Required correction** Provide higher-resolution figures or zoomed-in views of the regions around the mutation sites to allow readers to assess variant-specific differences.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Terminology
- **Affected element** Section 2.6.2
- **Evidence pointer** Section 2.6.2
- **Issue** The section is titled "Per-Residue Flexibility Results" and describes RMSF calculations, but the methods in section 4.6.3 describe RMSF calculated "on the Cα coordinates of all the structures aligned to the wild-type structure." This is not a standard flexibility calculation, which typically requires an ensemble from molecular dynamics or NMR. The term "flexibility" is misleading for this analysis.
- **Required correction** Rename the analysis to something more accurate, such as "per-residue coordinate variability across models," and clarify in the text that this does not represent true dynamic flexibility.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Reference accuracy
- **Affected element** Section 2.7
- **Evidence pointer** Section 2.7
- **Issue** The text states "The G516R mutation demonstrated the highest frequency in East Asians (AF_pop = 2.27 × 10−3), surpassing that of the overall mutation frequency more than fifty times." The overall frequency is given as 4.58 × 10−5, and 4.58 × 10−5 × 50 = 2.29 × 10−3, which is approximately equal to 2.27 × 10−3. The claim of "more than fifty times" is borderline and should be stated more precisely.
- **Required correction** Revise to "approximately fifty times" or provide the exact ratio.

## Risk / unsupported claims
- The claim that the four variants "may affect the structure and function of SLC15A4 with the potential to impair immune regulation and contribute to the aberrant innate and adaptive immune activation characteristic of SLE" (Abstract) is unsupported. No functional or clinical data link these variants to immune dysregulation.
- The claim that "our data indicate that SLC15A4 variants may play a role in SLE disease" (Conclusions) is unsupported. Computational prediction of deleteriousness does not constitute evidence of disease association.
- The claim of "increased flexibility" in the Abstract and Discussion is unsupported by the static structural analysis performed. The authors' own caveat in section 2.6.1 contradicts this claim.
- The claim that "the detected destabilizing effect appears to be biologically sound for the predicted disease-causing nsSNPs" (Discussion) is an overstatement. Stability prediction tools have known limitations, and no experimental validation was performed.
- The negative correlation between AlphaMissense pathogenicity score and allele frequency (section 2.7) is based on only three data points, which is insufficient for a meaningful statistical correlation. This claim should be presented with appropriate caution or removed.
- The statement in the Introduction that "SLC15A4 is a proton-coupled oligopeptide transporter" is presented as established fact, which is appropriate, but the subsequent implication that destabilization of this transporter necessarily affects TLR signaling is speculative without functional evidence.