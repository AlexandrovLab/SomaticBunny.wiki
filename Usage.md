<html><head></head><body><h1>Usage</h1>
<h2>Basic Usage</h2>
<h3>Step 1 – Request a Compute Node</h3>
<pre><code class="language-bash">srun -N 1 -n 1 -c 16 --mem 250G -t 80:00:00 -p platinum -q hcp-ddp302 -A ddp302 --pty bash
</code></pre>
<h3>Step 2 – Activate Nextflow Environment</h3>
<pre><code class="language-bash">conda activate env_nf
</code></pre>
<h3>Step 3 – Set Temporary Directories</h3>
<pre><code class="language-bash">export TMPDIR=/path/to/restricted/folder/
export NXF_OPTS="-Djava.io.tmpdir=${TMPDIR} -Xms4g -Xmx16g"
</code></pre>
<h3>Step 4 – Run the Pipeline</h3>
<pre><code class="language-bash">nextflow run main.nf \
  --type [genome|exome] \
  --genome [GRCh38|GRCh37|mm39|RN7] \
  --first_step [mapping|markdup|recalibration|variant_calling] \
  --tool [ascat,manta,...]
</code></pre>
<hr>
<h2>Pipeline Steps (<code>--first_step</code>)</h2>

Value | Description | Required Input
-- | -- | --
mapping | Align FASTQ files to the reference genome | fastq_1, fastq_2
markdup | Mark duplicate reads from aligned BAMs | Raw BAM + BAI
recalibration | Base quality score recalibration (BQSR) | Mark-duplicated BAM + BAI
variant_calling | Run variant calling tools | Recalibrated BAM + BAI


<h3>Resuming Failed Runs</h3>
<p>If a run is interrupted, resume from the last successful process with <code>-resume</code>:</p>
<pre><code class="language-bash">nextflow run main.nf \
  --type genome \
  --genome GRCh38 \
  --first_step mapping \
  --tool ascat,manta \
  -resume
</code></pre>
<h3>Email Notifications</h3>
<p>Receive a completion email with the <code>-N</code> flag:</p>
<pre><code class="language-bash">nextflow run main.nf \
  --type genome \
  --genome GRCh38 \
  --first_step mapping \
  --tool ascat,manta \
  -N your_email@example.com
</code></pre></body></html>