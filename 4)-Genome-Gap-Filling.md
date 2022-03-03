### Input Data
- Scaffolded Bailey II genome sequence
- Bailey II PacBio CLR data
- config.yaml (see block below)
```
jobs:                50
max-jobs-per-second: 10
cluster-config:      "/lustre/project/gbru/gbru_peanut2/RawData/R5_dentist/snakemake_ragtag/cluster.yml"
cluster:             "sbatch -N 1 -n {cluster.nCPUs} -p {cluster.partition} --mem={cluster.memory}"
```
- cluster.yml

### Run [Dentist](https://github.com/a-ludi/dentist) for Genome Gap-Filling
```
module load snakemake dentist/1.0.0-beta.3 daligner/2020.01.15
cd ${SLURM_SUBMIT_DIR}
snakemake --configfile snakemake.yml --local-cores 4 --profile snakemake_ragtag
```