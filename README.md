# InSilico-NG-Repurposing-
In silico drug repurposing pipeline using machine learning to identify novel therapeutic candidates against multidrug-resistant Neisseria gonorrhoeae.

# Neisseria-DTI-Screen

**In silico drug repurposing pipeline using machine learning to identify novel therapeutic candidates against multidrug-resistant *Neisseria gonorrhoeae*.**

## 1. Context & Problem Statement
Antimicrobial resistance (AMR) in *Neisseria gonorrhoeae* poses a critical global public health threat, with the emergence of strains resistant to first-line treatments such as ceftriaxone and azithromycin. Traditional *de novo* antibiotic discovery is time-consuming and costly. **Drug repurposing** offers an accelerated pathway by identifying new therapeutic uses for existing FDA-approved drugs.

## 2. Project Objective
This repository implements a computational screening workflow leveraging pre-trained Drug-Target Interaction (DTI) models to predict high-affinity binding candidates among approved small molecules against essential *N. gonorrhoeae* protein targets.

## 3. Methodology
1. **Target Selection:** Retrieval of essential protein sequences and 3D structures for *N. gonorrhoeae* (e.g., Penicillin-Binding Protein 2 - PBP2) via UniProt and PDB.
2. **Compound Library:** Curation of FDA-approved drugs represented as SMILES strings from DrugBank / PubChem.
3. **AI Virtual Screening:** Inference using pre-trained deep learning DTI architectures (e.g., DeepPurpose / ChemBERTa) executed on cloud GPU environments.
4. **Validation:** Molecular docking prioritization of top-ranked drug candidates.

## 4. Repository Structure
* `data/` — Curated protein target sequences and SMILES chemical libraries.
* `notebooks/` — Jupyter / Google Colab notebooks for data preprocessing and DTI inference.
* `results/` — Ranked candidate molecules and predicted binding affinity scores.

## 5. Disclaimer
*This project is strictly for academic and computational research purposes. Predicted candidates require rigorous in vitro and clinical validation.*
