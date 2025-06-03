##  1. Getting the CpHMD container into your running directory

The first step of the CpHMD workflow is naturally getting the container from the git into you home. The CpHMD container is disseminated under the form of github releases. As such you either download the container from [Download link](https://github.com/mms-fcul/CpHMD-container/releases/latest/download/CpHMD.sif) or by doing:
```
wget https://github.com/mms-fcul/CpHMD-container/releases/latest/download/CpHMD.sif
``` 

## 2. Preparing your pdb file to be compliant with CpHMD nomenclature.

Since CpHMD has its own version of titratable amino acids, it is required to adjust your starting pdb file with the correct naming. 
This is mainly due to CpHMD including tautomers for each state of the titratable amino acids, in example, an aspartic acid instead of being called ASP as regular force fields, it retains the first two letters and the third is the tautomer numbering, making the array AS0, AS1, AS2, AS3 and AS4. There are 4 different states with positions to protonate a carboxylic acid (AS0-3) and one state with no protonation (AS4). 

To prepare your pdb, the container already has an app that reads your pdb file and exchanges the amino acids of your choice to the CpHMD nomenclature. This tool is called pdb2cphmd and can be called like so: 

```
singularity run --app pdb2cphmd CpHMD.sif [-h for help] -p <pdb file> \
-f <force-field (G54a7pH;CHARMM36pH;Amber14SBpH)> \
-r  <residue names to change for CpHMD - ASP GLU HIS, etc>
```

This bash script will run over your starting pdb structure and 

