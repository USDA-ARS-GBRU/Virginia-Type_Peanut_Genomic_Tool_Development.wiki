**Input Data:**

Raw vcf file from GATK joint calling 

**Use [VCFtools](https://vcftools.github.io/index.html) and [BCFtools](https://samtools.github.io/bcftools/bcftools.html) to filter, sort and compress the marker set:** 

```
module load bcftools vcftools htslib
module list

### 1 - Sort & compress origonal file
bcftools sort joint66final_tmpdir.vcf.gz -T ../../tmp_bcftools/ -O z -o joint66final.sorted.vcf.gz
### Try Tabix to make sure it is compressed properly
tabix -p vcf joint66final.sorted.vcf.gz

### 2 - Only keep chromosomes
vcftools --gzvcf joint66final.sorted.vcf.gz --chr arahy.BaileyII.gnm1.chr01 --chr arahy.BaileyII.gnm1.chr02 --chr arahy.BaileyII.gnm1.chr03 --chr arahy.BaileyII.gnm1.chr04 --chr arahy.BaileyII.gnm1.chr05 \
--chr arahy.BaileyII.gnm1.chr06 --chr arahy.BaileyII.gnm1.chr07 --chr arahy.BaileyII.gnm1.chr08 --chr arahy.BaileyII.gnm1.chr09 --chr arahy.BaileyII.gnm1.chr10 \
--chr arahy.BaileyII.gnm1.chr11 --chr arahy.BaileyII.gnm1.chr12 --chr arahy.BaileyII.gnm1.chr13 --chr arahy.BaileyII.gnm1.chr14 --chr arahy.BaileyII.gnm1.chr15 \
--chr arahy.BaileyII.gnm1.chr16 --chr arahy.BaileyII.gnm1.chr17 --chr arahy.BaileyII.gnm1.chr18 --chr arahy.BaileyII.gnm1.chr19 --chr arahy.BaileyII.gnm1.chr20 --recode --out joint66final.chr_only
### Sort and Compress
bcftools sort joint66final.chr_only.recode.vcf -T ../../tmp_bcftools/ -O z -o joint66final.chr_only.sorted.vcf.gz
### Do tabix 
tabix -p vcf joint66final.chr_only.sorted.vcf.gz

### 3 -  keep only biallelic sites
vcftools --gzvcf joint66final.chr_only.sorted.vcf.gz --remove-indels --min-alleles 2 --max-alleles 2 --recode --out joint66final.chr_only.Bi
bcftools sort joint66final.chr_only.Bi.recode.vcf -T ../../tmp_bcftools/ -O z -o joint66final.chr_only.Bi.sorted.vcf.gz

### 4 - Remove all sites that are heterozygous in Bailey II or alternative homozygous in Bailey II (which is sample 6 here)
vcftools --gzvcf joint66final.chr_only.Bi.sorted.vcf.gz --extract-FORMAT-info GT
awk -v OFS='\t' {'print $1, $2, $57'} out.GT.FORMAT > out.S6.GT.FORMAT
cat out.S6.GT.FORMAT | grep '0/1\|1/0\|1/1' > out.S6.GT.filtered.FORMAT
awk -v OFS='\t' {'print $1, $2'} out.S6.GT.filtered.FORMAT > inlist.txt
vcftools --gzvcf joint66final.chr_only.Bi.sorted.vcf.gz --exclude-positions inlist.txt --recode --out joint66final.chr_only.Bi.4
bcftools sort joint66final.chr_only.Bi.4.recode.vcf -T ../../tmp_bcftools/ -O z -o  joint66final.chr_only.Bi.4.sorted.vcf.gz

### 5 - Filter by Missingness & site depth
vcftools --gzvcf  joint66final.chr_only.Bi.4.sorted.vcf.gz --min-meanDP 5 --max-meanDP 200 --max-missing 1 --recode --out joint66final.all.5
bcftools sort joint66final.all.5.recode.vcf -T ../../tmp_bcftools/ -O z -o joint66final.all.5.sorted.vcf.gz

### 6 - Remove all sites without an alternative homozygous call
bcftools view -i 'GT="AA"' joint66final.all.5.sorted.vcf.gz -O v -o joint66final.all.6.vcf
bcftools sort joint66final.all.6.vcf -T ../../tmp_bcftools/ -O z -o joint66final.all.6.sorted.vcf.gz

### 7 - Remove monomorphic sites
vcftools --gzvcf joint66final.all.6.sorted.vcf.gz --non-ref-ac-any 1 --recode --out joint66final.all.7
bcftools sort joint66final.all.7.recode.vcf -T ../../tmp_bcftools/ -O z -o joint66final.all.7.sorted.vcf.gz
```