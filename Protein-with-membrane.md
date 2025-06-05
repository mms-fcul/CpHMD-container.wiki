# Preparing a CpHMD system of a peptide and membrane. 

In this tutorial, we will learn the steps to prepare a CpHMD simulation using a peptide in a membrane system. We will be using the CHARMM36m force field in our simulations of a glu pentapeptide system, with its termini capped, in a POPC/POPG mixture membrane. 

This tutorial assumes you are already in possession of a file with the protein structure (typically a pdb) and a file with the membrane system hydrated (obtained from CHARMM-GUI). In this tutorial, we assume the membrane lipids are not included in the force field but as external .itp, therefore, they will be treated as includes in the topology file.  


<u>**We discuss 3 main topics in this tutorial: **</u>
1. [System building, minimization, and initialization](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-with-membrane#system-building-minimization-and-initialization)

   1.1 [Getting CpHMD container](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-with-membrane/getting-the-cphmd-container-into-your-running-directory)

   1.2 [Peptide Preparation](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-with-membrane/peptide-preparation)

   1.3 [Membrane Preparation](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-with-membrane/membrane-preparation)
2. [CpHMD setup and simulation](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-with-membrane#cphmd-setup-and-simulation)
3. [CpHMD analysis](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-with-membrane#cphmd-analysis)


# 1. System building, minimization, and initialization. 

### &emsp; <u>Getting the CpHMD container into your running directory</u>

The first step of the CpHMD workflow is naturally getting the container from the git into your home. The CpHMD container is disseminated in the form of github releases. As such, you either download the container from [Download link](https://github.com/mms-fcul/CpHMD-container/releases/latest/download/CpHMD.sif) or by doing:
```
wget https://github.com/mms-fcul/CpHMD-container/releases/latest/download/CpHMD.sif
``` 
--------------------------------------------
### &emsp; <u>Peptide Preparation</u>

#### &emsp; i. Preparing your peptide pdb file to be compliant with CpHMD nomenclature.

> [!WARNING]
>This preparation assumes the protein has both termini capped. If the termini are uncapped an extra step is required on the **c-termini**, making sure only one Oxygen is present with the name "O". All O2;OXT;OT2 and alike need to be removed for the success of the treatment.

Since CpHMD has its own version of titratable amino acids, it is required to adjust your starting pdb file with the correct naming. 
This is mainly due to CpHMD including tautomers for each state of the titratable amino acids, in example, an aspartic acid instead of being called ASP as regular force fields, it retains the first two letters and the third is the tautomer numbering, making the array AS0, AS1, AS2, AS3 and AS4. There are 4 different states with positions to protonate a carboxylic acid (AS0-3) and one state with no protonation (AS4). 

To prepare your pdb, the container already has an app that reads your pdb file and exchanges the amino acids of your choice to the CpHMD nomenclature. This tool is called pdb2cphmd and can be called like so: 

```
singularity run --app pdb2cphmd CpHMD.sif [-h for help] -p <pdb file> \
-f <force-field (G54a7pH;CHARMM36pH;Amber14SBpH)> \
-r  <residue names to change for CpHMD - ASP GLU HIS, etc>
```

This bash script will run over your starting pdb structure and change the given amino acid names into their CpHMD compatible forms. This script will **output a file named after your initial file with the suffix "_CpHMD.pdb".** 

Additionally the script will copy the chosen force field from the container into your base directory. This will enable the future treatment of the molecules with the CpHMD compatible force field. 

>[!Note]
> Any user modified/created residue on the pdb, will not be present in the force field. 
>
>To add a custom residue/molecule to the CpHMD simulation, one must implement that residue block into the force field created from the pdb2cphmd app. 

#### &emsp; ii. Generating a peptide topology with pdb2gmx.

Having a corrected pdb file of our peptide, we need to build the topology of our molecule for further use. Since the container already carries GROMACS 2024.3, the user can use the container to call the pdb2gmx command. 


```
singularity exec --bind <your current directory> CpHMD.sif gmx pdb2gmx -f ./<your pdb file.pdb> -p out.top -o out.gro -ignh -renum -ter
```

The program will ask you to select the force field to be used, ***which should be the first option (1)*** since the CpHMD compatible FF is present in the folder. Alternatively, you could provide the force field to use with the -ff command, giving the specific force field folder name, G54a7pH for GROMOS, CHARMM36pH for CHARMM36, and Amber14SBpH for AMBER.

Then you will select both the <u>water type</u> and the <u>termini</u> of your system. 


>[!Important]
>If your protein system has uncapped termini you need to take note of what option to give on the termini construction.
>
>If protein termini are ***uncapped***: 
>    When pdb2gmx asks for the termini residue you should select the option <u>CpH+(3) for the N-termini</u> and <u>CpH-(4) for the C-termini</u>.
>
>If the protein termini are ***capped***:
>    You won't need to treat these residues, hence when asked for the termini construction select <u>None</u>.


--------------------------------------------
### &emsp; <u>Membrane Preparation</u>

For the membrane preparation you will need to have: 
- pdb/gro file with hydrated membrane
- topology of that membrane
- itp files with the parameters for the lipids.

#### &emsp; I. Adding the peptide structure to the membrane system

This step consists on adding the peptide obtained in the Peptide Preparation step into the hydrated membrane system. 
To do so you need to open both the peptide gro file from the pdb2gmx and the membrane system in your preferred molecular viewing software (pymol, VMD, etc).

After dragging the peptide into the membrane system box, in the water phase, you should save the complete structure as a new file and then reconvert it back into gro. This will be the gro to be used for the minimization and initialization of the system.

>[!Note]
> If you don't have a GROMACS compilation in your system, you can convert the pdb to gro with the container with:
> ``` singularity run --bind <current directory> CpHMD.sif gmx editconf -f <pdb complete file>.pdb -o <output complete gro>.gro -resnr 1 ```

#### &emsp; II. Completing the peptide topology with membrane information

>[!warning]
> Currently CpHMD only supports 3 letter code residues. Hence, lipids who typically have 4 letter codes need to have their residue name changed on the .itp file to comply with the 3 letter code
>
> This also needs to be changed on the structure file obtained in the previous step, editing the 4 letter lipid name to the chosen 3 letter name

To complete the topology of the peptide obtained in the [Peptide Preparation](), we will need to add the information of the membrane. 

First, the lipid itps should be included in the topology:
```
#include "./CHARMM36pH.ff/.itp"  
```

Secondly, the correct number of molecules of each type in your structure file needs to be corrected in the [ molecules ] section at the end of the topology.

--------------------------------------------
### &emsp; <u>Minimization and Initialization preparation</u>

#### 1. Building the system index file.

> [!WARNING]
> The index of your system needs to have certain group names for CpHMD to work. These will be described below.

Since the Poisson-Boltzmann/Monte Carlo cycle of the CpHMD methodology requires a whole system, without PBC artifacts, it is crucial to provide an index with the following groups: 

- Protein - This group should only have the molecules of the solute, which will be given to the PB/MC calculation, in this case its only the peptide and membrane.

The next 3 groups are mainly used to ensure a correct centering of the membrane in the system box when passing to PB/MC.
- Onetail - This group is only 1 atom, being the last carbon of one of the acyl chains of a single lipid
- Monotail - This group includes all terminal carbons of one of the lipid acyl chains. 
- Bitail - Finally, this group includes all terminal carbons of both the lipid acyl chains.


#### 2. Running minimization and initialization

The following step is to run a minimization of the system followed by an initialization. We will not delve too deep on these steps since those should be accounted for in a regular MD tutorial. 

In case the user does not have a GROMACS compilation, the one provided in the container can be used with: 

```
for CPU:

singularity run --bind <current directory> CpHMD.sif gmx grompp|mdrun (etc) 

for GPU:

singularity run --nv --bind <current directory> CpHMD.sif gmx grompp|mdrun (etc)
```

# 2. CpHMD settings and starting your simulation! 

# 3. CpHMD result analysis 
