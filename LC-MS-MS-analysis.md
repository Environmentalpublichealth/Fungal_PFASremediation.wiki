Raw files stored at `/scratch/user/jialiyu/projects/PFAS/proteomics_S12_July2023/rawdata/20231219`, and the group folder '/scratch/group/biosynlab/jyu/S12_proteomics_RawData/'. 

## Raw file convert
```bash
module load Mono
cd /scratch/user/jialiyu/projects/PFAS/proteomics_S12_July2023/rawdata/20231219
mkdir mzML
mono $SCRATCH/software/ThermoRawFileParser1.4.2/ThermoRawFileParser.exe -d=./ -o=mzML/ -f=2
```
Convert mzML to mzXML
```bash
module load OpenMS
cd mzML
FileConverter -in /path/to/input/MSfile.mzML -out /path/to/output/MSfile.mzXML
```