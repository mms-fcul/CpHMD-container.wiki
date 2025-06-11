In this tutorial, we will learn the steps to prepare a CpHMD simulation using a peptide in a membrane system. We will be using the CHARMM36m force field in our simulations of a glu pentapeptide system, with its termini capped, in a 100 lipid POPC/POPG mixture membrane in 80:20 proportion.

This tutorial assumes you are already in possession of a file with the protein structure (typically a pdb) and a file with the membrane system hydrated (obtained from CHARMM-GUI). 

In this tutorial, we assume the membrane lipids are not included in the force field but as external .itp, therefore, they will be treated as includes in the topology file.

To get all tutorial files from the container into your directory use:
```
singularity run --app get-tutorials CpHMD.sif
```


### The main topics of this tutorial are as follows: 
1. System building, minimization, and initialization
   1. [Protein preparation](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-w-membrane:-Protein-Preparation)
   2. [Membrane preparation](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-w-membrane:-Membrane-Preparation)
   2. [System construction](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-w-membrane:-System-Construction)
   3. [Index creation, Minimization and Initialization](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-w-membrane:-Index-Creation,-Minimization,-and-Initialization)
2. [CpHMD settings editing](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-w-membrane:-CpHMD-settings)
3. [CpHMD simulation](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-w-membrane:-CpHMD-simulation)
3. CpHMD Analysis

<details>
<summary><h2>Super advanced cheat sheet to run </h2>
</summary>

- First section
1. Get and clean pdb
2. pdb2cphmd | singularity run --app pdb2cphmd CpHMD.sif -p <protein>.pdb -f <force-field> -r <residues to titrate>
3. Gmx pdb2gmx  | singularity exec CpHMD.sif gmx pdb2gmx -f ./<protein>_CpHMD.pdb -p <protein>.top -o <protein>.gro -ignh -renum -ter
4. Gmx editconf (build box)
5. Gmx solvate (solvate box)
7. Gmx Make_ndx | singularity exec CpHMD.sif gmx make_ndx -f <protein>_solv.gro -o index.ndx
8. Minim + init

- Second section
9. Cphmd settings preparation
10. Make sites test
11. run CpHMD | singularity exec --nv --bind $HOME CpHMD.sif /CpHMD/scripts/CpHMD.sh CpHMD-basic.settings
12. Analysis
</details>

<img align="left" height="30" src="https://i.imgur.com/fPSHwV7.png">[[Previous Step|https://github.com/mms-fcul/CpHMD-container/wiki/]]
<div align="right"><img align="right" height="30" src="https://i.imgur.com/6yFVJuJ.png">[[Next Step|https://github.com/mms-fcul/CpHMD-container/wiki/Protein-w-membrane:-Protein-Preparationn]]</div>
