# Install LongQC via conda
```bash
module load Anaconda3/2020.07
conda create -n longqc python=3.7
source activate longqc
conda install -c bioconda longqc
```
Some required packages are not available for python 3.8. Try python 3.7 when creating a new environment. Refer to [developer's github](https://github.com/yfukasawa/LongQC). Keep getting the same error:
```txt
UnsatisfiableError: The following specifications were found to be incompatible with each other:

Output in format: Requested package -> Available versions

Package __glibc conflicts for:
@|@/linux-64::__glibc==2.17=0
@/linux-64::__glibc==2.17=0
```
Try different versions of python but still get the same error. Use fastqc instead. 
# Run FastQC on the HiFi Pacbio raw data
Start an interactive node
```bash
srun --nodes=1 --ntasks-per-node=4 --mem=2G --time=01:00:00 --pty bash -i
```
Analysis output files stored in `assemblyS7_July2022`.     
```bash
cd /scratch/user/jialiyu/PFAS/genomes/assemblyS7_July2022
module load FastQC/0.11.9-Java-11
mkdir fastQC
fastqc -o fastQC -f fastq -t 4 -d $SCRATCH/tmp ../../genomes/rawdata/S7/demultiplexed/RESUB-A.subreads.fastq.gz
```
Doesn't really work...not producing quality information. 