<html><head></head><body><h1>Output</h1>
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
POST/ | snvs_filtered/   indels_filtered/   special_mutations/
RECALIBRATE/ | Base quality score recalibration tables | ✅ `--publish recal_bam`
REPORT/ | Aggregate pipeline report |  
SAGE/ | SNV/INDEL calls (SAGE) |  
STRELKA/ | SNV/INDEL calls (Strelka2) |  


<blockquote>
<p>Directories marked with ✅ are only created when the corresponding <code>--tool</code> or <code>--publish</code> flag is specified.</p>
</blockquote></body></html>