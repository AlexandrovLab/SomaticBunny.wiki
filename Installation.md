## 🚀 Clone the Repository

```bash
git clone https://github.com/AlexandrovLab/SomaticBunny.git
cd SomaticBunny
```

---

## 🔧 Install [Nextflow](https://www.nextflow.io/docs/latest/install.html)

Install [Nextflow](https://www.nextflow.io/docs/latest/install.html) as a conda environment.

> SomaticBunny requires **Nextflow 25.10.0 or later**. An older version stops at startup.

```bash
conda create -n env_nf -c conda-forge -c bioconda "nextflow>=25.10" openjdk=17
```

---

## 🌟 Download the SomaticBunny_database
Download the `SomaticBunny_database` and place it on your cluster. You will pass its location to every run with `--database_path` (required).

After installing or updating the database, verify its content once:

```bash
bash bin/verify_database.sh /path/to/SomaticBunny_database --hash
```

At every startup the pipeline also checks that each file listed in `checksums/database_files.sha256` is present (see `--verify_database` in [Advanced Usage](Advanced-Usage)).

## 📋 Verify Required Files

Make sure the following files and folders are present in your working directory:
> You only need to provide your own `sample.csv`. Other files and folders should already be pulled when cloning SomaticBunny.

| File | Description |
|------|-------------|
| `main.nf` | Main Nextflow pipeline script |
| `nextflow.config` | Pipeline configuration |
| `conf/base.config` | Base resource configuration |
| `consensus_scenarios.sh`, `consensus_scenarios_nonhuman.sh` | Consensus calling scripts |
| `VAF.py` | VAF annotation script |
| `sample.csv` | Your sample input file |

| Folder | Description |
|------|-------------|
| `conf` | Configuration folder |
| `Modules` | All process module scripts |
| `yml` | Conda environment definitions of every tool |
| `lib`, `bin` | Startup checks and helper scripts |
| `checksums` | Database manifest and component list |
