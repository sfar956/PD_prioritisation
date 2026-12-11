# PD prioritisation

## Overview

This repository contains the analysis code associated with our manuscript:

**Cell-type-specific 3D genome architecture refines variant-to-gene prioritisation in Parkinson’s disease**

We integrate high-resolution 3D chromatin interaction data (Micro-C) generated in iPSC-derived dopaminergic neurons (DaN) and microglia (MG) with chromatin accessibility, expression quantitative trait loci (eQTL) and gene expression datasets to prioritise candidate target genes associated with Parkinson's disease (PD) genetic risk.

Cell-type-specific chromatin interactions form the foundation of variant-to-gene assignment, with complementary functional genomic evidence incorporated to refine candidate gene and regulatory variant prioritisation.

## Repository structure

The repository is organised according to the main stages of the analysis workflow.

### 01 — Micro-C

- Sequencing data processing and contact map generation
- Contact map reproducibility
- A/B compartment analysis
- Identification of significant chromatin contacts using FitHiC2

### 02 — ATAC-seq

- Sequencing data processing using PEPATAC
- Peak calling and consensus peak generation
- Chromatin accessibility quantification

### 03 — RNA-seq

- Sequencing data processing using nf-core/rnaseq
- Differential gene expression analysis
- Principal component analysis and sensitivity analyses

### 04 — Integration of functional evidence

- Selection of PD-associated genetic variants
- Chromatin interaction-based variant-to-gene mapping
- Comparison with nearest-gene assignments
- Integration of chromatin accessibility evidence
- Integration of published eQTL datasets
- Candidate gene prioritisation
- Human Phenotype Ontology (HPO) annotation

### 05 — Benchmarking and therapeutic tractability

- Open Targets Locus-to-Gene (L2G) predictions
- GP2 polygenic priority scores (PoPS)
- TargetDB therapeutic tractability assessment
- ChEMBL pharmacological target comparison
- PPMI peripheral blood transcriptomic data comparison

### 06 — Figure generation

Scripts used to generate manuscript and supplementary figures.

## Data availability

Data accession numbers and instructions for accessing the datasets will be provided upon publication.

## Software and dependencies

Software requirements, version information and instructions for running individual analyses will be provided alongside the relevant scripts.

All genomic analyses were performed using the GRCh38/hg38 human reference genome.

## Citation

Manuscript in preparation.
## Citation

