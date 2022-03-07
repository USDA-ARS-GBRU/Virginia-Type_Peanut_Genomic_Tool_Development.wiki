## Step 1 - Clean Data
**Input Data:**

Raw short read data in fastq format from the sequencing center
 
**Assess quality with [seqkit](https://bioinf.shenwei.me/seqkit/), [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/), and [MultiQC](https://multiqc.info/)**
```
# Summarize volume of data with seqkit stats version 0.10.1 
seqkit stats <in_files>

# Run fastQC to assess the quality of data
for i in {1..66};
do
        zcat $i\_S$i\_R1_001.fastq.gz | fastqc stdin:$i\_S$i\_R1_001
        zcat $i\_S$i\_R2_001.fastq.gz | fastqc stdin:$i\_S$i\_R2_001
done

# Run MultiQC in the same folder to condense fastQC results
multiqc .
```

**Do necessary cleaning with [fastp](https://github.com/OpenGene/fastp)**
```
#fastp version 0.20.1 
./fastp -i <prefix>_R1.fastq.gz -I <prefix>_R2.fastq.gz -o <prefix>_R1_p.fastq.gz -O <prefix>_R2_p.fastq.gz -j <prefix>.json -h <prefix>.html --length_required 55 --detect_adapter_for_pe --trim_poly_g --cut_tail --cut_tail_window_size 4 --cut_tail_mean_quality 28 --trim_front1 12 --trim_front2 12 -average_qual 25
```

## Step 2 - Align Short Read Data to Reference Genome
**Input Data:** 

Reference genome and cleaned short read data

**Use [Bowtie 2](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml) to do short read alignment:**

```
#SBATCH --array=1-66

module load bowtie2/2.3.4
module list

#IN SHELL MAKE INDEX#################################################################################################
#bowtie2-build BaileyII_rearranged_joined.fasta BaileyII_rearranged_joined

#Set Up Array########################################################################################################
#make a file of numbers for the reads 2 be mapped named 'jobs'
LINE=$(sed -n "$SLURM_ARRAY_TASK_ID"p jobs)
echo $LINE

#START SCRIPT########################################################################################################
#LANE 1##############################################################################################################
###Set up read groups
header=$(zcat $LINE\_S$LINE\_L001_R1_001_p.fastq.gz | head -n 1)
ID=$(echo $header | cut -f 3-4 -d":" | sed 's/:/./g')
SM=$LINE
LB=$(echo $header | cut -f 2 -d":")
echo Read Group "@RG\tID:$ID\tSM:$SM\tPL:ILLUMINA\tLB:$LB"

###Run Mapper
bowtie2 --phred33 --end-to-end --very-sensitive --rg-id $ID --rg SM:$SM --rg PL:ILLUMINA --rg LB:$LB \
-p 4 -x BaileyII_rearranged_joined -1 $LINE\_S$LINE\_L001_R1_001_p.fastq.gz -2 $LINE\_S$LINE\_L001_R2_001_p.fastq.gz \
-S $LINE\_S$LINE\_L001_p.sam

#LANE 2##############################################################################################################
###Set up read groups
header=$(zcat $LINE\_S$LINE\_L002_R1_001_p.fastq.gz | head -n 1)
ID=$(echo $header | cut -f 3-4 -d":" | sed 's/:/./g')
SM=$LINE
LB=$(echo $header | cut -f 2 -d":")
echo Read Group "@RG\tID:$ID\tSM:$SM\tPL:ILLUMINA\tLB:$LB"

###Run Mapper
bowtie2 --phred33 --end-to-end --very-sensitive --rg-id $ID --rg SM:$SM --rg PL:ILLUMINA --rg LB:$LB \
-p 4 -x BaileyII_rearranged_joined -1 $LINE\_S$LINE\_L002_R1_001_p.fastq.gz -2 $LINE\_S$LINE\_L002_R2_001_p.fastq.gz \
-S $LINE\_S$LINE\_L002_p.sam
```
## Step 3 - Clean Alignment Files
**Input Data:**

Newly generated SAM files 

**Use [Samtools](http://www.htslib.org/doc/samtools.html) to filter the SAM files:**
```
#SBATCH --array=1-66

#export path to samtools 1.12 utils
export PATH=/lustre/project/gbru/gbru_peanut2/wgs_vc/bin:$PATH

###Set up array
#make a file of names for the reads 2 be mapped named jobs with full paths
i=$(sed -n "$SLURM_ARRAY_TASK_ID"p jobs)
echo $i

###Process Lane One
samtools view -h -o $i\_S$i\_L001_p_PEQ12.sam -f 2 -F 12 -q 12 -@ 8 $i\_S$i\_L001_p.sam
samtools sort -n -O bam -@ 8 $i\_S$i\_L001_p_PEQ12.sam \
| samtools fixmate -m - - \
| samtools sort -O bam -@ 8 \
| samtools markdup -s -S -d 2500 -m s -@ 8 - $i\_S$i\_L001_p_PEQ12_mdup.bam
rm $i\_S$i\_L001_p_PEQ12.sam

###Process Lane Two
samtools view -h -o $i\_S$i\_L002_p_PEQ12.sam -f 2 -F 12 -q 12 -@ 8 $i\_S$i\_L002_p.sam
samtools sort -n -O bam -@ 8 $i\_S$i\_L002_p_PEQ12.sam \
| samtools fixmate -m - - \
| samtools sort -O bam -@ 8 \
| samtools markdup -s -S -d 2500 -m s -@ 8 - $i\_S$i\_L002_p_PEQ12_mdup.bam
rm $i\_S$i\_L002_p_PEQ12.sam
```

## Step 4 - Validate BAM files
**Input Data:** 

Filtered BAM files

**Validate files with [picard](https://github.com/broadinstitute/picard):**

```
#SBATCH --array=1-66

module load picard/2.22.3
module list

###Set up array
#make a file of names for the reads 2 be mapped named jobs with full paths
i=$(sed -n "$SLURM_ARRAY_TASK_ID"p jobs)
echo $i

###Process Lane One
java -jar /software/7/apps/picard/64/2.22.3/picard.jar ValidateSamFile I=$i\_S$i\_L001_p_PEQ12_mdup.bam MODE=SUMMARY
###Process Lane Two
java -jar /software/7/apps/picard/64/2.22.3/picard.jar ValidateSamFile I=$i\_S$i\_L002_p_PEQ12_mdup.bam MODE=SUMMARY
```

## Step 5 - Haplotypecaller
**Input Data:**

Reference genome and Filtered & validated BAM files

**Use [GATK](https://gatk.broadinstitute.org/hc/en-us)'s haplotype caller to generate a <prefix>.g.vcf.gz for each individual in the population**

```
#SBATCH --array=1-66

module load samtools/1.10 gatk/4.0.8.1 picard
module list

###Set up array
#make a file of names for the reads 2 be mapped named jobs with full paths
i=$(sed -n "$SLURM_ARRAY_TASK_ID"p jobs)
echo $i

###IN SHELL#############################################################################
###Index Ref
#samtools faidx BaileyII_rearranged_joined.fasta

###Create Dict using Picard
#java -jar /software/7/apps/picard/64/2.9.2/picard.jar CreateSequenceDictionary R=BaileyII_rearranged_joined.fasta O=BaileyII_rearranged_joined.dict
########################################################################################

###Index BAMs with samtools and call each sample separately
samtools index -@ 10 $i\_S$i\_L001_p_PEQ12_mdup.bam
samtools index -@ 10 $i\_S$i\_L002_p_PEQ12_mdup.bam
echo "bam files have been indexed"

###Do Calling
gatk HaplotypeCaller -R BaileyII_rearranged_joined.fasta -I $i\_S$i\_L001_p_PEQ12_mdup.bam \
-I $i\_S$i\_L002_p_PEQ12_mdup.bam -O S$i\_BaileyII.g.vcf.gz -ERC GVCF
```

## Step 6 - Create Interval List
**Input Data:**

Reference genome and desired bin length

**Use GATK to preprocess intervals:**
```
module load gatk/4.0.8.1
module list

###Make Intervals
gatk PreprocessIntervals \
          -R BaileyII_genome.fasta \
          --bin-length 400000 \
          --padding 0 \
          -O B2.interval_list
```

## Step 7 - Full Population Variant Calling
**Input Data:**

Reference genome, B2.interval_list, and <prefix>.g.vcf.gz files

**Use GATK to do joint calling across the entire population:**
```
module load gatk/4.0.8.1 samtools/1.10 picard
module list

### Make List of your input g.vcf.gz files, made with echo loop in shell
VCF_LIST='--variant S1_BaileyII.g.vcf.gz --variant S2_BaileyII.g.vcf.gz --variant S3_BaileyII.g.vcf.gz --variant S4_BaileyII.g.vcf.gz --variant S5_BaileyII.g.vcf.gz --variant S6_BaileyII.g.vcf.gz --variant S7_BaileyII.g.vcf.gz --variant S8_BaileyII.g.vcf.gz --variant S9_BaileyII.g.vcf.gz --variant S10_BaileyII.g.vcf.gz --variant S11_BaileyII.g.vcf.gz --variant S12_BaileyII.g.vcf.gz --variant S13_BaileyII.g.vcf.gz --variant S14_BaileyII.g.vcf.gz --variant S15_BaileyII.g.vcf.gz --variant S16_BaileyII.g.vcf.gz --variant S17_BaileyII.g.vcf.gz --variant S18_BaileyII.g.vcf.gz --variant S19_BaileyII.g.vcf.gz --variant S20_BaileyII.g.vcf.gz --variant S21_BaileyII.g.vcf.gz --variant S22_BaileyII.g.vcf.gz --variant S23_BaileyII.g.vcf.gz --variant S24_BaileyII.g.vcf.gz --variant S25_BaileyII.g.vcf.gz --variant S26_BaileyII.g.vcf.gz --variant S27_BaileyII.g.vcf.gz --variant S28_BaileyII.g.vcf.gz --variant S29_BaileyII.g.vcf.gz --variant S30_BaileyII.g.vcf.gz --variant S31_BaileyII.g.vcf.gz --variant S32_BaileyII.g.vcf.gz --variant S33_BaileyII.g.vcf.gz --variant S34_BaileyII.g.vcf.gz --variant S35_BaileyII.g.vcf.gz --variant S36_BaileyII.g.vcf.gz --variant S37_BaileyII.g.vcf.gz --variant S38_BaileyII.g.vcf.gz --variant S39_BaileyII.g.vcf.gz --variant S40_BaileyII.g.vcf.gz --variant S41_BaileyII.g.vcf.gz --variant S42_BaileyII.g.vcf.gz --variant S43_BaileyII.g.vcf.gz --variant S44_BaileyII.g.vcf.gz --variant S45_BaileyII.g.vcf.gz --variant S46_BaileyII.g.vcf.gz --variant S47_BaileyII.g.vcf.gz --variant S48_BaileyII.g.vcf.gz --variant S49_BaileyII.g.vcf.gz --variant S50_BaileyII.g.vcf.gz --variant S52_BaileyII.g.vcf.gz --variant S53_BaileyII.g.vcf.gz --variant S54_BaileyII.g.vcf.gz --variant S55_BaileyII.g.vcf.gz --variant S56_BaileyII.g.vcf.gz --variant S57_BaileyII.g.vcf.gz --variant S58_BaileyII.g.vcf.gz --variant S59_BaileyII.g.vcf.gz --variant S60_BaileyII.g.vcf.gz --variant S61_BaileyII.g.vcf.gz --variant S62_BaileyII.g.vcf.gz --variant S63_BaileyII.g.vcf.gz --variant S64_BaileyII.g.vcf.gz --variant S66_BaileyII.g.vcf.gz'

###CombineGVCF
gatk --java-options "-Xmx1200g" CombineGVCFs --intervals B2.interval_list -R BaileyII_genome.fasta $VCF_LIST -O cohort94.g.vcf.gz

###Joint Calling
gatk --java-options "-Xmx1200g" GenotypeGVCFs --TMP_DIR /lustre/project/gbru/gbru_peanut2/tmp_gatk/ -R BaileyII_genome.fasta \
-V cohort66.g.vcf.gz -O joint66final_tmpdir.vcf.gz
```
