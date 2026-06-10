<html><head></head><body><h1>Output</h1>

## Log file
You can find the pipeline execution log file `pipeline.log` in your work directory 

## All output files
<p>All results and reports are stored in the <strong><code>RESULTS/</code></strong> folder upon pipeline completion.</p>

Directory | Description | Optional (exists only when specified)
-- | -- | --
ASCAT/ | Allele-specific copy number calls | ✅ `--tool ascat`
BAM/ | Processed BAM files | ✅ `--publish raw_bam / markdup_bam / recal_bam`
CNVkit/ | Copy number variant calls | ✅ `--tool cnvkit`
Conpair/ | Tumor-normal concordance & contamination estimates |  
Delly/ | Structural variant calls | ✅ `--tool delly`
FASTQC/ | Read quality reports |  
MANTA/ | Structural variant calls | ✅ `--tool manta`
MKDUP/ | MarkDuplicates metrics |  
mosdepth/ | Coverage statistics |  
MuSE/ | SNV calls (MuSE2) |  
Mutect2/ | SNV/INDEL calls (Mutect2) |  
POST/ | consensus called mutations (see details below)
POST/VAF/ | VAF values annotated files (see details below) |
RECALIBRATE/ | Base quality score recalibration tables | ✅ `--publish recal_bam`
REPORT/ | Aggregated pipeline report with all bam file check report |  
SAGE/ | SNV/INDEL calls (SAGE) |  
STRELKA/ | SNV/INDEL calls (Strelka2) |  

<blockquote>
<p>Directories marked with ✅ are only created when the corresponding <code>--tool</code> or <code>--publish</code> flag is specified.</p>
</blockquote></body></html>

* The final consensus-called and filtered mutations will be located inside `POST` individual's folders: `snvs_filtered/`   `indels_filtered/`: 

For SNVs, please refer to `snvs_filtered/2outof4` _**_PASSed.vcf**_ files, which contain the snv mutations that have been called by at least 2 callers after PASS filtering

For INDELs, please refer to `indels_filtered/2outof3` _**_PASSed.vcf**_ files, which contain the indel mutations that have been called by at least 2 callers after PASS filtering

The sixth column in the PASSed.vcf file denotes the caller that calls such a mutation: where **_mt_** represents mutect2, _**sa**_ represents sage, _**st**_ represents strelka2, and _**ms**_ represents muse2

* Within the `VAF/` folder, you will find the VAF value annotated vcf file `${patient}_${sample}_VAF.vcf` using the 2 out of 3 INDEL and 2 out of 4 SNV combined vcf for each individual.

