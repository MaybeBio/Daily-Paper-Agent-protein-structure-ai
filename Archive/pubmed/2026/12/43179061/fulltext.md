# Dental material-derived toxicants targeting inflammation, proliferation, and apoptosis pathways in lung cancer: An in silico molecular docking study


## ABSTRACT
  Occupational exposure to dental materials chemical may increase respiratory irritation and carcinogenic risk. This study evaluated the of methyl methacrylate (MMA), benzoyl peroxide (BPO), bisphenol-A (BPA), and hydroquinone with proteins related to inflammation, proliferation, and apoptosis using molecular docking. Toxicity prediction was conducted using ADMETlab 3.0. Ligand energy minimization was performed using PyRx, while protein structures were prepared with BIOVIA Discovery Studio. The prepared complexes were them subjected to molecular docking using CB-Dock 2.0. Interactions were further analyzed using BIOVIA Discovery Studio. BPO and BPA showed the highest predicted binding affinities across the evaluated proteins, whereas MMA and hydroquinone exhibited weaker interactions. These findings suggest that BPO and BPA demonstrate the strongest predicted interactions with proteins involved inflammatory, proliferation, and apoptotic proteins, indicating their potential to affect multiple carcinogenesis-related pathways.


## INTRODUCTION
  Chronic occupational exposure to volatile and aerosolized constituents of dental materials is a recognized concern for respiratory health among dental clinicians and laboratory personnel. Repeated inhalation of monomers, polymerization initiators, and degradation products in clinical and laboratory settings can induce airway irritation and long-term pulmonary stress, potentially contributing to respiratory disease burden in dental workers.[1] Several recent occupational and toxicology reviews emphasize the need for improved exposure assessment and mechanistic evaluation of dental workplace hazards to better understand cumulative risks to lung tissue.[2]

  Methyl methacrylate (MMA), benzoyl peroxide (BPO), bisphenol-A (BPA), and hydroquinone are chemically distinct dental material compounds with different toxicological profiles. MMA has been associated with mucosal irritation, respiratory sensitization, and genotoxicity,[3] while BPO may induce oxidative and inflammatory responses through ROS generation.[4] BPA is known as an endocrine disruptor linked to inflammatory and proliferative signaling,[5] whereas hydroquinone shows higher predicted carcinogenic and respiratory toxicity due to its redox-active properties.[6] Therefore, these compounds represent relevant ligands for evaluating interactions with proteins involved in lung carcinogenesis pathways.

  MMA, commonly used in acrylic dental prostheses and resins, has been associated with respiratory sensitization and genotoxic effects following chronic exposure.[1] BPO functions as a polymerization initiator in self-cured acrylic resins and composites through free radical generation.[7] BPA serves as a major resin component in dental composites and sealants but may be released in small amounts during or after treatment.[8] Hydroquinone is used as a stabilizer in acrylic resin monomers, although residual exposure has been linked to allergic reactions in susceptible individuals.[9]

  Persistent chemical exposure in the lung microenvironment may promote carcinogenesis through chronic inflammation, abnormal proliferation, and impaired apoptosis.[101112] Pro-inflammatory mediators such as tumor necrosis factor-alpha (TNF-α), interleukin (IL)-6, IL-1 β, and toll-like receptor 4 (TLR-4) contribute to oxidative stress and tumor-promoting conditions, while the activation of K-Ras, B-Raf, and ERK-1/2 enhances abnormal cell proliferation. Dysregulation of apoptotic proteins, including TNFR, TRADD, Caspase-8, and Caspase-3, further supports the evasion of programmed cell death.[1314] Although the toxic effects of MMA, BPO, BPA, and hydroquinone have been widely reported, in silico studies investigating their interactions with lung cancer-related pathways remain limited.[18] Therefore, this study evaluated molecular docking analysis of these dental material-derived toxicants with proteins involved in inflammation, proliferation, and apoptosis.


## MATERIALS AND METHODS

### Ligand and protein data mining
  Canonical SMILES and SDF structures of MMA (Pubchem CID: 6658), BPO (Pubchem CID: 7187), BPA (Pubchem CID: 6623), and hydroquinone (Pubchem CID: 785) were retrieved from the PubChem database. The crystal structures of TNF-α (PDB ID: 2AZ5), IL-6 (PDB ID: 1ALU), IL-1 β (PDB ID: 4DEP), TLR-4 (PDB ID: 3FXI), K-Ras (PDB ID: 5UK9), B-Raf (PDB ID: 8C7X), ERK-1 (PDB ID: 4QTB), extracellular signal-regulated kinase (ERK)-2 (PDB ID: 6G54), TNFR (PDB ID: 1NCF), TRADD (PDB ID: 1F3V), Caspase-8 (PDB ID: 5 L08), and Caspase-3 (PDB ID: 3KJF) were obtained from the Protein Data Band as pdb files. Proteins included in this study were selected according to their structural quality for docking studies.


### Ligand toxicity prediction and physicochemical analysis
  Toxicological properties of the ligands were computationally evaluated using ADMETlab 3.0 (https://admetlab3.scbdd.com/) by individually inputting the canonical SMILES of each compound. This tool was employed to systematically predict multiple toxicity endpoints, with a particular focus on evaluating the potential for respiratory toxicity and carcinogenicity. All predictions were generated using the default computational models provided by Admetlab 3.0 to ensure consistency and reproducibility across all tested ligands.


### Ligand and protein preparations
  Ligand structures were energy-minimized using PyRx. Geometry optimization was carried out using conjugate gradient algoritm for up to 200 iterations until the energi gradient dropped below 0.01 kcal/mol·Å. For further analysis, the optimized structures were exported as.pdb files. Protein preparation was performed using Biovia Discovery Studio 2016 by removing water molecules, ligands, and irrelevant heteroatoms.


### Molecular docking interaction
  CB-Dock 2.0 (https://cadd.labshare.cn/cb-dock2/php/index.php) was used to perform the molecular docking procedures integrated with AutoDock Vina docking engine. Prepared ligands and proteins were uploaded for automatic cavity detection and docking simulation. The best ligand–protein complex was selected based on the lowest binding affinity (Vina score, kcal/mol) and pocket compatibility. To validate the reliability of the docking protocol, a redocking procedure was performed using the same docking parameters and workflow. BIOVIA Discovery Studio 2016 was used to visualize the interaction profiles in both two-dimensional (2D) and 3D representations.


## RESULTS

### Toxicity and physicochemical profiles of ligands
  In silico ADMETlab 3.0 toxicity profiling demonstrated heterogeneous respiratory and carcinogenic toxicity among the studied dental material compounds. Hydroquinone showed the highest predicted respiratory and carcinogenic toxicity, followed by MMA and BPO with moderate carcinogenic potential. BPA exhibited the lowest predicted carcinogenicity despite comparable respiratory toxicity [Table 1]. The evaluated compounds also exhibited distinct chemical and toxicological properties supporting their inclusion in the docking analysis. MMA is associated with irritative and genotoxic effects, BPO with oxidative and inflammatory responses, BPA with endocrine-disrupting and pro-inflammatory activity, and hydroquinone with redox-active carcinogenic potential [Table 2].


### Binding affinity and interaction dental material with inflammation-related proteins
  Molecular docking analysis showed that BPO exhibited the strongest binding affinity toward all inflammation-related proteins, with the lowest Vina scores for TNF-α (−7.7 kcal/mol), IL-6 (−6.9 kcal/mol), and IL-1 β (−8.1 kcal/mol) [Table 3]. Interaction analysis demonstrated multiple stabilizing hydrophobic and hydrogen-bond interactions with key amino acid residues, supporting its stable binding orientation. For the TLR-4 protein, BPA exhibits a stronger binding affinity than BPO. BPA showed the second-highest binding affinity, with Vina scores of − 7.5 kcal/mol (TNF-α), −5.7 kcal/mol (IL-6), and − 7.2 kcal/mol (IL-1 β) [Table 3]. Its binding stability was supported by consistent hydrophobic and hydrogen-bond interactions with several key residues across all protein targets [Figure 1].


### Binding affinity and interaction dental material with proliferation-related proteins
  Across all proliferation-related proteins, BPO demonstrated the strongest binding affinities, showing the lowest Vina scores for K-Ras (−7.7 kcal/mol), B-Raf (−8.8 kcal/mol), and ERK-1 (−8.1 kcal/mol) [Table 4]. Interaction analysis revealed multiple hydrophobic and hydrogen-bond interactions with key residues, supporting stable binding within the active sites of MAPK pathway proteins. For the ERK-2, BPA exhibits a stronger binding affinity than BPO. BPA showed the second-highest binding affinities, with Vina scores of − 7.6 kcal/mol for K-Ras, −7.9 kcal/mol for B-Raf, and − 8.0 kcal/mol for ERK-1 [Table 4]. Its binding stability was supported by consistent hydrophobic and hydrogen-bond interactions across all target proteins [Figure 2].


### Binding affinity and interaction dental material with apoptotic-related proteins
  Docking analysis showed that BPO exhibited the strongest binding affinity toward all apoptosis-related proteins, with the lowest Vina scores for TNFR (−6.8 kcal/mol), TRADD (−7.4 kcal/mol), and Caspase-8 (−6.5 kcal/mol) [Table 5]. Interaction analysis demonstrated multiple hydrophobic and hydrogen-bond interactions that stabilized ligand binding within the protein active sites. For the Caspase-3, BPA exhibits a stronger binding affinity than BPO. BPA showed the second-highest binding affinity, with Vina scores ranging from −5.9 to −7.3 kcal/mol across TNFR, TRADD, and Caspase-8 [Table 5]. Its binding stability was supported by hydrophobic and hydrogen-bond interactions, although these interactions were less extensive than those observed for BPO [Figure 3].


## DISCUSSION
  In silico toxicity assessment predicted that hydroquinone had the highest respiratory and carcinogenic toxicity potential among the tested dental material [Table 1]. Molecular docking showed that BPO and BPA exhibited strong binding affinities across inflammation, proliferation, and apoptosis-related proteins, suggesting their potential to affect multiple cancer-related pathways [Tables 3-5]. Previous studies have associated chronic exposure to dental monomers with respiratory irritation and genotoxic effects, indicating that prolonged exposure may induce molecular alterations beyond local irritation.[1216]

  In the inflammatory pathway, BPO showed the strongest predicted binding to TLR-4, TNF-α, IL-6, and IL-1 β, followed by BPA. Activation of these proteins is linked to chronic inflammatory processes and cancer formation, particularly through nuclear factor kappa B and Mitogen-activated protein kinase (MAPK) signaling pathways.[17181920] Both compounds also demonstrated strong binding affinities toward proliferation-related proteins in the Ras/Raf/ERK pathway, which plays an important role in lung cancer progression.[21222324] Their strong interactions with K-Ras and B-Raf may promote abnormal cell proliferation and apoptosis resistance.[252627] Consistent with our docking results showed strong binding of BPO and BPA to both proliferative and apoptotic proteins.

  For apoptosis-related proteins, including TNFR, TRADD, Caspase-8, and Caspase-3, BPO and BPA demonstrated strong predicted binding affinities. These proteins form the core of the extrinsic apoptosis pathway, which induces programmed cell death through receptor-mediated caspase activation.[2829] Interference with these protein interactions may reduce apoptotic sensitivity, enabling the survival of damaged or transformed cells. Prior studies also show that dysregulated Ras or Raf signaling can reduce caspase activation, facilitating tumor progression.[3031]

  Taken together, the consistent interaction patterns of BPO and BPA across inflammation, proliferation, and apoptosis pathways suggest their potential to affect multiple cellular processes [Figure 4]. These findings support the possible role of dental material toxicants in cancer-related pathways and highlight the importance of occupational safety and safer dental material formulations. However, the ADMET, carcinogenicity, and molecular docking analyses were based on computational predictions and require further experimental validation through dose-response and functional studies in relevant cell models.


## CONCLUSION
  This study demonstrated that BPO and BPA showed the strongest computationally predicted binding affinities toward proteins involved in inflammation, proliferation, and apoptosis, suggesting their potential to disrupt multiple cancer-related pathways associated with lung carcinogenesis. In contrast, MMA and hydroquinone exhibited weaker predicted molecular interactions, indicating a lower predicted impact on these pathways. These findings provide preliminary mechanistic insight into potential toxic effect of dental material compounds and highlight the need for further experimental validation and development of safer dental material formulations.


### Conflicts of interest
  There are no conflicts of interest.