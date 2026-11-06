<h2>Custom Reference Genome</h2>
<p>
  When starting the pipeline from BAM files (<code>--first_step markdup</code>, <code>recalibration</code>, or <code>variant_calling</code>),
  you <strong>must</strong> provide your own reference genome files. This is because BAM files are already aligned to a specific reference,
  and the pipeline needs the matching reference for downstream analysis.
</p>
<p>
  When starting from <code>mapping</code>, these parameters are <strong>optional</strong> and will fall back to the pipeline's
  built-in defaults for the selected <code>--genome</code>.
</p>

<h3>Required Parameters</h3>
<p>All five files must be provided together. The pipeline will exit with an error if any are missing.</p>
<table>
  <thead>
    <tr><th>Parameter</th><th>Description</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr><td><code>--ref</code></td><td>Reference FASTA file</td><td><code>/path/to/hg38_genome.fa</code></td></tr>
    <tr><td><code>--ref_fai</code></td><td>FASTA index file</td><td><code>/path/to/hg38_genome.fa.fai</code></td></tr>
    <tr><td><code>--ref_dict</code></td><td>Sequence dictionary</td><td><code>/path/to/hg38_genome.dict</code></td></tr>
    <tr><td><code>--bed</code></td><td>Callable regions BED file (bgzipped)</td><td><code>/path/to/callable_regions.bed.gz</code></td></tr>
    <tr><td><code>--bed_tbi</code></td><td>Tabix index for the BED file</td><td><code>/path/to/callable_regions.bed.gz.tbi</code></td></tr>
  </tbody>
</table>

<h3>Example</h3>
<pre><code class="language-bash">nextflow run main.nf \
  --type genome \
  --genome GRCh38 \
  --first_step variant_calling \
  --sample sample.csv \
  --ref /path/to/hg38_genome.fa \
  --ref_fai /path/to/hg38_genome.fa.fai \
  --ref_dict /path/to/hg38_genome.dict \
  --bed /path/to/hg38_genome_callable_regions.bed.gz \
  --bed_tbi /path/to/hg38_genome_callable_regions.bed.gz.tbi
</code></pre>

<p>
  When a custom reference is provided, the pipeline will automatically generate the scattered interval lists
  required by GATK tools (Mutect2, BaseRecalibrator, etc.) from your reference.
</p>

<blockquote>
<p>
  ⚠️ <strong>Your custom reference genome must use the <code>chr</code> prefix for contig names</strong>
  (e.g., <code>chr1</code>, <code>chr2</code>, ..., <code>chrX</code>, <code>chrY</code>).
  The pipeline's built-in database files (dbSNP, gnomAD, Panel of Normals, known indels, etc.) all use
  <code>chr</code>-prefixed contig names. A reference without the <code>chr</code> prefix
  (e.g., <code>1</code>, <code>2</code>, ..., <code>X</code>, <code>Y</code>) will cause tools such as
  Mutect2, MuSE, Strelka, SAGE, and BQSR to fail due to contig name mismatches.
</p>
<p>
  Different GRCh38 builds that include additional or fewer contigs (e.g., alt contigs, decoys, HLA) are
  supported as long as the standard chromosomes use the <code>chr</code> prefix.
</p>
</blockquote>

<hr>

<h2>More Advanced Options</h2>

<h3>Publishing Intermediate Files</h3>
<p>
  By default, intermediate files are not saved to reduce disk usage. Use the <code>--publish</code> parameter
  to retain specific file types for downstream analysis or troubleshooting:
</p>
<pre><code class="language-bash">nextflow run main.nf --type genome --genome GRCh38 --first_step mapping --publish raw_bam,markdup_bam
</code></pre>
<table>
  <thead>
    <tr><th>Option</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr><td><code>raw_bam</code></td><td>Raw BAM files from BWA-MEM2 alignment</td></tr>
    <tr><td><code>markdup_bam</code></td><td>BAM files after duplicate marking</td></tr>
    <tr><td><code>recal_bam</code></td><td>Base quality score recalibrated BAM files</td></tr>
  </tbody>
</table>

<h3>Aggressive Cleanup of Intermediate Files</h3>
<p>
  By default, all intermediate files are kept in the Nextflow work directory so runs can be resumed with
  <code>-resume</code>. Use the <code>--cleanup</code> flag to delete intermediate BAM files and work
  directories during the run and save disk space:
</p>
<pre><code class="language-bash">nextflow run main.nf --type genome --genome GRCh38 --first_step mapping --cleanup
</code></pre>
<p>
  A warning is printed at the start of the run and written to <code>pipeline.log</code> when cleanup is enabled.
  Files are removed per sample, and only after the relevant step has finished successfully.
</p>
<table>
  <thead>
    <tr><th>Cleanup step</th><th>Runs when</th><th>Deletes</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><code>CLEANUP_BWA</code></td>
      <td><code>--first_step</code> is <code>mapping</code> or <code>markdup</code></td>
      <td>BWA-MEM2 work directories and staged raw BAM files</td>
    </tr>
    <tr>
      <td><code>CLEANUP_MKDUP_RECAL</code></td>
      <td><code>--type genome</code> with <code>--genome GRCh38</code> or <code>GRCh37</code></td>
      <td>Duplicate-marked BAMs, per-chunk and merged recalibration BAMs, and their work directories</td>
    </tr>
  </tbody>
</table>
<p><strong>Before enabling cleanup:</strong></p>
<ul>
  <li><code>-resume</code> cannot reuse cleaned steps. If a run fails, those steps and everything downstream will be recomputed.</li>
  <li>Cleanup searches the entire work directory by sample ID. Use a separate <code>-work-dir</code> per project to avoid deleting files from other runs that share sample names.</li>
  <li>Deleted intermediate files cannot be recovered. Leave cleanup off for test runs or when you may need to troubleshoot.</li>
</ul>

<h3>Unvalidated Genomes (RN7)</h3>
<p>
  <code>RN7</code> is listed as a genome but has not been validated: the database ships no Mutect2 panel of
  normals and no MuSE dbSNP file for it, and no RN7 sample has been run through the pipeline end to end.
  To avoid producing unverified calls by accident, the pipeline refuses <code>--genome RN7</code> at startup:
</p>
<pre><code class="language-text">ERROR: genome 'RN7' is not validated: no Mutect2 panel of normals exists and no RN7 sample has been run
through the pipeline. Re-run with --allow_unvalidated_genome true to proceed; Mutect2 will run without -pon.
</code></pre>
<p>
  To run it anyway, opt in explicitly:
</p>
<pre><code class="language-bash">nextflow run main.nf --type genome --genome RN7 --first_step mapping --sample sample.csv --allow_unvalidated_genome true
</code></pre>
<p>What changes in an opted-in RN7 run:</p>
<table>
  <thead>
    <tr><th>Tool</th><th>Behaviour</th></tr>
  </thead>
  <tbody>
    <tr><td>Mutect2</td><td>Runs without <code>--panel-of-normals</code> (a warning is printed at startup). Expect lower specificity; recurrent artefacts and germline leakage are not filtered by a PON.</td></tr>
    <tr><td>MuSE</td><td>Runs without a dbSNP file (<code>-D</code> omitted).</td></tr>
    <tr><td>SAGE, Conpair, BQSR, ASCAT, Delly, consensus calling (POST)</td><td>Not run. These are available for GRCh38 and GRCh37 only, so an RN7 run produces per-caller VCFs but no consensus VCF.</td></tr>
  </tbody>
</table>
<blockquote>
<p>
  ⚠️ Results from an unvalidated genome have not been benchmarked. Use them for exploratory work only, and
  state the missing PON in any downstream report. If a rat panel of normals becomes available, add it as
  <code>mutect2_pon</code> in the <code>RN7</code> block of <code>main.nf</code>; the startup refusal can then
  be removed once an end-to-end run has been checked.
</p>
</blockquote>

<h3>Resuming Failed Runs</h3>
<p>
  If the pipeline terminates with an error or the interactive node is killed, you can resume from the last
  successfully completed process using Nextflow's built-in caching with the <code>-resume</code> flag.
  Only failed or incomplete tasks will be re-executed:
</p>
<pre><code class="language-bash">nextflow run main.nf ...... -resume
</code></pre>

<h3>Email Notifications</h3>
<p>To receive an email when the pipeline completes (successfully or with errors), use the <code>-N</code> flag:</p>
<pre><code class="language-bash">nextflow run main.nf ...... -N your_email@example.com
</code></pre>