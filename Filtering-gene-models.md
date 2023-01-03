We do two steps of gene filtering

First, filtering based on the gene structure.

### Structural filtering - gFACs
I used the program [gFACs](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6818179/), designed for eukaryotes. It removes overlapping genes, and keeps one transcript isoform per gene. 
```bash
$SCRATCH/gFACs/gFACs.pl \
-f braker_2.1.5_gtf \
--statistics \
--min-CDS-size 100 \
--unique-genes-only \
--fasta repeatmasker_repeatscout/S12_ONT.pilon.chr.fasta.masked \
--rem-genes-without-start-and-stop-codon \
--rem-all-incompletes \
--get-fasta-without-introns \
--get-protein-fasta \
--create-gff3 \
-p braker_filtered \
-O gFACs/ \
Braker2/augustus.hints.gff3
```
I tried `braker.gff3` first, but the program does not recognized Braker 2.6 format. Use augustus output instead. 

```txt
Before gFACs, 11073 genes. 
STATS:
Number of genes:	10646
Number of monoexonic genes:	1991
Number of multiexonic genes:	8655
```

Next, from the gFACs filtered genes, we do functional filtering, follow the JGI genome annotation pipeline. 
### Functional filtering
I BLAST proteins against Uniprot and NCBI nr databases to find protein homology. 
```bash
## BLASTP against uniprot
module load GCC/11.2.0  OpenMPI/4.1.1
module load BLAST+/2.12.0

blastp -query gFACs/braker_filtered_genes.fasta.faa -db /scratch/data/bio/blastdb-2022.10.27/swissprot \
-evalue 1e-5 \
-outfmt "6 qseqid sseqid pident qlen length evalue bitscore" \
-max_target_seqs 1 -num_threads 20 \
-out gFACs/BLAST.uniprot.tsv
```
Takes ~ 30 min, Swissprot database is small, I do blastp again for NCBI nr database but it takes too long. I changed to a fast BLAST tool diamond instead.
```bash
module purge
module load GCC/11.2.0
module load DIAMOND/2.0.15

diamond blastp -q gFACs/braker_filtered_genes.fasta.faa -d /scratch/data/bio/diamond/nr \
--evalue 0.00001 \
--outfmt 6 qseqid sseqid pident qlen length evalue bitscore \
--max-target-seqs 1 \
--threads 20 \
--out gFACs/BLAST.nr.tsv \
--tmpdir $TMPDIR
```
Takes ~ 30 min too. 

Take the results and filter through R script to retain gene models with a score > 50 and the hit covers at least 25% of length of the gene models.

A list of filtered genes were generated, one gene ID per line. A total of 10,490 genes are included. Proteins from these genes were extracted:
```bash
module load GCC/10.2.0
module load seqtk
seqtk subseq braker_filtered_genes.fasta.faa filtered_geneID.tsv > braker_filtered_function_filtered.genes.faa
```
Check number of genes
```bash
grep -c '>' braker_filtered_function_filtered.genes.faa
#10490
```
Do the same for CDS, gff files