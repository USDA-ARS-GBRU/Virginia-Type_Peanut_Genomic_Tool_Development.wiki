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
```__default__:```
    ```jobname:    dentist.{rule}```
    ```partition:  short```
    ```nCPUs:      "{threads}"```
```mask_dust:```
    ```memory:     4096```
    ```time:       "00:30"```
```tandem_alignment_block:```
    ```memory:     327680```
    ```time:       "00:30"```
```tandem_alignment:```
    ```memory:     10240```
    ```time:       "00:30"```
```mask_tandem_block:```
    ```memory:     327680```
    ```time:       "00:30"```
```mask_tandem:```
    ```memory:     327680```
    ```time:       "00:30"```
```self_alignment_block:```
    ```memory:     120768```
    ```time:       "01:00"```
```self_alignment:```
    ```memory:     1002400```
    ```time:       "24:30"```
```self_alignment_by_block:```
    ```memory:     120768```
    ```time:       "00:30"```
```mask_self_block:```
    ```memory:     8192```
    ```time:       "00:30"```
```mask_self:```
    ```memory:     380000```
    ```time:       "24:00"```
```ref_vs_reads_alignment_block:```
    ```memory:     327680```
    ```time:       "02:00"```
```ref_vs_reads_alignment:```
    ```memory:     104000```
    ```time:       "01:00"```
```reads_vs_ref_alignment:```
    ```memory:     102400```
    ```time:       "01:00"```
```ref_vs_reads_alignment_by_ref_block:```
    ```memory:     102400```
    ```time:       "00:30"```
```ref_vs_reads_alignment_by_reads_block:```
    ```memory:     102400```
    ```time:       "00:30"```
```reads_vs_ref_alignment_by_reads_block:```
    ```memory:     102400```
    ```time:       "00:30"```
```ref_vs_reads_chained_alignment_block:```
    ```memory:     327680```
    ```time:       "00:30"```
```ref_vs_reads_chained_alignment:```
    ```memory:     10240```
    ```time:       "00:30"```
```mask_reads_block:```
    ```memory:     8192```
    ```time:       "00:30"```
```mask_reads:```
    ```memory:     102400```
    ```time:       "00:15"```
```propagate_mask_to_reads_block:```
    ```memory:     8192```
    ```time:       "00:30"```
```propagate_mask_back_to_reference_block:```
    ```memory:     8192```
    ```time:       "02:00"```
```collect:```
    ```memory:     120768```
    ```time:       "24:00"```
```process:```
    ```memory:     26384```
    ```time:       "24:00"```
```preliminary_output:```
    ```memory:     26384```
    ```time:       "01:00"```
```preliminary_gap_closed_vs_reads_alignment_block:```
    ```memory:     32768```
    ```time:       "00:30"```
```preliminary_gap_closed_vs_reads_alignment:```
    ```memory:     10240```
    ```time:       "01:00"```
```validate_regions_block:```
    ```memory:     327680```
    ```time:       "00:30"```
```unpurged_output:```
    ```memory:     16384```
    ```time:       "01:00"```
```purged_output:```
    ```memory:     16384```
    ```time:       "01:00"```
```output:```
    ```memory:     16384```
    ```time:       "01:00"```

### Run [Dentist](https://github.com/a-ludi/dentist) for Genome Gap-Filling
```
module load snakemake dentist/1.0.0-beta.3 daligner/2020.01.15
cd ${SLURM_SUBMIT_DIR}
snakemake --configfile snakemake.yml --local-cores 4 --profile snakemake_ragtag
```