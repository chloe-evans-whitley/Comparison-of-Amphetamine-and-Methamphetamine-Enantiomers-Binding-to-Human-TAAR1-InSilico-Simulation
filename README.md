
## Abstract
Amphetamine and methamphetamine are structurally similar stimulants that exhibit differences in activity and addictive potential. Both compounds interact with trace amine-associated receptor 1 (TAAR1), a G protein-coupled receptor involved in the regulation of dopamine signaling. This project investigates the influence of stereochemistry and chemical structure on the binding affinities of (R)-amphetamine, (S)-amphetamine, (R)-methamphetamine, and (S)-methamphetamine to human TAAR1. The amphetamine and methamphetamine structures were created in Avagadro2 and optimized using General Atomic and Molecular Electronic Structure System (GAMESS). The TAAR1 structure used (PDB ID: 8W87) was selected by comparing multiple protein data bank (PDB) files found on the PDB database. The selected structure is a cryo-electron microscopy structure of the methamphetamine-bound TAAR1 complex. Following removal of the bound ligand and preparation of the receptor in PyMOL, the four ligands and the receptor were used for in-silico simulation using POKY DOCK (Auto Dock Vina). Both global and binding-pocket-focused docking simulations were performed to evaluate predicted binding affinities and the spatial distribution of binding locations using root-mean-square deviation (RMSD). Focused docking produced predicted binding affinities of −6.135, −6.181, −6.455, and −6.272 kcal/mol for (R)-amphetamine, (S)-amphetamine, (R)-methamphetamine, and (S)-methamphetamine, respectively. Both methamphetamine enantiomers exhibited slightly more favorable docking scores than the amphetamine enantiomers; however, this may be due to possible inconsistencies and bias towards the methamphetamine structures in the selected TAAR1 structure. The small differences in the predicted binding affinities make it difficult to determine the impact of structure and stereochemistry on the binding affinity of methamphetamine and amphetamine to human TAAR1.

## Methods 

### 1. Preparation and Optimization of Ligands
The molecular structures of (R)-amphetamine, (S)-amphetamine, (R)-methamphetamine, and (S)-methamphetamine were constructed using Avogadro2. All four ligands were protonated using the OpenBabel tool within Avogadro2 to reflect their protonation states under physiological conditions (pH 7.4). Following construction, the four ligands were each optimized using the built-in geometry optimization feature in Avogadro2. 

Geometry optimization of the four ligands was performed using the General Atomic and Molecular Electronic Structure System (GAMESS). Input files were generated using the GAMESS input generator within Avogadro2. The files were then edited to increase the memory allocation. These files are included in the 01_Ligand_Preparation/GAMESS_Inputs directory. 

GAMESS calculated the equilibrium geometry using density functional theory (DFT) with the long-range corrected ωB97X exchange-correlation functional and the 6-31G(d) basis set. The solvent was selected as water, cation was selected as the charge, and the multiplicity was set to singlet. The resulting optimized structures (gamess and stdout formats) are included in the 01_Ligand_Preparation/GAMESS_Outputs directory. 

**NOTE:** The file names are abbreviated, where amp indicates an amphetamine structure and methamp indicates a methamphetamine structure. The stereoisomers are represented by an R or S at the beginning of the file name. These abbreviations are used throughout. 

The resulting optimized structures were then converted to the .pdbqt file format using OpenBabel. These files are provided in the 01_Ligand_Preparation/Ligand_pdbqt_Files directory. 

### 2. Preparation of Receptor

Experimentally determined structures of human trace amine-associated receptor 1 (TAAR1) were obtained from the Research Collaboratory for Structural Bioinformatics Protein Data Bank (RCSB PDB). Multiple TAAR1 structures, including structures containing experimentally bound ligands relevant to this investigation, were selected for comparative analysis. The clash scores of each protein were evaluated via the RCSB PDB database. The protein structures were then overlayed in PyMOL and structurally aligned to assess agreement in receptor geometry and conformation.  PDB ID [8W87](https://www.rcsb.org/structure/8W87), a cryogenic electron microscopy (cryo-EM) structure of the methamphetamine-bound human TAAR1 complex, was selected for subsequent molecular docking simulations. The original structure was downloaded in macromolecular Crystallographic Information File (mmCIF) format (.cif). This structure, as well as the other protein structures used for comparison, are provided within the 02_Receptor_Preparation/PDB_Files_for_Comparison directory. 

The selected TAAR1 structure was imported into PyMOL for receptor preparation. The solvent molecules, water, were removed from the structure and the bound methamphetamine molecule was removed to allow the binding pocket to be accessible. The resulting structure was then exported as a .pdb file. This file is accessible in the 02_Receptor_Preparation/Prepared_Receptor directory. 

OpenBabel was then used to convert the .pdb file to a .pdbqt file and to adjust the protonation states of the protein to physiological conditions (pH 7.4). This file is also accessible in the 02_Receptor_Preparation/Prepared_Receptor directory. 

### 3. In-Silico Simulations

Molecular docking simulations were performed using POKY DOCK, which utilizes AutoDock Vina (version 1.2.5), to evaluate the predicted binding affinities and binding configurations of (R)-amphetamine, (S)-amphetamine, (R)-methamphetamine, and (S)-methamphetamine to human TAAR1. The optimized ligand structures and prepared TAAR1 receptor structure were used as inputs for the docking simulations. Two docking approaches were used for each ligand: global molecular docking and binding-pocket-focused molecular docking.

##### 3.1 Global Search 
Global molecular docking simulations were performed to investigate potential ligand-binding locations throughout the TAAR1 receptor without restricting the search to the experimentally identified binding pocket. The search box was defined using the 'global' option in POKY DOCK. The binding of all four ligands to TAAR1 was evaluated. The predicted binding affinities and predicted bound structure were saved for each ligand. The predicted bound complexes were visualized in PyMOL to evaluate their spatial distribution and proximity to the experimentally identified methamphetamine-binding pocket. The results from these POKY DOCK simulations can be found in the 03_POKY_DOCK_Results/Global_Search directory. 

##### 3.2 Binding Pocket Focused Search 
Binding-pocket-focused molecular docking simulations were performed to investigate the predicted binding affinities and orientations of the four ligands within the experimentally identified methamphetamine-binding pocket of the TAAR1 structure used. The location of the binding pocket was identified using the original methamphetamine-bound TAAR1 structure (PDB ID: 8W87) in PyMOL. The search region was restricted to 20 angstroms surrounding the center of the pocket to investigate the predicted binding affinities and orientations of the four ligands within the experimentally determined binding pocket for methamphetamine. The predicted binding affinities and predicted bound structure were saved for each ligand. The predicted bound complexes were visualized in PyMOL to evaluate their spatial distribution and proximity to the experimentally identified methamphetamine-binding pocket. The results from these POKY DOCK simulations can be found in the 03_POKY_DOCK_Results/Focused_Search directory. 

## Results and Discussion 
Focused docking produced predicted binding affinities of −6.135, −6.181, −6.455, and −6.272 kcal/mol for (R)-amphetamine, (S)-amphetamine, (R)-methamphetamine, and (S)-methamphetamine, respectively. Both methamphetamine enantiomers exhibited more favorable predicted binding affinities than the amphetamine enantiomers. However, the maximum difference in predicted binding affinity between the four ligands was only 0.320 kcal/mol. 

In the original validation of AutoDock Vina, Trott and Olson (2010) reported a standard error of 2.85 kcal/mol between predicted and experimentally determined binding affinities across 190 protein–ligand complexes. Evaluation of the 116 complexes not included in the PDBbind dataset used to develop the scoring function yielded a standard error of 2.75 kcal/mol. The maximum difference in predicted binding affinity observed in this investigation (0.320 kcal/mol) was substantially smaller than the previously reported prediction errors of the AutoDock Vina. Therefore, it is not possible to conclude that any differences in binding affinity can be attributed to stereochemistry or molecular structure. It is worth noting that the uncertainty can vary based on protein complex, however, the uncertainty still serves as a valuable metric for the magnitude (or lack there of) of differences in binding affinity.

Further limitations of this project include potential bias introduced due to the selected receptor. The TAAR1 structure selected for this investigation (PDB ID: 8W87) was experimentally determined in the presence of bound methamphetamine. Although the experimentally bound ligand was removed during receptor preparation, the receptor would retain its methamphetamine-associated conformation/binding pocket. The geometry of the binding pocket may therefore favor interactions with methamphetamine over amphetamine, introducing potential bias into the in-silico simulations. 

The global search in-silico simulations identified predicted ligand-binding positions for both (R) and (S)-Amphetamine outside the experimentally determined methamphetamine-binding pocket of TAAR1. The identification of this alterative binding position could suggest that other regions of the receptor may be favorable for amphetamine as compared to methamphetamine. However, this finding is inconsistent with the literature structure for an amphetamine-bound TAAR1 complex (PDB ID: 8JSO), which indicates that the amphetamine structure binds in a similar binding pocket to methamphetamine in the methamphetamine-bound TAAR1 complex (PDB ID: 8W87). The aforementioned potential biases introduced by the selection of the the methamphetamine-bound TAAR1 complex could contribute to the appearance of an alterative binding site, as the amphetamine structure may be less likely to interact with the methamphetamine binding pocket due to shape-specificity. A potential avenue of study may include investigating this potential binding position in other TAAR1 structures. 

Although this study investigated differences in the predicted binding affinities of amphetamine and methamphetamine enantiomers to human TAAR1, binding affinity to a single receptor is insufficient to fully explain differences in activity or addictive potential. Additional factors, including interactions with other biological targets and other potential pathways and receptors should also be explored. 

## References 
Shi, F.; Lin, Y.; Wang, J. RCSB PDB - 9JKQ: Cryo-EM Structure of the METH-bound hTAAR1-Gs Complex. Rcsb.org. https://www.rcsb.org/structure/9JKQ.

Xu, Z.; Guo, L.L.; Zhao, C.; Shen, S.Y.; Sun, J.P.; Shao, Z.H. RCSB PDB - 8JSO: AMPH-bound hTAAR1-Gs Protein Complex. www.rcsb.org. https://www.rcsb.org/structure/8JSO.

Liu, H., Zheng, Y., Wang, Y., Wang, Y., He, X., Xu, P., Huang, S., Yuan, Q., Zhang, X., Wang, S., Xu, H.E., Xu, F. RCSB PDB - 8W88: Cryo-EM Structure of the SEP363856-bound TAAR1-Gs Complex. Rcsb.org. https://www.rcsb.org/structure/8W88.

Liu, H., Zheng, Y., Wang, Y., Wang, Y., He, X., Xu, P., Huang, S., Yuan, Q., Zhang, X., Wang, S., Xu, H.E., Xu, F. RCSB PDB - 8W87: Cryo-EM Structure of the METH-TAAR1 Complex. Rcsb.org. https://www.rcsb.org/structure/8W87 

E, J.; D, E.; K, S.; K, M.; J, B.; Le, F.; Brookes DH; L, W.; J, C.; K, L.; M, C.; P, L.; Gohara DW; T, D.; R, K.; Koes DR; Je, N.; T, H.-G.; W, G.; R, K.; Gw, W.; Holst MJ; Ja, M.; Baker NA. Improvements to the APBS Biomolecular Solvation Software Suite. Protein Sci. 2018, 27 (1), 112–128. https://doi.org/10.1002/pro.3280.

J. Eberhardt, D. Santos-Martins, A. F. Tillack, and S. Forli. AutoDock Vina 1.2.0: New Docking Methods, Expanded Force Field, and Python Bindings, J. Chem. Inf. Model. (2021) DOI 10.1021/acs.jcim.1c00203 

O. Trott, A. J. Olson, AutoDock Vina: improving the speed and accuracy of docking with a new scoring function, efficient optimization and multithreading, J. Comp. Chem. (2010) DOI 10.1002/jcc.21334 

Hanwell, M. D.; Curtis, D. E.; Lonie, D. C.; Vandermeersch, T.; Zurek, E.; Hutchison, G. R. Avogadro: an advanced semantic chemical editor, visualization, and analysis platform. Journal of Cheminformatics 2012, 4 (1), 17. DOI: 10.1186/1758-2946-4-17.

Schmidt, M. W.; Baldridge, K. K.; Boatz, J. A.; Elbert, S. T.; Gordon, M. S.; Jensen, J. H.; Koseki, S.; Matsunaga, N.; Nguyen, K. A.; Su, S.; et al. General atomic and molecular electronic structure system. Journal of Computational Chemistry 1993, 14 (11), 1347-1363. DOI: https://doi.org/10.1002/jcc.540141112.

Schrödinger, LLC. _The PyMOL Molecular Graphics System_, Version 2.5.0a0. [https://pymol.org/](https://pymol.org/).

O'Boyle, N. M.; Banck, M.; James, C. A.; Morley, C.; Vandermeersch, T.; Hutchison, G. R. Open Babel: An open chemical toolbox. Journal of Cheminformatics 2011, 3 (1), 33. DOI: 10.1186/1758-2946-3-33.

cclarks. Amphetamines [TUSOM | Pharmwiki]. tmedweb.tulane.edu. https://tmedweb.tulane.edu/pharmwiki/doku.php/amphetamines 

PubChem. Dextroamphetamine. pubchem.ncbi.nlm.nih.gov. [https://pubchem.ncbi.nlm.nih.gov/compound/5826](https://pubchem.ncbi.nlm.nih.gov/compound/5826) 

PubChem. Methamphetamine. Nih.gov. [https://pubchem.ncbi.nlm.nih.gov/compound/10836](https://pubchem.ncbi.nlm.nih.gov/compound/10836) 
