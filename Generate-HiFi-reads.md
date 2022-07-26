Need to use PacBio tools [pbccs](https://ccs.how/).

# Install pbccs via conda
All Pacbio tools are worked under Python2! In Grace, create a new conda environment with anoconda2 and install pbccs.
```bash
cd /scratch/user/jialiyu/PFAS/genomes/assemblyS7_July2022/ccs
module load Anaconda2/5.3.0
conda create -n pbccs
source activate pbccs
conda install -c bioconda pbccs
```
Error!
```txt
CondaUpgradeError: This environment has previously been operated on by a conda version that's newer
than the conda currently being used. A newer version of conda is required.
  target environment location: /scratch/user/jialiyu/.conda/envs/pbccs
  current conda version: 4.5.11
  minimum conda version: 4.8

Update conda and try again.
```
Asked the help desk for conda upgrade. 