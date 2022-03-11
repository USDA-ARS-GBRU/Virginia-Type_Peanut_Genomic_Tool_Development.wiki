**Purpose:**

It can be observed that tetraploid peanut reference genomes, like Bailey II and Tifrunner, have computationally duplicated regions (specifically on distal parts of select chromosome arms). Using next generation read sequencing and standard short variant calling pipelines will result in no markers being called in the computationally duplicated parts of the reference genome. The following variant calling script is a very lienent, with the intention of capturing markers in the the duplicated regions of the Bailey II genome. 

**Input Data:**

Cleaned, short read DNA Illumina data for a population of 66 individuals, Bailey II reference genome, and genomic coordinates of the computationally duplicated part of the reference genome

## Step 1 - Align Short Read Data to Bailey II

**Align Illumina data to Bailey II with [Bowtie 2](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml):**

```
#SBATCH --array=1-66

module load bowtie2/2.3.4
module list

#Shell Prep##########################################################################################################
#Do the following in the shell before running the script

#make 'jobs' file that can be used to iterate through data
#bowtie2-build -f --threads 10 BaileyII_genome.fasta BaileyII_genome

#Set Up Array########################################################################################################
#set variable for path to data
DPATH=/PATH/1_processed_fastas
LINE=$(sed -n "$SLURM_ARRAY_TASK_ID"p $DPATH/jobs)
echo $LINE

#LANE 1##############################################################################################################

###Set up read groups
header=$(zcat $DPATH/$LINE\_S$LINE\_L001_R1_001_p.fastq.gz | head -n 1)
ID=$(echo $header | cut -f 3-4 -d":" | sed 's/:/./g')
SM=$LINE
LB=$(echo $header | cut -f 2 -d":")
echo Read Group "@RG\tID:$ID\tSM:$SM\tPL:ILLUMINA\tLB:$LB"

###Run Mapper
bowtie2 --phred33 --end-to-end --very-sensitive --rg-id $ID --rg SM:$SM --rg PL:ILLUMINA --rg LB:$LB \
-p 4 -x $DPATH/BaileyII_genome -1 $DPATH/$LINE\_S$LINE\_L001_R1_001_p.fastq.gz -2 $DPATH/$LINE\_S$LINE\_L001_R2_001_p.fastq.gz \
-S $LINE\_S$LINE\_L001_p.sam

#LANE 2##############################################################################################################

###Set up read groups
header=$(zcat $DPATH/$LINE\_S$LINE\_L002_R1_001_p.fastq.gz | head -n 1)
ID=$(echo $header | cut -f 3-4 -d":" | sed 's/:/./g')
SM=$LINE
LB=$(echo $header | cut -f 2 -d":")
echo Read Group "@RG\tID:$ID\tSM:$SM\tPL:ILLUMINA\tLB:$LB"

###Run Mapper
bowtie2 --phred33 --end-to-end --very-sensitive --rg-id $ID --rg SM:$SM --rg PL:ILLUMINA --rg LB:$LB \
-p 4 -x $DPATH/BaileyII_genome -1 $DPATH/$LINE\_S$LINE\_L002_R1_001_p.fastq.gz -2 $DPATH/$LINE\_S$LINE\_L002_R2_001_p.fastq.gz \
-S $LINE\_S$LINE\_L002_p.sam
```

## Step 2 - Lenient Alignment Filtering and Mark Duplicates

**Use [samtools](http://www.htslib.org/doc/samtools.html) for filtering alignments and marking duplicates (_no minimum mapping quality threshold_):**

```
#SBATCH --array=1-66

#export path to samtools 1.12 utils
export PATH=/PATH/samtools-1.12/:$PATH

i=$(sed -n "$SLURM_ARRAY_TASK_ID"p jobs)
echo $i

###Process Lane One
samtools view -h -o $i\_S$i\_L001_p_PE.sam -f 2 -F 12 -@ 8 $i\_S$i\_L001_p.sam
samtools sort -n -O bam -@ 8 $i\_S$i\_L001_p_PE.sam \
| samtools fixmate -m - - \
| samtools sort -O bam -@ 8 \
| samtools markdup -s -S -d 2500 -m s -@ 8 - $i\_S$i\_L001_p_PE_mdup.bam

rm $i\_S$i\_L001_p_PE.sam #remove intermediate files

###Process Lane Two
samtools view -h -o $i\_S$i\_L002_p_PE.sam -f 2 -F 12 -@ 8 $i\_S$i\_L002_p.sam
samtools sort -n -O bam -@ 8 $i\_S$i\_L002_p_PE.sam \
| samtools fixmate -m - - \
| samtools sort -O bam -@ 8 \
| samtools markdup -s -S -d 2500 -m s -@ 8 - $i\_S$i\_L002_p_PE_mdup.bam

rm $i\_S$i\_L002_p_PE.sam
```
## Step 3 - Validate Alignment Files

**Validate the alignment files with [picard](https://broadinstitute.github.io/picard/):**

```
#SBATCH --array=1-66

module load picard/2.22.3
module list

###Set up array
#make a file of names for the reads 2 be mapped named jobs with full paths
i=$(sed -n "$SLURM_ARRAY_TASK_ID"p jobs)
echo $i

###Process Lane One
java -jar /PATH/picard.jar ValidateSamFile I=$i\_S$i\_L001_p_PE_mdup.bam MODE=SUMMARY

###Process Lane Two
java -jar /PATH/picard.jar ValidateSamFile I=$i\_S$i\_L002_p_PE_mdup.bam MODE=SUMMARY
```

## Step 4 - Correct Read Group and Do Variant Calling

**Use [bamaddrg](https://github.com/ekg/bamaddrg) to add read groups that [_freebayes_](https://github.com/freebayes/freebayes) will recognize, and use freebayes to call variants on the computationally duplicated parts of the reference genome:**

**region.txt file used:**

```
arahy.BaileyII.gnm1.chr02:102624496-104866288
arahy.BaileyII.gnm1.chr12:118633482-120875274
arahy.BaileyII.gnm1.chr05:0-6377890
arahy.BaileyII.gnm1.chr15:0-6377890
arahy.BaileyII.gnm1.chr06:117209951-119095274
arahy.BaileyII.gnm1.chr16:148700593-150585916
```


**script:**

```
#SBATCH --array=1-6 # a job for each genomic region

i=$(sed -n "$SLURM_ARRAY_TASK_ID"p region.txt)
echo $i

ml freebayes bamtools
module list

bamaddrg -b 10_S10_L001_p_PE_mdup.bam -s 10 -r 10.1 -b 10_S10_L002_p_PE_mdup.bam -s 10 -r 10.2 \
-b 11_S11_L001_p_PE_mdup.bam -s 11 -r 11.1 -b 11_S11_L002_p_PE_mdup.bam -s 11 -r 11.2 \
-b 12_S12_L001_p_PE_mdup.bam -s 12 -r 12.1 -b 12_S12_L002_p_PE_mdup.bam -s 12 -r 12.2 \
-b 13_S13_L001_p_PE_mdup.bam -s 13 -r 13.1 -b 13_S13_L002_p_PE_mdup.bam -s 13 -r 13.2 \
-b 14_S14_L001_p_PE_mdup.bam -s 14 -r 14.1 -b 14_S14_L002_p_PE_mdup.bam -s 14 -r 14.2 \
-b 15_S15_L001_p_PE_mdup.bam -s 15 -r 15.1 -b 15_S15_L002_p_PE_mdup.bam -s 15 -r 15.2 \
-b 16_S16_L001_p_PE_mdup.bam -s 16 -r 16.1 -b 16_S16_L002_p_PE_mdup.bam -s 16 -r 16.2 \
-b 17_S17_L001_p_PE_mdup.bam -s 17 -r 17.1 -b 17_S17_L002_p_PE_mdup.bam -s 17 -r 17.2 \
-b 18_S18_L001_p_PE_mdup.bam -s 18 -r 18.1 -b 18_S18_L002_p_PE_mdup.bam -s 18 -r 18.2 \
-b 19_S19_L001_p_PE_mdup.bam -s 19 -r 19.1 -b 19_S19_L002_p_PE_mdup.bam -s 19 -r 19.2 \
-b 1_S1_L001_p_PE_mdup.bam -s 1 -r 1.1 -b 1_S1_L002_p_PE_mdup.bam -s 1 -r 1.2 \
-b 20_S20_L001_p_PE_mdup.bam -s 20 -r 20.1 -b 20_S20_L002_p_PE_mdup.bam -s 20 -r 20.2 \
-b 21_S21_L001_p_PE_mdup.bam -s 21 -r 21.1 -b 21_S21_L002_p_PE_mdup.bam -s 21 -r 21.2 \
-b 22_S22_L001_p_PE_mdup.bam -s 22 -r 22.1 -b 22_S22_L002_p_PE_mdup.bam -s 22 -r 22.2 \
-b 23_S23_L001_p_PE_mdup.bam -s 23 -r 23.1 -b 23_S23_L002_p_PE_mdup.bam -s 23 -r 23.2 \
-b 24_S24_L001_p_PE_mdup.bam -s 24 -r 24.1 -b 24_S24_L002_p_PE_mdup.bam -s 24 -r 24.2 \
-b 25_S25_L001_p_PE_mdup.bam -s 25 -r 25.1 -b 25_S25_L002_p_PE_mdup.bam -s 25 -r 25.2 \
-b 26_S26_L001_p_PE_mdup.bam -s 26 -r 26.1 -b 26_S26_L002_p_PE_mdup.bam -s 26 -r 26.2 \
-b 27_S27_L001_p_PE_mdup.bam -s 27 -r 27.1 -b 27_S27_L002_p_PE_mdup.bam -s 27 -r 27.2 \
-b 28_S28_L001_p_PE_mdup.bam -s 28 -r 28.1 -b 28_S28_L002_p_PE_mdup.bam -s 28 -r 28.2 \
-b 29_S29_L001_p_PE_mdup.bam -s 29 -r 29.1 -b 29_S29_L002_p_PE_mdup.bam -s 29 -r 29.2 \
-b 2_S2_L001_p_PE_mdup.bam -s 2 -r 2.1 -b 2_S2_L002_p_PE_mdup.bam -s 2 -r 2.2 \
-b 30_S30_L001_p_PE_mdup.bam -s 30 -r 30.1 -b 30_S30_L002_p_PE_mdup.bam -s 30 -r 30.2 \
-b 31_S31_L001_p_PE_mdup.bam -s 31 -r 31.1 -b 31_S31_L002_p_PE_mdup.bam -s 31 -r 31.2 \
-b 32_S32_L001_p_PE_mdup.bam -s 32 -r 32.1 -b 32_S32_L002_p_PE_mdup.bam -s 32 -r 32.2 \
-b 33_S33_L001_p_PE_mdup.bam -s 33 -r 33.1 -b 33_S33_L002_p_PE_mdup.bam -s 33 -r 33.2 \
-b 34_S34_L001_p_PE_mdup.bam -s 34 -r 34.1 -b 34_S34_L002_p_PE_mdup.bam -s 34 -r 34.2 \
-b 35_S35_L001_p_PE_mdup.bam -s 35 -r 35.1 -b 35_S35_L002_p_PE_mdup.bam -s 35 -r 35.2 \
-b 36_S36_L001_p_PE_mdup.bam -s 36 -r 36.1 -b 36_S36_L002_p_PE_mdup.bam -s 36 -r 36.2 \
-b 37_S37_L001_p_PE_mdup.bam -s 37 -r 37.1 -b 37_S37_L002_p_PE_mdup.bam -s 37 -r 37.2 \
-b 38_S38_L001_p_PE_mdup.bam -s 38 -r 38.1 -b 38_S38_L002_p_PE_mdup.bam -s 38 -r 38.2 \
-b 39_S39_L001_p_PE_mdup.bam -s 39 -r 39.1 -b 39_S39_L002_p_PE_mdup.bam -s 39 -r 39.2 \
-b 3_S3_L001_p_PE_mdup.bam -s 3 -r 3.1 -b 3_S3_L002_p_PE_mdup.bam -s 3 -r 3.2 \
-b 40_S40_L001_p_PE_mdup.bam -s 40 -r 40.1 -b 40_S40_L002_p_PE_mdup.bam -s 40 -r 40.2 \
-b 41_S41_L001_p_PE_mdup.bam -s 41 -r 41.1 -b 41_S41_L002_p_PE_mdup.bam -s 41 -r 41.2 \
-b 42_S42_L001_p_PE_mdup.bam -s 42 -r 42.1 -b 42_S42_L002_p_PE_mdup.bam -s 42 -r 42.2 \
-b 43_S43_L001_p_PE_mdup.bam -s 43 -r 43.1 -b 43_S43_L002_p_PE_mdup.bam -s 43 -r 43.2 \
-b 44_S44_L001_p_PE_mdup.bam -s 44 -r 44.1 -b 44_S44_L002_p_PE_mdup.bam -s 44 -r 44.2 \
-b 45_S45_L001_p_PE_mdup.bam -s 45 -r 45.1 -b 45_S45_L002_p_PE_mdup.bam -s 45 -r 45.2 \
-b 46_S46_L001_p_PE_mdup.bam -s 46 -r 46.1 -b 46_S46_L002_p_PE_mdup.bam -s 46 -r 46.2 \
-b 47_S47_L001_p_PE_mdup.bam -s 47 -r 47.1 -b 47_S47_L002_p_PE_mdup.bam -s 47 -r 47.2 \
-b 48_S48_L001_p_PE_mdup.bam -s 48 -r 48.1 -b 48_S48_L002_p_PE_mdup.bam -s 48 -r 48.2 \
-b 49_S49_L001_p_PE_mdup.bam -s 49 -r 49.1 -b 49_S49_L002_p_PE_mdup.bam -s 49 -r 49.2 \
-b 4_S4_L001_p_PE_mdup.bam -s 4 -r 4.1 -b 4_S4_L002_p_PE_mdup.bam -s 4 -r 4.2 \
-b 50_S50_L001_p_PE_mdup.bam -s 50 -r 50.1 -b 50_S50_L002_p_PE_mdup.bam -s 50 -r 50.2 \
-b 51_S51_L001_p_PE_mdup.bam -s 51 -r 51.1 -b 51_S51_L002_p_PE_mdup.bam -s 51 -r 51.2 \
-b 52_S52_L001_p_PE_mdup.bam -s 52 -r 52.1 -b 52_S52_L002_p_PE_mdup.bam -s 52 -r 52.2 \
-b 53_S53_L001_p_PE_mdup.bam -s 53 -r 53.1 -b 53_S53_L002_p_PE_mdup.bam -s 53 -r 53.2 \
-b 54_S54_L001_p_PE_mdup.bam -s 54 -r 54.1 -b 54_S54_L002_p_PE_mdup.bam -s 54 -r 54.2 \
-b 55_S55_L001_p_PE_mdup.bam -s 55 -r 55.1 -b 55_S55_L002_p_PE_mdup.bam -s 55 -r 55.2 \
-b 56_S56_L001_p_PE_mdup.bam -s 56 -r 56.1 -b 56_S56_L002_p_PE_mdup.bam -s 56 -r 56.2 \
-b 57_S57_L001_p_PE_mdup.bam -s 57 -r 57.1 -b 57_S57_L002_p_PE_mdup.bam -s 57 -r 57.2 \
-b 58_S58_L001_p_PE_mdup.bam -s 58 -r 58.1 -b 58_S58_L002_p_PE_mdup.bam -s 58 -r 58.2 \
-b 59_S59_L001_p_PE_mdup.bam -s 59 -r 59.1 -b 59_S59_L002_p_PE_mdup.bam -s 59 -r 59.2 \
-b 5_S5_L001_p_PE_mdup.bam -s 5 -r 5.1 -b 5_S5_L002_p_PE_mdup.bam -s 5 -r 5.2 \
-b 60_S60_L001_p_PE_mdup.bam -s 60 -r 60.1 -b 60_S60_L002_p_PE_mdup.bam -s 60 -r 60.2 \
-b 61_S61_L001_p_PE_mdup.bam -s 61 -r 61.1 -b 61_S61_L002_p_PE_mdup.bam -s 61 -r 61.2 \
-b 62_S62_L001_p_PE_mdup.bam -s 62 -r 62.1 -b 62_S62_L002_p_PE_mdup.bam -s 62 -r 62.2 \
-b 63_S63_L001_p_PE_mdup.bam -s 63 -r 63.1 -b 63_S63_L002_p_PE_mdup.bam -s 63 -r 63.2 \
-b 64_S64_L001_p_PE_mdup.bam -s 64 -r 64.1 -b 64_S64_L002_p_PE_mdup.bam -s 64 -r 64.2 \
-b 65_S65_L001_p_PE_mdup.bam -s 65 -r 65.1 -b 65_S65_L002_p_PE_mdup.bam -s 65 -r 65.2 \
-b 66_S66_L001_p_PE_mdup.bam -s 66 -r 66.1 -b 66_S66_L002_p_PE_mdup.bam -s 66 -r 66.2 \
-b 7_S7_L001_p_PE_mdup.bam -s 7 -r 7.1 -b 7_S7_L002_p_PE_mdup.bam -s 7 -r 7.2 \
-b 8_S8_L001_p_PE_mdup.bam -s 8 -r 8.1 -b 8_S8_L002_p_PE_mdup.bam -s 8 -r 8.2 \
-b 9_S9_L001_p_PE_mdup.bam -s 9 -r 9.1 -b 9_S9_L002_p_PE_mdup.bam -s 9 -r 9.2 \
--region $i | freebayes -f BaileyII_genome.fasta \
--stdin \
--min-mapping-quality 0 \
--min-coverage 5 \
-v $i\.vcf
```

## Step 5 - Filter Variant Sites 

**Use samtools, [VCFtools](https://vcftools.github.io/man_latest.html), and [BCFtools](https://samtools.github.io/bcftools/bcftools.html) to filter the marker set:**

```
#SBATCH --array=1-6 #one job per region

i=$(sed -n "$SLURM_ARRAY_TASK_ID"p region.txt)
echo $i

ml htslib samtools bcftools vcftools plink/1.9

### Sort & compress origonal file [use tmp, compress the output, name the output like so]
bcftools sort $i\.vcf -O z -o $i\.5.vcf.gz
tabix -p vcf $i\.5.vcf.gz

### 3 - Keep Biallelic Sites
vcftools --gzvcf $i\.5.sorted.vcf.gz --remove-indels --min-alleles 2 --max-alleles 2 --recode --out $i\.3
### sort & compress
bcftools sort $i\.3.recode.vcf -O z -o $i\.3.sorted.vcf.gz

### 6.0 - Filter by 0 Missingness
vcftools --gzvcf  $i\.3.sorted.vcf.gz --max-missing 1.0 --recode --out $i\.6
### sort & compress
bcftools sort $i\.6.recode.vcf -O z -o $i\.6.sorted.vcf.gz

### 6.5 - Filter 5<=x<=200 site depth
vcftools --gzvcf $i\.6.sorted.vcf.gz --min-meanDP 5 --max-meanDP 200 --recode --out $i\.6.5
### sort & compress
bcftools sort $i\.6.5.recode.vcf -O z -o $i\.6.5.sorted.vcf.gz

### 8 - Remove monomorphic sites
vcftools --gzvcf $i\.6.5.sorted.vcf.gz --non-ref-ac-any 1 --recode --out $i\.8
### sort & compress
bcftools sort $i\.8.recode.vcf -O z -o $i\.8.sorted.vcf.gz

### 7 - Remove all sites without an alternative homozygous call
bcftools view -i 'GT="AA"' $i\.8.sorted.vcf.gz -O v -o $i\.7.vcf
bcftools sort $i\.7.vcf -O z -o $i\.7.vcf.gz
```