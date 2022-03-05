**Input Data**
- Bailey II genome
- Bailey II short read RNASeq data 
- Bailey II long read IsoSeq data 
- [_A. hypogaea_ cv. Tifrunner short read RNASeq data](https://www.peanutbase.org/gene_expression/atlas) 
- [_A. hypogaea_ custom repeat library](https://legumeinfo.org/data/v2/Arachis/hypogaea/repeats/Tifrunner.rpt.GZZS/) 

**Method** \
To annotate the Bailey II genome I followed the [BIND_annotation](https://github.com/PeanutBase/BIND_annotation) pipeline, which is a [BIND](https://github.com/eswlab/orphan-prediction) method tailored for peanut. However, instead of using one RNA dataset, I incorporated three datasets into the pipeline.

![16_annot](https://user-images.githubusercontent.com/53481039/156902888-d5f8c076-ff90-4d1b-8cca-a04bada7bda8.png)


**Major changes to the [BIND_annotation](https://github.com/PeanutBase/BIND_annotation) pipeline in annotating the Bailey II genome**
- Three input RNA datasets, instead of one
- The Bailey II RNASeq data was directional, so parameters within the annotation pipeline were set to reflect the directional nature of the data
    - For example, during [Strawberry](https://github.com/ruolin/strawberry) transcriptome assembly the `--rf` flag was used to represent the strandedness of the data
- Ran [BRAKER2](https://github.com/Gaius-Augustus/BRAKER#running-braker) using RNASeq data only (no protein) with a hard masked genome
- Combining Data
    - Combining the two short read datasets before BRAKER2  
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
    - Combining the two short read datasets before BRAKER2  
```

```
# To merge the two infrence-based datasets
agat_sp_merge_annotations.pl --gff BaileyII_Directional_InferenceBased.gff3 --gff JClev_NonDirectional_InferenceBased.gff3 --out Combined_Inference_based

```

- IsoSeq Processing  
-Combining data

