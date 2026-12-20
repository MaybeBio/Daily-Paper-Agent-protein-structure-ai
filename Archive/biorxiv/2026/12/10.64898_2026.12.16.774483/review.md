## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract, as supplied
- **Shared manuscript claim summary** The authors introduce ESM3Di, a framework that fine-tunes ESM protein language models on specialized datasets to predict Foldseek 3Di structural representations. Combined with a novel phylogenetic pipeline, ESM3Di enables more accurate end-to-end reconstruction of viral structural evolution at metagenomic scale. The tool is freely available.
- **Visible evidence base** Abstract text, competing interest statement, footnote with Zenodo DOI, and repository URL
- **Missing materials affecting confidence** Full manuscript text, all figures and tables, methods description, benchmark datasets, baseline comparisons, statistical analyses, and validation results

## Reviewer

- **Overall assessment** The abstract presents a potentially valuable contribution to viral structural phylogenetics by adapting protein language models to predict structural representations at scale. However, the abstract provides only high-level claims without quantitative results, methodological detail, or comparative benchmarks. The core assertions regarding accuracy and metagenomic-scale capability cannot be evaluated from the supplied material. The work may be of interest to the community, but the evidence base is insufficient to assess whether the claims are established.
- **Who would be interested in the results, and why** Researchers in viral evolution, structural biology, and computational genomics would be interested. Those working on deep phylogenetic inference, protein language model applications, and metagenomic analysis of viral diversity would find the framework relevant. The promise of resolving deep evolutionary relationships in the virosphere addresses a recognized gap in current methods.
- **Major strengths** The problem is well motivated, as viral proteins are indeed underrepresented in existing sequence-to-structure inference models. The proposed approach of fine-tuning ESM models on specialized datasets is a reasonable strategy. The combination of structural prediction with phylogenetic reconstruction addresses a genuine methodological need. The commitment to open availability of the tool is commendable.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3
- **Assessment against Nature-style criteria** Originality cannot be fully assessed from the abstract, though the specific combination of ESM fine-tuning for 3Di prediction with phylogenetic reconstruction appears novel. Scientific importance is potentially high given the scale of viral diversity and the difficulty of structural inference in this domain, but the abstract does not provide evidence of impact. Interdisciplinary readership is plausible, spanning virology, evolutionary biology, and machine learning. Technical soundness cannot be evaluated without methods and validation data. Readability for nonspecialists is adequate, though terms such as "Foldseek 3Di" and "metagenomic scale" are used without definition or context.
- **Recommendation posture** Currently not established from the provided evidence. The abstract alone does not permit assessment of whether the technical claims are supported. A full manuscript with methods, benchmarks, and validation would be required to evaluate the contribution.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "ESM3Di enables more accurate end-to-end reconstruction of viral structural evolution at metagenomic scale"
- **Evidence pointer** Abstract, location not provided
- **Concern** The central claim of improved accuracy is presented without any quantitative support. No benchmark results, baseline comparisons, or statistical measures are reported. The term "more accurate" implies a comparison against existing methods, but no comparator is named and no performance data are shown.
- **Why it matters** Accuracy is the core claim of the work. Without quantitative evidence, the reader cannot determine whether ESM3Di offers any advantage over existing approaches. The claim as stated is unfalsifiable from the supplied material.
- **Resolution test** Provide benchmark results comparing ESM3Di against established methods for 3Di prediction and structural phylogenetic reconstruction, including appropriate error metrics and statistical significance tests.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Reproducibility
- **Claim pointer** "a framework for fine-tuning ESM protein language models on specialized datasets to predict Foldseek 3Di structural representations"
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract provides no information about the specialized datasets used for fine-tuning, the model architecture, training procedures, hyperparameters, or evaluation protocols. The Zenodo DOI and GitHub URL are mentioned, but the contents of these resources are not described.
- **Why it matters** Reproducibility is a fundamental requirement for computational methods. Without details on data and training, other researchers cannot apply or validate the framework. The claim of a "framework" implies a reusable method, but the abstract does not establish this.
- **Resolution test** Describe the datasets, model configuration, training details, and evaluation methodology in the full manuscript. Confirm that the GitHub repository and Zenodo archive contain all code, data, and instructions needed to reproduce the results.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "enables more accurate end-to-end reconstruction of viral structural evolution at metagenomic scale"
- **Evidence pointer** Abstract, location not provided
- **Concern** The claim of metagenomic-scale capability is not supported by any described application. No information is given about the number of viral sequences analyzed, the diversity of viral families covered, the computational resources required, or the biological findings obtained. The phrase "end-to-end reconstruction" suggests a complete pipeline, but no pipeline components are described.
- **Why it matters** The scale of application is a key differentiator of this work. Without evidence of application to real metagenomic data, the practical utility of the method remains unsubstantiated. The biological relevance of the reconstructed evolutionary relationships is also not demonstrated.
- **Resolution test** Present a case study applying ESM3Di to a large-scale viral metagenomic dataset, including details on dataset size, taxonomic coverage, computational cost, and validation of inferred phylogenetic relationships against known biology.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract terminology
- **Evidence pointer** Abstract, location not provided
- **Issue** The term "Foldseek 3Di" is used without explanation. Nonspecialist readers may not know what this representation is or why it is relevant for structural inference.
- **Required correction** Add a brief definition or context for Foldseek 3Di, such as noting that it is a structural alphabet encoding protein backbone geometry.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Abstract claims
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract states that viral proteins are "underrepresented" in existing models but does not quantify this underrepresentation or explain its consequences.
- **Required correction** Provide a brief quantitative statement, such as the proportion of viral proteins in existing training datasets or the performance gap on viral sequences.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Accessibility
- **Affected element** Resource availability
- **Evidence pointer** Abstract and footnote, location not provided
- **Issue** The GitHub repository and Zenodo DOI are mentioned, but the abstract does not state what is contained in these resources or whether they include trained model weights, training data, or only inference code.
- **Required correction** Specify the contents of the repository and archive, and state the license under which the resources are released.

## Risk / unsupported claims

- The claim that ESM3Di enables "more accurate" reconstruction is unsupported by any quantitative comparison.
- The claim of "metagenomic-scale" capability is unsupported by any described application or performance data.
- The claim that the framework is "novel" is not assessable from the abstract alone.
- The claim that viral proteins are underrepresented in existing models is plausible but not quantified.
- The availability and usability of the GitHub repository and Zenodo archive cannot be verified from the supplied material.