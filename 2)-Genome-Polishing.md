## Step 1 - Polish Genome with Long Read Data
**Input** - Raw genome contigs & PacBio CLR data from Bailey II cultivar

### Index reference genome contigs for samtools and pbmm2
Create a [samtools](http://www.htslib.org/doc/samtools.html) and [pbmm2](https://github.com/PacificBiosciences/pbmm2) to create an index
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

Use samtools and pbindex to index the sorted bam file 
```
samtools index OUT.sorted.bam
pbindex OUT.sorted.bam   
```

Use [smrtlink](https://www.pacb.com/wp-content/uploads/SMRT_Link_Installation_v701.pdf) arrow command to polish the genome
```
arrow -j 40 --maskRadius 3 --minCoverage 15 OUT.sorted.bam -r BaileyII.contigs.fasta -o ArrowVariants.gff -o CANU_peanut.contigs.arrow.fasta
```

## Step 2 - Polish Genome with Short read Data
**Input** - PacBio-polished genome contigs & Illumina 150 bp PE data from Bailey II cultivar

### Generate Quick Summary Statistics for Illumina dataset

Use [SeqKit](https://bioinf.shenwei.me/seqkit/usage/) version 0.10.1 for a general summary 
```
module load seqkit/0.10.1
seqkit stats *.fq.gz
```

Use [fastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) version 0.11.9 to assess the quality of the reads
```
module load fastqc/0.11.9 java/1.8.0_121
zcat R1_001.fastq.gz | fastqc stdin:R1_001
zcat R2_001.fastq.gz | fastqc stdin:R2_001
```

Use [fastp](https://github.com/OpenGene/fastp) to clean the data 
```
fastp -i R1_001.fastq -I R2_001.fastq --length_required 55 --detect_adapter_for_pe --cut_tail --cut_tail_window_size 4 --cut_tail_mean_quality 28 --trim_front1 8 --trim_front2 8 --average_qual 25 -o R1_001_OUT.fastq -O R1_002_OUT.fastq 
#Add the --trim_poly_g flag if g-homopolymer is detected in the fastqc report
```

Use [Bowtie 2](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml) to index and align the short read data to the contigs
```
bowtie2-build CANU_peanut.contigs.arrow.fasta canu_BaileyII_Arrowrd1 --threads 40
bowtie2 -p 40 --sensitive -x canu_BaileyII_Arrowrd1 -1 /PATH/R1_001_OUT.fastq.gz -2 /PATH/R2_001_OUT.fastq.gz -S /PATH/canu_BaileyII_Arrowrd1_bowtie2_sensitive.sam
```

Use samtools to reformat the sam file 
```
samtools sort canu_BaileyII_Arrowrd1_bowtie2_sensitive.sam -o canu_BaileyII_Arrowrd1_bowtie2_sensitive_sorted.bam -O bam
samtools index canu_BaileyII_Arrowrd1_bowtie2_sensitive_sorted.bam
```

Use [Pilon](https://github.com/broadinstitute/pilon) for polishing 
```
java -Xmx1250G -jar /software/7/apps/pilon/1.23/pilon-1.23.jar --genome CANU_peanut.contigs.arrow.fasta --frags canu_BaileyII_Arrowrd1_bowtie2_sensitive_sorted.bam --output canu_BaileyII_Arrowrd1_Pilon --changes --vcf --tracks --diploid --fix indels,gaps,local --nostrays
```
```