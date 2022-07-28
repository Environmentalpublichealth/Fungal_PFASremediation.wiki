Use the HiFi only mode to assemble genome
```bash
module load GCC/9.3.0
module load hifiasm/0.16.0

hifiasm -o S7hifiasm -t 20 --write-paf --primary -l0 ../ccs/S7raw.ccs.fa
```