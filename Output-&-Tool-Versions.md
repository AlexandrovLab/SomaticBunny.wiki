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
<h3>Quality Control</h3>

Tool | Version
-- | --
FastQC | v0.12.1

</body></html>