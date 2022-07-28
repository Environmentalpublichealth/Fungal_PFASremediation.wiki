Use the HiFi only mode to assemble genome
```bash
module load GCC/9.3.0
module load hifiasm/0.16.0

hifiasm -o S7hifiasm -t 20 --write-paf --primary -l0 ../ccs/S7raw.ccs.fa
```
Covert output to fasta format
```bash
awk '/^S/{print ">"$2;print $3}' S7hifiasm.p_ctg.gfa > S7.p_ctg.fa
```
Access genome assembly stats
```bash
module load  GCC/9.3.0  OpenMPI/4.0.3
module load QUAST/5.0.2-Python-3.8.2
quast -o ./ S7.p_ctg.fa --threads 4
```

OUTPUT - phased hap1 assembly
```txt
# contigs       456
Largest contig  1104005
Total length    38406934
GC (%)  55.45
N50     121686
N75     64374
L50     77
L75     190
# N's per 100 kbp       0.00
```
OUTPUT - primary assembly
```txt
# contigs	343
Largest contig	1824586
Total length	47590573
GC (%)	55.40
N50	209557
N75	112061
L50	51
L75	126
# N's per 100 kbp	0.00
```
## Assess genome completeness
```bash
module load GCC/10.2.0  OpenMPI/4.0.5
module load BUSCO/5.1.2
busco -i S7.p_ctg.fa -l busco_downloads/lineages/agaricomycetes_odb10 -o busco_out -m genome --offline
```
HPRC has no internet in the compute node, download lineage files first and run with the option `--offline`. 