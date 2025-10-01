In the current state of the CpHMD workflow, all the required input variables have been compiled into a single \textit{.settings} file. 
Two versions of this file (basic and advanced) can be obtained directly with the Singularity app _**get-settings**_, allowing the user to edit them. 

The _.settings_ file is divided into 3 different sections with distinct objectives:

## Section 1 - CpHMD simulation parameters and file location

The first block of parameters of this section refers to the parameters to run the simulation. It is here that the user should define the CPU/GPU requested, the system name, time, and pH of the simulation, amongst others. At the end of this section, the mdrun options for GROMACS are defined, the user should adapt these options according to the needs of the system.

```
export GPU=0                  # Flag to activate GPU (0/1)
export nCPU=8                 # Number of parallel CPUs cores (default:8)
export SysName="Protein"      # Name of our protein or system (default:Protein)
export SimTime=25             # Total running time (ns) for CpHMD (default 1 ns)
export StartTime=0            # Start simulation time (ns) (default 0 ns)
export ffID=G54a7pH           # Force fields: G54a7pH, CHARMM36pH, or AMBER~14SBpH (default:G54a7pH)
export pH=7.0                 # Solution pH (default 7.0)
export temp=310.0             # Temperature (Kelvin)
export sites="all 1N 100C"    # list of residue numbers to titrate 
#
export memb=0                 # Flag to signal the presence of membrane systems          
export multiple_solutes=0     # Flag to signal multiple solutes are within the solution 
export include_itp=0          # Flag to indicate some molecules are treated as included itps
#
export TOPin="penta.top"      # The topology of your system
export GROin="penta.gro"      # The initial structure (gro) file
export NDXin="index.ndx"      # The index file
#
export mdruncpu="mdrun -nt $nCPU -pin auto "
export mdrungpu="mdrun -ntmpi 1 -ntomp $nCPU -gpu_id 0 -pin auto "
```

The sites variable definition is one of the most important variables since it will dictate which residues will be considered as titratable. Even if you changed them to the CpHMD-compliant name, they may not be titrating if you don't include them in this list. 

To construct this variable, the user can either use the <ins><b>all</b></ins> flag to select all CpHMD-named residues or input the individual residue numbers. If termini are also titrating, then they should be created by their residue number, followed by N and C, for which termini it is. 

>[!caution]
>The <ins><b>all</b></ins> flag will check your structure file for all residue names ending with a number and will consider them as titratable. 
>It implies that only the CpHMD titratable amino acids end in a number due to their tautomers.
>
>If, perchance, you have custom residues that end in a number, the all flag may raise problems.


_**--- Advanced setting options ---**_

In addition to the previous parameters, the advanced version of the settings file adds the possibility of editing details regarding the PB/MC cycle. These are often never changed unless the user has extended experience and understanding of these parameters. 

```
export epsin=2.0            # Dielectric constant of molecular interior
export epssol=80.0          # Dielectric constant of the solvent 
export PBdim=0              # dimensions in the PB PBC settings (0 or 2)
export cutoff=-1            # Cutoff (in nm) for background and pairwise interactions (-1 will not cutoff)
export GridSize=81          # PB grid size (multiply by ~1 Angstr) (was 81)
export scaleP=1.0           # scale large box (1.0 -> 1 Angstrm)
export scaleM=4.0           # scale focusing box (4.0 -> 1/4 Angstrm)
export bndcon=4             # Potential at Boundary of large box (4 -> Coul)
export maxc=0.01            # The convergence threshold values
export pot=0.0              # Electrostatic potential (mV).
export offset=2000          # Integer higher than residue number .gro 
export seed=1234567         # Monte Carlo seed used in program petit.
```

In the advanced version of settings, there is also the option to define a custom location for several core software, force field, and databases. If the user intends to use a custom/personal version of any input, either modified databases/FFs for new residues or other gromacs versions, etc, these are needed to be defined here.

```
export CpHDIR=""            # CpHMD distribution
export GroDIR=""            # GROMACS Binaries
export DelphiDir=""         # DELPHI Programs and scripts
export StDIR=""             # Location of .st files
export PetitDIR=""          # Petit program
export ffDIR=""             # Forcefield folder
export DatabaseDIR=""       # Location of the Delphi databases
```

------------------------------------------------------------

## Section 2 - MDP parameters 

As with every GROMACS MD run, the user must define a set of MD parameters (mdp). These are usually done in a _.mdp_ file, however, for the sake of simplicity, we have inserted this definition into the CpHMD _.settings_ file, preceded with the _**#mdp#**_ flag. The _.mdp_ settings used in our method are the same as those presented in the GROMACS manuals and should be tailored by the user for their specific system. 

```
#mdp# define                 = 
#mdp# integrator             =  md
#mdp# tinit                  =  0.0 ; Overridden with the value calculated by CpHMD
#mdp# dt                     =  0.002    ; ps !
#mdp# nsteps                 =  10000 ; Overridden with the value from settings
#mdp# nstcalcenergy          =  5
#mdp# nstcomm                =  5
#mdp# nstxout-compressed     =  5000
#mdp# compressed-x-precision =  1000
#mdp# nstenergy              =  5000
#mdp# nstxout                =  0
#mdp# nstvout                =  0
#mdp# nstfout                =  0
#mdp# nstlog                 =  0
#mdp# ns_type		     =  grid
#mdp# 
#mdp# ; PME 
#mdp# coulombtype         = PME
#mdp# nstlist             = 10
#mdp# rlist               = 1.4
#mdp# fourierspacing      = 0.12
#mdp# rcoulomb            = 1.4
#mdp# pme-order           = 4
#mdp# rvdw                = 1.4
#mdp# cutoff-scheme       = verlet
#mdp# 
#mdp# vdwtype             = cut-off
#mdp# 
#mdp# ; Energy monitoring 
#mdp# ; (ions - when present - should be added to the SOL group in the index file)
#mdp# energygrps          =  Protein SOL
#mdp# 
#mdp# Tcoupl              =  v-rescale
#mdp# tc-grps             =  Protein  SOL
#mdp# tau_t               =  1       1
#mdp# ref_t               =  310.0   310.0 ; Overridden with the value from settings   
#mdp# 
#mdp# Pcoupl              =  Parrinello-Rahman
#mdp# Pcoupltype          =  isotropic
#mdp# tau_p               =  5.0
#mdp# compressibility     =  4.5e-5
#mdp# ref_p               =  1.0
#mdp# 
#mdp# ; lincs_order value of 8 works better than 4
#mdp# constraint_algorithm = lincs
#mdp# lincs_order          = 8
#mdp# constraints          = all-bonds
#mdp# lincs-warnangle      = 90
```

## Section 3 - Fixbox parameters 

The last section of the _.settings _file is only required for systems where multiple solutes are present, for example, when dealing with protein:drug complexes. 

This requirement is tied to Delphi's need to take as input a complete system devoid of periodic boundary condition (PBC) artifacts. Often, simulations of two or more solutes in system boxes with reduced sizes are complex to remove the PBC effects and rebuild their initial interacting structures. To overcome this problem, we utilized the _fixbox_ tool ([DOI:10.1021/acs.jcim.2c00823](https://doi.org/10.1021/acs.jcim.2c00823)), which mounts each molecule individually inside the system box, effectively preventing PBC artifacts. To use this tool, one must define all molecules to be sequentially assembled in a _.fixbox_ file. In the current iteration of CpHMD code, the definition of the _.fixbox_ file is also contained within the _.settings_ file with the #fixbox# tag. 

```
#fixbox# G Protein
#fixbox# a 1 1367
#fixbox# 
#fixbox# G Drug
#fixbox# a 1368 1382
#fixbox# 
#fixbox# # Groups to be (sequentially) assembled:
#fixbox# A Protein
#fixbox# A Drug
#fixbox# 
#fixbox# # Groups to be centered along each of the three box vectors:
#fixbox# C Protein Protein Protein W W W
#fixbox# 
#fixbox# # Use PBC "P System System None" along each of the three box vectors:
#fixbox# P Protein Protein Protein
```