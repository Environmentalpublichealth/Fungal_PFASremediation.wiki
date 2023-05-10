# Installation
Follow the manuscript in https://github.com/sguizard/DensityMap/tree/master

The only dependency is gd-svg-perl. Install it through conda
```bash
conda create -n densitymap
conda activate densitymap
conda install -c bioconda perl-gd-svg
```
When in this conda environment, the program should be run directly with the installed perl version. 

```bash
perl DensityMap.pl -h
# Can't load '/opt/anaconda3/envs/densitymap/lib/site_perl/5.26.2/darwin-thread-multi-2level/auto/GD/GD.bundle' for module GD:  dlopen(/opt/anaconda3/envs/densitymap/lib/site_perl/5.26.2/darwin-thread-multi-2level/auto/GD/GD.bundle, 0x0001): Library not loaded: @rpath/libwebp.6.dylib
#  Referenced from: /opt/anaconda3/envs/densitymap/lib/site_perl/5.26.2/darwin-thread-multi-2level/auto/GD/GD.bundle
#  Reason: tried: '/opt/anaconda3/envs/densitymap/lib/libwebp.6.dylib' (no such file), #'/opt/anaconda3/envs/densitymap/lib/site_perl/5.26.2/darwin-thread-multi-2level/auto/GD/../../../../../libwebp.6.dylib' (no such file), #'/opt/anaconda3/envs/densitymap/lib/libwebp.6.dylib' (no such file), '/opt/anaconda3/envs/densitymap/lib/site_perl/5.26.2/darwin-thread-#multi-2level/auto/GD/../../../../../libwebp.6.dylib' (no such file), '/opt/anaconda3/envs/densitymap/lib/libwebp.6.dylib' (no such file), #'/opt/anaconda3/envs/densitymap/bin/../lib/libwebp.6.dylib' (no such file), '/opt/anaconda3/envs/densitymap/lib/libwebp.6.dylib' (no such #file), '/opt/anaconda3/envs/densitymap/bin/../lib/libwebp.6.dylib' (no such file), '/usr/local/lib/libwebp.6.dylib' (no such file), #'/usr/lib/libwebp.6.dylib' (no such file) at /opt/anaconda3/envs/densitymap/lib/5.26.2/darwin-thread-multi-2level/DynaLoader.pm line 197.
```
It is trying to find `libwebp.6.dylib` but it is a `libwebp.7.dylib` in the lib directory. Then I change symbolic link to 6.
```bash
mv /opt/anaconda3/envs/densitymap/lib/libwebp.dylib /opt/anaconda3/envs/densitymap/lib/libwebp.6.dylib
```
Now, run the help command, it prints out a help page! 

# Modify the gff3 
The program only accept gff3 format and it has to match the way it wants. 

chromosome IDs in the gene gff3 file is unsorted, and it is missing chromosome sizes. 

Sort the gff3 first
```bash
sort -k1,1V -k4,4n -k5,5rn -k3,3r S12.function_filtered.genes.gff3 > S12.function_filtered.genes.sorted.gff3
```
Add the contig size information on top of the sorted gff3 to include this information:
```txt
##sequence-region tig00000001_pilon 1 7430297
##sequence-region tig00000002_pilon 1 5052371
##sequence-region tig00000003_pilon 1 4863333
##sequence-region tig00000004_pilon 1 4445713
##sequence-region tig00000005_pilon 1 3640309
##sequence-region tig00000006_pilon 1 4385898
##sequence-region tig00000007_pilon 1 3963365
##sequence-region tig00000008_pilon 1 2763582
```
Re-order the size and gene annotation, all chromosomes have to start with the size first
```bash
grep -w 'tig00000001_pilon' S12.function_filtered.genes.sorted.gff3 > S12.function_filtered.genes.sorted.fixed.gff3
```