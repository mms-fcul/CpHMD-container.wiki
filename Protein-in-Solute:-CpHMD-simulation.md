When all the settings within the .settings file are verified and confirmed, you are set to run CpHMD simulations. To do so, you will simply need to do:

```
for CPU only 

singularity exec --bind <your home directory> <CpHMD container> /CpHMD/scripts/CpHMD.sh  <CpHMD.settings file>

for GPU

singularity exec --nv --bind <your home directory> <CpHMD container> /CpHMD/scripts/CpHMD.sh  <CpHMD.settings file>
```

In this tutorial, we have defined our  CpHMD.settings to run on GPU support and binding the home directory to the parent folder of this tutorial, this will ensure the mount of the folder where the system preparation was performed. If one prefers to keep everything contained in the same folder, it is as simple as copying the .gro, .top, and .ndx files to the running directory, referencing them in the CpHMD.settings, and mounting the current directory to run the program. 

```
singularity exec --nv --bind $HOME ../boxmin/CpHMD.sif  /CpHMD/scripts/CpHMD.sh CpHMD-basic.settings 
```

Upon running the command, all the steps performed in the CpHMD production run will be outputted to the terminal; it is advised to redirect this output to a file at the user's discretion. If any error arises, usually it is verbally outputted and the simulation is stopped. 

When debugging possible errors, in the running directory, you will have available the CpHMD-run_$$ folder, where all the files generated from the run are. Debugging CpHMD is quite complex, and it depends on the origin of the error, whether it was an MD error or a PB/MC error. Most times we have outputted an error message explaining what went wrong. 

--------------------------------------------------------
<img align="left" height="30" src="https://i.imgur.com/fPSHwV7.png">[[Previous Step|https://github.com/mms-fcul/CpHMD-container/wiki/Protein-in-Solute:-CpHMD-settings]]
<div align="right"><img align="right" height="30" src="https://i.imgur.com/6yFVJuJ.png">[[Next Step|https://github.com/mms-fcul/CpHMD-container/wiki/Protein-in-Solute:-CpHMD-analysis]]</div>