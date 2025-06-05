# Preparing a CpHMD system of a peptide and membrane. 

In this tutorial, we will learn the steps to prepare a CpHMD simulation using a peptide in a membrane system. We will be using the CHARMM36m force field in our simulations of a glu pentapeptide system, with its termini capped, in a POPC/POPG mixture membrane. 

This tutorial assumes you are already in possession of a protein pdb and a pdb with the membrane system hydrated (obtained from CHARMM-GUI). 


We discuss 3 main topics in this tutorial: 
1. [System building, minimization, and initialization](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-with-membrane#system-building-minimization-and-initialization)

   1.1 [Getting CpHMD container](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-with-membrane/_edit#-getting-the-cphmd-container-into-your-running-directory)

   1.2 [Peptide Preparation](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-with-membrane/getting-the-cphmd-container-into-your-running-directory)

   1.2 [Prepare Peptide](https://github.com/mms-fcul/CpHMD-container/wiki/Protein-with-membrane/_edit#-getting-the-cphmd-container-into-your-running-directory)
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


--------------------------------------------
### &emsp; <u>Membrane Preparation</u>



--------------------------------------------
### &emsp; <u>Minimization and Initialization</u>

#### 1. Building the system index file.

> [!WARNING]
> -- warning that index needs to have Protein with all the solute in it (Protein, membrane, drug, molecule, etc) --



# 2. CpHMD settings and starting your simulation! 

# 3. CpHMD result analysis 
