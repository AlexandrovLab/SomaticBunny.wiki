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
    <tr><td><code>--bed</code></td><td>BED of the chromosomes to call, whole contigs (bgzipped). Used by Strelka2 <code>--callRegions</code>. <strong>Not an exome target BED</strong> (use <code>--callable_bed</code> for that)</td><td><code>/path/to/hg38_chr.bed.gz</code></td></tr>
    <tr><td><code>--bed_tbi</code></td><td>Tabix index for the BED file</td><td><code>/path/to/hg38_chr.bed.gz.tbi</code></td></tr>
  </tbody>
</table>

<h3>Example</h3>
<pre><code class="language-bash">nextflow run main.nf \
  -profile tscc_slurm,conda \
  --type genome \
  --genome GRCh38 \
  --first_step variant_calling \
  --sample sample.csv \
  --database_path /path/to/SomaticBunny_database \
  --ref /path/to/hg38_genome.fa \
  --ref_fai /path/to/hg38_genome.fa.fai \
  --ref_dict /path/to/hg38_genome.dict \
  --bed /path/to/hg38_chr.bed.gz \
  --bed_tbi /path/to/hg38_chr.bed.gz.tbi
</code></pre>

<p>
  When a custom reference is provided, the pipeline will automatically generate the scattered interval lists
  required by GATK tools (Mutect2, BaseRecalibrator, etc.) from your reference.
</p>

<blockquote>
<p>
  ⚠️ <strong>A custom reference must match the packaged resources of the selected <code>--genome</code>.</strong>
  At startup the pipeline compares the contig names and lengths of every packaged resource the run will use
  (Mutect2 germline resource and panel of normals, MuSE dbSNP, BQSR known sites, SAGE and Conpair files, exome BEDs,
  Delly exclude list, ASCAT loci) with <code>--ref_fai</code>, and <code>--ref_dict</code> must list exactly the
  reference contigs. <strong>Any mismatch stops the run before a job is submitted.</strong>
</p>
<p>
  The packaged resources use <code>chr</code>-prefixed contig names (<code>chr1</code>, ..., <code>chrX</code>, <code>chrY</code>),
  so a reference without the <code>chr</code> prefix is refused.
  Different GRCh38 builds that differ only in alt, decoy or HLA contigs pass.
</p>
<p>
  If the check fails, either supply resources built for your reference (see <strong>Overriding Packaged Resources</strong> below),
  leave the tool out of <code>--tool</code>, or use the packaged reference.
</p>
</blockquote>

<h3>Overriding Packaged Resources</h3>
<p>Each packaged resource can be replaced on the command line with the option of the same name:</p>
<table>
  <thead>
    <tr><th>Tool</th><th>Options</th></tr>
  </thead>
  <tbody>
    <tr><td>Mutect2</td><td><code>--mutect2_germline</code>, <code>--mutect2_pon</code></td></tr>
    <tr><td>MuSE</td><td><code>--muse_vcf</code></td></tr>
    <tr><td>BQSR</td><td><code>--recal_knownsite1</code>, <code>--recal_knownsite2</code>, <code>--recal_interval_wes</code></td></tr>
    <tr><td>SAGE</td><td><code>--SAGE_hotspots</code>, <code>--SAGE_panel_bed</code>, <code>--SAGE_high_confidence_bed</code>, <code>--SAGE_ref_dir</code></td></tr>
    <tr><td>Conpair</td><td><code>--conpair_marker</code>, <code>--conpair_marker_txt</code></td></tr>
    <tr><td>mosdepth / CNVkit (exome)</td><td><code>--mosdepth_bed</code></td></tr>
    <tr><td>Delly</td><td><code>--delly_excl</code></td></tr>
    <tr><td>ASCAT</td><td><code>--ascat_loci_prefix</code>, <code>--ascat_allele_prefix</code>, <code>--ascat_GCcontentfile</code>, <code>--ascat_replictimingfile</code> (and the same with <code>_wes</code> for exome)</td></tr>
  </tbody>
</table>

<hr>

<h2>Consensus Options</h2>

<h3>Regions Allowed into the Consensus</h3>
<p>
  The SNV/INDEL callers are never restricted to exome targets, for either <code>--type</code>. The consensus step then applies
  one region set to all callers identically. Variants outside it (viral, decoy, alt, unplaced contigs, chrM) are kept out of the consensus.
</p>
<table>
  <thead>
    <tr><th>Parameter</th><th>Description</th><th>Default</th></tr>
  </thead>
  <tbody>
    <tr><td><code>--consensus_contigs</code></td><td>Contigs allowed into the consensus: a comma list, or a file with one name per line</td><td>Primary chromosomes (human chr1-22, X, Y; mm39 chr1-19, X, Y; RN7 chr1-20, X, Y)</td></tr>
    <tr><td><code>--callable_bed</code></td><td>BED of callable regions applied to all callers at the consensus step, e.g. the WES capture targets</td><td>none</td></tr>
  </tbody>
</table>
<p>
  The two options can be combined: only BED regions on the allowed contigs are used. For mm39 and RN7 a BED on its own
  is still limited to the default chromosomes. Calls kept out of the consensus are not written to the results folder.
</p>
<blockquote>
  ⚠️ For <code>--type exome</code>, pass your capture kit's target BED as <code>--callable_bed</code>.
  Without it the off-target calls stay in the consensus, and a warning is printed at startup.
</blockquote>
<pre><code class="language-bash">nextflow run main.nf -profile tscc_slurm,conda --type exome --genome GRCh38 --first_step mapping \
  --sample sample.csv --database_path /path/to/SomaticBunny_database \
  --callable_bed /path/to/capture_targets.bed
</code></pre>

<h3>Scenario 6 Thresholds</h3>
<p>The six consensus scenarios are described in <a href="Output">Output</a>. Scenario 6 can be tuned:</p>
<table>
  <thead>
    <tr><th>Parameter</th><th>Description</th><th>Default</th></tr>
  </thead>
  <tbody>
    <tr><td><code>--tlod</code></td><td>Minimum Mutect2 TLOD</td><td><code>10</code></td></tr>
    <tr><td><code>--somatic_evs</code></td><td>Minimum Strelka2 SomaticEVS</td><td><code>13</code></td></tr>
    <tr><td><code>--pon_veto</code></td><td><code>true</code>: drop variants that Mutect2 flagged <code>panel_of_normals</code></td><td><code>false</code> (kept; the flag stays visible in <code>caller_filters</code>)</td></tr>
  </tbody>
</table>

<hr>

<h2>More Advanced Options</h2>

<h3>Output and Log Locations</h3>
<table>
  <thead>
    <tr><th>Parameter</th><th>Description</th><th>Default</th></tr>
  </thead>
  <tbody>
    <tr><td><code>--outdir</code></td><td>Results directory</td><td><code>RESULTS</code> in the launch directory</td></tr>
    <tr><td><code>--log_file</code></td><td>Run log</td><td><code>pipeline.log</code> in the launch directory</td></tr>
    <tr><td><code>--sample</code></td><td>Sample sheet</td><td><code>sample.csv</code></td></tr>
  </tbody>
</table>

<h3>Publishing Intermediate Files</h3>
<p>
  By default, intermediate files are not saved to reduce disk usage. Use the <code>--publish</code> parameter
  to retain specific file types for downstream analysis or troubleshooting:
</p>
<pre><code class="language-bash">nextflow run main.nf -profile tscc_slurm,conda --type genome --genome GRCh38 --first_step mapping \
  --sample sample.csv --database_path /path/to/SomaticBunny_database --publish raw_bam,markdup_bam
</code></pre>
<table>
  <thead>
    <tr><th>Option</th><th>Description</th><th>Published to</th></tr>
  </thead>
  <tbody>
    <tr><td><code>raw_bam</code></td><td>Raw BAM files from BWA-MEM2 alignment</td><td><code>RESULTS/BAM/</code></td></tr>
    <tr><td><code>markdup_bam</code></td><td>BAM files after duplicate marking</td><td><code>RESULTS/MKDUP/</code></td></tr>
    <tr><td><code>recal_bam</code></td><td>Base quality score recalibrated BAM files and recalibration tables (WGS, GRCh38 / GRCh37)</td><td><code>RESULTS/RECALIBRATE/</code></td></tr>
  </tbody>
</table>

<h3>Aggressive Cleanup of Intermediate Files</h3>
<p>
  By default, all intermediate files are kept in the Nextflow work directory so runs can be resumed with
  <code>-resume</code>. Use the <code>--cleanup</code> flag to delete intermediate BAM files and work
  directories during the run and save disk space:
</p>
<pre><code class="language-bash">nextflow run main.nf -profile tscc_slurm,conda --type genome --genome GRCh38 --first_step mapping \
  --sample sample.csv --database_path /path/to/SomaticBunny_database --cleanup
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
      <td>Duplicate-marked BAMs, per-chunk recalibration BAMs, and their work directories. The merged recalibrated BAM is kept</td>
    </tr>
  </tbody>
</table>
<p><strong>Before enabling cleanup:</strong></p>
<ul>
  <li><code>-resume</code> cannot reuse cleaned steps. If a run fails, those steps and everything downstream will be recomputed.</li>
  <li>Cleanup searches the entire work directory by sample ID. Use a separate <code>-work-dir</code> per project to avoid deleting files from other runs that share sample names.</li>
  <li>Deleted intermediate files cannot be recovered. Leave cleanup off for test runs or when you may need to troubleshoot.</li>
</ul>

<h3>Optical Duplicate Distance</h3>
<p>
  <code>--mkdup_optical_pixel_distance</code> sets Picard MarkDuplicates <code>OPTICAL_DUPLICATE_PIXEL_DISTANCE</code>.
  Default <code>100</code> (unpatterned flow cells such as HiSeq 2000/2500); use <code>2500</code> for patterned flow cells
  (HiSeq X, HiSeq 4000, NovaSeq). The value affects only the duplicate metrics, not which reads are flagged as duplicates,
  so variant calls are unchanged.
</p>

<h3>Database Verification</h3>
<p>
  At startup the pipeline checks that every file listed in <code>checksums/database_files.sha256</code> is present in
  <code>--database_path</code>. Change this with <code>--verify_database</code>:
</p>
<table>
  <thead>
    <tr><th>Value</th><th>Behaviour</th></tr>
  </thead>
  <tbody>
    <tr><td><code>exists</code> (default)</td><td>Every manifest file must be present</td></tr>
    <tr><td><code>hash</code></td><td>Also verify the SHA256 of every file (slow; same as <code>bash bin/verify_database.sh /path/to/SomaticBunny_database --hash</code>)</td></tr>
    <tr><td><code>none</code></td><td>Skip the check</td></tr>
  </tbody>
</table>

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
<pre><code class="language-bash">nextflow run main.nf -profile tscc_slurm,conda --type genome --genome RN7 --first_step mapping \
  --sample sample.csv --database_path /path/to/SomaticBunny_database --allow_unvalidated_genome true
</code></pre>
<p>What changes in an opted-in RN7 run:</p>
<table>
  <thead>
    <tr><th>Tool</th><th>Behaviour</th></tr>
  </thead>
  <tbody>
    <tr><td>Mutect2</td><td>Runs without <code>--panel-of-normals</code> (a warning is printed at startup). Expect lower specificity; recurrent artefacts and germline leakage are not filtered by a PON.</td></tr>
    <tr><td>MuSE</td><td>Runs without a dbSNP file (<code>-D</code> omitted).</td></tr>
    <tr><td>Consensus calling (POST) and VAF</td><td>Run with <code>consensus_scenarios_nonhuman.sh</code>, as for mm39: Mutect2, Strelka2 and MuSE; SNVs need 2 of 3 callers, INDELs 2 of 2 (Mutect2 and Strelka2).</td></tr>
    <tr><td>SAGE, Conpair, mosdepth, BQSR, ASCAT, Delly</td><td>Not run. These are available for GRCh38 and GRCh37 only.</td></tr>
  </tbody>
</table>
<blockquote>
<p>
  ⚠️ Results from an unvalidated genome have not been benchmarked. Use them for exploratory work only, and
  state the missing PON in any downstream report. If a rat panel of normals becomes available, pass it with
  <code>--mutect2_pon /path/to/pon.vcf.gz</code>.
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
