<hr>
<h2>Tool Versions</h2>

**SomaticBunny 1.0.1** (requires Nextflow 25.10.0 or later)

| Category | Tool | Version |
|----------|------|---------|
| QC | FastQC | v0.12.1 |
| | Conpair | v0.2 (legacy QC, see note) |
| | mosdepth | v0.3.14 |
| Data Processing | Picard | v3.4.0 |
| | samtools | v1.24 |
| | bwa-mem2 | v2.3 |
| | GATK4 | v4.6.2.0 |
| SNV/INDEL Callers | Strelka2 | v2.9.10 |
| | Mutect2 | v4.6.2.0 |
| | SAGE | v4.2 with HMF pipeline resources 2.3.0--2 |
| | MuSE2 | v2.1.2 |
| VAF annotation | alleleCounter | v4.3.0 |
| Structural Variants | Delly | v2.6.0 |
| | Manta | v1.6.0 |
| Copy Number Variants | CNVkit | v0.9.13 |
| | ASCAT | v3.2.0 |

> **Conpair 0.2 is kept as legacy QC.** It reports tumor-normal concordance and cross-contamination per pair. Nothing downstream reads its output, so the variant calls do not depend on it. It runs for GRCh38 and GRCh37 only.

> **SAGE runs outside the Hartwig workflow.** It runs on the same BAMs as the other callers (bwa-mem2, Picard MarkDuplicates, GATK BQSR), not on REDUX output, and with `-skip_msi_jitter`.

Every tool is installed from the pinned environments in `yml/`. GATK 4.6.2.0, SAGE 4.2, Conpair 0.2 and the DKFZ bias filter are shipped in the SomaticBunny database; `checksums/components.tsv` lists every component with its version and source.
