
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