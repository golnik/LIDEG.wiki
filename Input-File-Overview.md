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
- `E0`: Field magnitude in V/nm.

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