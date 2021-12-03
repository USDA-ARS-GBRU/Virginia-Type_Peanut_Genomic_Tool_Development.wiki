### Data

PacBio Continous Long Read (CLR) Data was used as the input for genome assembly of the Bailey II genome

### Genome Assembly with [CANU ](https://canu.readthedocs.io/en/latest/index.html) version 1.9

```
#!/bin/bash

module load canu/1.9
canu -p BaileyII -d canu_1 genomeSize=2700m -pacbio-raw split_raw_8150.fastq gridOptions=--partition=mem corMhapSensitivity=normal corOutCoverage=200 "batOptions=-dg 3 -db 3 -dr 1 -ca 500 -cp 50"
```