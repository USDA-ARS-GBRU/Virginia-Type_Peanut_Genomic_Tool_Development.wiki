**Input Data:** 
- Linear Bailey II contigs that have been scaffolded by BioNano
- corrected PacBio CLR data (intermediate data in the CANU pipeline)
- a reference genome: [Tifrunner version two](https://peanutbase.org/data/v2/Arachis/hypogaea/genomes/Tifrunner.gnm2.J5K5/)
- a text file of reference genome sequences to exclude, I excluded unplaced scaffolds of Tifrunner v2 in a text file called exclude.txt

**[RagTag](https://github.com/malonge/RagTag/wiki) correction and scaffolding:**

```
module load ragtag/1.0.1

#Set Variables
Ref=arahy.Tifrunner.gnm2.J5K5.genome_main.fna
Threads=40
Minimap2=/software/7/apps/minimap2/2.6/minimap2 
Nucmer=/software/7/apps/mummer/4.0.0beta2/bin/nucmer
Corrected_canu=BaileyII.correctedReads.fasta.gz

#Do correction 
ragtag.py correct -f 60000 --remove-small --inter --gff combined.collapsed.gff -u -w -t $Threads --aligner $Minimap2 --read-aligner $Minimap2 \
-R Corrected_canu -T corr -e exclude.txt -o /PATH/RagTag_Corr/ragtag_output $Ref canu_baileyII_arrow1_pilon1_bionanocontigs.fasta

#Order and orient corrected sequence
ragtag.py scaffold -t $Threads -u --aligner $Minimap2 -e exclude.txt -o /PATH/RagTag_Corr/ragtag_output \
$Ref ragtag_output/canu_baileyII_arrow1_pilon1_bionanocontigs.corrected.fasta

```