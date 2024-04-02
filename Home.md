[[/images/conductivity.jpeg|ALT TEXT]]

# Introdcution

This graphene project encompasses a range of simulations triggered by laser excitation, including k-space dynamics, real-space dynamics, diffraction, interference, and conductivity. The computational framework is based on the tight-binding model and the semiconductor Bloch equations. The theoretical foundations are detailed in this paper. (TBD)

This markdown file provides guidance on utilizing this code, encompassing aspects such as downloading, environment setup, code execution, and understanding the results. The complete project, available for download from this repository, is divided into seven distinct sections:

- The **code** folder houses all the simulation scripts.
  
- Documentation for managing parallel computations can be found in the **mpi_manager** folder.
  
- The **python** folder contains all files related to plotting and visualization.
  
- Execution of the code will be demonstrated in the **example** folder.



# Download and Setup

1. Start by creating a dedicated folder on your computer where you wish to store the project. Then, download the project from the repository using your preferred method.

2. Inside the project directory, create a new folder named **build**.

3. Navigate to the build folder and execute the following command to configure the project using CMake,\
`cmake ../code/ -DCMAKE_TOLCHAIN_FILE=../cmaketoolchainfiles/UofA_HPC_gnu.cmake`

4. Compile the project to generate .exe executable files with the command,
`make -j`
After compilation, you will find the .exe files within the build folder.

Following these instructions prepares the environment for running simulations.


# Simulation Input File Overview

This document provides an overview of the input file for a specific simulation. The input file is divided into several sections, each dedicated to a different aspect of the simulation. Below is a summary of these sections and the variables they contain.

## Propagation

- `tmin`: Time start in fs.
- `tmax`: Time end in fs.
- `Nt`: Number of time points.
- `ddt`: Time step increment.
- `err_abs`: Absolute error tolerance.
- `err_rel`: Relative error tolerance.

## k-Grid

- `dkx`, `dky`: Increment in reciprocal space (nm^-1).
- `Nkx`, `Nky`: Number of k-points.
- `type`: Grid type, specifically for the reciprocal lattice.

## r-Grid

- `type`: Grid type for real space lattice.
- `Nclx`, `Ncly`: Number of cells in x and y directions.
- `Rmax`: Maximum radius.
- Dimensions in Angstroms: `xmin`, `xmax`, `ymin`, `ymax`, `zmin`, `zmax`.
- Number of grid points: `Nx`, `Ny`, `Nz`.

## Field

- `fname`: File name for the field data.
- `E0`: Field strength in V/nm.

## System

- `model`: Theoretical model used.
- `layers`: Number of layers in the system.
- `d`: Lattice constants in Angstroms.
- `a`: Distance between adjacent layer in Angstroms.
- `e2p`: Energy of orbital in eV.
- `gamma`: Electron hopping energy in eV.
- `s`: Orbitals overlapping.
- `Z`: Effective nuclear charge.
- `Td`: Temperature in Kelvin.

## Output

- `outdir`: Directory for output files.
- Files: `kgfile`, `rgfile`, `tfile`, `densfile`, `rhofile`, `afile`, `pkfile`, `prfile`, `GKMGfile`. Each file corresponds to a specific output data set, including k-grid, r-grid, time grid, density, atomic positions, and more.


# Code execution

1. Begin by navigating to the **examples** folder.

2. You have the flexibility to generate any laser electric and vector fields. Ensure to save them in the same format as found in _field/field.dat_ for consistency and compatibility.

3. All the simulation parameters are detailed within main.tex. Feel free to modify these settings to suit your needs. However, be mindful that adjusting these parameters might result in significantly large output files.

4. To initiate the k-space dynamics simulation, execute the following command,\
`sbatch run_kspace.sh`

5. After completing the k-space simulation, certain modules need to be loaded before proceeding with the real-space simulation. Run the following commands to load the necessary modules,\
`module load intel/2020.4`\
`module load gnu8/8.3.0`\
`module load openmpi3/3.1.4`\
`module load anaconda/2020.11`\
`pip3 intsall mpi4py`\
With these preparations complete, you're ready to launch the real-space dynamics simulation using,\
`sbatch run_rspace.sh`

6. Upon the conclusion of the simulation calculations, the next step involves plotting the results. To select the specific datasets for plotting, modify the tasks variable in run_plotting.sh as shown below,\
`tasks=pulse,kspace,rspace    #specify plot tasks`\
in _run_plotting.sh_.
This allows you to specify which simulations' results—pulse, k-space, or real-space—you wish to plot. To proceed with plotting, first load the appropriate Python module and then execute the plotting script,\
`module load python/3.9/3.9.10`\
`sbatch run_plotting.sh`

Up to now, you have finish all the simulation. This procedure sets the stage for running your simulation, offering a balance between customization and structure.





