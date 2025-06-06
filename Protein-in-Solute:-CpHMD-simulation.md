When all the settings within the .settings file are verified and confirmed, you are set to run CpHMD simulations. To do so, you will simply need to do:

```
for CPU only 

singularity exec --bind <your home directory> <CpHMD container> /CpHMD/scripts/CpHMD.sh  <CpHMD.settings file>

for GPU

singularity exec --nv --bind <your home directory> <CpHMD container> /CpHMD/scripts/CpHMD.sh  <CpHMD.settings file>
```

In this tutorial, we have defined our  CpHMD.settings to run on GPU support and binding the home directory to the parent folder of this tutorial, this will ensure the mount of the folder where the system preparation was performed. If one prefers to keep everything contained in the same folder, it is as simple as copying the .gro, .top, and .ndx files to the running directory, referencing them in the CpHMD.settings, and mounting the current directory to run the program. 

```
singularity exec --nv --bind ../ ../boxmin/CpHMD.sif  /CpHMD/scripts/CpHMD.sh CpHMD-basic.settings 
```

