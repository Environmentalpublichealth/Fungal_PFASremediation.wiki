[Jellyfish](https://github.com/gmarcais/Jellyfish/blob/c563885ccaf4960665ffe06889dba169461b49f6/doc/Readme.md) counts K-mers in a genome, we used the two passes method here on the HiFi reads.
```bash
cd /scratch/user/jialiyu/PFAS/genomes/assemblyS7_July2022/jellyfish

module load GCC/11.2.0
module load Jellyfish/2.3.0

jellyfish bc -m 21 -s 100G -t 16 -o homo_sapiens.bc homo_sapiens.fa
jellyfish count -m 21 -s 3G -t 16 --bc homo_sapiens.bc homo_sapiens.fa
```