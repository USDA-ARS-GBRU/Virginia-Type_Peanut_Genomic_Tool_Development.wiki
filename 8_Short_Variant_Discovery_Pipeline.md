## Step 1 - Clean Data
**Input Data: **
FILL 
**Assess Quality with Fastqc **
FILL
**Do cleaning with Fastp**
FILL

## Step 2 - Align Short Read Data to Reference Genome
**Input Data:** 

Reference genome and cleaned short read data

**Use [Bowtie 2](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml) to do short read alignment:**

```
#SBATCH --array=1-66

module load bowtie2/2.3.4
module list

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

## Step 4 - Validate the filtered BAM files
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

Filtered & validated BAM files and reference genome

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

