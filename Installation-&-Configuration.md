<html><head></head><body><h1>Installation &amp; Configuration</h1>
<h2>1. Clone the Repository</h2>
<pre><code class="language-bash">git clone https://github.com/AlexandrovLab/SMURFS.git
cd SMURFS
</code></pre>
<hr>
<h2>2. Install Nextflow</h2>
<p>Install <a href="https://www.nextflow.io/docs/latest/install.html">Nextflow</a> as a conda environment.</p>
<hr>
<h2>3. Verify Required Files</h2>
<p>Make sure the following files are present in your working directory:</p>

File | Description
-- | --
main.nf | Main Nextflow pipeline script
nextflow.config | Pipeline configuration
conf/base.config | Base resource configuration
sample.csv | Sample input file


<blockquote>
<p>These files can also be found in the shared directory: <code>/tscc/projects/ps-lalexandrov/shared/EVC_nextflow</code></p>
</blockquote>
<hr>
<h2>4. Prepare Your <code>sample.csv</code></h2>
<p>The format of <code>sample.csv</code> depends on your starting point.</p>
<h3>Starting from FASTQ</h3>
<pre><code class="language-csv">patient,sample,status,fastq_1,fastq_2
UCSD101,A,normal,/PATH/TO/ERR5285401_1.fastq.gz,/PATH/TO/ERR5285401_2.fastq.gz
UCSD101,A,tumor,/PATH/TO/ERR5285402_1.fastq.gz,/PATH/TO/ERR5285402_2.fastq.gz
UCSD101,B,tumor,/PATH/TO/ERR5285402_1.fastq.gz,/PATH/TO/ERR5285402_2.fastq.gz
</code></pre>
<h3>Starting from BAMs</h3>
<pre><code class="language-csv">patient,sample,status,bam,bai,sex
UCSD101,A,normal,/PATH/TO/UCSD101_A_normal.bam,/PATH/TO/UCSD101_A_normal.bam.bai,XY
UCSD101,A,tumor,/PATH/TO/UCSD101_A_tumor.bam,/PATH/TO/UCSD101_A_tumor.bam.bai,XY
UCSD101,B,tumor,/PATH/TO/UCSD101_B_tumor.bam,/PATH/TO/UCSD101_B_tumor.bam.bai,XY
</code></pre>
<h3>For ASCAT Analysis (requires <code>sex</code> column)</h3>
<pre><code class="language-csv">patient,sample,status,fastq_1,fastq_2,sex
UCSD101,A,normal,/PATH/TO/ERR5285401_1.fastq.gz,/PATH/TO/ERR5285401_2.fastq.gz,XY
UCSD101,A,tumor,/PATH/TO/ERR5285402_1.fastq.gz,/PATH/TO/ERR5285402_2.fastq.gz,XY
UCSD101,B,tumor,/PATH/TO/ERR5285402_1.fastq.gz,/PATH/TO/ERR5285402_2.fastq.gz,XY
</code></pre>
<hr>
<h2>5. Configure Memory &amp; Directories</h2>
<p>Before running, adjust these two settings to suit your compute environment.</p>
<h3>Temporary Directory — <code>main.nf</code></h3>
<p>Set <code>params.mkdup_temp_dir</code> to a writable location for MarkDuplicates temporary files.</p>
<pre><code class="language-nextflow">// In main.nf
params.mkdup_temp_dir = "/path/to/ideal/mkdup_tmp/folder/"
</code></pre>
<p><strong>Default:</strong> <code>$projectDir/mkdup_tmp</code></p>
<h3>Nextflow Work Directory — <code>nextflow.config</code></h3>
<p>Set <code>workDir</code> to control where Nextflow stores intermediate pipeline files.</p>
<pre><code class="language-nextflow">// In nextflow.config
workDir = "/path/to/ideal/intermediate/work/folder/"
</code></pre>
<p><strong>Default:</strong> <code>./work</code></p>
<blockquote>
<p><strong>Tip:</strong> On shared HPC clusters, point both directories to a high-throughput scratch filesystem to avoid filling up your home quota.</p>
</blockquote>
<hr>
<h2>Next Steps</h2>
<ul>
<li><a href="https://claude.ai/chat/Usage">Run the pipeline →</a></li>
</ul></body></html># Installation & Configuration

## 1. Clone the Repository

```bash
git clone https://github.com/AlexandrovLab/SMURFS.git
cd SMURFS
```

---

## 2. Install [Nextflow](https://www.nextflow.io/docs/latest/install.html)

Install [Nextflow](https://www.nextflow.io/docs/latest/install.html) as a conda environment.

---

## 3. Verify Required Files

Make sure the following files are present in your working directory:

| File | Description |
|------|-------------|
| `main.nf` | Main Nextflow pipeline script |
| `nextflow.config` | Pipeline configuration |
| `conf/base.config` | Base resource configuration |
| `sample.csv` | Sample input file |

> These files can also be found in the shared directory: `/tscc/projects/ps-lalexandrov/shared/EVC_nextflow`

---

## 4. Prepare Your `sample.csv`

The format of `sample.csv` depends on your starting point.

### Starting from FASTQ

```csv
patient,sample,status,fastq_1,fastq_2
UCSD101,A,normal,/PATH/TO/ERR5285401_1.fastq.gz,/PATH/TO/ERR5285401_2.fastq.gz
UCSD101,A,tumor,/PATH/TO/ERR5285402_1.fastq.gz,/PATH/TO/ERR5285402_2.fastq.gz
UCSD101,B,tumor,/PATH/TO/ERR5285402_1.fastq.gz,/PATH/TO/ERR5285402_2.fastq.gz
```

### Starting from BAMs

```csv
patient,sample,status,bam,bai,sex
UCSD101,A,normal,/PATH/TO/UCSD101_A_normal.bam,/PATH/TO/UCSD101_A_normal.bam.bai,XY
UCSD101,A,tumor,/PATH/TO/UCSD101_A_tumor.bam,/PATH/TO/UCSD101_A_tumor.bam.bai,XY
UCSD101,B,tumor,/PATH/TO/UCSD101_B_tumor.bam,/PATH/TO/UCSD101_B_tumor.bam.bai,XY
```

### For ASCAT Analysis (requires `sex` column)

```csv
patient,sample,status,fastq_1,fastq_2,sex
UCSD101,A,normal,/PATH/TO/ERR5285401_1.fastq.gz,/PATH/TO/ERR5285401_2.fastq.gz,XY
UCSD101,A,tumor,/PATH/TO/ERR5285402_1.fastq.gz,/PATH/TO/ERR5285402_2.fastq.gz,XY
UCSD101,B,tumor,/PATH/TO/ERR5285402_1.fastq.gz,/PATH/TO/ERR5285402_2.fastq.gz,XY
```

---

## 5. Configure Memory & Directories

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

---

## Next Steps

- [[Run the pipeline →](https://claude.ai/chat/Usage)](Usage)