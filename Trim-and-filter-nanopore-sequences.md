```bash
mkdir nanofilt

module load iccifort/2019.5.281  impi/2018.5.28
module load NanoFilt/2.6.0-Python-3.7.4
NanoFilt -l 500 -q 12 --headcrop 10 < all_pass.fastq | gzip > nanofilt/trimmed-reads.fastq.gz
```

```bash
module load GCC/10.3.0  OpenMPI/4.1.1
module load Biopython/1.79
module load Seaborn/0.11.2
```