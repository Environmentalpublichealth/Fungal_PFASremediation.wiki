We follow the ONT instruction to assembly nanopore reads and polish with Illumina reads: https://github.com/nanoporetech/ont-assembly-polish

* Run Canu using the script template

### Racon polish
Using nanopore reads to polish canu assembly.

Generate alignment file
```bash
module load GCCcore/10.3.0
module load minimap2/2.23
minimap2 -x ava-ont -t $(CORES) $(CANU_CONTIGS) $(NANOPORE_READS) > $(MINIMAP_OVERLAPS)
```
Run Racon
```bash
module load GCCcore/11.2.0
module load Racon/1.5.0
racon -t $(CORES) $(NANOPORE_READS) $(MINIMAP_OVERLAPS) $(CANU_CONTIGS) > $(RACON_CONTIGS)
```
### Pilon polish
Index genome assembly, and map reads to the contigs with BWA
```bash
module purge
module load GCC/11.2.0  OpenMPI/4.1.1  snakemake/6.10.0
module load SAMtools/1.14  BWA/0.7.17
bwa index $(RACON_CONTIGS)
```
Map Illumina reads to contigs. There is a template BWA batch script.

Run Pilon
```bash
# bam file must be sorted and indexed
module load GCC/11.2.0
module load SAMtools/1.14
samtools sort S12_Racon.bam > S12_Racon_sorted.bam
samtools index S12_Racon_sorted.bam
# run Pilon
module load Pilon/1.23-Java-11
java -Xmx$PILON_MAX_MEM -XX:+UseConcMarkSweepGC -XX:-UseGCOverheadLimit -jar $EBROOTPILON/pilon.jar --threads $threads --genome $RACON_CONTIGS \
		--bam $BWA_BAM --outdir $WDIR --output pilon.contigs
```

Mapping stats
```txt
# Canu
40350510 + 0 in total (QC-passed reads + QC-failed reads)
40344678 + 0 primary
0 + 0 secondary
5832 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
40245114 + 0 mapped (99.74% : N/A)
# Racon
40358826 + 0 in total (QC-passed reads + QC-failed reads)
40344678 + 0 primary
0 + 0 secondary
14148 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
40260368 + 0 mapped (99.76% : N/A)
# Pilon
```