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