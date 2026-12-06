## Review setup

- **Input scope** Title, author list, and arXiv landing page metadata only. No abstract, no main text, no figures, no tables, no methods, no supplementary material.
- **Assessment boundary** Assessment is limited to the title and the bibliographic record. No scientific content, methodology, results, or claims beyond the title can be evaluated.
- **Shared manuscript claim summary** The title asserts that noise applied at inference time can serve as a control axis for diffusion models that are frozen (i.e., not fine-tuned or retrained). The phrase "control axis" implies a mechanism for directing or modulating generation outputs.
- **Visible evidence base** Title, author list, arXiv identifier, submission date, and the arXiv landing page structure. No technical content is available.
- **Missing materials affecting confidence** Abstract, full text, all figures, all tables, methods description, experimental results, code availability, and any supplementary information. The absence of these materials makes any substantive scientific assessment impossible.

## Reviewer

- **Overall assessment** The manuscript cannot be evaluated on scientific merit because no technical content was provided. The title is intriguing and suggests a potentially useful contribution to the diffusion model literature, but without the abstract or body text, there is no basis for assessing originality, validity, or significance. The review below is therefore limited to the framing implied by the title and the completeness of the submission record.
- **Who would be interested in the results, and why** Researchers working on diffusion models, particularly those interested in inference-time control, sampling strategies, and parameter-efficient methods for pretrained generative models. The idea of controlling frozen models via noise manipulation would appeal to practitioners seeking to avoid costly fine-tuning. However, this assessment is speculative given the absence of content.
- **Major strengths** From the title alone, the concept of using inference-time noise as a control axis for frozen models is potentially elegant, as it avoids retraining and could be broadly applicable across existing diffusion model checkpoints. The framing suggests a low-cost, post-hoc control mechanism. No further strengths can be identified from the supplied material.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** The title claims that inference-time noise can act as a control axis for frozen diffusion models.
  - **Evidence pointer** No section, figure, or table provided. Location not provided.
  - **Concern** The submission contains no abstract, no main text, and no figures or tables. The only substantive element is the title. There is no way to verify the existence of a method, experimental validation, or even a formal problem statement.
  - **Why it matters** A scientific claim cannot be assessed without evidence. The title alone does not constitute a manuscript. The absence of all technical content means the core assertion is entirely unsupported.
  - **Resolution test** Provide the full manuscript, including an abstract, methods, results, and figures. The claim can then be evaluated against the presented evidence.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Completeness of submission record
  - **Affected element** Abstract and metadata
  - **Evidence pointer** arXiv landing page, location not provided
  - **Issue** The arXiv record lacks an abstract. This is unusual and reduces the discoverability of the work.
  - **Required correction** Ensure the abstract is included in the submission record.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Reproducibility and transparency
  - **Affected element** Code and data availability
  - **Evidence pointer** arXiv landing page, "Code, Data and Media Associated with this Article" section, location not provided
  - **Issue** No code, data, or media links are visible in the provided material.
  - **Required correction** Add links to any associated code or data, or state explicitly that none are available.
- **Technical failings that need to be addressed before the case is established** R1-M1 is the sole blocking issue. The absence of all technical content means the case is not established. No other technical failings can be identified because no technical material exists to examine.
- **Assessment against Nature-style criteria** Originality cannot be assessed without content. Scientific importance cannot be assessed without content. Interdisciplinary readership cannot be assessed without content. Technical soundness cannot be assessed without content. Readability for nonspecialists cannot be assessed without content. On all five criteria, the submission is currently unevaluable.
- **Recommendation posture** Currently not established from the provided evidence. The manuscript must be resubmitted with the full text and all supporting materials before any meaningful review can occur.

## Risk / unsupported claims

- The title's assertion that inference-time noise can serve as a control axis for frozen diffusion models is entirely unsupported by the supplied material.
- Any implication that the work presents a novel method, experimental results, or practical utility is unevaluable and should be treated as unverified.
- The submission date of 2026-12-01 and the arXiv identifier 2612.01015v1 are bibliographic facts, but they carry no scientific weight.