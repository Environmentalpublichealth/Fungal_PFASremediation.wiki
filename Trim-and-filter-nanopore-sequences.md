### QC for nanopore reads
I tried FastQC but did not work, probably due to the long reads. It keeps giving me java OOM error. Instead of doing QC, I decided to do trimming and filtering low quality bases following this repo: https://timkahlke.github.io/LongRead_tutorials/FTR_N.html

To obtain a position to trim, I used this [python script to visualize reads quality](https://gist.githubusercontent.com/wdecoster/7cad6080950fa1e3ae3eaeeac4f6ae4d/raw/b5b6430fe703ad9632d81a8a71c6ccd5808e960d/PerBaseSequenceContentandQuality.py) to plot reads.
```bash
module load GCC/10.3.0  OpenMPI/4.1.1
module load Biopython/1.79
module load Seaborn/0.11.2
python PerBaseSequenceContentandQuality.py ../rawdata/S12_nanopore/all_pass.fastq
```

```bash
module load iccifort/2019.5.281  impi/2018.5.288
module load NanoFilt/2.6.0-Python-3.7.4
NanoFilt –l 500 --headcrop 10 < ../rawdata/S12_nanopore/all_pass.fastq \
| gzip > nanofilt/trimmed_reads.fastq.gz