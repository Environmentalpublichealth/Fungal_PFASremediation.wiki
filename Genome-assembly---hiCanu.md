```bash
#!/bin/bash
#SBATCH --export=NONE               # do not export current env to the job
#SBATCH --job-name=canu             # job name
#SBATCH --time=01:00:00           # max job run time dd-hh:mm:ss
#SBATCH --ntasks-per-node=1         # tasks (commands) per compute node
#SBATCH --cpus-per-task=20          # CPUs (threads) per command
#SBATCH --mem=128G                  # total memory per node
#SBATCH --output=stdout.%x.%j       # save stdout to file
#SBATCH --error=stderr.%x.%j        # save stderr to file

module load GCCcore/8.3.0 canu/2.1.1-Java-1.8

<<README
    - Canu Tutorial: http://canu.readthedocs.io/en/latest/tutorial.html
README

################################### VARIABLES ##################################
# TODO Edit these variables as needed:

########## INPUTS ##########
pacbio_raw_reads='./ccs/S7raw.ccs.fa'

######## PARAMETERS ########
genome_size='54m'             	    # supported units: g, m, k
stop_on_low_coverage='stopOnLowCoverage=4'  # default 10, using 4 for sample dataset, adjust as needed

########## OUTPUTS #########
prefix='S7'
assembly_directory='S7_canu'

################################### COMMANDS ###################################
# bigmem partition time limit is 2 days

canu useGrid=false -p $prefix -d $assembly_directory genomeSize=$genome_size \
  -pacbio-hifi $pacbio_raw_reads $stop_on_low_coverage
```

Genome assembly quality
```bash
# contigs	1098
Largest contig	905639
Total length	62015071
GC (%)	55.30
N50	76423
N75	40317
L50	191
L75	473
# N's per 100 kbp	0.00
```