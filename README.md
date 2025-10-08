# OVARIAN CANCER IMMUNE CELL ANALYSIS

This repository contains my undergraduate capstone project analyzing immune cell infiltration patterns in ovarian cancer samples using CIBERSORTx, gene expression data, and machine learning models.  
The goal was to explore how immune cell composition relates to patient survival outcomes and disease recurrence using multi-step data processing, clustering, and predictive modeling.


## Project Structure
ovarian-immune-analysis/
│
├── data/ # Input datasets
│ ├── data_mrna_seq_v2_rsem.csv
│ ├── LM22.csv
│ ├── finalCleanedClinical.csv
│ └── CIBERSORTxGEP_Job26_Fractions_copy.txt
│
├── notebooks/ # Jupyter notebooks (run in order)
│ ├── 01_data_preprocessing.ipynb
│ ├── 02_immune_analysis.ipynb
│ └── 03_modeling_and_visualization.ipynb
│
└── results/ # Generated figures and reduced data



## Overview of the Workflow

### **Data Preprocessing (`01_data_preprocessing.ipynb`)**
- Cleans and normalizes **mRNA-seq data** (20,000+ genes × 308 samples).
- Applies **variance thresholding** to keep the most variable genes.
- Generates a reduced gene expression matrix for downstream analysis.
- Exports gene lists compatible with **CIBERSORTx**.

### **Immune Cell Exploration (`02_immune_analysis.ipynb`)**
- Loads **CIBERSORTx immune cell fractions** and **clinical data**.
- Performs:
  - **Principal Component Analysis (PCA)** on immune cell fractions.
  - **KMeans clustering** to identify immune subtypes.
  - **t-SNE visualization** for sample-level immune profiles.
- Generates **heatmaps** and **clustermaps** to visualize differences between:
  - Surviving vs deceased patients.
  - Disease-free vs recurred/progressed cases.

### **Modeling and Visualization (`03_modeling_and_visualization.ipynb`)**
- Trains several predictive models to associate immune composition with survival:
  - **LASSO Regression** for feature selection (continuous survival time).
  - **Random Forest Classifier** for binary survival outcomes.
  - **Logistic Regression** for comparison and interpretability.
- Produces evaluation plots:
  - ROC and Precision-Recall curves.
  - Feature importance and coefficient visualizations.

