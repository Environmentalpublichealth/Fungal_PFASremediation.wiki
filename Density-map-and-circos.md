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

