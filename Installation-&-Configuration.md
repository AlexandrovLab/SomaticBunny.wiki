<html><head></head><body><h1>Installation</h1>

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