After finishing the steps on **Home page**, you may get some results. Here are some reference examples for you to compare.
# Diffraction 
Currently, the script does not include a command to run the diffraction simulation. However, you can easily integrate this step into the workflow by modifying the _run_kspace.sh_ script. After completing your diffraction code, add the following line\
`$graphene_prog_path/build/diffraction.exe $input`\
Insert this command right after the existing line for running the analysis,\
`$graphene_prog_path/build/analysis.exe $input`\
Upon successful execution of the diffraction simulation, three data files will be generated and stored in the output folder. These files include,
- diffr_inter.dat
- diffr_intra.dat
- diffr_tot.dat

This will ensure that your simulation workflow is complete and the necessary output files are produced for further analysis. 
## Total Diffraction
Here is the example for the total diffraction intensity dynamics.
[[/images/tot_diff.png|1]]

## Intraband Diffraction
Here is the example for the intraband diffraction intensity dynamics.
[[/images/intra_diff.png|1]]

## Interband Diffraction
Here is the example for the interband diffraction intensity dynamics.
[[/images/inter_diff.png|1]]