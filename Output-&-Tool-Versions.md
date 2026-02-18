<html><head></head><body><h1>Output &amp; Tool Versions</h1>
<h2>Output</h2>
<p>All results and reports are stored in the <strong><code>RESULTS/</code></strong> folder upon pipeline completion.</p>
<pre><code>RESULTS/
├── ASCAT/          # CNV calls (optional — requires --tool ascat)
├── BAM/            # Processed BAMs (optional — requires --publish)
├── CNVkit/         # CNV calls (optional — requires --tool cnvkit)
├── Conpair/        # Tumor-normal concordance &amp; contamination estimates
├── Delly/          # SV calls (optional — requires --tool delly)
├── FASTQC/         # Read quality reports
├── MANTA/          # SV calls (optional — requires --tool manta)
├── MKDUP/          # MarkDuplicates metrics
├── mosdepth/       # Coverage statistics
├── MuSE/           # SNV calls
├── Mutect2/        # SNV/INDEL calls
├── RECALIBRATE/    # BQSR tables (optional — requires --publish recal_bam)
├── REPORT/         # Aggregate pipeline report
├── SAGE/           # SNV/INDEL calls
└── STRELKA/        # SNV/INDEL calls
</code></pre>
<blockquote>
<p>Directories marked <strong>optional</strong> are only created when the corresponding tool is selected via <code>--tool</code> or the relevant <code>--publish</code> flag is set.</p>
</blockquote>
<hr>
<h2>Tool Versions</h2>

Category | Tool | Version
-- | -- | --
Quality Control | FastQC | v0.12.1
Data Processing | bwa-mem2 | v2.2.1
  | samtools | v1.21
  | Picard | v2.18.27
  | Picard MarkDuplicates | v3.2.0-1
  | GATK4 | v4.6.0.0
  | mosdepth | v0.3.8
  | Conpair | v0.2
SNV/INDEL Callers | Mutect2 (GATK4) | v4.6.0.0
  | Strelka2 | v2.9.10
  | SAGE | v3.3
  | MuSE2 | v2.1.2
Structural Variant Callers | Manta | v1.6.0
  | Delly | v1.3.1
Copy Number Variant Callers | ASCAT | v3.2.0
  | CNVkit | v0.9.8

</body></html>