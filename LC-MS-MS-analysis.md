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


## Run percolator
```bash
/scratch/group/biosynlab/software/crux-4.1.Linux.x86_64/bin/crux percolator --search-input concatenated --overwrite T --output-dir sample1 /path/to/sqt
```
