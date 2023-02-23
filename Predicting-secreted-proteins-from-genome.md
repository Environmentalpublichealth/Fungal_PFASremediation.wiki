Secretome annotation is following [Pellegrin et al 2015](http://dx.doi.org/10.3389/fmicb.2015.01278).

All analyses stored at `$SCRATCH/PFAS/genomes/Secretome_prediction_Feb2023` on Grace.

### Predict proteins contain signal peptides
We will use [SignalP 6.0](https://github.com/fteufel/signalp-6.0/blob/main/installation_instructions.md) under CPU mode. It takes protein sequence fasta file as input. I run it with the default setting.
```bash
ln -s ../annotationS12_Nov2022/gFACs/braker_filtered_function_filtered.genes.faa S12_proteins.fa # symbolic link the protein files to the working directory.

# load SignalP
module load GCC/11.2.0  OpenMPI/4.1.1
module load SignalP/6.0g.fast

signalp6 -h # get help page

export FAST_MODEL_PATH=/scratch/user/jialiyu/signalp6_fast/signalp-6-package/models/distilled_model_signalp6.pt

signalp6 --fastafile S12_proteins.fa \
--organism eukarya \
--output_dir SignalP_results \
--format txt \
--write_procs 8
```
