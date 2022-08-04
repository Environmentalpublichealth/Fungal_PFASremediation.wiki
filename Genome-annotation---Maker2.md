# Prerequisitions
Download D.squalens EST, protein hits from JGI, a total of four genomes.

Generate repeats hits from RepeatScout and from the database RepetDB.

Generate GeneMark self-trained gene hits from GeneMark-ET.
```bash
module load GCCcore/9.3.0 GeneMark-ET/4.69
gmes_petap.pl --cores 4 --ES --sequence S7.hifiasm.primary.fasta
```
Add the hmm.mod file into `maker_bopts.ctl` and edit the required parameters following the instructions. 

