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
* ProtHint breaks in the middle because there is not enough space for the temporary files in the working directory. Get help from the HPRC and set the working directory to $TMPDIR, which creates a folder in /tmp/ in the compute node. Then all the output files are written in there. We have to cp files to the current directory after the prohint scripts. 

```bash
module load GCC/9.3.0  OpenMPI/4.0.3
module load ProtHint/2.6.0-Python-3.8.2

prothint.py \
../repeatmasker_repeatscout/S12_ONT.pilon.chr.fasta.masked \
../fungi/Pvar.proteins.fasta \
--fungus \
--geneMarkGtf GeneMark_ES/genemark.gtf \
--threads 24 \
--workdir $TMPDIR \
--cleanup

cp -r $TMPDIR/* $SCRATCH/PFAS/genomes/annotationS12_Nov2022/prothints
```

**GeneMark license key expires after a year!!** Download the license key from http://exon.gatech.edu/genemark/license_download.cgi. 
* Choose any software and enter email information, then it will take you to the next download page.
* Just download the 64_bit key, no need to download entire software.
* Unzip the `gm_key_64.gz` file and move it to home directory as `.gm_key`
```bash
gunzip gm_key_64.gz
mv gm_key_64 ~/.gm_key
```


## Run Braker2 with the protein hints
Braker needs to optimize parameters of Augustus so the Augustus config directory should be writable. I followed [this instruction](https://researchit.las.iastate.edu/how-run-and-configure-braker) to set up the augustus environment:
```bash
whereis augustus
# augustus: /sw/eb/sw/AUGUSTUS/3.4.0-gompi-2020a-Python-3.8.2/bin/augustus
cd /sw/eb/sw/AUGUSTUS/3.4.0-gompi-2020a-Python-3.8.2/
# copy augustus folders into my own working directory.
cp -r bin /scratch/user/jialiyu/PFAS/genomes/Libraries/
cp -r config/ /scratch/user/jialiyu/PFAS/genomes/Libraries/
cp -r scripts/ /scratch/user/jialiyu/PFAS/genomes/Libraries/
# set environment:
export AUGUSTUS_CONFIG_PATH=/scratch/user/jialiyu/PFAS/genomes/Libraries/config
export AUGUSTUS_BIN_PATH=/scratch/user/jialiyu/PFAS/genomes/Libraries/bin
export AUGUSTUS_SCRIPTS_PATH=/scratch/user/jialiyu/PFAS/genomes/Libraries/scripts
```
Then I tested braker.pl, but still get this error:
```txt
# Sun Aug  7 13:32:42 2022: ERROR: in file /sw/eb/sw/BRAKER/2.1.6-foss-2020a-Python-3.8.2/scripts/braker.pl at line 1710
AUGUSTUS_CONFIG_PATH/species (in this case /scratch/user/jialiyu/PFAS/genomes/Libraries/config/Dicsqualens) is not writeable.
```
I then checked the folder permissions and found they are not writable:
```bash
[jialiyu@grace1 Braker2]$ ls -ld /scratch/user/jialiyu/PFAS/genomes/Libraries/config
# dr-xr-xr-x 7 jialiyu jialiyu 4096 Aug  7 13:30 /scratch/user/jialiyu/PFAS/genomes/Libraries/config
```
So I changed the entire `Libraries` directory with write permission:
```bash
chmod -R 777 /scratch/user/jialiyu/PFAS/genomes/Libraries/
[jialiyu@grace1 Braker2]$ ls -ld /scratch/user/jialiyu/PFAS/genomes/Libraries/config/
# drwxrwxrwx 7 jialiyu jialiyu 4096 Aug  7 13:30 /scratch/user/jialiyu/PFAS/genomes/Libraries/config/
```
Now the augustus setup is good and braker can run!

Submit a batch job to run braker!
```bash
braker.pl --genome=../repeatMasker1/S7.hifiasm.primary.fasta.masked \
--species=Dicsqualens --hints=../GTH/prothint_augustus.gff \
--AUGUSTUS_CONFIG_PATH=/scratch/user/jialiyu/PFAS/genomes/Libraries/config \
--gff3 \
--cores=8 \
--geneMarkGtf=/scratch/user/jialiyu/PFAS/genomes/annotationS7_Aug2022/genemark.gtf
```
Takes about 2 hours.

# Filtering gene models
Use gFACs to filter annotated genes (manual: https://gfacs.readthedocs.io/en/latest/Flags/index.html). It uses bioperl, load the program first:
```bash
module load GCCcore/10.3.0 BioPerl/1.7.8
perl ../../../../gFACs/gFACs.pl -f braker_2.1.5_gtf \
--statistics \
--min-CDS-size 100 \
--unique-genes-only \
--fasta ../repeatMasker1/S7.hifiasm.primary.fasta.masked \
--allowed-inframe-stop-codons 0 \
--rem-genes-without-start-and-stop-codon \
--get-fasta-without-introns --get-protein-fasta \
--create-gff3 -p braker_filtered \
-O ./ \
../Braker2/braker/braker.gtf
```

S12 is annotated with Braker 2.1.6. The brake gtf format somehow miss gene information, only have exons and introns...gFACs cannot recognize it correctly. Instead, gFACs is filtering the augustus gff output. 
```bash
module load GCCcore/10.3.0 BioPerl/1.7.8
perl /scratch/user/jialiyu/gFACs/gFACs.pl -f braker_2.1.5_gtf \
--statistics \
--min-CDS-size 100 \
--unique-genes-only \
--fasta repeatmasker_repeatscout/S12_ONT.pilon.chr.fasta.masked \
--rem-genes-without-start-and-stop-codon \
--rem-all-incompletes \
--get-fasta-without-introns --get-protein-fasta \
--create-gff3 -p braker_filtered \
-O gFACs/ \
Braker2/augustus.hints.gff3
```