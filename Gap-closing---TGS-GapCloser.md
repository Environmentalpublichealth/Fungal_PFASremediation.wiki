[GapCloser](https://github.com/BGI-Qingdao/TGS-GapCloser) fills gaps of genome scaffolds.

```bash
module load GCC/10.2.0
module load TGS-GapCloser/1.0.1
module load Racon/1.4.21
TGS-GapCloser.sh --scaff ../samba/S7.ctg.fa.scaffolds.fa \
--reads ../../rawdata/S7/demultiplexed/RESUB-A.subreads.fasta \
--output S7 \
--racon /sw/eb/sw/Racon/1.4.21-GCCcore-10.2.0/bin/racon \
--tgstype pb
```
default uses 16 threads. 