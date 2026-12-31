# mouse-cortex-snrnaseq

A reproducible single-cell RNA-seq workflow for mouse cortex,
implemented in both R (Seurat) and Python (scanpy).

## Goal

Take a public single-cell dataset from raw counts through QC,
clustering, annotation, differential expression, and pathway
enrichment — with the full pipeline reproducible from a clean
checkout.

## Data

[dataset name and link — not tracked in this repo]

## Status

- [x] Environment setup (renv, conda)
- [ ] QC and filtering
- [ ] Normalization, PCA, clustering, UMAP
- [ ] Cell type annotation
- [ ] Differential expression
- [ ] Pathway enrichment
- [ ] Python (scanpy) implementation

## Setup

R: `renv::restore()`
Python: `conda env create -f environment.yml`