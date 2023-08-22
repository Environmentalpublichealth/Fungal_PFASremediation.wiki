Combine the forward and reverse primers as one input sequence and run blast against the CDS. 

```bash
module load BLAST+
blastn -query primer_sets.fasta -db braker_filtered_genes.fasta -outfmt 6 -out primer_blast.out -task "blastn-short" -evalue 1e-1
```