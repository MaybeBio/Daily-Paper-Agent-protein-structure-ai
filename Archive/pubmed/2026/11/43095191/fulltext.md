# Detecting Local Structural Conservation in Flavonoid Biosynthesis Enzymes Using Convex Hull-Based Geometric Similarity


## Background
  Proteins often perform multiple distinct functions through conserved structural domains and motifs. While sequence based methods such as PROSITE are effective at identifying known functional domains, they are limited in detecting structurally conserved regions with low sequence conservation. A reliable method for identifying conserved local structural topologies from 3D protein structures is therefore required to predict potential functional domains.


## Results
  The convex hull algorithm was used to identify potential flavonoid backbone recognition domains in enzymes of the flavonoid/anthocyanin biosynthesis pathway. The structures of ten enzymes from this pathway were predicted with AlphaFold2, and their structural quality and binding stability were validated using Ramachandran analysis and molecular docking analysis of 100 ns. The convex hull algorithm was then applied to build polyhedrons from 30-residue peptide segments using a sliding window approach. Polyhedrons are represented as triangular facets defined by three vertex residues. Two metrics, Shared Triangles (ST) and Adjacent Shared Triangles (AST), were calculated from these facets between two polyhedrons to assess structural similarity. Seven of the ten enzymes showed fully conserved topological similarity in two peptide segments. One segment falls within PROSITE pattern PS51471, and the other lies approximately 40-50 residues upstream. Both segments are hypothesized to be responsible for flavonoid backbone recognition. The upstream segment was not identified by PROSITE pattern matching, suggesting it represents a structurally conserved region without sequence conservation, demonstrating the importance of incorporating structural information into functional annotation.


## Conclusions
  The convex hull method identifies conserved local structural topologies by comparing polyhedrons. It is particularly suitable for analyzing exonized protein isoforms and detecting potentially novel functional domains.