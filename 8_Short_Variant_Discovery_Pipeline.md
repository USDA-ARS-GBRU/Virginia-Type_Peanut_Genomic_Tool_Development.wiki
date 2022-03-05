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

**Use [Bowtie 2](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml) to do short read alignment**

```
#SBATCH --array=1-96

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
## Step 3 - Clean Alignemnt Files
**Input Data: **
 