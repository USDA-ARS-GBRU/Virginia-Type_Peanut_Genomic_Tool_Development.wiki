## General Annotation

**Input Data:**
- Bailey II genome
- Bailey II short read RNASeq data 
- Bailey II long read IsoSeq data 
- [_A. hypogaea_ cv. Tifrunner short read RNASeq data](https://www.peanutbase.org/gene_expression/atlas) 
- [_A. hypogaea_ custom repeat library](https://peanutbase.org/data/v2/Arachis/hypogaea/repeats/Tifrunner.rpt.GZZS/) 

**Method:** \
To annotate the Bailey II genome I followed the [BIND_annotation](https://github.com/PeanutBase/BIND_annotation) pipeline, which is a [BIND](https://github.com/eswlab/orphan-prediction) method tailored for peanut. However, instead of using one RNA dataset, I incorporated three datasets into the pipeline.

![image](https://user-images.githubusercontent.com/53481039/156902921-7131243f-4bf3-486f-8c8a-293a62cddf78.png)

**Major changes to the [BIND_annotation](https://github.com/PeanutBase/BIND_annotation) pipeline in annotating the Bailey II genome:**
* Three input RNA datasets (depicted in gray ovals in the image above), instead of one
* Processed IsoSeq data to obtain unique, full-length, high-quality isoforms via [Cupcake](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake:-supporting-scripts-for-Iso-Seq-after-clustering-step). Isoforms from Cupcake were incorporated with Bailey II RNASeq data at the Mikado pick step as the 'reference' annotation.

```
### Index Reference Genome
#minimap2-2.24_x64-linux/minimap2 -d BaileyII_genome.mmi BaileyII_genome.fasta

### Map IsoSeq Data
minimap2-2.24_x64-linux/minimap2 -t 30 -ax splice -uf --secondary=no -C5 BaileyII_genome.fasta hq_transcripts.fastq > hq_transcripts.fastq.sam 2> hq_transcripts.fastq.sam.log

### Sort SAM file
sort -k 3,3 -k 4,4n hq_transcripts.fastq.sam > hq_transcripts.fastq.sorted.sam

### Collapse Isoforms
collapse_isoforms_by_sam.py --input hq_transcripts.fastq --fq -s hq_transcripts.fastq.sorted.sam -o hq_transcripts_collapsed --cpus 1

```

* The Bailey II RNASeq data was directional, so parameters within the annotation pipeline were set to reflect the directional nature of the data
    * For example, during [Strawberry](https://github.com/ruolin/strawberry) transcriptome assembly the `--rf` flag was used to represent the strandedness of the data
* Ran [BRAKER2](https://github.com/Gaius-Augustus/BRAKER#running-braker) using RNASeq data only (no protein) with a hard masked genome
* Combined the two inference-based datasets with [AGAT](https://agat.readthedocs.io/en/latest/index.html). In the image above, this is where the two red rectangles are combined into one purple rectangle.

```
agat_sp_merge_annotations.pl --gff BaileyII_Directional_InferenceBased.gff3 --gff JClev_NonDirectional_InferenceBased.gff3 --out Combined_Inference_based
```

* Used the _A. hypogaea_ custom repeat library _arahy.Tifrunner.rpt.GZZS.repeats.fna_ from the Tifrunner genome
* Running BRAKER2 with two short read datasets

```
#!/bin/bash

#SBATCH -e stderr.%j.%A-%a.BR
#SBATCH -o stdout.%j.%A-%a.BR
#SBATCH --array=1-2

date
#Done in shell:singularity pull braker2.sif shub://aseetharam/braker
### SCRIPT ###
I=$(sed -n ${SLURM_ARRAY_TASK_ID}p job.list)
echo BRAKER for subgenome $I combining both data types

ml singularity
module list

cd $I\sub/

readonly SINGULARITY_IMAGE=/PATH/braker2.sif
readonly D_BAM=/PATH/annotation_baileyII/02.format.bams/merged$I\sub.sorted.bam
readonly ND_BAM=/PATH/annotation_ND_baileyII/02.format.bams/sub$I\.sorted.bam
readonly GENOME=/PATH/annotation_ND_baileyII/00.genome/genome.sub$I\.hardmask.fasta
readonly SPECIES=Arahy
readonly NAME_D_BAM=merged$I\sub.sorted.bam
readonly NAME_ND_BAM=sub$I\.sorted.bam

cp ${D_BAM} .
cp ${ND_BAM} .

singularity exec ${SINGULARITY_IMAGE} cp -R /usr/local/config augustus_config

env time -v singularity run \
    --no-home \
    --home /opt/gm_key \
    --cleanenv \
    --env AUGUSTUS_CONFIG_PATH=${PWD}/augustus_config \
    ${SINGULARITY_IMAGE} \
        --cores ${SLURM_JOB_CPUS_PER_NODE} \
        --species=${SPECIES} \
        --genome=${GENOME} \
        --bam=${NAME_D_BAM},${NAME_ND_BAM} \
        --min_contig=1000 \
        --nocleanup \
        --gff3
```

## Annotate Repetative Content 
**Use [RepeatMasker](https://www.repeatmasker.org/webrepeatmaskerhelp.html#uses) to screen genome for interspersed repeats and low complexity DNA sequences:**

Inputs are genome(s) split by chromosome and the custom repeat library _arahy.Tifrunner.rpt.GZZS.repeats.fna_ from above

```
### SCRIPT ###
I=$(cat job.list | sed -n ${SLURM_ARRAY_TASK_ID}p)
echo running repeatmasker for chr $I

ml repeatmasker
cd $I\sub/

### REPEATMASKER for genome hard masking ###
RepeatMasker -e ncbi -pa 6 -q -lib /PATH/arahy.Tifrunner.rpt.GZZS.repeats.fna -nocut -gff arahy.BaileyII.gnm1.chr$I\.fa
```

## Standardize and Compare Annotations 
