# PSSKB: a database of annotated protein structural motifs from AI-based recognition


## Summary
  Structural motifs, or supersecondary structures, are compact, spatially conserved protein fragments that serve as folding nuclei and scaffolds for designing artificial antibodies (affibodies, DARPins). Despite their importance, no specialized database has systematically combined geometric, physicochemical, and biological annotations for these motifs. Here, we present PSSKB (Protein Supersecondary Structure Knowledge Base), a publicly accessible resource comprising over 5.15 million structural entries for the 50 most prevalent motif types extracted from the PDB. Each entry is annotated with 37 unique features, including the radius of gyration, solvent-accessible surface area, hydrogen bonds, hydrophobic interactions, and binding sites. The database enables flexible searching, sorting, and statistical analysis of large datasets and integrates structural analysis tools for identifying spatially similar structures and in silico modeling of amino acid substitutions and post-translational modifications. The database is populated using a neural network algorithm based on a structural alphabet.


## Availability and implementation
  The PSSKB structural motifs database is freely available at https://psskb.org/structural-elements under the Creative Commons Attribution 4.0 International (CC BY 4.0) license. The web interface offers both basic and advanced search options, 3D visualization through NGL Viewer, and individual motif pages featuring four functional tabs (3D View, Substitutions, Modifications, Similar Motifs). Programmatic access is provided via a REST API (https://api.psskb.org/docs/swagger_ui/#/). The source codes of SAFoldNet and SCPacker are hosted on GitHub at https://github.com/protdb/ABBNet and https://github.com/protdb/SCPacker under the MIT license.


## 1 Introduction
  The analysis of full-length proteins remains challenging owing to the computational demands of modeling. A justified strategy in structural bioinformatics is therefore to focus on conserved structural and functional units: domains and supersecondary structural motifs (Chothia 1992, Mackenzie and Grigoryan 2017, Rudnev et al. 2021, Nikolsky et al. 2024). Structural motifs are formed by several secondary-structure elements packed into a compact spatial arrangement with a fixed sequential order along the polypeptide chain (Efimov 2010, Su et al. 2013, Mackenzie and Grigoryan 2017, Rudnev et al. 2021, Nikolsky et al. 2024).

  These fragments frequently constitute enzyme active sites, ligand-binding sites, and protein-protein interaction surfaces (Pugalenthi et al. 2008, Watkins et al. 2015, Ivarsson and Jemth 2019). Their autonomous stability is evidenced by the existence of small proteins (≤100 amino acids) that consist of a single motif and can fold into a stable conformation in vitro (Lee and Blaber 2011, Lai et al. 2015, Culka and Rulíšek 2019). Small proteins make up a substantial fraction of the proteomes of living organisms (Hobbs et al. 2011, Su et al. 2013). For example, more than 7000 short open reading frames have been identified in the human genome, whose products perform regulatory functions that include the control of transcription, apoptosis, and intracellular signaling (Valdivia-Francia and Sendoel 2024, Raj et al. 2016). However, the autonomous stability of a motif in a small protein does not guarantee the preservation of its structural and functional properties within a multidomain protein or a protein complex, where long-range tertiary interactions contribute significantly. The properties of a motif can be modulated by the surrounding fold environment. In PSSKB, we account for this by including motifs from proteins of various sizes and providing metrics (burial coefficient, solvent-accessible surface area (SASA), and counts of internal and external hydrogen bonds and hydrophobic interactions) to assess the motif’s environment. Moreover, motif properties can be modulated by the global protein fold. For instance, a previous study on three-helix bundles and SH3-like barrels in small and large proteins demonstrated that while such motifs may retain autonomous stability, their structural and functional characteristics can be context-dependent.

  The Protein Supersecondary Structure Knowledge Base (PSSKB) was developed to systematize and functionally annotate structural motifs. Its construction involves identifying the most prevalent folds among small proteins and then searching for structural homologs in the PDB. The current release contains 5.15 million entries covering 50 motif types, each annotated with 37 attributes (string, numeric, and list). The database is integrated with tools for searching spatially similar motifs, modeling amino-acid substitutions, and simulating post-translational modifications (Petrovskiy et al. 2023a, 2023 b, 2025) (Fig. 1). PSSKB is also synchronized with UniProt, PDB, AlphaFold DB, CATH, and Gene Ontology. It is publicly accessible at https://psskb.org/structural-elements and is intended for structural bioinformatics, proteomics, antibody-mimetic design, and the structural analysis of aberrant protein forms.


## 2 Methods

### 2.1. Collection and annotation of structural motifs
  The source of structural motifs comprised small proteins, protein fragments, and artificially synthesized sequences annotated in the PDB, each no longer than 100 amino acid residues (aa) and selected without taxonomic restrictions (≈ 1760 chains). For each protein, the structural fold type was assigned according to the CATH classification (version 4.3) (Sillitoe et al. 2021). Although small proteins served as the initial templates, searching the entire PDB without length restrictions enables the inclusion of motifs from large multidomain proteins and complexes. This facilitates the comparison of the same motif type across different contexts. The current version of PSSKB covers sequence-continuous motifs: their secondary structure elements may be separated by loops but belong to a single polypeptide chain segment. Non-contiguous (discontinuous) motifs are not included in the current release.

  Based on occurrence frequency among small proteins, the 50 most represented motif types (e.g. 3-helix bundle, SH3 domain, Rossmann fold) were chosen as reference templates. Using the SAFoldNet neural network algorithm, which converts 3D dimensional geometry into a structural alphabet sequence, a search for topologically similar fragments was performed across the entire PDB without length restrictions.

  A REST API (https://api.psskb.org/docs/swagger_ui/#/) was implemented to enable automation and integration with third-party resources.


### 2.2. Structural motif annotation
  For each motif, 37 descriptors were calculated, including geometric parameters (radius of gyration, solvent-accessible surface area, burial coefficient), physicochemical properties (numbers of internal and external hydrogen bonds, hydrophobic interactions, and disulfide bridges), secondary structure composition (number and length of α-helices, β-strands, and loops), and biological features (presence of binding sites, molecular function, biological process). Among the 37 descriptors, the motif burial coefficient (Surface K) and solvent-accessible surface area (SASA) are of particular importance. These metrics quantify the extent to which the motif is shielded from the solvent and integrated into the overall fold, and they can be used to evaluate potential changes in motif stability and function upon transfer into a different protein context. In addition, the counts of internal and external hydrogen bonds, hydrophobic interactions, and disulfide bridges characterize the local stability of the motif.

  Calculations were performed using the ProDy (Zhang et al. 2021) library for interactions, Biopython for radius of gyration and sequence handling, FreeSASA (Mitternacht 2016) for solvent-accessible surface area, and custom scripts for metadata extraction from UniProt (PSSKB.ORG | Laboratory of Structural Proteomics, IBMC, Moscow 2024).


### 2.3 Architecture
  The database architecture consists of four main components:


### 2.4 Technical validation
  Two datasets with sequence homology below 20% - SCOP (3537 proteins) and CATH (1754 domains) were used to validate SAFoldNet. True positive (TP) and false positive (FP) matches were assessed, and coverage was calculated as TP/Total across varying E-value thresholds. For the SCOP set, coverage reached 91.71% at E-value < 10−10 and 92.31% at E-value < 10−15; for the CATH set, the values were 93.54% and 93.07%, respectively. Optimal performance was achieved with E-values between 10−5 and 10−15. Comparative analysis against 3D-BLAST (Mavridis and Ritchie 2010), PDBeFold (Krissinel and Henrick 2004), and RCSB PDB Search (Berman et al. 2000) showed that SAFoldNet matches PDBeFold performance and outperforms both 3D-BLAST and RCSB PDB Search by at least twofold in the number of correctly identified structures and overall protein identifications (Petrovskiy et al. 2023b).


## 3 Application

### 3.1 Search interface
  PSSKB provides two search modes (Fig. 1). Basic search enables queries by UniProt ID, PDB ID, or amino acid sequence in FASTA format. Advanced search supports filtering across three parameter categories: textual (protein name, organism, function), numerical (resolution, Rg, SASA, motif length), and list-based (motif type, experimental method, data source). Numerical fields allow range selection with dynamic prompts displaying minimum and maximum values. Multiple criteria are combined using the logical “AND” operator.

  Search results are presented in a customizable table whose columns can be configured, with options for sorting, filtering, and pagination (30–210 records per page). Each entry includes hyperlinks to UniProt, PDB, NCBI Taxonomy, and CATH. The “3D View” link opens an individual motif page.


### 3.2 Individual structural motif page
  Each database entry is accompanied by a dedicated web page that provides detailed information on a specific structural motif. The motif page consists of four functional tabs that enable sequential analysis from general properties to modeling of modified motif variants.

  The “3D View” tab displays an interactive visualization of the structural motif generated with the NGL Viewer. The platform supports a hierarchical display mode, allowing the motif to be viewed in isolation, within the parent polypeptide chain, or as part of the complete quaternary structure of the protein. This hierarchical representation enables the user to assess the impact of the global fold environment on the structural and functional properties of the motif.

  A control panel permits export of the displayed structure in standard .pdb format. Motif annotations, including quantitative parameters, are presented in a structured table.

  PSSKB is integrated with specialized analytical services for structural modeling. Users have access to in silico modeling tools based on SCPacker that enable post-translational modifications (Modifications tab) and amino acid substitutions (Substitutions tab), allowing calculation and visualization of the predicted 3D structure of modified motif variants (Petrovskiy et al. 2023a, 2025).


### 3.3 Application of the PSD-95 PDZ framework for the design of neuroprotective inhibitors
  A user searches the PSSKB database for “PDZ3 domain” motifs with Rg values of 11.8–12 Å, SASA of 5100–5600 Å2, 4–6 β-strands, chain A, X-ray method, and resolution up to 3.5 Å. The search completes in a fraction of a second. Among the 161 structures retrieved from 5245 possible entries, the PDZ domains of PSD-95 were identified: 3ZRT (containing two motifs) and 3GSL (containing three motifs).

  Using the spatial structure of 3ZRT, a high-affinity dimeric inhibitor Tat-N dimer was designed. This compound bivalently binds the PDZ1–2 domains of PSD-95 and reduces cerebral infarct severity by 40% in a mouse model of ischemic stroke (Bach et al. 2012). The 3GSL structure serves as an alternative modeling scaffold for in silico screening and molecular docking of potential neuroprotectors (Sainlos et al. 2011).

  Using the canonical sequence HLETTFTGDGTPKTIRVTQ and UniProt ID P29475, the user retrieves an initial scaffold for modeling a peptide that disrupts the NMDAR–nNOS–PSD-95 complex, a promising therapeutic target in acute ischemic stroke (Balboa et al. 2023). The query returns the nNOS β-hairpin entry, from which the user can proceed to structural modification and the design of neuroprotective PSD-95 inhibitors.


## 4 Conclusion
  PSSKB provides the scientific community with a geometrically oriented database of structural motifs suitable for machine-readable applications, engineering design, and educational purposes. Unlike existing resources, PSSKB integrates quantitative physicochemical descriptors with interactive tools for 3D visualization and modeling. The database is freely available at https://psskb.org/structural-elements.


## Author contributions
  Kirill Nikolsky (Conceptualization [equal], Formal analysis [equal], Methodology [equal], Writing—original draft [equal]), Vladimir Rudnev (Conceptualization [equal], Formal analysis [equal], Validation [equal]), Denis Petrovskiy (Conceptualization [equal], Methodology [equal], Writing—original draft [equal]), Liudmila Kulikova (Conceptualization [equal], Formal analysis [equal], Writing—original draft [equal]), Tatiana Butkova (Formal analysis [equal], Validation [equal], Writing—original draft [equal]), Kristina Malsagova (Validation [equal]), Arthur Kopylov (Formal analysis [equal]), Valeriya Nakhod (Validation [equal]), and Anna Kaysheva (Conceptualization [equal], Formal analysis [equal], Validation [equal], Writing—original draft [equal], Writing—review & editing [equal])


## Conflict of interests
  None declared.


## Funding
  This work has been supported by the Program for Basic Research in the Russian Federation for a long-term period (2021–2030) [125020701771–5]. The study was performed using the equipment of “Human Proteome” Core Facilities of the Institute of Biomedical Chemistry (Russia).


## Data availability
  The PSSKB database is freely available at https://psskb.org/structural-elements under the Creative Commons Attribution 4.0 International License (CC BY 4.0). The source code and actively maintained software tools are openly developed on GitHub: data preparation scripts (https://github.com/protdb/dbenrich26), SAFoldNet (https://github.com/protdb/ABBNet), and SCPacker (https://github.com/protdb/SCPacker). The exact versions of the database and software used to generate the results presented in this study are archived on Zenodo (https://doi.org/10.5281/zenodo.23477480 for the PSSKB Database, https://doi.org/10.5281/zenodo.23477563 for the data preparation scripts, https://doi.org/10.5281/zenodo.23474341 for SAFoldNet, and https://doi.org/10.5281/zenodo.23474321 for SCPacker).


## Acknowledgements
  The work was performed using the equipment of the Center for Collective Use of the Ministry of Industry and Trade of Russia "Interdepartmental platform for modeling and application of artificial intelligence technologies".