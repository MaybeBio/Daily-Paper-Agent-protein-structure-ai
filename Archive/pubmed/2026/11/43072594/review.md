## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no access to the database, figures, tables, or supplementary materials
- **Shared manuscript claim summary** The authors present RNAbridge, a database and web application that identifies, quantifies, and visualizes extended non-canonical helices and multi-way junctions in RNA structures from the Protein Data Bank, with a catalog of 153,148 structural elements and a representative subset of 7,453 elements, including bend angles and stacking paths, and claim it is a valuable resource for structural biologists and a foundation for machine learning applications.
- **Visible evidence base** Abstract text only; no figures, tables, or database access provided
- **Missing materials affecting confidence** Full manuscript, database interface, methodology details, validation statistics, and any figures or tables; the abstract alone does not allow independent verification of the reported counts or the pipeline's accuracy

## Reviewer
- **Overall assessment** The abstract describes a potentially useful resource for RNA structural biology, but the evidence provided is insufficient to evaluate the technical soundness, novelty, or practical utility of the database. The reported counts and the pipeline's methodology are not substantiated with any quantitative validation or comparison to existing tools. The claim of serving as a foundation for machine learning is plausible but unsupported by the presented material.
- **Who would be interested in the results, and why** Structural biologists studying RNA 3D architecture, particularly those interested in non-canonical interactions and multi-way junctions, would find this resource relevant. Computational biologists developing RNA structure prediction tools may also be interested, given the potential for using the database as training or benchmarking data. The web application's interactive features could appeal to educators and researchers needing accessible visualization tools.
- **Major strengths** The abstract addresses a clear gap in RNA structural resources by focusing on extended non-canonical helices, which are often underrepresented in standard 2D models. The reported scale of the catalog (153,148 elements) suggests a comprehensive effort. The inclusion of bend angles and stacking paths, along with synchronized 2D and 3D visualizations, indicates a user-oriented design that could enhance accessibility.
- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3  
  - R1-M4
- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3
- **Assessment against Nature-style criteria**  
  - Originality: The concept of a database for extended non-canonical helices appears novel, but the abstract does not demonstrate how it differs from existing RNA structure databases such as RNA Bricks or RNA 3D Hub.  
  - Scientific importance: The resource could be valuable, but the abstract does not provide evidence of biological or methodological impact beyond a descriptive catalog.  
  - Interdisciplinary readership: The abstract is written for a specialized audience of structural biologists and computational scientists; it may not be accessible to a broader readership without additional context on RNA structure terminology.  
  - Technical soundness: Not assessable from the abstract alone; the pipeline's geometry- and stacking-based approach lacks validation details.  
  - Readability for nonspecialists: The abstract uses technical terms without sufficient explanation, which may limit accessibility.
- **Recommendation posture** Currently not established from the provided evidence; supportive if technical concerns are resolved with full manuscript and validation data.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical soundness  
- **Claim pointer** The pipeline "systematically identifies, quantifies, and visualizes extended non-canonical helices and multi-way junctions" and reports a catalog of 153,148 structural elements.  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The abstract provides no details on the geometry- and stacking-based pipeline, including the specific criteria for defining "extended non-canonical helices," the thresholds for bend angle measurements, or the methods for handling redundancy in the Protein Data Bank. Without this information, the accuracy and reproducibility of the reported counts cannot be assessed.  
- **Why it matters** The core value of the database depends on the reliability of the identification and quantification pipeline. If the criteria are ambiguous or the pipeline is not validated, the catalog may contain errors that propagate to downstream users.  
- **Resolution test** Provide a detailed methodology section with explicit definitions, thresholds, and a validation strategy, such as comparison to manually curated structures or existing databases, in the full manuscript.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Scientific importance  
- **Claim pointer** "RNAbridge serves as a valuable resource for structural biologists and lays the foundation for future machine learning applications in RNA structure prediction."  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The abstract does not provide any examples of biological insights or practical applications enabled by the database. The claim of value for machine learning is speculative without demonstrating how the data could be used, such as in a benchmark or training set.  
- **Why it matters** A database's utility is judged by its ability to address real research questions. Without evidence of use cases or comparisons to existing resources, the claim of value is unsupported.  
- **Resolution test** Include case studies or examples in the full manuscript showing how the database has been used to answer a structural biology question, or provide a comparative analysis with existing RNA structure databases.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical soundness  
- **Claim pointer** "a representative view of 7,453 elements" with "4,998 multi-segment extended helices and junction arrangements have measurable bend angles, and 2,455 are single-segment canonical stem-loops."  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The abstract does not explain how the "representative view" was selected from the full catalog of 153,148 elements. The criteria for representativeness, such as redundancy reduction or structural diversity, are not stated, and the sum of the two categories (4,998 plus 2,455 equals 7,453) suggests a complete partition, but the basis for this partition is unclear.  
- **Why it matters** The representative subset is likely the primary data users will interact with, and its selection method affects the generalizability of any conclusions drawn from it.  
- **Resolution test** Describe the selection criteria for the representative view and provide a breakdown of the full catalog in the full manuscript.

- **Concern ID** R1-M4  
- **Severity** Major  
- **Blocking** No  
- **Axis** Interdisciplinary readership  
- **Claim pointer** The abstract describes "non-canonical" as "the interruptions between canonical stems rather than non-canonical pairing within them."  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The terminology is potentially confusing, as "non-canonical" in RNA structure typically refers to base pairs that are not Watson-Crick. The abstract's definition is a departure from common usage, and the distinction is not elaborated.  
- **Why it matters** Misleading terminology could cause misinterpretation by users, especially those from outside the immediate field, and may lead to incorrect usage of the database.  
- **Resolution test** Clarify the terminology in the full manuscript with a figure or table illustrating the difference between the authors' definition and standard usage, and consider a more precise term.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Readability for nonspecialists  
- **Affected element** Abstract text  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The abstract uses terms such as "coaxial stacking" and "multi-way junctions" without definition, which may be inaccessible to readers outside structural biology.  
- **Required correction** Add brief definitions or context for these terms in the abstract or introduce them with examples.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Technical soundness  
- **Affected element** Database update claim  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The abstract states the database is "automatically updated once a week" but does not specify how updates are validated or whether the reported counts are stable across updates.  
- **Required correction** Provide a statement on update validation and versioning in the full manuscript.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Scientific importance  
- **Affected element** Machine learning claim  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The claim that the database "lays the foundation for future machine learning applications" is vague and does not specify what types of models or tasks it would support.  
- **Required correction** Elaborate on potential machine learning use cases, such as structure prediction or classification, in the full manuscript.

## Risk / unsupported claims
- The claim that RNAbridge is a "comprehensive" database is unsupported without a comparison to the full scope of the Protein Data Bank or existing RNA structure resources.
- The claim that the database "serves as a valuable resource" is unsupported without user studies, usage statistics, or examples of applications.
- The claim that it "lays the foundation for future machine learning applications" is speculative and not backed by any demonstration of data suitability.
- The reported counts (153,148, 7,453, 4,998, 2,455) are not verifiable from the abstract alone and require access to the database or supplementary data.