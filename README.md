🧬 Neisseria-DTI-Screen




In silico drug repurposing pipeline using machine learning to identify novel therapeutic candidates against multidrug-resistant Neisseria gonorrhoeae.

1. Context & Problem Statement

Antimicrobial resistance (AMR) in Neisseria gonorrhoeae poses a critical global public health threat (classified as a high-priority pathogen by the WHO), with the rapid emergence of strains resistant to first-line treatments such as ceftriaxone and azithromycin.
Traditional de novo antibiotic discovery takes over a decade and costs billions of dollars. Computational Drug Repurposing offers an accelerated, cost-effective pathway by identifying new therapeutic applications for existing FDA-approved small molecules.

2. Project Objective

This repository implements an end-to-end virtual screening workflow leveraging pre-trained Drug-Target Interaction (DTI) deep learning models to predict high-affinity binding candidates among approved drugs against essential N. gonorrhoeae protein targets.

3. Pipeline Architecture

Show Code
Download diagram SVG

4. Methodology

1. Target Selection: Retrieval of essential protein sequences and 3D crystal structures for N. gonorrhoeae (specifically focusing on Penicillin-Binding Protein 2 - PBP2, encoded by penA) via UniProt and RCSB PDB.
2. Compound Library Curation: Extraction and standardization of FDA-approved small molecules represented as canonical SMILES strings from DrugBank and PubChem.
3. AI Virtual Screening: Zero-shot / fine-tuned inference using pre-trained DTI architectures (such as DeepPurpose and ChemBERTa) executed on cloud GPU environments (Google Colab / Kaggle).
4. In Silico Validation: Structure-based molecular docking prioritization of top-ranked drug candidates to evaluate binding stability.

5. Repository Structure

Show Code
Download diagram SVG

6. Project Roadmap

• [x] Literature review & identification of key resistance targets (N. gonorrhoeae PBP2)

• [x] Architecture design for cloud-based virtual screening

• [x] Curation of FDA-approved SMILES dataset (data/)

• [x] First inference baseline notebook on Google Colab (notebooks/)

• [ ] Interactive web demo deployment on Hugging Face Spaces

7. Collaboration & Contact

Open to collaborations with computational biologists, bioinformaticians, and ML researchers interested in antimicrobial resistance. Feel free to open an Issue or submit a Pull Request.

8. Disclaimer

This project is strictly for academic and computational research purposes. Predicted molecular candidates are theoretical and require rigorous in vitro, in vivo, and clinical validation before any therapeutic consideration.# InSilico-NG-Repurposing-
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
