```bash
cd $SCRATCH/PFAS/genomes/assemlyS7_July2022
mkdir samba
cd samba
samba.sh -r ../wtdbg2/S7.ctg.fa -q ../../rawdata/S7/demultiplexed/RESUB-A.subreads.fasta -d pbclr -t 4
```