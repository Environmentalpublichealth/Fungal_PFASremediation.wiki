We use [AutoDock Vina](https://autodock-vina.readthedocs.io/en/latest/docking_basic.html) for the docking analysis. 

## Installation
All required packages can be installed in the conda environment. Python version and the conda channels need to be carefully selected. 
```bash
module load miniconda3 # load conda
conda create -n vina python=3.11
```
**Note!** I tried both python3.9 and the latest python3.12, not all packages compatible with them. In python3.12, vina1.2.7 will be installed, but it has rdkit not found error. In python3.9, meeko cannot be installed. The python3.11 can have everything, but vina and meeko are a version older. 

```bash
source activate vina

### install all packages
conda install -c conda-forge numpy swig boost-cpp libboost sphinx sphinx_rtd_theme
conda install -c conda-forge vina
conda install -c conda-forge autogrid
conda install -c conda-forge::molscrub
conda install reduce -c bioconda
pip install meeko
```
Try install each package at once, each package especially vina and autogrid, take a long time to resolve the conflicts in the environment. I tried `conda install meeko`, but there are conflicts, but `pip` works. 

## Prepare molecules
### Prepare ligands and receptors
The protein files can be downloaded from PDB as `.pdb` files, the ligands should be downloaded as `.sdf` files. The PDB structures do not contain hydrogens, to protonated the ligands and receptors, use `reduce` to add H to proteins, use `scrub` from Molscrub to add H to ligands.
```bash
# add H to receptor
reduce -FLIP 2ij2.pdb > 2ij2H.pdb
# add H to ligands
scrub.py PLM_ideal.sdf -o PLM_idealH.sdf
```
Prepare receptors
```bash
mk_prepare_receptor.py -i 2ij2H.pdb -o prep/2ij2H -p -v -g\
--box_size 30 30 30 --box_center 15.190 53.903 16.917
```
Adjust the box center and box size for different receptors and ligands. Box center should be the hypothetical activate site of the binding. Box size can be changed based on the ligand size, for small ligand, 20, medium ligand 25, big ligand 28-30. `-g` is used for the autogrid4 mode to generate affinity maps. 

Prepare ligands
```bash
mk_prepare_ligand.py -i PLM_idealH.sdf -o prep/PLM_H.pdbqt
```
## Docking
There are two docking mode, one is autodock4 forcefield using affinity maps for docking, one vina forcefield using box-center coordinates. Vina is run faster and it is appropriate for quick look or docking hundreds of different ligands like drug discover. autodock4 needs more computing resource and it is more appropriate for research.
### Autodock4 forcefield
```bash
autogrid4 -p 2ij2H_receptor.gpf -l 2ij2H_receptor.glg
vina --ligand prep/PLM_H.pdbqt --maps prep/2ij2H --scoring ad4 --exhaustiveness 32 --out analysis/2ij2_ad4_out_PLM.pdbqt
```
This takes > 10 minutes, can submit batch job to run.

The output pdbqt file can be visualize in Pymol.