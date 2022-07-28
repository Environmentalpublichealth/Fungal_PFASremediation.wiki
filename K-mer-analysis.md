[Jellyfish](https://github.com/gmarcais/Jellyfish/blob/c563885ccaf4960665ffe06889dba169461b49f6/doc/Readme.md) counts K-mers in a genome, we used the two passes method here on the HiFi reads.
```bash
cd /scratch/user/jialiyu/PFAS/genomes/assemblyS7_July2022/jellyfish

module load GCC/11.2.0
module load Jellyfish/2.3.0

jellyfish count -C -m 21 -s 1G -t 16 --bc homo_sapiens.fa
```
Must be unzip file as input, zip fq or fa is not accepted.  

Create histogram
```bash
jellyfish histo -o reads.histo  mer_counts.jf
```
Move `.histo` file to R for plot and estimate genome size. 