Before running, adjust these settings to suit your compute environment. None of them requires editing the pipeline code: everything is set on the command line or in a small config file of your own.

***

<h2> 📋 Where the Pipeline Writes </h2>

Everything the pipeline writes goes under the directory you launch it from, never under the pipeline code.

| What | Default | Change with |
|------|---------|-------------|
| Results | `<launch dir>/RESULTS` | `--outdir /path/to/results` |
| Run log | `<launch dir>/pipeline.log` | `--log_file /path/to/pipeline.log` |
| Nextflow work directory | `<launch dir>/work` | `-work-dir /path` (one dash, Nextflow option) |
| MarkDuplicates temporary files | the task's scratch directory on the compute node | `--mkdup_temp_dir /path` |

***

<h3> 📋 Nextflow Work Directory </h3>

The work directory holds the intermediate files and takes the most space during a run. Set it at launch:

```bash
nextflow run main.nf -work-dir /path/to/ideal/intermediate/work/folder/ ...
```

**Default:** `./work` (in the launch directory)

> **Tip:** On shared HPC clusters, point the work directory to a high-throughput scratch filesystem to avoid filling up your home quota.

***

<h3> 📋 MarkDuplicates Temporary Directory </h3>

By default the MarkDuplicates spill files are written to the task's scratch directory on the compute node (every step runs with Nextflow `scratch true`; on TSCC this is `/scratch/$USER/job_$SLURM_JOB_ID`). You only need to set this when the local disk of your nodes is too small (for a 90x genome the spill files take several hundred GB):

```bash
nextflow run main.nf --mkdup_temp_dir /path/to/ideal/mkdup_tmp/folder/ ...
```

**Default:** not set (task scratch directory)

***
<h3> ⚙️ Executor Configuration </h3>

Where jobs run is chosen with `-profile`, combined with `conda` for the software. You do not need to edit `nextflow.config` or `conf/base.config`.

| Profile | Runs on |
|---------|---------|
| `tscc_slurm,conda` | UCSD TSCC: each job is submitted to SLURM with the lab's partition, QoS and account |
| `slurm,conda` | Any SLURM cluster: each job is submitted to SLURM with the cluster's defaults, or with your own options |
| `conda` | The current machine only (no scheduler; not practical for WGS data) |

`-profile mamba` can replace `conda` for faster environment creation. Container engines (Docker, Singularity) are not supported.

<h3>Your own partition, account or QoS</h3>

Put them in a small config file of your own and pass it with `-c`:

```groovy
// my_cluster.config
process.clusterOptions = '-p <partition> -A <account>'
```

```bash
nextflow run main.nf -profile slurm,conda -c my_cluster.config ...
```

<h3>Other schedulers</h3>

Only SLURM profiles are shipped. For another scheduler (SGE, PBS, LSF, ...), set the executor in your own config file and run with `-profile conda -c my_cluster.config`:

```groovy
// my_cluster.config
process.executor = 'sge'
process.clusterOptions = '<your scheduler options>'
```

<blockquote>
  ℹ️ For a full list of supported executors, see the
  <a href="https://www.nextflow.io/docs/latest/executor.html">Nextflow Executor documentation</a>.
</blockquote>

***
<h3> ⚙️ Resource Limits </h3>

Resource requests per step are in `conf/base.config` (largest: 16 CPUs and 64 GB, for bwa-mem2 and MuSE). A job killed for memory or time is retried with a larger request: 2x the base memory and time on the first retry, 3x on the second, and so on. If your nodes are smaller, cap what any job can request:

```bash
nextflow run main.nf ... --max_cpus 32 --max_memory 192.GB --max_time 72.h
```

**Defaults:** `--max_cpus 64`, `--max_memory 1.TB`, `--max_time 240.h`
