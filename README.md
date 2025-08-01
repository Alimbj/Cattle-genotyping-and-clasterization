Cattle Genotype Data Analysis Pipeline
This repository contains a step-by-step workflow for processing, merging, and analyzing cattle genotype data using PLINK and Python. The analysis includes PCA computation, data merging, visualization with PCA, UMAP, t-SNE, and clustering using DBSCAN.

Overview
The project aims to:

Convert raw genotype data in .ped format to PLINK binary format.

Filter common SNPs across datasets.

Merge multiple datasets.

Perform Principal Component Analysis (PCA) using PLINK.

Visualize genetic structure with PCA, UMAP, and t-SNE.

Identify clusters in data with DBSCAN clustering on UMAP projections.
