Need to use PacBio tools [pbccs](https://ccs.how/).

# Install pbccs via conda
All Pacbio tools are worked under Python2! In Grace, create a new conda environment with anoconda2 and install pbccs.
```bash
cd /scratch/user/jialiyu/PFAS/genomes/assemblyS7_July2022/ccs
module load Anaconda2/5.3.0
conda create -n pbccs
source activate pbccs
conda install -c bioconda pbccs
```
Error!
```txt
CondaUpgradeError: This environment has previously been operated on by a conda version that's newer
than the conda currently being used. A newer version of conda is required.
  target environment location: /scratch/user/jialiyu/.conda/envs/pbccs
  current conda version: 4.5.11
  minimum conda version: 4.8

Update conda and try again.
```
Asked the help desk for help. A `SMRT-Link/10.1.0.119588-cli-tools-only` module has all pacbio tools, use packages from there. [Reference guide](https://urldefense.com/v3/__https://www.pacb.com/wp-content/uploads/SMRT_Tools_Reference_Guide_v10.2.pdf__;!!KwNVnqRv!BnS5Fm2LijkYlHxVuFo01O5ydZNjETe8TNoiAtPWouMvSaVcAIRhu1LXhh3JkSYu0WY5KMh8XcU2T_TZqzx6ug$). Run with a batch script:
```bash
#!/bin/bash
#
##NECESSARY JOB SPECIFICATIONS
#SBATCH --job-name=pbccs
#SBATCH --time=06:00:00
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=24
#SBATCH --mem=48G
#SBATCH --output=Out.%j

module load SMRT-Link/11.0.0.146107-cli-tools-only
ccs --hifi-kinetics --num-threads 24 ../../rawdata/S7/demultiplexed/RESUB-A.Cr54278220620A01.subreads.bam ./S7.ccs.bam
```

## Count read length in bam file
```
module load GCC/11.2.0
module load SAMtools/1.14
samtools view test.bam | awk '{print length($10)}' | head -1000 | sort -u
```
Doesn't seem right....run the same protocol on undemultiplex subreads and demultiplex with lima.
```bash
lima S7raw.ccs.bam adapters_all.fa S7raw.ccs.fa --hifi-preset SYMMETRIC
```
Must use SMRT-link 11.0.0 version.       
Barcodes obtained from pacbio website, adapter sequences are in the `Cr54278220620A01.subreadset.xml` file. `RESUB-A.Cr54278220620A01.subreadset.xml` has the information about which barcode is used for sample A. Use this barcode to extract reads. 68,107 reads were obtained as CCS(HiFi) reads.

Count total bases:
```bash
grep -v ">" S7raw.ccs.fa | wc | awk '{print $3-$1}' # output 897,513,555 - 22x of the genome size
```

To confirm the data is correct, I mapped the reads back to a D.squalens genome
```bash
module load GCCcore/10.3.0
module load minimap2/2.23
minimap2 -ax map-hifi ../../Dicsqu463_1_AssemblyScaffolds.fasta ../ccs/S7raw.ccs.fa > aln.sam
```
Check mapping stats
```bash
module load GCC/11.2.0
module load SAMtools
samtools flagstat aln.sam
```
Samtools output:
```txt
168727 + 0 in total (QC-passed reads + QC-failed reads)
68352 + 0 primary
27334 + 0 secondary
73041 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
163037 + 0 mapped (96.63% : N/A)
62662 + 0 primary mapped (91.68% : N/A)
0 + 0 paired in sequencing
0 + 0 read1
0 + 0 read2
0 + 0 properly paired (N/A : N/A)
0 + 0 with itself and mate mapped
0 + 0 singletons (N/A : N/A)
0 + 0 with mate mapped to a different chr
0 + 0 with mate mapped to a different chr (mapQ>=5)
```