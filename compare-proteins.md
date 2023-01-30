OrthoFinder is used to identify orthologs in the S12, Paecilomyces and related species.

Filtered protein file from each genome is taken and put in the same directory. Paecilomyces genomes were obtained from Mycocosm including:
* [Isaria fumosorosea ARSEF 2679](https://mycocosm.jgi.doe.gov/Corfu1)
* [Purpureocillium lilacinum PLFJ-1](https://mycocosm.jgi.doe.gov/Purli1)
* [Paecilomyces variotii CBS144490 HYG1 v1.0](https://mycocosm.jgi.doe.gov/Paevar_HGY_1)
* [Paecilomyces niveus CO7 v1.0](https://mycocosm.jgi.doe.gov/Bysni1)
* [Paecilomyces variotii CBS 101075 v1.0](https://mycocosm.jgi.doe.gov/Paevar1)
* [Byssochlamys spectabilis No. 5](https://mycocosm.jgi.doe.gov/Byssp1)

### Run OrthoFinder
```bash
module load OrthoFinder
orthofinder -f Paecilomyces/ -t 16
```
Results include a species tree and gene counts in each orthogroups. Use the phylogenetic tree to determine S12 species and it is the closest to Paecilomyces niveus. 

A separated run to identify orthologs between P.niveus CO7 and S12. Output results are analyzed in R. 