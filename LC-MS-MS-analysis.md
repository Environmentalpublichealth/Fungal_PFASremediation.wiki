Raw files stored at `/scratch/user/jialiyu/projects/PFAS/proteomics_S12_July2023/rawdata/20231219`, and the group folder '/scratch/group/biosynlab/jyu/S12_proteomics_RawData/'. 

## Raw file convert
```bash
module load Mono
cd /scratch/user/jialiyu/projects/PFAS/proteomics_S12_July2023/rawdata/20231219
mkdir mzML
mono $SCRATCH/software/ThermoRawParser1.4.2/ThermoRawFileParser.exe -d=./ -o=mzML/ -f=2
```
Convert mzML to mzXML
```bash
module load OpenMS
cd mzML
FileConverter -in /path/to/input/MSfile.mzML -out /path/to/output/MSfile.mzXML
```

## Generate index file
```bash
/scratch/group/biosynlab/software/crux-4.1.Linux.x86_64/bin/crux tide-index --decoy-format protein-reverse S12_contaminations.fasta Crux_idx/ --overwrite T --mods-spec C+57.02146 --missed-cleavages 1
```

Run everything in one batch
```bash
module load Mono
module load OpenMS
file=/scratch/user/jialiyu/projects/PFAS/proteomics_S12_July2023/rawdata/20231219/121723_BL_9.raw
BASE=$(basename $file | sed ''s/.raw//g'')
# convert raw to mzML
mono $SCRATCH/software/ThermoRawParser1.4.2/ThermoRawFileParser.exe -i=$file -o=/scratch/user/jialiyu/projects/PFAS/proteomics_S12_July2023/rawdata/20231219/mzML/ -f=2
# convert mzML to mzXML
FileConverter -in /scratch/user/jialiyu/projects/PFAS/proteomics_S12_July2023/rawdata/20231219/mzML/$BASE.mzML -out /scratch/user/jialiyu/projects/PFAS/proteomics_S12_July2023/rawdata/20231219/mzML/$BASE.mzXML

# run prolucid
module load Java

java -Xmx2560M -jar /scratch/user/jialiyu/software/prolucid13/ProLuCID1_3.jar \
/scratch/user/jialiyu/projects/PFAS/proteomics_S12_July2023/rawdata/20231219/mzML/$BASE.mzXML \
./search.xml 2

```
It takes forever to run because we have over 200 million MS each file. The algorithm could not get everything done in a timely manner. I switch to another program crux, which used Sequest scoring and optimized it in the way to recover the highest number of proteins.

## Entire Search pipeline with Crux
```bash
#!/bin/bash
##ENRONMENT SETTINGS; CHANGE WITH CAUTION
#SBATCH --export=NONE                #Do not propagate environment
#SBATCH --get-user-env=L             #Replicate login environment

##NECESSARY JOB SPECIFICATIONS
#SBATCH --job-name=TideSearch       #Set the job name to "JobExample1"
#SBATCH --time=08:00:00              #Set the wall clock limit to 1hr and 30min
#SBATCH --ntasks=10                   #Request 1 task
#SBATCH --nodes=1
#SBATCH --mem=16G                  #Request 8G per node
#SBATCH --output=out.%j      #Send stdout/err to "out.[jobID]"

module load Mono
module load OpenMS

for file in /scratch/user/jialiyu/projects/PFAS/proteomics_S12_July2023/rawdata/20231219/*.raw

do
BASE=$(basename $file | sed ''s/.raw//g'')

# convert raw to mzML
mono $SCRATCH/software/ThermoRawParser1.4.2/ThermoRawFileParser.exe -i=$file -o=/scratch/user/jialiyu/projects/PFAS/proteomics_S12_July2023/rawdata/20231219/mzML/ -f=2
# convert mzML to mzXML
FileConverter -in /scratch/user/jialiyu/projects/PFAS/proteomics_S12_July2023/rawdata/20231219/mzML/$BASE.mzML -out /scratch/user/jialiyu/projects/PFAS/proteomics_S12_July2023/rawdata/20231219/mzML/$BASE.mzXML


/scratch/group/biosynlab/software/crux-4.1.Linux.x86_64/bin/crux tide-search \
--compute-sp T \
--concat T \
--precursor-window 50 \
--mz-bin-width 1.0005079 \
--spectrum-parser mstoolkit \
--num-threads 10 \
--exact-p-value T \
--isotope-error 1 \
--min-peaks 5 \
--use-neutral-loss-peaks T \
--max-precursor-charge 9 \
--overwrite T \
--output-dir $BASE /scratch/user/jialiyu/projects/PFAS/proteomics_S12_July2023/rawdata/20231219/mzML/$BASE.mzML ../../database/Crux_idx/

/scratch/group/biosynlab/software/crux-4.1.Linux.x86_64/bin/crux percolator --test-fdr 0.1 --train-fdr 0.1 --search-input concatenated --output-dir $BASE $BASE/tide-search.txt --overwrite T

/scratch/group/biosynlab/software/crux-4.1.Linux.x86_64/bin/crux spectral-counts $BASE/percolator.target.psms.txt --output-dir $BASE/ --measure RAW --protein-database ../../database/S12.fa --overwrite T --threshold 0.1
done
```
Each sample has a folder to stored intermediate files and output files. Final output is raw spectral count for each identified protein. Downstream process including normalization, imputation and differential expression analysis are done in R using bioconductor package 'DEP'.

