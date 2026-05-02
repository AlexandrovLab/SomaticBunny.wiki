# MS-SOMATICX

## Somatic MUtation Recognition Framework & Suite

MS-SOMATICX is an ensemble pipeline for somatic variant calling that integrates multiple tools to provide comprehensive variant detection in tumor-normal paired samples.

![MS-SOMATICX Pipeline Workflow](https://github.com/AlexandrovLab/MS-SOMATICX/blob/main/workflow_logo/MS-SOMATICX.png)

---
## Quick Links
- [Installation](Installation)
- [Configuration](Configuration)
- [Basic Usage](Basic-Usage)
- [Advanced Usage](Advanced-Usage)
- [Output](Output)

---
## What MS-SOMATICX Detects

MS-SOMATICX integrates multiple variant calling tools to improve detection accuracy for:

- **SNVs** – Single Nucleotide Variants
- **INDELs** – Insertions and Deletions
- **SVs** – Structural Variants
- **CNVs** – Copy Number Variants

This pipeline is designed to work with **paired tumor-normal** whole-genome or whole-exome sequencing data.

---
Available reference genomes:

| Genomes | 
|---------|
| GRCh38  | 
| GRCh37  | 
| mm39  | 
| RN7  | 

---

## Prerequisites

- **Conda / Mamba** for environment management
- **Nextflow** (installed as a conda environment — see [installation guide](https://www.nextflow.io/docs/latest/install.html)

---
Copyright (c) 2026 Ting Yang, George Wu, and the Alexandrov lab

All rights reserved.

This repository contains unpublished research software and analysis workflows.

Permission is granted only to authorized collaborators for review and collaborative research purposes.

Redistribution, public posting, reuse, modification, or incorporation into other projects without explicit written permission from the authors is prohibited.

This software and associated methods are unpublished work.

---

## Contact

For questions or issues, please open a GitHub Issue or contact the [Alexandrov Lab](https://github.com/AlexandrovLab).