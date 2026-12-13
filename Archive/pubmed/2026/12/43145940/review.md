## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the supplied abstract text
- **Shared manuscript claim summary** The authors report engineering prenyltransferase AmbP1 through an integrated semirational strategy to break the activity-thermostability trade-off, yielding variants M9 and M10 with thermostability increased by over 20 degrees C and catalytic efficiency improved 1.58-fold relative to wild-type. Mechanistic explanations invoke disulfide bonds, surface electrostatic potential tuning, and enlarged substrate channels.
- **Visible evidence base** Abstract text only; no figures, tables, methods, or supplementary data provided
- **Missing materials affecting confidence** Full manuscript, experimental methods, all numerical data, statistical analyses, structural models, and supporting figures

## Reviewer
- **Overall assessment** The abstract presents a potentially interesting enzyme engineering result with clear practical relevance to biomanufacturing of prenylated phenolics. However, the evidence base available for review is limited to the abstract, which precludes verification of the central claims. The mechanistic interpretation is plausible but underspecified, and several quantitative claims lack the statistical and methodological context needed for rigorous assessment. The work may be of interest to the biocatalysis and enzyme engineering community, but the case is not fully established from the supplied material.
- **Who would be interested in the results, and why** Researchers in enzyme engineering, protein design, and biocatalysis would be interested in the reported strategy for overcoming the activity-thermostability trade-off. Those working on prenyltransferases or phenolic biotransformation would value the specific variants and mechanistic insights. The broader synthetic biology and green chemistry communities may also find the engineering paradigm relevant.
- **Major strengths** The abstract describes a multi-pronged engineering approach combining experimental and computational methods, which is commendable in scope. The reported magnitude of thermostability improvement (over 20 degrees C) is substantial and, if reproducible, would represent a meaningful advance. The explicit focus on breaking a known trade-off addresses a recognized bottleneck in enzyme engineering.
- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3
- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3  
  - R1-m4
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3
- **Assessment against Nature-style criteria**  
  Originality: The integrated strategy is not entirely novel, as combinations of directed evolution and computational design are established, but the specific application to prenyltransferases and the reported trade-off breaking may offer incremental novelty. Scientific importance: The result is potentially useful for applied biocatalysis, but the abstract does not demonstrate broad conceptual advance beyond the specific system. Interdisciplinary readership: The work may appeal to enzymologists and bioprocess engineers, but the abstract does not frame the findings for a wider audience. Technical soundness: Cannot be assessed from the abstract alone; key quantitative and mechanistic claims are unverifiable. Readability for nonspecialists: The abstract is concise and generally clear, though some terms assume domain familiarity.
- **Recommendation posture** Currently not established from the provided evidence. A supportive posture would require access to the full manuscript to verify the quantitative claims, statistical rigor, and mechanistic evidence.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Evidence sufficiency  
- **Claim pointer** The abstract claims that variants M9 and M10 broke the activity-thermostability trade-off, with thermostability elevated by over 20 degrees C and catalytic efficiency improved 1.58-fold versus wild-type AmbP1.  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** The quantitative claims of thermostability improvement and catalytic efficiency enhancement are presented without any supporting data, error estimates, or statistical context. No information is given on the number of replicates, the assay conditions, the specific metrics used for thermostability (for example T50 or Tm), or the substrate and conditions for catalytic efficiency measurements.  
- **Why it matters** These numbers are the central quantitative outcome of the study. Without verification of their accuracy and reproducibility, the core claim of breaking the trade-off cannot be evaluated. Enzyme engineering studies are highly sensitive to assay conditions, and uncontextualized fold changes can be misleading.  
- **Resolution test** Provide full experimental details and raw data for thermostability and kinetic measurements, including replicates, error bars, and statistical tests, in the full manuscript.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Mechanistic support  
- **Claim pointer** The abstract states that rationally introduced disulfide bonds, tuned surface electrostatic potential, and enlarged substrate channels rigidified protein conformation, synchronously boosting catalysis and thermal resistance.  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** The mechanistic explanation is presented as a definitive conclusion, but no structural, biophysical, or computational evidence is described in the abstract. It is unclear whether these features were experimentally verified, computationally predicted, or merely hypothesized. The causal link between the proposed structural changes and the observed dual performance enhancement is asserted rather than demonstrated.  
- **Why it matters** The mechanistic claim is a major part of the paper's contribution. If the proposed mechanisms are not directly supported by structural or mutational evidence, the interpretation remains speculative and could mislead follow-up studies.  
- **Resolution test** Provide structural data (for example crystal structures or MD simulation analyses), mutational controls, or biophysical measurements that directly link each proposed feature to the observed effects.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Methodological transparency  
- **Claim pointer** The abstract describes an integrated semirational strategy combining high-throughput fluorescence screening, computational prediction, deep learning-aided kinetic forecasting, and molecular dynamics simulation.  
- **Evidence pointer** Abstract only; location not provided  
- **Concern** The abstract lists four distinct methods but provides no detail on how they were integrated, what each contributed, or how the variants were selected. The role of deep learning-aided kinetic forecasting is particularly unclear, as this is not a standard approach in enzyme engineering and its validation is not described.  
- **Why it matters** The methodological integration is presented as a key innovation. Without clarity on the workflow and the specific contribution of each component, the reproducibility and generalizability of the approach cannot be assessed.  
- **Resolution test** Provide a detailed methods section describing the workflow, the criteria for variant selection at each stage, and validation of the computational predictions against experimental results.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** Thermostability metric  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The abstract states thermostability was elevated by over 20 degrees C but does not specify the metric used, such as T50, Tm, or half-life at a given temperature.  
- **Required correction** Specify the thermostability metric and the conditions under which it was measured.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Quantitative context  
- **Affected element** Catalytic efficiency improvement  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The 1.58-fold improvement in catalytic efficiency is reported without stating the substrate used or the kinetic parameters measured, such as kcat, Km, or kcat/Km.  
- **Required correction** State the substrate and the specific kinetic parameters that were compared.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Scope of claim  
- **Affected element** Generalizability  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The abstract claims the work offers a robust engineering paradigm to overcome enzymatic performance antagonism, but this generalization is based on a single enzyme system.  
- **Required correction** Soften the claim to reflect that the paradigm is demonstrated in one case and requires further validation across other enzymes.

- **Concern ID** R1-m4  
- **Severity** Minor  
- **Axis** Terminology  
- **Affected element** Variant naming  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The variants are named M9 and M10 without explanation of the naming convention or the number of mutations introduced.  
- **Required correction** Briefly describe the nature of the mutations and the rationale for the naming.

## Risk / unsupported claims
- The claim that variants M9 and M10 broke the activity-thermostability trade-off is unsupported from the abstract alone, as no comparative data against wild-type or other variants are shown.
- The mechanistic claim that disulfide bonds, surface electrostatic potential tuning, and enlarged substrate channels rigidified protein conformation is unsupported without structural or biophysical evidence.
- The claim that the integrated strategy constitutes a robust engineering paradigm is an overgeneralization from a single enzyme system and is not supported by the abstract.
- The effectiveness and validation of the deep learning-aided kinetic forecasting component cannot be assessed from the supplied material.