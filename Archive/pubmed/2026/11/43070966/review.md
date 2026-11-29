## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as presented in the abstract, without access to full text, figures, tables, or supplementary materials
- **Shared manuscript claim summary** The authors present a perspective on the limitations of deep-learning-based biomolecular structure prediction tools, with a focus on AlphaFold. They report that explicit addition of potassium cations to predictions of intrinsically disordered regions (IDRs) or G-quadruplexes can substantially shift AlphaFold3's predicted conformations compared to "dry" predictions. They propose a practical protocol of modeling sequences both with and without explicit potassium cations to sample alternative conformations and expose overfolded disordered regions. They also discuss confidence metric reporting and challenges in RNA structure prediction.
- **Visible evidence base** Abstract text only. No figures, tables, methods, or detailed case studies are available for inspection.
- **Missing materials affecting confidence** Full manuscript, all figures and tables, detailed methods for ion addition protocols, specific case study data, confidence metric analyses, and any quantitative comparisons between "dry" and ion-explicit predictions.

## Reviewer
- **Overall assessment** This perspective addresses a timely and relevant topic in computational structural biology. The central observation that explicit ion addition can alter AlphaFold3 predictions for IDRs and G-quadruplexes is potentially interesting and could offer practical value to the community. However, the abstract alone provides insufficient detail to evaluate the robustness, generalizability, or mechanistic basis of this claim. The broader discussion of limitations in current prediction tools is well-aligned with ongoing debates in the field, but the novelty and scientific impact cannot be fully assessed without the supporting evidence.
- **Who would be interested in the results, and why** Computational biologists, structural biologists, and experimentalists who use AlphaFold or similar tools for structure prediction would be interested. The proposed ion-addition protocol could be practically useful for researchers studying disordered proteins, nucleic acid structures, or ion-dependent conformational changes. The discussion on confidence metrics and RNA prediction challenges is also relevant to method developers and users seeking to interpret prediction outputs responsibly.
- **Major strengths** The topic is highly relevant and timely. The focus on explicit ion effects on deep-learning predictions is a relatively underexplored angle. The proposed practical protocol is simple and potentially accessible to a broad user base. The emphasis on reporting confidence metrics addresses an important community need.
- **Major Concerns** The central claim regarding ion-induced conformational shifts is presented without quantitative detail or statistical support in the abstract. The generalizability of the observation across different sequences, ion types, and prediction tools is unclear. The mechanistic explanation for why ion addition shifts predictions is not provided. The scope of the perspective relative to existing literature is not clearly delineated.
- **Minor Comments** The abstract would benefit from clearer definitions of "dry" predictions and the specific conditions of ion addition. The phrase "substantially shift" is vague and should be quantified. The relationship between the ion-addition protocol and existing sampling methods for conformational diversity is not discussed.
- **Technical failings that need to be addressed before the case is established** The abstract does not provide any quantitative evidence, such as RMSD values, confidence score changes, or statistical comparisons, to support the claim that ion addition substantially shifts predictions. Without such data, the central observation remains anecdotal.
- **Assessment against Nature-style criteria** Originality: The focus on explicit ion effects is a fresh angle, though the broader limitations of AlphaFold are well documented. Scientific importance: Potentially high if the ion-addition effect is robust and generalizable, but this is not established from the abstract. Interdisciplinary readership: The topic bridges computational and experimental structural biology, with potential appeal to a broad audience. Technical soundness: Cannot be assessed from the abstract alone; the lack of quantitative evidence is a concern. Readability for nonspecialists: The abstract is generally clear, though some terms such as "IDRs" and "G-quadruplexes" may require prior knowledge.
- **Recommendation posture** Currently not established from the provided evidence. The central claim requires quantitative support and detailed methodology to be convincing. A revised manuscript with full evidence could be supportive.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The authors claim that explicit addition of a few potassium cations to predictions of IDRs or G-quadruplexes can substantially shift AlphaFold3's predicted conformation compared to "dry" predictions.
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract states that ion addition "can substantially shift" predictions, but no quantitative data, such as structural deviation metrics, confidence score changes, or replicate variability, are provided. The number of test cases, the magnitude of the shifts, and the consistency of the effect across different sequences are not described.
- **Why it matters** Without quantitative evidence, the reader cannot judge whether the observed shifts are biologically meaningful, reproducible, or within the normal variability of AlphaFold3 predictions. The claim could be an artifact of a few selected examples or a general phenomenon, and the abstract does not allow this distinction.
- **Resolution test** Provide quantitative comparisons between "dry" and ion-explicit predictions for multiple test cases, including metrics such as RMSD, TM-score, or per-residue confidence changes, along with statistical analysis and a description of the number and diversity of sequences tested.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological clarity
- **Claim pointer** The authors propose modeling sequences both "dry" and in the presence of explicit potassium cations as a practical way to sample alternative conformations and expose disordered regions.
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract does not specify how the potassium cations are added in the prediction protocol. Details such as ion placement, number of ions, simulation or prediction setup, and whether this is compatible with AlphaFold3's input format are absent. The reproducibility of the proposed protocol is therefore unclear.
- **Why it matters** For a practical recommendation to be adopted by the community, the protocol must be described with sufficient detail to be replicated. Without this, the suggestion remains a conceptual idea rather than a usable method.
- **Resolution test** Provide a step-by-step description of the ion-addition protocol, including ion placement strategies, any preprocessing steps, and validation that the protocol is compatible with AlphaFold3. Ideally, include a demonstration of reproducibility across independent runs.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Generalizability
- **Claim pointer** The authors suggest that the ion-addition approach can expose disordered regions that current predictors tend to overfold.
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract focuses on IDRs and G-quadruplexes with potassium ions, but it is unclear whether the effect extends to other ion types, other nucleic acid structures, or other classes of disordered regions. The scope of the claim relative to the evidence is not defined.
- **Why it matters** If the effect is specific to potassium and G-quadruplexes, the broader recommendation to use ion addition for general IDR prediction may be overgeneralized. The community needs to know the boundaries of the proposed approach.
- **Resolution test** Clarify the range of systems tested, including different ion species, sequence contexts, and structural classes. If the effect is limited, state this explicitly and temper the general recommendation accordingly.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of terminology
- **Affected element** Definition of "dry" predictions
- **Evidence pointer** Abstract; location not provided
- **Issue** The term "dry" is used without definition. It is unclear whether this refers to predictions without any ions, without explicit solvent, or under standard AlphaFold3 default conditions.
- **Required correction** Define "dry" predictions explicitly in the abstract or introduction, and clarify the exact conditions used for comparison.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Quantitative language
- **Affected element** Phrase "substantially shift"
- **Evidence pointer** Abstract; location not provided
- **Issue** The phrase "substantially shift" is subjective and not quantified. The reader cannot assess the practical significance of the reported changes.
- **Required correction** Replace with specific quantitative descriptors, such as average RMSD values or percentage of residues with significant conformational changes, and provide context for what constitutes a meaningful shift.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Contextualization
- **Affected element** Relationship to existing sampling methods
- **Evidence pointer** Abstract; location not provided
- **Issue** The abstract does not discuss how the proposed ion-addition protocol relates to existing methods for sampling conformational diversity, such as molecular dynamics or ensemble generation tools.
- **Required correction** Briefly situate the proposed approach within the existing methodological landscape, noting any advantages or limitations relative to current alternatives.

## Risk / unsupported claims
- The claim that explicit potassium ion addition substantially shifts AlphaFold3 predictions is unsupported by quantitative evidence in the abstract.
- The generalizability of the ion-addition effect across different sequences, ion types, and structural classes is not assessable from the abstract.
- The practical utility of the proposed "dry" and ion-explicit dual modeling protocol is not established without methodological details.
- The assertion that current predictors "tend to overfold" IDRs is presented as a general statement without specific supporting data in the abstract.
- The discussion of RNA structure prediction limitations is mentioned but not substantiated with examples or data in the abstract.