# Single-Cell RNA-seq Analysis Pipeline (PBMC3K)

This repository contains an end-to-end Single-Cell RNA-seq (scRNA-seq) analysis pipeline developed using the PBMC3K dataset. The project demonstrates a complete single-cell transcriptomics workflow, from raw data preprocessing to cell type annotation and biological interpretation.

The pipeline includes quality control, filtering of low-quality cells and genes, normalization, highly variable gene selection, dimensionality reduction using PCA and UMAP, neighborhood graph construction, Leiden clustering, differential gene expression analysis, automatic cell type annotation, functional enrichment analysis, and visualization of cellular populations.

The workflow is implemented entirely in Python using Scanpy and follows a modular notebook-based structure, making every analysis step reproducible and easy to understand. This repository serves as a practical learning resource for single-cell transcriptomics, a bioinformatics portfolio project, and a reusable template for analyzing other scRNA-seq datasets.

**Dataset:** 10x Genomics PBMC3K (Peripheral Blood Mononuclear Cells)

**Tools & Libraries:** Python, Scanpy, AnnData, Pandas, NumPy, Matplotlib, Seaborn, SciPy, GSEApy, Scikit-learn, and Jupyter Notebook.

The repository is organized into sequential notebooks covering data preprocessing, quality control, normalization, clustering, cell type annotation, differential expression analysis, pathway enrichment, and biological interpretation, providing a complete reproducible scRNA-seq workflow from raw data to biological insights.
