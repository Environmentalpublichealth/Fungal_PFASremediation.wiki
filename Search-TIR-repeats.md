Use [MITE-tracker](https://github.com/INTABiotechMJ/MITE-Tracker) to annotate TIR repeats.

No installation needed, clone the repo and use the program in the cloned folder

### Dependencies
* Vsearch
* BLAST+
* biopython
* pandas
pandas and biopython should match the same python version

Load the dependencies. They have to load in order, otherwise the environment get massed up.
```bash
module load VSEARCH
module load pandas
module load biopython
module load BLAST+

# test the program can be run successfully
python MITETracker.py -h

# run the job on S12 genome
python MITETracker.py -g /scratch/user/jialiyu/projects/S12_annotation/S12_ONT.pilon.chr.fasta -w 2 -j S12
```
Outputs are written in `results/S12`