This tutorial will explain how to use the CpHMD container to perform simulations with stochastic-CpHMD on a <ins>simple protein in water</ins>. We will perform this tutorial with the GROMOS force field using only regular, already parameterized amino acids. 

The system used for this tutorial will be hen egg lysozyme (HEWL) with the PDBid: 3lzt. 
Since no custom molecules will be required, the tutorial will outline all the steps necessary for a basic user to perform CpHMD simulations.

To get all tutorial files from the container into your directory use:
```
singularity run --app get-tutorials CpHMD.sif
```


### The main topics of this tutorial are as follows: 
1. System building, minimization, and initialization
   1. [Protein preparation](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-in-Solution:-Protein-Preparation)
   2. [System construction](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-in-Solution:-System-Construction)
   3. [Index creation, Minimization and Initialization](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-in-Solution:-Index-Creation,-Minimization,-and-Initialization)
2. [CpHMD settings editing](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-in-Solution:-CpHMD-settings)
3. [CpHMD simulation](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-in-Solution:-CpHMD-simulation)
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
<div align="right"><img align="right" height="30" src="https://i.imgur.com/6yFVJuJ.png">[[Next Step|https://github.com/mms-fcul/CpHMD-container/wiki/Protein-in-Solution:-Protein-Preparation]]</div>
