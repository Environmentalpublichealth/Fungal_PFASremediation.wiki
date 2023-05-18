analysis is stored at `$SCRATCH/PFAS/genomes/assemblyS12_Nov2022`. Use the pipeline modified from [this tutorial](https://bioinformaticsworkbook.org/phylogenetics/reconstructing-species-phylogenetic-tree-with-busco-genes-using-maximum-liklihood-method.html)

## Run BUSCO on genome data
Collect Paecilomyces genome sequences summarized in https://doi.org/10.3390/jof9030285. One genome JAGJCD000000000.1 was removed by NCBI due to contaminations.

Download all genomes from GenBank and stored at `$SCRATCH/PFAS/genomes/assemblyS12_Nov2022/Genbank`.

Run BUSCO using fungi orthDB on all genomes including S12. 
```bash
module load GCC/10.2.0 OpenMPI/4.0.5 BUSCO/5.1.2

threads=$SLURM_CPUS_PER_TASK

busco_mode='genome'                 # genome, transcriptome, proteins
busco_lineage='/scratch/user/jialiyu/PFAS/genomes/assemblyS12_Nov2022/lineages/fungi_odb10/'         # Download the correct lineages from BUSCO lineage databases.
download_path='./'    # use this if database is available

# use offline when lineage is downloaded
for file in Genbank/*
do
genome_file=$file
baseID=$(basename $file | sed 's/.1.fsa_nt//g')
out_prefix="out_busco_${baseID}"
busco --offline --in $genome_file --mode $busco_mode --cpu $threads --lineage $busco_lineage --out $out_prefix --download_path $download_path
done
```

## Process BUSCO results
Obtain BUSCO IDs from each genome and filter
```bash
mkdir busco_out_all
mv out_busco_* busco_out_all/

# grab busco IDs from busco outputs from each genome
for file in $(find . -name "full_table.tsv"); do
grep -v "^#" ${file} | awk '$2=="Complete" {print $1}' >> complete_busco_ids.txt;
done
# filter out IDs only present in less than 3 genomes
sort complete_busco_ids.txt |uniq -c > complete_busco_ids_with_counts.txt
awk -v val=2 '$1 > val {print $2}' complete_busco_ids_with_counts.txt > final_busco_ids.txt
# we got 753 IDs
```
Extract protein sequences from each genome from the given BUSCO IDs
```bash
mkdir -p busco_aa
for dir in out_busco_*/run_; do
  sppname=$(basename $(dirname $dir) | sed 's/out_busco_//g');
  for file in ${dir}/busco_sequences/single_copy_busco_sequences/*.faa; do
    filename=$(basename $file)
    cp $file busco_aa/${sppname}_${filename}
    sed -i 's/^>/>'${sppname}'|/g' busco_aa/${sppname}_${filename}
  done
done
```
This command takes some time to copy and edit the faa files. 

Then we only use the sequences from the final IDs and combine the same gene from all species into one file. We don't need the copied sequence files any more and can delete them.
```bash
cd busco_aa
while read line; do
cat *_${line}.faa >> ${line}_aa.fasta;
done<../final_busco_ids.txt
# count the aa.fasta file number
ls *aa.fasta | wc # print 753 - the correct number
# Then we can remove the individual sequence files
rm *faa
```
## Run sequence alignment for each gene
```bash
#!/bin/bash
#SBATCH --export=NONE               # do not export current env to the job
#SBATCH --job-name=clustalo         # job name
#SBATCH --time=8:00:00           # max job run time
#SBATCH --nodes=1                   # total number of nodes for job
#SBATCH --cpus-per-task=8           # CPUs (threads) per command
#SBATCH --mem=16G                  # total memory
#SBATCH --output=stdout.%x.%j       # save stdout to file
#SBATCH --error=stderr.%x.%j        # save stderr to file

mkdir MSA
module load icc/2018.3.222-GCC-7.3.0-2.30  impi/2018.3.222
module load Clustal-Omega/1.2.4
for file in busco_aa/*fasta
do
base=$(basename $file | sed 's/_aa.fasta//g')
clustalo -i $file -o MSA/${base}_MSA.fa -v --outfmt=fa --threads=8
done
```
## Build gene trees
```bash
module load iccifort/2019.5.281 impi/2018.5.288 RAxML/8.2.12-hybrid-avx2

model='GTRGAMMA'                # see manual for many available options
algorithm='a'                   # see manual for many available options
p_seed=12345                    # random seed for parsimony inferences
num_runs=100                    # number of alternative runs on distinct starting trees

mpi_threads=$(( $SLURM_JOB_NUM_NODES * $SLURM_NTASKS_PER_NODE ))    # number of raxmlHPC commands across all nodes
perhost=$SLURM_NTASKS_PER_NODE  # number of raxmlHPC commands per node
pthreads=$SLURM_CPUS_PER_TASK   # number of threads per raxmlHPC command

########## OUTPUTS #########
working_dir=`pwd`/working_singlenode            # RAxML only accepts absolute path names, not relative ones
[ -d $working_dir ] || mkdir $working_dir       # make working_dir if it doesn't exist

################################### COMMANDS ###################################
mkdir RAxML
for file in MSA/*
do
sed -i 's/|.*//g' $file
input_dna_phy=$file
base=$(basename $file | sed 's/_MSA.fa//g')
output_suffix="${base}-bestTree"
mpiexec -perhost $perhost -np $mpi_threads raxmlHPC -T $pthreads -m $model -p $p_seed -s $input_dna_phy -N $num_runs -n $output_suffix -w $working_dir
mv $working_dir/RAxML_bestTree.${base}-bestTree RAxML
rm $working_dir/*bestTree.RUN.*
done
```
This takes more than 24 hrs to finish. Count the file number in `RAxML` to see if all gene generated a tree file.
```bash
ls RAxML/ | wc
#    753     753   27709
```
Merge all gene trees to a single file
```bash
cat RAxML/* > busco_genes_ML.tree
```
Generate a species tree using [ASTRAL](https://www.ncbi.nlm.nih.gov/pubmed/25161245). 
```bash
# install ASTRAL following the instruction. Download the zip file and decompress it. It should be ready to use.
# ASTRAL runs with java, we need to load java 
module load Java
java -jar $SCRATCH/Astral/astral.5.7.8.jar --input busco_genes_ML.tree --output busco_genes_ASTRAL_spp.tree
```
A species tree file is generated and we visualize the file in R.