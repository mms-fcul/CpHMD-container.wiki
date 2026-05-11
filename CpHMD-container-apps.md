The CpHMD-container has been packaged with several container applications, which aim at providing several tools for users to set up the system and extract crucial information about the method, enabling better usage of our CpHMD framework. 

<details open>

<summary> App index: </summary>

* [[pdb2gmx|https://github.com/mms-fcul/CpHMD-container/wiki/CpHMD-container-apps#pdb2gmx]]
* [[extract-[files type]|https://github.com/mms-fcul/CpHMD-container/wiki/CpHMD-container-apps#extract-files-type]]
* [[add-mol-db|https://github.com/mms-fcul/CpHMD-container/wiki/CpHMD-container-apps#add-mol-db]]
* [[get-settings|https://github.com/mms-fcul/CpHMD-container/wiki/CpHMD-container-apps#get-settings]]
* [[make-sites|https://github.com/mms-fcul/CpHMD-container/wiki/CpHMD-container-apps#make-sites]]
* [[protonation|https://github.com/mms-fcul/CpHMD-container/wiki/CpHMD-container-apps#protonation]]

</details>

-----------------------------------------------------------------
## pdb2cphmd

The <u>_**pdb2cphmd**_</u> app is a command that converts the user's PDB file from a regular PDB naming scheme into the CpHMD-compliant scheme. 

In CpHMD, the regular amino acids have been parameterized with all possible **protonation tautomers**, which are tested for the highest probability state in the PB/MC cycle. To recognize all tautomers, the titratable amino acids are named with two characters followed by a tautomer number, ex: ASP becomes AS0-4 for all 5 tautomers in aspartic acid, 4 hydrogen possible positions (AS0-3), and a deprotonated aspartic acid (AS4). Such modification is necessary to set the residues as titratable for the CpHMD framework, since only by changing their naming can they be titrated. 

<u>_**The user can run this app using: **_</u>

```
singularity run --app pdb2cphmd CpHMD.sif  [-h for help] -p <[pdb file]> -f <[force-field (G54a7pH;CHARMM36pH;AMBER14SBpH)]> -r <[residue names to change for CpHMD - ASP GLU HIS, etc]>
```

Upon running this app, a series of _**sed**_ commands will be executed, converting the amino acid standard names to their respective most common tautomers at pH~7. 
* ASP and GLU are converted into AS4 and GL4 (deprotonated states);
* ASPH and GLUH are converted into AS0 and GL0 (protonated states);
* TYR is converted into TY0 (protonated state);
* LYS is converted into LY3 (protonated state);
* HIS, HSP, and HIP are converted into HI2 (protonated state);
* HID|HSD and HIE|HSE are converted into their respective tautomers HI0 and HI1, respectively. 

An exception is made for **cysteines**, which are not automatically converted into CpHMD-compliant naming since they can be found in disulfide bonds. A warning is displayed when attempting to change cysteines, prompting the user to <u>confirm that all cysteine residues are reduced.</u> If the user is sure of their state, cysteines can be changed into CpHMD-compliant naming using the residue name "cys-force". 

Currently, arginines are not supported for titration in CHARMM and AMBER; therefore, they are removed from the changed residue list.

## extract-[files type]

Often, users may need to edit specific files to add custom molecules of their choice. To achieve this, we provide an app that enables users to extract force fields, Delphi databases, and tautomer files. These files are crucial to edit when extending the CpHMD support to custom molecules, either via _.itp_ or parameterization in the force field. The user can obtain these specific files in their current directory by running the following command:

```
singularity run --app extract-(force-fields|tautomers|databases) CpHMD.sif  <[force-field (G54a7pH;CHARMM36pH;AMBER14SBpH)]>
```

## add-mol-db

The Delphi program requires charge and radii databases for each residue present in the system, which the user must construct from scratch to support all custom molecules. The \textit{add-mol-db} app is a tool that saves time for the user by automatically building the database block of custom molecules from a given \textit{.itp} file. Building the databases automatically requires all atom types in the new molecule to be defined in the force field files. The charges for the database are copied straight from the .itp file, while the radii for the molecules are converted from the C6--C12/$\epsilon$--$\delta$ Lennard-Jones parameters of each atom type of the molecule. This conversion followed the 2RT~energy rule previously established \cite{teixeira2005}. Running the \textit{add-mol-db} app will output a folder with the databases for the requested molecules:

```
singularity run --app add-mol-db CpHMD.sif <[-h for help]> -f <[force-field (G54a7pH;CHARMM36pH;AMBER14SBpH) or custom FF folder]> -i <[molecule itp file]> -r <[name of the molecule to add]> 
```

## get-settings

The current iteration of CpHMD simulations has abandoned the old file scheme, which required the user to edit \textit{.pHmdp}, \textit{.dat}, \textit{.mdp}, and \textit{.sites} files. Currently, the program only requires a single input file containing all the necessary information, greatly simplifying the user experience. Two settings file versions are available: a basic settings file with only the most important variables, and an advanced version with all possible variables. To obtain these settings files, we provide an app that copies them into the current directory:

```
singularity run --app get-settings CpHMD.sif <[basic|advanced]> 
```

## make-sites

In the current version of CpHMD, the code automatically creates the \textit{.sites} file with the information of which molecules to titrate from the "sites" variable within the \textit{.settings} file. The "sites" definition can be performed with a string of residue numbers to select for titration or by using the "all" flag, and it is recommended to confirm that the automatic sites creation is correctly interpreted. To do so, an app is provided that takes the settings file and a pdb to create the sites file: 

```
singularity run --app make-sites CpHMD.sif <[CpHMD settings file]> <[pdb file]>
```

## protonation

After the CpHMD simulation is complete, the program outputs all the regular MD files and an additional file, the \textit{.occ} file, which contains the chosen titratable molecule states at each cycle. These files need to be converted from tautomeric states to the protonation state of each residue to obtain the protonation sampling during the simulation. We provide an app that receives the \textit{.occ} and the \textit{.sites} files as input and converts the states at each cycle, outputting the protonation sampling to a single file per residue. This allows the user to plot the time evolutions of the individual protonations:

```
singularity run --app  protonation CpHMD.sif <[occ file]> <[sites file]>
```



