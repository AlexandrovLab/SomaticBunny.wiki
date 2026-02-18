## Configure Memory & Directories

Before running, adjust these two settings to suit your compute environment.

### Temporary Directory — `main.nf`

Set `params.mkdup_temp_dir` to a writable location for MarkDuplicates temporary files.

```nextflow
// In main.nf
params.mkdup_temp_dir = "/path/to/ideal/mkdup_tmp/folder/"
```

**Default:** `$projectDir/mkdup_tmp`

### Nextflow Work Directory — `nextflow.config`

Set `workDir` to control where Nextflow stores intermediate pipeline files.

```nextflow
// In nextflow.config
workDir = "/path/to/ideal/intermediate/work/folder/"
```

**Default:** `./work`

> **Tip:** On shared HPC clusters, point both directories to a high-throughput scratch filesystem to avoid filling up your home quota.
