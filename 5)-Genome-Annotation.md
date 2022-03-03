### Input Data
- Bailey II genome
- Bailey II short read RNASeq data 
- Bailey II long read IsoSeq data 
- [_A. hypogaea_ cv. Tifrunner short read RNASeq data](https://www.peanutbase.org/gene_expression/atlas) 
- [_A. hypogaea_ custom repeat library](https://legumeinfo.org/data/v2/Arachis/hypogaea/repeats/Tifrunner.rpt.GZZS/) 

### Method 
To annotate the Bailey II genome I followed the [BIND_annotation](https://github.com/PeanutBase/BIND_annotation) pipeline, which is a [BIND](https://github.com/eswlab/orphan-prediction) method tailored for peanut. However, instead of using one RNA dataset, I incorporated three datasets into the pipeline.

![16chart](https://user-images.githubusercontent.com/53481039/156579840-349b078c-267d-490d-bd44-3f58ce859d1d.png)

### Major changes to the [BIND_annotation](https://github.com/PeanutBase/BIND_annotation) pipeline in annotating the Bailey II genome
- Three input RNA dataset, instead of one
- the Bailey II RNASeq data was directional, so parameters within the annotation pipeline were set to reflect the directional nature of the data
    - For example, during [Strawberry](https://github.com/ruolin/strawberry) transcriptome assembly I added the `--rf` flag to represent the strandedness of the data
- Braker 
    - Ran [BRAKER2](https://github.com/Gaius-Augustus/BRAKER#running-braker) using RNASeq data only (no protein) with a hard masked genome
## Start Editing here:
- Combining data
    - Used AGAT agat_sp_merge_annotations.pl to combine data
- IsoSeq Processing  
-Combining data

