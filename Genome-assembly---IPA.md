IPA is a pacbio developed tool to assemble genome with HiFi reads. The version on Grace is in SMRT-Link tool `pbcromwell run pb_assembly_hifi`. It takes input of <consensus.xml>. 

Run lima again to generate XML consensus file.
```bash
cd $SCRATCH/ccs
module load SMRT-Link/11.0.0.146107-cli-tools-only
lima S7raw.ccs.bam bc1021.fa S7raw.ccs.xml
```
```bash
module load SMRT-Link/11.0.0.146107-cli-tools-only
pbcromwell run pb_assembly_hifi -e ../ccs/S7raw.ccs.xml.consensusreadset.xml
```
This run takes about 40 min to run. 

OUTPUT:
```txt
	--------------------------------------------------
	|Results from dataset agaricomycetes_odb10        |
	--------------------------------------------------
	|C:53.3%[S:52.9%,D:0.4%],F:2.0%,M:44.7%,n:2898    |
	|1543	Complete BUSCOs (C)                       |
	|1532	Complete and single-copy BUSCOs (S)       |
	|11	Complete and duplicated BUSCOs (D)        |
	|57	Fragmented BUSCOs (F)                     |
	|1298	Missing BUSCOs (M)                        |
	|2898	Total BUSCO groups searched               |
	--------------------------------------------------
```
Combined primary and haplotigs
```txt
	--------------------------------------------------
	|Results from dataset agaricomycetes_odb10        |
	--------------------------------------------------
	|C:71.9%[S:65.9%,D:6.0%],F:2.6%,M:25.5%,n:2898    |
	|2085	Complete BUSCOs (C)                       |
	|1911	Complete and single-copy BUSCOs (S)       |
	|174	Complete and duplicated BUSCOs (D)        |
	|74	Fragmented BUSCOs (F)                     |
	|739	Missing BUSCOs (M)                        |
	|2898	Total BUSCO groups searched               |
	--------------------------------------------------
```