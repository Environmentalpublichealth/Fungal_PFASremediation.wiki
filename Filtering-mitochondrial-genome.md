Get D.squalens mitochondrial genomes from JGI. Change the headers for specific strains. 

```bash
# Build blast database
module load GCC/11.2.0  OpenMPI/4.1.1 BLAST+/2.12.0
cd /scratch/user/jialiyu/PFAS/genomes/mitogenome
makeblastdb -in Dsq_mitogenomes.fasta -dbtype nucl
# run Blast
cd /scratch/user/jialiyu/PFAS/genomes/assemblyS7_July2022/filterMito
blastn -query ../DsqS7.assembly.v1.fasta -out ./blast_mito.tsv -evalue 1e-10 -db ../../mitogenome/Dsq_mitogenomes.fasta -outfmt 6
```

S12 genome BLAST against P.variotii mitochondria, one contig entirely matched! We separate nuclear genome and mitochondrial genome. Create two lists containing eight chromosome headers and one mitochondrial header.
```bash
module load GCC/10.2.0
module load seqtk
seqtk subseq ONT.pilon.contigs.fasta header.list > S12_ONT.pilon.chr.fasta
seqtk subseq ONT.pilon.contigs.fasta mt_header.list > S12_ONT.pilon.mt.fasta
```