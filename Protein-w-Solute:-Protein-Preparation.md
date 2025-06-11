The first step of every CpHMD preparation is fairly similar and lies in the preparation of the protein we are going to simulate. 

In this tutorial, we will be starting from the structure of a beta glucosidade (Bglu) with an inhibitor (PNW) from the PDB id: 3ai0.
Since the inhibitor will be treated as an include and will not be added natively to the force field, we are going to treat the protein separately from the solute.


## 1. Getting the CpHMD container into your directory

The first step of the CpHMD workflow is naturally getting the container from the git into your home. The CpHMD container is disseminated in the form of GitHub releases. As such, you either download the container from [Download link](https://github.com/mms-fcul/CpHMD-container/releases/latest/download/CpHMD.sif) or by doing:

```
wget https://github.com/mms-fcul/CpHMD-container/releases/latest/download/CpHMD.sif
```

## 2. Obtaining the system pdb and cleaning the protein.

After having the container ready in your folder, the next step is to obtain the protein structure into your folder in the form of a .pdb 

For the purpose 

If your starting structure already has your solute within the protein 



Sometimes, these structures come with other unrelated molecules/features, so it is <ins><b>required that you strip your pdb of these non-parameterized molecules (water, solutes, solvents) and clean up possible anisotropies</ins></b>. 

The resulting file (HEWL.pdb) should be a clean protein structure only containing its amino acid structure.


>[!warning]
>For protein with termini uncapped (N-ter and C-ter exposed), the current code is restricted to have them <ins>**always titrating**</ins>, hence they need to be treated so they are titrating.  
>
> The C-termini need to have any O2; OXT ;OT2 atoms removed from the starting pdb. These will be created in the pdb2gmx step with the correct CpHMD termini block. 


With this clean pdb (HEWL.pdb), the next step to perform is to convert the amino acids from their regular naming into the CpHMD compliant naming. 

CpHMD includes tautomers for each each state of the titratable amino acids, for example, an aspartic acid instead of being called ASP as regular force fields, it retains the first two letters and the third is the tautomer numbering, making the array AS0, AS1, AS2, AS3 and AS4. 

This comes from the titratable carboxylic acid of the side chain having 4 different positions where protonation can occur (2 per each Oxygen atom with hydrogen facing forward or backward - AS0-3) and one state with no protonation (AS4).

To prepare your pdb, the container already has an app that reads your pdb file and exchanges the amino acids of your choice to the CpHMD nomenclature. This tool is called pdb2cphmd and can be called like so:

```
singularity run --app pdb2cphmd CpHMD.sif [-h for help] -p <pdb file> \
-f <force-field (G54a7pH;CHARMM36pH;Amber14SBpH)> \
-r  <residue names to change for CpHMD - ASP GLU HIS, etc>

in this tutorial we used: 

singularity run --app pdb2cphmd CpHMD.sif -p HEWL.pdb -f GROMOS -r ASP GLU LYS TYR HIS
```

This bash script will run over your starting pdb structure and change the given amino acid names into their CpHMD compatible form. This script will output a file named after your initial file with the suffix "_CpHMD.pdb".

Additionally, the script will copy the chosen force field from the container into your base directory. This will enable the future treatment of the molecules with the CpHMD compatible force field.

>[!Note]
>Any user modified/created residue on the pdb, will not be present in the force field.
>To add a custom residue/molecule to the CpHMD simulation, one must implement that residue block into the force field created from the pdb2cphmd app.

----------------------------------------------------------
<img align="left" height="30" src="https://i.imgur.com/fPSHwV7.png">[[Previous Step|https://github.com/mms-fcul/CpHMD-container/wiki/Protein-with-solute-as-include]]
<div align="right"><img align="right" height="30" src="https://i.imgur.com/6yFVJuJ.png">[[Next Step|https://github.com/mms-fcul/CpHMD-container/wiki/Protein-in-Solution:-System-Construction]]</div>