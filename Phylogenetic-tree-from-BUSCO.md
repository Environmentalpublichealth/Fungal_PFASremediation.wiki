analysis is stored at `$SCRATCH/PFAS/genomes/assemblyS12_Nov2022`.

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
cat ??????_${line}.faa >> ${line}_aa.fasta;
done<../final_busco_ids.txt
# count the aa.fasta file number
ls *aa.fasta | wc # print 753 - the correct number
# Then we can remove the individual sequence files
rm *faa
```
## Run sequence alignment for each gene
```bash
```
