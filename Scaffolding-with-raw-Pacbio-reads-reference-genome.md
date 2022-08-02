# SAMBA

```bash
module load GCC/10.2.0  OpenMPI/4.0.5 MaSuRCA/4.0.9-Perl-5.32.0
cd $SCRATCH/PFAS/genomes/assemlyS7_July2022
mkdir samba
cd samba
samba.sh -r ../wtdbg2/S7.ctg.fa -d asm -q ../../Dicsq1_AssemblyScaffolds.fasta -t 4
```ls -lh


QUAST output
```txt
# contigs	441
Largest contig	2184390
Total length	44572778
GC (%)	55.43
N50	259304
N75	107340
L50	40
L75	105
# N's per 100 kbp	0.00
```
N50 even decrease from the original assembly...Change to another strategy, using reference genome for scaffolding. 

# LRScaf
First map subreads to the assembly by minimap2
```bash
module purge
module load GCCcore/10.3.0
module load minimap2/2.23
minimap2 -x map-pb ../wtdbg2/S7.ctg.fa ../../rawdata/S7/demultiplexed/RESUB-A.subreads.fasta > aln.mm
```
Load LRScaf
```bash
module load LRScaf/1.1.10-Java-1.8
# To execute Trimmomatic run: java -jar $EBROOTLRSCAF/LRScaf-1.1.10.jar
```
Run LRScaf
```bash
mkdir scaf_out
java -jar $EBROOTLRSCAF/LRScaf-1.1.10.jar -c ../wtdbg2/S7.ctg.fa -a aln.mm -t mm -o scaf_out
```
