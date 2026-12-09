<h2>🚀 Quick Start Guide</h2>

### Preparing your sample.csv

The format of `sample.csv` depends on your starting point.

<details>
  <summary>📄 Starting from FASTQ</summary>

  ```csv
  patient,sample,status,fastq_1,fastq_2
  UCSD101,A,normal,/PATH/TO/ERR5285401_1.fastq.gz,/PATH/TO/ERR5285401_2.fastq.gz
  UCSD101,A,tumor,/PATH/TO/ERR5285402_1.fastq.gz,/PATH/TO/ERR5285402_2.fastq.gz
  UCSD101,B,tumor,/PATH/TO/ERR5285403_1.fastq.gz,/PATH/TO/ERR5285403_2.fastq.gz
  ```
</details>

<details>
  <summary>📄 Starting from BAMs</summary>

  ```csv
  patient,sample,status,bam,bai
  UCSD101,A,normal,/PATH/TO/UCSD101_A_normal.bam,/PATH/TO/UCSD101_A_normal.bam.bai
  UCSD101,A,tumor,/PATH/TO/UCSD101_A_tumor.bam,/PATH/TO/UCSD101_A_tumor.bam.bai
  UCSD101,B,tumor,/PATH/TO/UCSD101_B_tumor.bam,/PATH/TO/UCSD101_B_tumor.bam.bai
  ```
</details>

<details>
  <summary>📄 For ASCAT Analysis (requires sex column)</summary>

  ```csv
  patient,sample,status,bam,bai,sex
  UCSD101,A,normal,/PATH/TO/UCSD101_A_normal.bam,/PATH/TO/UCSD101_A_normal.bam.bai,XY
  UCSD101,A,tumor,/PATH/TO/UCSD101_A_tumor.bam,/PATH/TO/UCSD101_A_tumor.bam.bai,XY
  UCSD101,B,tumor,/PATH/TO/UCSD101_B_tumor.bam,/PATH/TO/UCSD101_B_tumor.bam.bai,XY
  ```
</details>

The sample sheet is checked at startup, before any job is submitted:

* `status` is `tumor` or `normal`. Each patient needs **exactly one** `normal` row and one or more `tumor` rows.
* `patient` and `sample` may contain only letters, digits, `.`, `_` and `-`, and must start with a letter or digit.
* **One FASTQ pair (or one BAM) per sample.** A sample listed twice is refused. Concatenate the lanes of a multi-lane library into one `fastq_1`/`fastq_2` pair first (`cat` the lane files in the same order for R1 and R2).

---

<h3>Step 1 – Request a Compute Node</h3>
<p>Request an interactive node with sufficient resources for the pipeline (TSCC example; on another cluster, use your own partition and account):</p>
<pre><code class="language-bash">srun -N 1 -n 1 -c 16 --mem 250G -t 80:00:00 -p platinum -q hcp-ddp302 -A ddp302 --pty bash
</code></pre>

<h3>Step 2 – Activate Nextflow Environment</h3>
<pre><code class="language-bash">conda activate env_nf
</code></pre>

<h3>Step 3 – Set Temporary Directories</h3>
<p>Set the system and Nextflow temporary directories, and configure JVM memory:</p>
<pre><code class="language-bash">export TMPDIR=/path/to/a/folder/
export NXF_OPTS="-Djava.io.tmpdir=${TMPDIR} -Xms4g -Xmx16g"
</code></pre>

<h3>Step 4 – Run the Pipeline</h3>
<p>Choose where jobs run with <code>-profile</code> (see <strong>Choosing Where Jobs Run</strong> below). This example runs on TSCC:</p>
<pre><code class="language-bash">nextflow run main.nf \
  -profile tscc_slurm,conda \
  --type [genome|exome] \
  --genome [GRCh38|GRCh37|mm39|RN7] \
  --first_step [mapping|markdup|recalibration|variant_calling] \
  --sample sample.csv \
  --tool [ascat,manta,...] \
  --database_path /path/to/SomaticBunny_database
</code></pre>

When starting from `mapping`, the packaged reference of the selected `--genome` is used and no reference files need to be given.

When starting from BAM files (`markdup`, `recalibration` or `variant_calling`), you must also give the five reference files (see [Advanced Usage](Advanced-Usage)). If you don't have your own, point them to the SomaticBunny reference files:

### GRCh38
<pre><code class="language-bash">--ref /path/to/SomaticBunny_database/GRCh38_ref/GRCh38.d1.vd1.fa 
--ref_fai /path/to/SomaticBunny_database/GRCh38_ref/GRCh38.d1.vd1.fa.fai 
--ref_dict /path/to/SomaticBunny_database/GRCh38_ref/GRCh38.d1.vd1.dict 
--bed /path/to/SomaticBunny_database/GRCh38_ref/hg38_chr.bed.gz 
--bed_tbi /path/to/SomaticBunny_database/GRCh38_ref/hg38_chr.bed.gz.tbi
</code></pre>

Results are written to `RESULTS/` and the log to `pipeline.log`, both in the directory you launch from (see [Configuration](Configuration) and [Output](Output)).

<hr>

<h2>🖥️ Choosing Where Jobs Run</h2>
<p>
  Use <code>-profile</code> to choose the scheduler, combined with <code>conda</code> for the software.
  Profiles are separated by a comma, with no space.
</p>

<table>
  <thead>
    <tr><th>Profile</th><th>Runs on</th></tr>
  </thead>
  <tbody>
    <tr><td><code>tscc_slurm,conda</code></td><td>UCSD TSCC: each job is submitted to SLURM with the lab's partition, QoS and account</td></tr>
    <tr><td><code>slurm,conda</code></td><td>Any SLURM cluster: each job is submitted to SLURM with the cluster's defaults, or with your own options (see below)</td></tr>
    <tr><td><code>conda</code></td><td>The current machine only (no scheduler)</td></tr>
  </tbody>
</table>

<blockquote>
  ⚠️ Without <code>tscc_slurm</code> or <code>slurm</code>, all jobs run on the machine where Nextflow is started,
  which is not practical for WGS data.
</blockquote>

<h3>Running on Other SLURM Clusters</h3>
<p>
  If your cluster needs a partition, account or QoS, put them in a small config file of your own and pass it with <code>-c</code>.
  You don't need to edit SomaticBunny's <code>nextflow.config</code>, so your settings are kept when you update the pipeline.
</p>

<p>1. Create <code>my_cluster.config</code> (any name works):</p>
<pre><code class="language-groovy">// my_cluster.config
process.clusterOptions = '-p &lt;partition&gt; -A &lt;account&gt;'
</code></pre>

<p>2. Run with the <code>slurm</code> profile and your config:</p>
<pre><code class="language-bash">nextflow run main.nf \
  -profile slurm,conda \
  -c my_cluster.config \
  --type genome \
  ......
</code></pre>

<p>
  <code>process.clusterOptions</code> is passed to every job as extra <code>sbatch</code> options, so anything <code>sbatch</code> accepts works,
  e.g. <code>--partition=compute --account=mylab --qos=normal</code>.
</p>

<p>
  If your nodes are smaller than the default requests (up to 16 CPUs and 64 GB, for bwa-mem2 and MuSE; memory and time grow on each retry: 2x on the first, 3x on the second), cap what any job can request:
</p>
<pre><code class="language-bash">nextflow run main.nf -profile slurm,conda -c my_cluster.config --max_cpus 32 --max_memory 192.GB --max_time 72.h ...
</code></pre>

<h3>Software</h3>
<p>
  SomaticBunny installs its tools with Conda (<code>-profile conda</code>, or <code>-profile mamba</code> for faster environment creation).
  Container engines such as Docker and Singularity are not supported.
</p>

<hr>


<h2>ℹ️ Parameters</h2>
<h3>🔴 Database (required)</h3>
<p>Use the <code>--database_path</code> parameter to point at your <code>SomaticBunny_database</code> directory. The pipeline stops at startup without it.</p>

<hr>

<h3>🔴 Type (required)</h3>
<p>Use the <code>--type</code> parameter to specify which type of sequencing files to run: <code>exome</code> or <code>genome</code>.</p>

<blockquote>
  ⚠️ With <code>--type exome</code>, also pass your capture kit's target BED as <code>--callable_bed</code>.
  The SNV/INDEL callers are never restricted to the exome targets, so without it off-target calls stay in the consensus
  (a warning is printed at startup). See <a href="Advanced-Usage">Advanced Usage</a>.
</blockquote>

<hr>

<h3>🔴 Reference Genomes (required)</h3>
<p>Use the <code>--genome</code> parameter to select a built-in reference genome. Note that tool availability varies by genome — comprehensive support is provided for human references.</p>

<table>
  <thead>
    <tr><th>Genome</th><th>Species</th><th>Status</th></tr>
  </thead>
  <tbody>
    <tr><td><code>GRCh38</code></td><td>Human (hg38)</td><td>Supported</td></tr>
    <tr><td><code>GRCh37</code></td><td>Human (hg19)</td><td>Supported</td></tr>
    <tr><td><code>mm39</code></td><td>Mouse</td><td>Supported</td></tr>
    <tr><td><code>RN7</code></td><td>Rat</td><td>Experimental: refused unless <code>--allow_unvalidated_genome true</code> is given (see <a href="Advanced-Usage">Advanced Usage</a>)</td></tr>
  </tbody>
</table>

<h3> Tools Support by Reference Genome</h3>
<p>Not all tools are available for every reference genome. The table below shows which tools are supported for each genome.</p>

<table>
  <thead>
    <tr>
      <th>Tool</th>
      <th>Category</th>
      <th>GRCh38</th>
      <th>GRCh37</th>
      <th>mm39</th>
      <th>RN7</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>fastqc</code></td>
      <td>QC</td>
      <td>✅</td><td>✅</td><td>✅</td><td>✅</td>
    </tr>
    <tr>
      <td><code>bwa_mem</code></td>
      <td>Alignment</td>
      <td>✅</td><td>✅</td><td>✅</td><td>✅</td>
    </tr>
    <tr>
      <td><code>mkdup</code></td>
      <td>Pre-processing</td>
      <td>✅</td><td>✅</td><td>✅</td><td>✅</td>
    </tr>
    <tr>
      <td><code>recalibrate</code></td>
      <td>Pre-processing</td>
      <td>✅</td><td>✅</td><td>⚪</td><td>⚪</td>
    </tr>
    <tr>
      <td><code>mutect2</code></td>
      <td>SNV/INDEL</td>
      <td>✅</td><td>✅</td><td>✅</td><td>✅ (no panel of normals)</td>
    </tr>
    <tr>
      <td><code>strelka</code></td>
      <td>SNV/INDEL</td>
      <td>✅</td><td>✅</td><td>✅</td><td>✅</td>
    </tr>
    <tr>
      <td><code>sage</code></td>
      <td>SNV/INDEL</td>
      <td>✅</td><td>✅</td><td>⚪</td><td>⚪</td>
    </tr>
    <tr>
      <td><code>muse</code></td>
      <td>SNV/INDEL</td>
      <td>✅</td><td>✅</td><td>✅</td><td>✅</td>
    </tr>
    <tr>
      <td>consensus + VAF</td>
      <td>SNV/INDEL</td>
      <td>✅ 4 callers</td><td>✅ 4 callers</td><td>✅ 3 callers</td><td>✅ 3 callers</td>
    </tr>
    <tr>
      <td><code>manta</code></td>
      <td>SV</td>
      <td>✅</td><td>✅</td><td>✅</td><td>✅</td>
    </tr>
    <tr>
      <td><code>delly</code></td>
      <td>SV</td>
      <td>✅</td><td>✅</td><td>⚪</td><td>⚪</td>
    </tr>
    <tr>
      <td><code>ascat</code></td>
      <td>CNV</td>
      <td>✅</td><td>✅</td><td>⚪</td><td>⚪</td>
    </tr>
    <tr>
      <td><code>cnvkit</code></td>
      <td>CNV</td>
      <td>✅</td><td>✅</td><td>✅</td><td>✅</td>
    </tr>
    <tr>
      <td><code>mosdepth</code></td>
      <td>QC</td>
      <td>✅</td><td>✅</td><td>⚪</td><td>⚪</td>
    </tr>
    <tr>
      <td><code>conpair</code></td>
      <td>QC</td>
      <td>✅</td><td>✅</td><td>⚪</td><td>⚪</td>
    </tr>
  </tbody>
</table>

<p>✅ Supported &nbsp;&nbsp; ⚪ Not available for this genome</p>

<p>
  The consensus needs 2 of 4 callers for SNVs and 2 of 3 for INDELs on human genomes (MuSE is SNV-only);
  on mm39 and RN7, without SAGE, 2 of 3 for SNVs and 2 of 2 for INDELs. See <a href="Output">Output</a>.
</p>

<hr>


<h3>🔴 Pipeline Steps (required)</h3>
<p>
  The SomaticBunny workflow is divided into four sequential steps. Use the <code>--first_step</code> parameter
  to start from any point in the pipeline — useful when you already have intermediate files (e.g., BAMs)
  from a previous run or external source.
</p>

<table>
  <thead>
    <tr><th><code>--first_step</code></th><th>Description</th><th>Required Input</th></tr>
  </thead>
  <tbody>
    <tr><td><code>mapping</code></td><td>Align FASTQ files to the reference genome using BWA-MEM2</td><td><code>fastq_1</code>, <code>fastq_2</code></td></tr>
    <tr><td><code>markdup</code></td><td>Mark duplicate reads in aligned BAM files using Picard MarkDuplicates</td><td>Raw BAM + BAI</td></tr>
    <tr><td><code>recalibration</code></td><td>Perform base quality score recalibration (BQSR). <strong>GRCh38 and GRCh37 only</strong></td><td>Mark-duplicated BAM + BAI</td></tr>
    <tr><td><code>variant_calling</code></td><td>Run somatic variant calling tools</td><td>Recalibrated BAM + BAI (mm39 / RN7: mark-duplicated BAM + BAI)</td></tr>
  </tbody>
</table>

<blockquote>
  ⚠️ If starting from any type of BAM file, you must provide your own reference genome files.
  See <a href="Advanced-Usage">Advanced Usage</a>.
</blockquote>

<blockquote>
  ℹ️ mm39 and RN7 run no BQSR, so <code>--first_step recalibration</code> is refused for them.
  Start from <code>markdup</code> (raw BAMs) or <code>variant_calling</code> (mark-duplicated BAMs).
</blockquote>

<hr>

<h3>⚪ Available Tools (optional)</h3>
<p>
  Use the <code>--tool</code> parameter to enable optional variant callers. Multiple tools can be specified as a comma-separated list.
  The SNV/INDEL callers (<code>mutect2</code>, <code>strelka</code>, <code>muse</code>, and <code>sage</code> on human genomes) are always run by default.
</p>

<h3>Default Tools (always run)</h3>
<table>
  <thead>
    <tr><th>Category</th><th>Tool</th></tr>
  </thead>
  <tbody>
    <tr><td>SNV/INDEL Callers</td><td><code>mutect2</code></td></tr>
    <tr><td></td><td><code>strelka</code></td></tr>
    <tr><td></td><td><code>sage</code> (GRCh38 / GRCh37 only)</td></tr>
    <tr><td></td><td><code>muse</code></td></tr>
  </tbody>
</table>

<h3>Optional Tools (enabled via <code>--tool</code>)</h3>
<table>
  <thead>
    <tr><th>Category</th><th>Tool</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr><td>SV Callers</td><td><code>manta</code></td><td>Structural variant and indel caller</td></tr>
    <tr><td></td><td><code>delly</code></td><td>Integrated structural variant detection <strong>(<code>--type genome</code> only; refused for exome data)</strong></td></tr>
    <tr><td>CNV Callers</td><td><code>ascat</code></td><td>Allele-specific copy number analysis <strong>(requires <code>sex</code> column in <code>sample.csv</code>)</strong></td></tr>
    <tr><td></td><td><code>cnvkit</code></td><td>Copy number variation detection from targeted DNA sequencing</td></tr>
  </tbody>
</table>

<p>
  <code>--tool</code> accepts only these four names. An unknown name, or a tool not supported by the selected genome,
  stops the run at startup before any job is submitted.
</p>

<p>Example — running multiple optional tools:</p>
<pre><code class="language-bash"># Run Manta for SVs and ASCAT for CNVs
nextflow run main.nf -profile tscc_slurm,conda ...... --tool manta,ascat
</code></pre>
