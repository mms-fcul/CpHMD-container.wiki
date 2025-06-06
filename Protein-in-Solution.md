This tutorial will explain how to use the CpHMD container to perform simulations with stochastic-CpHMD on a simple protein in water. We will perform this tutorial with the GROMOS force field using only regular, already parameterized amino acids. 

The system used for this tutorial will be the hen egg lysozyme (HEWL) with the PDBid: 3lzt. Since no custom molecules will be required, the tutorial will outline all the steps necessary for a basic user to perform CpHMD simulations.

### The main topics of this tutorial are as follows: 
1. [System building, minimization, and initialization](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-with-membrane#system-building-minimization-and-initialization)
   1. [Protein preparation](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-in-Solute:-Protein-Preparation)
   2. [System construction](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-in-Solute:-System-Construction)
   3. [Index creation, Minimization and Initialization](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-in-Solute:-Index-Creation,-Minimization,-and-Initialization)
2. CpHMD settings and simulation
3. CpHMD Analysis


Super advanced cheat sheet
 First section
1. Get and clean pdb (remove ctermini) 
2. Pdb2cphmd
3. Gmx pdb2gmx
4. Gmx editconf (build box)
5. Gmx solvate
6. Gmx genion
7. Gmx Make_ndx
8. Minim + init

2nd section
9. Cphmd settings prep
10. Make sites test
11. Run_cphmd
12. Analysis

<img align="left" height="30" src="https://i.imgur.com/fPSHwV7.png">[[Previous Step|https://github.com/mms-fcul/CpHMD-container/wiki/]]
<div align="right"><img align="right" height="30" src="https://i.imgur.com/6yFVJuJ.png">[[Next Step|https://github.com/mms-fcul/CpHMD-container/wiki/Protein-in-Solute:-Protein-Preparation]]</div>
