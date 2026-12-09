# SomaticBunny

SomaticBunny is an ensemble pipeline for somatic variant calling that integrates multiple tools to provide comprehensive variant detection in tumor-normal paired samples.

**Current version:** 1.0.1 (see [Tool Versions](Tool-Versions))

![SomaticBunny Pipeline Workflow](https://github.com/AlexandrovLab/SomaticBunny/blob/main/workflow_logo/SomaticBunny.png)

---
## Quick Links
- [Installation](Installation)
- [Configuration](Configuration)
- [Basic Usage](Basic-Usage)
- [Advanced Usage](Advanced-Usage)
- [Output](Output)
- [Tool Versions](Tool-Versions)

---
## What SomaticBunny Detects

SomaticBunny integrates multiple variant calling tools to improve detection accuracy for:

- **SNVs** – Single Nucleotide Variants
- **INDELs** – Insertions and Deletions
- **SVs** – Structural Variants
- **CNVs** – Copy Number Variants

This pipeline is designed to work with **paired tumor-normal** whole-genome or whole-exome sequencing data.

---
Available reference genomes:

| Genome | Status |
|--------|--------|
| GRCh38 | Supported |
| GRCh37 | Supported |
| mm39   | Supported (Mutect2, Strelka2, MuSE; no SAGE, BQSR, Conpair, mosdepth, ASCAT or Delly) |
| RN7    | Experimental: same tools as mm39, no Mutect2 panel of normals, requires `--allow_unvalidated_genome true` (see [Advanced Usage](Advanced-Usage)) |

---

## Prerequisites

- **Conda / Mamba** for environment management
- **Nextflow 25.10.0 or later**, installed as a conda environment (see the [installation guide](https://www.nextflow.io/docs/latest/install.html))
- A **SLURM cluster** is recommended for WGS data (see [Basic Usage](Basic-Usage))


---

## Contact

For questions or issues, please open a GitHub Issue or contact the [Alexandrov Lab](https://github.com/AlexandrovLab).

## License

SomaticBunny is released under the BSD 2-Clause License (see [`LICENSE.txt`](https://github.com/AlexandrovLab/SomaticBunny/blob/main/LICENSE.txt)).

Copyright (c) 2026, The Regents of the University of California. Pipeline developed by Ting Yang and George Wu (Alexandrov Lab).

The tools the pipeline runs (GATK, Strelka2, SAGE, MuSE, Manta, Delly, ASCAT, CNVkit, Conpair, ...) are installed by Conda and keep their own licenses.
