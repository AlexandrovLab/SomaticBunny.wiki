Before running, adjust these settings to suit your compute environment.

***


<h2> 📋 Temporary Directory — `main.nf` </h2>

Set `params.mkdup_temp_dir` to a writable location for MarkDuplicates temporary files.

```nextflow
// In main.nf
params.mkdup_temp_dir = "/path/to/ideal/mkdup_tmp/folder/"
```

**Default:** `$projectDir/mkdup_tmp`

***

<h3> 📋 Nextflow Work Directory — `nextflow.config` </h3>

Set `workDir` to control where Nextflow stores intermediate pipeline files.

```nextflow
// In nextflow.config
workDir = "/path/to/ideal/intermediate/work/folder/"
```

**Default:** `./work`

> **Tip:** On shared HPC clusters, point both directories to a high-throughput scratch filesystem to avoid filling up your home quota.

***
<h3> ⚙️ Executor Configuration </h3>
<p>
  SomaticBunny uses <strong>SLURM</strong> as its default executor. If you are running on a different HPC scheduler
  or cluster, you will need to update the executor settings in two places.
</p>

<h3>1. <code>nextflow.config</code></h3>
<p>Specify your executor and job submission settings:</p>
<pre><code class="language-groovy">// Executor-specific settings
executor {
    name = 'slurm'                    // e.g. 'sge', 'pbs', 'lsf', 'local'
    submitRateLimit = '2sec'          // limit the rate at which jobs are submitted
}
</code></pre>

If you are running under a local interactive node without submitting jobs (which we do not recommend), comment these out 


<h3>2. <code>conf/base.config</code></h3>
<p>Set the executor and your cluster-specific queue and account options:</p>
<pre><code class="language-groovy">process.executor = 'slurm'
clusterOptions = '-p platinum -q hcp-ddp302 -A ddp302'
</code></pre>

If you are running under a local interactive node without submitting jobs (which we do not recommend), comment these out and do `executor = 'local'` instead

<blockquote>
  ℹ️ For a full list of supported executors (SGE, PBS, LSF, etc.), see the
  <a href="https://www.nextflow.io/docs/latest/executor.html">Nextflow Executor documentation</a>.
</blockquote>