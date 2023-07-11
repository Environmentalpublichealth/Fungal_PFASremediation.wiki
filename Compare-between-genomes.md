Paecilomyces niveus CO7 shared identical proteins with S12, and phylogenetically same as S12. However, the published CO7 genome is highly fragmented. I scaffold it using S12 assembly to better compare and visualize their comparison.
## Scaffold CO7 
Get CO7 genome assembly and genes GFF file from Mycocosm.
```bash
mkdir assemblyCO7_July2023
cd assemblyCO7_July2023
```
We used RagTag to scaffold it, follow manual: https://github.com/malonge/RagTag

Grace doesn't have RagTag installed, we installed it though conda
```bash
module load Anaconda3/5.3.0
conda create -n ragtag
source activate ragtag
conda install -c bioconda ragtag
```
Then an executive python file `ragtag.py` appears in the environment.
### Run RagTag
Use the chromosome only S12 assembly as reference and CO7 assembly as query.
```bash
ragtag.py scaffold ../ComparativeAnalysis_Jan2023/S12_ONT.pilon.chr.fasta ../ComparativeAnalysis_Jan2023/Bysni1_AssemblyScaffolds.fasta
```
A folder 'ragtag_output' is generated and the intermediate files and output files are saved there. 
```txt
# Results
placed_sequences        placed_bp       unplaced_sequences      unplaced_bp     gap_bp  gap_sequences
409     35023460        177     998994  40100   401
```
Over 90% of the sequences are placed on the 8 chromosomes, L90 = 8. 

### Update gene annotation
The CO7 gff3 file can be updated and coordinated with scaffolded assembly.
```bash
ragtag.py updategff Bysni1_GeneCatalog_genes_20180319.gff ragtag_output/ragtag.scaffold.agp > ragtag_output/ragtag.scaffold.genes.gff
```
10,408 genes out of 10,584 genes were placed.

### SynMap on CoGe
Sign in to CoGe and update both assemblies and their updated annotation. Run Synmap using CDS and get the DagChainer results. We analyzed the results in other programs for visualization. 