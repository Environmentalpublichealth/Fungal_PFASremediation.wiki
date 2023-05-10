The filtered gene models are annotated with InterProScan. 

Tried different versions on Grace and with the template batch script, none of them work. Transfer protein sequences to Terra and annotated there. Terra job breaks at preparing output...
```txt
[amqEmbeddedWorkerJmsContainer-6] [uk.ac.ebi.interpro.scan.jms.worker.LocalJobQueueListener:213] ERROR - Execution thrown when attemp
ting to executeInTransaction the StepExecution.  All database activity rolled back.
```
Not sure what happened. I have tested the program worked with one sequence, and my last job with ~17,000 sequences worked. I check the input fasta file but did not find typos or weird characters in it. Then I decided to split the proteome and run each small portion separately to make sure I got outputs. 

The file has one sequence in a line, so it can be simply split by bash script. I made 2,000 sequences per file
```bash
split -l 4000 braker_filtered_function_filtered.genes.fa
```
Six files were generated as `xaa`, `xab`, `xac`, `xad`, `xae`, `xaf`. Double check the files have the correct number of sequences:
```bash
for file in xa*; do grep -c '>' $file; done
#2000
#2000
#2000
#2000
#2000
#490
```
Then submit each file to interproscan to assign gene functions.

### Run EggNog
On terra
```bash
module load eggnog-mapper/2.1.7-foss-2021b
emapper.py -i S12.fa -o S12 --output_dir EggNog --cpu 8 --data_dir /scratch/data/bio/eggnogg-mapper --go_evidence all
```
Run batch job.