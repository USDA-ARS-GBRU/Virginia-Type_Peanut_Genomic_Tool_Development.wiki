## Step 1 - Polish Genome with Long Read Data
Input - Raw genome contigs & PacBio CLR data 

### Index reference genome contigs for samtools and pbmm2
Create a [samtools](http://www.htslib.org/doc/samtools.html) and [pbmm2](https://github.com/PacificBiosciences/pbmm2)to create an index
```
samtools faidx CANU_peanut.contigs.arrow.fasta
pbmm2 index BaileyII.contigs.fasta BaileyII.contigs.fasta.mmi
```

Use pbmm2 to align PacBio data to the genome 
```
pbmm2 align --alignment-threads 40 BaileyII.contigs.fasta IN.bam OUT.aligned.bam
```

Use samtools to sort the bam file 
```
samtools sort -@ 40 OUT.aligned.bam -o OUT.sorted.bam
```

## Step 2 - Polish Genome with Short read Data
Input - PacBio-polished genome contigs & Illumina 150 bp PE data

### Generate Quick Summary Statistics for Illumina dataset

Use [SeqKit](https://bioinf.shenwei.me/seqkit/usage/) version 0.10.1 for a general summary 
```
module load seqkit/0.10.1
seqkit stats *.fq.gz
```

Use [fastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) version 0.11.9 to assess the quality of the reads
```
module load fastqc/0.11.9 java/1.8.0_121
for i in {1..96};
do
    zcat A_$i\_S$i\_R1_001.fastq.gz | fastqc stdin:A_$i\_S$i\_R1_001
    zcat A_$i\_S$i\_R2_001.fastq.gz | fastqc stdin:A_$i\_S$i\_R2_001
done
```