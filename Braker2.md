Use protein hints to predict genes. 
```bash
module load GenomeThreader/1.7.3-Linux_x86_64-64bit
```
Generates error: 'gth: /lib64/libc.so.6: version `GLIBC_2.27' not found (required by gth)'. Cannot fix it without root permission. Then I installed in my conda environment
```bash
module load Anaconda3
conda create -n gth
source activate gth
conda install -c bioconda genomethreader
```
Then the program runs without problem. Several protein sequences has 'x' as stop codon, remove those and run gth on batch:
```bash

module purge
module load Anaconda3
source activate gth

gth -genomic ../repeatMasker1/S7.hifiasm.primary.fasta.masked \
-protein ../Dicsqu_proteins_all.fasta -gff3out \
-skipalignmentout -o gth.aln -force
```
It doesn't do multithreads, will take forever to finish. Use ProtHint instead.
```bash
module load GCC/9.3.0  OpenMPI/4.0.3
module load ProtHint/2.6.0-Python-3.8.2

prothint.py ../repeatMasker1/S7.hifiasm.primary.fasta.masked ../Dicsqu_proteins_all.fasta \
--geneMarkGtf ../genemark.gtf \
--threads 20
```