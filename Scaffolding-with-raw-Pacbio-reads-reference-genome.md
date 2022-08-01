```bash
cd $SCRATCH/PFAS/genomes/assemlyS7_July2022
mkdir samba
cd samba
samba.sh -r ../wtdbg2/S7.ctg.fa -q ../../rawdata/S7/demultiplexed/RESUB-A.subreads.fasta -d pbclr -t 4
```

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