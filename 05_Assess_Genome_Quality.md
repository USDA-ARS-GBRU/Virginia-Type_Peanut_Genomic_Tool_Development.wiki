## Generate Summary Statistics
**Input Data:** 

Genome that you want to generate a summary from
 
Note: If you plan to run these statistics for many genomes (or many drafts of the same genome) by way of comparison, be sure to only compare chromosomes (i.e. no unplaced scaffolds). If you do not equalize for unplaced scaffolds it may influence the comparison.

**Run [BBtools](https://jgi.doe.gov/data-and-tools/software-tools/bbtools/) for basic statistics:**

```
module load bbtools/37.02
stats.sh in=BaileyII_genome.fasta
```

**Run [BUSCO](https://busco.ezlab.org/) to assess gene content:**

Note: For each peanut genome do a fresh comparison using the same lineage

```
module load busco4/4.0.2
cp -r /software/augustus/3.2.3/config/ . #cp into working directory
export PATH=/software/augustus/3.2.3/bin:$PATH
export PATH=/software/augustus/3.2.3/scripts:$PATH
export AUGUSTUS_CONFIG_PATH=/evidence/busco/B2/config/

busco -m genome -i BaileyII_genome.fasta -o BaileyII_genome \
--offline -l /data/BUSCO/v4/lineages/fabales_odb10 --config /software/busco4/4.0.2/config/config.ini --cpu 40
```

**Run [RagTag](https://github.com/malonge/RagTag/wiki/file-utilities) to obtain contig Information:**

```
#Function of this script is mainly to generate AGP file(s) to compare contig lengths between different peanut assemblies
module load ragtag/2.1.0
ragtag.py splitasm genome_main.fna -n 10
```