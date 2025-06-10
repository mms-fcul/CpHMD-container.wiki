This tutorial will guide the user on the necessary steps to perform a CpHMD simulation with a <ins>protein in water + a solute treated as an included itp.</ins>

For this system we will be running the B-glucosidase (Bglu) protein with its inhibitor PNW (PDB id: 3ai0) in the GROMOS force field. The workflow highlighted in this tutorial can be transcribed into other force fields.

To get all tutorial files from the container into your directory use:
```
singularity run --app get-tutorials CpHMD.sif
```

### The main topics of this tutorial are as follows: 
1. System building, minimization, and initialization
   1. [Protein preparation](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-w-solu-itp:-Protein-Preparation)
   2. [Solute preparation](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-w-solu-itp:-Solute-Preparation)
   3. [System construction](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-w-solu-itp:-System-Construction)
   4. [Index creation, Minimization and Initialization](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-w-solu-itp:-Index-Creation,-Minimization,-and-Initialization)
2. [CpHMD settings editing](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-w-solu-itp:-CpHMD-settings)
3. [CpHMD simulation](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-w-solu-itp:-CpHMD-simulation)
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
<div align="right"><img align="right" height="30" src="https://i.imgur.com/6yFVJuJ.png">[[Next Step|https://github.com/mms-fcul/CpHMD-container/wiki/Protein-in-Solute:-Protein-Preparation]]</div>
