# RNA-seq Differential Expression Analysis

This repository contains a downstream RNA-seq analysis project based on a
public-style human dataset comparing disease vs control samples.

## Analysis overview
- loading expression matrix and sample metadata
- sample-level quality control using PCA
- log2 transformation of expression data
- differential expression analysis (logFC and statistical testing)
- visualization using a volcano plot
- biological interpretation of results

## Project structure
- `data/` – expression matrix and metadata
- `notebooks/` – analysis notebook
- `results/` – differential expression results and plots
- `environment.yml` – reproducible conda environment

## Tools & technologies
- Python
- pandas
- numpy
- scikit-learn
- scipy
- matplotlib
- Jupyter Notebook
- Git & GitHub
- conda

## Notes
This project focuses on downstream RNA-seq analysis.
Simplified statistical methods are used for demonstration purposes,
while reflecting real-world industry workflows.

## Author
Karolina Szczesna