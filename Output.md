# Output

## Log file
The pipeline execution log `pipeline.log` is written to the directory you launch the pipeline from (change with `--log_file`). The resolved parameters of each run are saved to `RESULTS/pipeline_info/params_<timestamp>.json`.

## All output files
All results and reports are stored under `--outdir` (default: `RESULTS/` in the launch directory).

Directory | Description | Exists only when
-- | -- | --
ASCAT/ | Allele-specific copy number calls | ✅ `--tool ascat`
BAM/ | Raw aligned BAM files | ✅ `--publish raw_bam`
CNVkit/ | Copy number variant calls | ✅ `--tool cnvkit`
Conpair/ | Tumor-normal concordance & contamination estimates | ✅ GRCh38 / GRCh37
custom_intervals/ | Interval lists used to scatter BQSR and Mutect2 |  
Delly/ | Structural variant calls | ✅ `--tool delly` (WGS only)
FASTQC/ | Read quality reports | ✅ `--first_step mapping`
MANTA/ | Structural variant calls | ✅ `--tool manta`
MKDUP/ | Duplicate-marked BAM files | ✅ `--publish markdup_bam`
mosdepth/ | Coverage statistics | ✅ GRCh38 / GRCh37
MuSE/ | SNV calls (MuSE2) |  
Mutect2/ | SNV/INDEL calls (Mutect2) |  
pipeline_info/ | Resolved parameters of each run (`params_<timestamp>.json`) |  
POST/ | Consensus called mutations (see details below) |  
POST/VAF/ | VAF tables of the consensus calls (see details below) |  
RECALIBRATE/ | Recalibrated BAM files and recalibration tables | ✅ `--publish recal_bam` (WGS, GRCh38 / GRCh37)
REPORT/ | BAM integrity reports (`quickcheck_bwa_report.txt`, `quickcheck_mkdup_report.txt`, `quickcheck_recal_report.txt`), one per step that ran (see below) | ✅ `--first_step` is `mapping`, `markdup` or `recalibration`
SAGE/ | SNV/INDEL calls (SAGE) | ✅ GRCh38 / GRCh37
STRELKA/ | SNV/INDEL calls (Strelka2) |  

> Directories marked with ✅ are only created under the stated condition.

## BAM integrity checks (`REPORT/`)

`samtools quickcheck` runs on every BAM the pipeline produces: after alignment, after MarkDuplicates and after recalibration (for mm39 and RN7 the last check runs on the duplicate-marked BAM). Each report lists every sample as `PASS` or `FAIL`.

* A BAM that fails is removed from the run with a warning (`quickcheck FAIL after ...: removing <patient>_<sample>_<status>`).
* A patient left without a passing normal or without a passing tumor is skipped with a warning (`Skipping patient ...`). Other tumors of the same patient still run.
* With `--first_step variant_calling` the BAMs you supply are **not** checked.

## Consensus calls (`POST/`)

Each tumor sample has its own folder with the result of six consensus scenarios:

```
POST/<patient>_<sample>/
├── scenario_1/
│   ├── <patient>_<sample>_final.vcf                 SNVs + INDELs, sorted, one header
│   ├── snvs/<patient>_<sample>_snv.vcf
│   ├── snvs/<patient>_<sample>_snv_annotated.tsv.gz
│   ├── indels/<patient>_<sample>_indel.vcf
│   └── indels/<patient>_<sample>_indel_annotated.tsv.gz
├── scenario_2/
...
└── scenario_6/
```

| Scenario | Variants kept |
|----------|---------------|
| 1 | All raw calls from every caller, no filtering (union) |
| 2 | Called by 2 or more callers, any FILTER status |
| 3 | PASS calls from any caller (union of PASS calls) |
| 4 | Called by 2 or more callers, at least one of them PASS |
| 5 | PASS in 2 or more callers |
| 6 | Scenario 5, then the DKFZ bias filter (SNVs), then Mutect2 TLOD and Strelka2 SomaticEVS thresholds, then (only with `--pon_veto`) removal of Mutect2 `panel_of_normals` sites. **The most stringent set.** |

Callers per genome:

| Genome | SNVs | INDELs |
|--------|------|--------|
| GRCh38, GRCh37 | Mutect2, SAGE, Strelka2, MuSE (2 of 4) | Mutect2, SAGE, Strelka2 (2 of 3) |
| mm39, RN7 | Mutect2, Strelka2, MuSE (2 of 3) | Mutect2, Strelka2 (2 of 2) |

Only variants on the primary chromosomes enter the consensus by default (see `--consensus_contigs` and `--callable_bed` in [Advanced Usage](Advanced-Usage)).

### Reading the consensus VCF

The `_final.vcf`, `_snv.vcf` and `_indel.vcf` files are sites-only VCFs with 8 columns.

* **FILTER** (column 7): `PASS` (PASS in 2 or more callers), `OnePassCaller` or `NoPassCaller`. Scenario 5 and 6 files contain only `PASS`.
* **INFO** (column 8) names the callers, where **_mt_** is Mutect2, **_sa_** is SAGE, **_st_** is Strelka2 and **_ms_** is MuSE2:

| INFO key | Content |
|----------|---------|
| `callers`, `ncallers` | Callers reporting the variant with any FILTER, and how many |
| `pass_callers`, `npass` | Callers with FILTER=PASS, and how many |
| `caller_filters` | FILTER of each caller, as `caller:filter` |
| `MNV_DERIVED`, `mnv_derived_callers` | The SNV comes from a multi-nucleotide call that was split, and which callers reported it that way |
| `caller_records` | Callers with more than one record for the variant, as `caller:count` |
| `mt_*`, `sa_*`, `st_*`, `ms_*` | The original INFO of each caller, with the caller tag as prefix (e.g. `mt_TLOD`, `st_SomaticEVS`) |

The `_annotated.tsv.gz` tables list every variant seen by any caller, with the scenario decision (PASS or the reason it was dropped) and each caller's FILTER and INFO.

## Variant allele fractions (`POST/VAF/`)

For each tumor sample and each of scenarios 4, 5 and 6 the pipeline writes `<patient>_<sample>_scenario_<N>_VAF.tsv`: one row per consensus variant, 21 tab-separated columns with a header, so it loads directly into pandas or R.

| Column | Content |
|--------|---------|
| `sample` | `<patient>_<sample>_scenario_<N>` |
| `CHROM`, `POS`, `ID`, `REF`, `ALT` | As in the consensus VCF |
| `TYPE` | `SNV`, `INDEL`, `MNP`, `MULTIALLELIC` or `INVALID` |
| `FILTER` | Consensus FILTER (`PASS`, `OnePassCaller`, `NoPassCaller`) |
| `CALLERS`, `PASS_CALLERS`, `CALLER_FILTERS` | Callers that reported the variant, those that passed, and each caller's filter |
| `TUMOR_REF`, `TUMOR_ALT`, `TUMOR_DEPTH`, `TUMOR_VAF` | Tumor counts and `ALT / DEPTH` |
| `NORMAL_REF`, `NORMAL_ALT`, `NORMAL_DEPTH`, `NORMAL_VAF` | The same for the matched normal |
| `STATUS` | `OK`, `NO_COVERAGE`, or why the counts are `NA` (`MNP`, `MULTIALLELIC`, `INVALID`) |
| `NORMALIZED` | `.`, or `POS:REF>ALT` of the left-aligned indel that was counted when it differs from the VCF record |

SNV counts come from alleleCounter (base quality >= 20, mapping quality >= 35). INDEL counts are taken from the BAMs with the same thresholds. The raw alleleCounter outputs (`*_tumor_alleleCounter.txt`, `*_normal_alleleCounter.txt`) are kept next to each table.
