**Input**

Genome in fasta format and annotation in gff3 format

**Get proteins in nucleotide format with [AGAT](https://agat.readthedocs.io/en/latest/?badge=latest) and [BBTools](https://jgi.doe.gov/data-and-tools/software-tools/bbtools/)**

```
/PATH/agat_sp_extract_sequences.pl -g annotation.gff3 -f BaileyII_genome.fasta -t cds -o cds_nucleotide.fasta

reformat.sh in=cds_nucleotide.fasta out=cds_nucleotide_UPPER.fasta tuc
```

**Use [diamond](https://github.com/bbuchfink/diamond/wiki) for Sequence Matching**

```
diamond blastx -q /PATH/cds_nucleotide_UPPER.fasta -d /PATH/ncbi/nr/nr --threads 16 --salltitles --max-target-seqs 20 --evalue 1e-10 --max-hsps 20 --outfmt 5 --out diamond_run.xml
```

**Use OmicsBox v. 2.0.36 for Gene Ontology Assignment**