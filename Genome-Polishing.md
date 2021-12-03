Illumina 150 bp PE data was used to for polishing

### Generate Quick Summary Statistics for Illumina dataset

Use [SeqKit](https://bioinf.shenwei.me/seqkit/usage/) version 0.10.1 for a general summary 

`module load seqkit/0.10.1' \
`seqkit stats *.fq.gz`

Use [fastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) version 0.11.9 to assess the quality of the reads

'module load fastqc/0.11.9 java/1.8.0_121' \
'fastqc *.fq.gz'