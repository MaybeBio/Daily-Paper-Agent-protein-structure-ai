## Review setup
- **Input scope** Full manuscript text, including abstract, introduction, results, discussion, methods, and figure legends
- **Assessment boundary** Scientific validity, technical soundness, and significance of the reported findings; no assessment of editorial fit or formatting
- **Shared manuscript claim summary** The authors used structure-conditioned machine learning protein design to optimize two broadly neutralizing sarbecovirus antibodies, PRO-37587 (class 4 anti-RBD) and GB-0669 (anti-S2 stem helix), from parental antibodies S2X259 and CV3-25, respectively. The optimized antibodies show improved neutralization potency and breadth against SARS-CoV-2 variants and non-SARS-CoV-2 sarbecoviruses, and their combination demonstrates enhanced neutralization, higher barrier to resistance in vitro, and improved protection in vivo.
- **Visible evidence base** Full text with results narrative, figure legends for Figures 1-7, methods section, and key resources table
- **Missing materials affecting confidence** Actual figure images, supplemental figures (S1-S14), supplemental tables (S1-S7), and Video S1 were not provided; raw data files and statistical analysis outputs not accessible

## Reviewer
- **Overall assessment** This manuscript describes a technically sophisticated application of machine learning-guided antibody engineering to address a clinically relevant problem: the loss of neutralizing activity of class 4 anti-RBD antibodies against Omicron variants. The work is generally well-executed, with a logical progression from antibody optimization through structural characterization to functional validation. However, several concerns limit the strength of the conclusions as currently presented. The structural mechanism for PRO-37587's broadened activity is not fully established, the in vivo data are limited to prophylactic settings with single-sex animals, and the escape experiments lack replication. The claim of "pan-sarbecovirus" activity is supported for the combination but the individual breadth of each antibody is variable. The manuscript would benefit from additional mechanistic experiments and more rigorous statistical treatment of the in vivo data.

- **Who would be interested in the results, and why** Researchers in the fields of antibody engineering, structural virology, and infectious disease therapeutics would find this work of interest. The demonstration of ML-guided optimization to rescue antibody activity against escape variants has broad applicability beyond coronaviruses. Clinicians and public health researchers focused on pandemic preparedness would also be interested in the potential therapeutic combination described. The structural findings regarding the conformational flexibility of the RBD and its implications for antibody binding are relevant to the broader coronavirus research community.

- **Major strengths**
  1. The ML-guided optimization approach is innovative and well-described, with clear integration of computational design and experimental validation.
  2. The combination strategy targeting two distinct, conserved epitopes (RBD class 4 and S2 stem helix) is scientifically sound and clinically relevant.
  3. The structural characterization, including the composite cryo-EM reconstruction, provides valuable insights into antibody-RBD interactions in the context of the trimeric spike.
  4. The functional validation is comprehensive, spanning pseudovirus neutralization, live virus neutralization, escape studies, and two in vivo models.
  5. The assessment of escape mutation frequencies in circulating SARS-CoV-2 genomes adds practical relevance to the findings.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The authors claim that the structural analysis reveals a conformational change on the RBD near a well-known viral escape mutation (S371L) that explains PRO-37587's ability to accommodate Omicron variants where S2X259 cannot.
- **Evidence pointer** Figure 4, Results section "PRO-37587 binding to the RBD class 4 region accommodates the mutations and RBD structure prevalent in SARS-CoV-2 Omicron lineages"
- **Concern** The structural mechanism is presented as a hypothesis ("we hypothesize that this alteration impacts neutralization") but the data supporting this are largely descriptive. The authors note that only one mutation (M57Y) contacts a non-conserved RBD residue, and that S371L does not directly participate in the epitope-paratope interface. The claim that the α2 helix conformational change explains the differential activity is not directly tested. The authors do not provide mutagenesis experiments that would establish causality, such as testing PRO-37587 against a Wuhan spike with the Omicron α2 helix conformation, or testing S2X259 with the M57Y mutation in isolation.
- **Why it matters** The structural mechanism is a central claim of the paper and is used to support the broader conclusion that ML-guided optimization can harness complex binding effects beyond simple interfacial energetics. Without direct experimental evidence linking the observed conformational change to functional activity, this conclusion remains speculative.
- **Resolution test** Provide mutagenesis experiments that directly test the proposed mechanism. For example, generate a Wuhan RBD with the Omicron α2 helix conformation (S371L, S373P) and test whether S2X259 binding is affected. Alternatively, generate a chimeric S2X259 with only the M57Y mutation to determine if this single change is sufficient to restore Omicron binding. Additional experiments could include hydrogen-deuterium exchange or NMR to directly probe conformational dynamics.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The authors claim that the combination of GB-0669 and PRO-37587 shows a higher barrier to resistance compared to single agents, based on the in vitro escape experiment.
- **Evidence pointer** Figure 6, Results section "Combination of GB-0669 and PRO-37587 shows enhanced SARS-CoV-2 neutralization and resistance to escape in vitro"
- **Concern** The escape experiment used one pooled lineage per treatment arm (n=1), as acknowledged in the figure legend. This is a significant limitation because escape experiments are inherently stochastic, and a single lineage cannot establish the reproducibility of the findings. The authors also do not report the number of independent experiments or provide statistical comparisons of the escape kinetics. The classification of "no escape" for the combination through P10 is based on a single observation.
- **Why it matters** The higher barrier to resistance is a key claim supporting the clinical utility of the combination. Without replicated escape experiments, it is not possible to determine whether the observed resistance profile is robust or a chance outcome of a single lineage.
- **Resolution test** Repeat the escape experiment with at least three independent lineages per treatment arm. Report the distribution of escape times and mutations across replicates. If the combination consistently shows no escape through P10 across multiple lineages, the claim would be substantially strengthened. Additionally, consider using a higher MOI or longer passage duration to more rigorously test the barrier to resistance.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Technical soundness
- **Claim pointer** The authors claim that the combination of GB-0669 and PRO-37587 shows enhanced in vivo protection compared to single agents, based on hamster and mouse challenge models.
- **Evidence pointer** Figure 7, Results section "Combination of GB-0669 and PRO-37587 protects from in vivo SARS-CoV-2 challenge"
- **Concern** The in vivo studies have several limitations that are acknowledged in the Limitations section: single-sex animals, prophylactic-only administration, and small group sizes (5-6 per group in hamsters, 10 per group in mice). The statistical analysis uses one-way ANOVA with correction for multiple comparisons, but the manuscript does not report effect sizes or confidence intervals for the key comparisons. The dose-response relationship for the combination is not fully explored, and the authors do not demonstrate that the combination provides benefit at doses where single agents are suboptimal.
- **Why it matters** The in vivo data are important for translational relevance, but the current experimental design does not fully establish the superiority of the combination over single agents. The claim that the combination "reduced lung infectious virus and subgenomic RNA more than either antibody alone" is based on a single dose comparison.
- **Resolution test** Include both male and female animals, test a range of doses for the combination and single agents to establish dose-response relationships, and report effect sizes with confidence intervals. Consider therapeutic administration in addition to prophylactic. If the combination shows benefit at lower doses than single agents, this would more convincingly demonstrate synergy.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Scientific importance
- **Claim pointer** The authors claim that the optimized antibodies show "remarkable resilience to SARS-CoV-2 evolution" and that the combination is a "promising strategy for epidemic and pandemic response and preparedness."
- **Evidence pointer** Abstract, Discussion
- **Concern** The neutralization data cover a panel of variants up to XBB.1.5 and KP.3 lineage pseudoviruses, but the most recent variants (e.g., XEC, LP.8.1) are not tested. The authors note that pemivibart and sipavibart have reduced activity against some currently circulating variants, but do not directly compare their antibodies against these variants. The claim of "pan-sarbecovirus" activity is based on a limited panel of clade 1a, 1b, 2, and 3 representatives, and the breadth of GB-0669 against non-SARS-CoV-2 sarbecoviruses appears more limited than PRO-37587.
- **Why it matters** The clinical and public health relevance of the antibodies depends on their activity against currently and potentially circulating variants. The absence of data on the most recent variants limits the strength of the claims about pandemic preparedness.
- **Resolution test** Test the antibodies and combination against a broader panel of currently circulating variants, including XEC and LP.8.1. Include additional non-SARS-CoV-2 sarbecoviruses to more comprehensively assess the "pan-sarbecovirus" claim. If activity is retained against these variants, the claims would be substantially strengthened.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity and reproducibility
- **Affected element** Methods, ML-guided optimization
- **Evidence pointer** Methods section "ML-guided protein optimization"
- **Issue** The description of the ML optimization process lacks sufficient detail for reproduction. The authors mention a "structure-conditioned sequence generative model" and "seq2func models" but do not provide specific architectural details, training procedures, or hyperparameters. The criteria for selecting lead candidates from each round are not fully specified.
- **Required correction** Provide additional details on the ML model architecture, training data, and selection criteria. Consider including a supplementary figure or table that outlines the optimization workflow and the specific metrics used for candidate selection at each round.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Statistical rigor
- **Affected element** Figure 7, in vivo data
- **Evidence pointer** Figure 7A-F
- **Issue** The in vivo data are presented as individual data points with medians, but the manuscript does not report the number of independent experiments or the statistical power of the comparisons. The use of one-way ANOVA assumes independence of observations, which may not hold if multiple samples are taken from the same animal.
- **Required correction** Clarify the experimental design, including whether samples from the same animal are treated as independent. Report the number of independent experiments and consider using mixed-effects models if repeated measures are taken from the same animal.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Data presentation
- **Affected element** Figure 1, Figure 3
- **Evidence pointer** Figure 1B, Figure 3B
- **Issue** The heatmaps in Figure 3B and the bar graphs in Figure 1B would benefit from error bars or confidence intervals. The manuscript states that results are representative of two independent experiments, but the variability between experiments is not shown.
- **Required correction** Include error bars or confidence intervals for all quantitative measurements. If the data are representative of multiple experiments, consider showing individual data points or a statistical summary across experiments.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Discussion, Limitations
- **Evidence pointer** Discussion section
- **Concern** The Discussion does not adequately address alternative explanations for the observed enhanced activity of the optimized antibodies. For example, the authors do not discuss whether the increased neutralization potency of GB-0669 could be due to increased binding affinity alone, rather than the proposed conformational stabilization mechanism.
- **Required correction** Add a paragraph discussing alternative mechanisms and how the current data distinguish between them. This would strengthen the scientific rigor of the interpretation.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Methods, in vivo studies
- **Evidence pointer** Methods section "Hamster SARS-CoV-2 Omicron BA.2 challenge" and "hACE2 AC70 mouse XBB.1.5 challenge"
- **Issue** The methods for the in vivo studies do not specify the randomization and blinding procedures used. This is important for assessing potential bias in the outcome measurements.
- **Required correction** Specify whether animals were randomized to treatment groups and whether the investigators were blinded to treatment allocation during outcome assessment.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Data availability
- **Affected element** Data and code availability section
- **Evidence pointer** Data and code availability
- **Issue** The authors state that "this paper does not report original code" but the ML models used for antibody optimization are central to the work. Without access to the model or its training procedures, the reproducibility of the optimization approach is limited.
- **Required correction** Consider providing the trained model weights or a detailed description of the model architecture and training data in a supplementary file or through a public repository.

## Risk / unsupported claims
1. The claim that the structural analysis reveals a conformational change that explains PRO-37587's broadened activity is not directly supported by functional experiments testing the proposed mechanism.
2. The claim of "remarkable resilience to SARS-CoV-2 evolution" is based on a limited panel of variants and does not include the most recently emerged lineages.
3. The claim that the combination shows a "higher barrier to resistance" is based on a single escape experiment with one pooled lineage per arm.
4. The claim that the ML optimization approach "harnessed complex binding effects, irrespective of whether the underlying mechanism is easily describable in structural terms" is not directly tested, as the authors do not compare their approach to alternative optimization strategies.
5. The statement that PRO-37587 "met the developability criteria used in our screening workflow" is not supported by the data shown, as the developability data are referenced as "data not shown" in the Results section.
6. The claim that the combination "protected from SARS-CoV-2 infection in in vivo challenge models" is supported, but the superiority of the combination over single agents is not fully established due to the limited dose range tested.
7. The assertion that the antibodies have "potential implications for pandemic response and preparedness" is reasonable but speculative, as no data on manufacturing scalability, pharmacokinetics, or safety in humans are presented.