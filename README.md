# Nano-rolling of single-crystal Cr5 steel

This package accompanies Effect of Rolling Depth on the Atomic-Scale Deformation of a Single-Crystal Cr5 Steel: A Molecular Dynamics Study. It contains LAMMPS input scripts and processed data for rolling depths of 2.0, 2.5 and 3.0 nm.

## Data

The [data](data%20and%20code/data/) directory contains 24 Excel workbooks. Each filename begins with the corresponding figure number and, where applicable, the panel letter.

- **Surface morphology and material removal (Figure 4)** — Pile-up height, atom count, remaining workpiece volume and mean material removal rate.

- **Forces and friction (Figure 6)** — Tangential, lateral, normal and resultant forces, force statistics and friction coefficient.

- **Temperature and energy (Figures 7 and 9)** — Temperature, kinetic energy and potential energy as functions of rolling distance.

- **Crystal structure and defects (Figures 11, 14, 17 and 18)** — Dislocation length and density, pair radial distribution functions, subsurface defect depth and defect atom count.

- **Stress and dislocations (Figure 20)** — Maximum von Mises stress, mean hydrostatic stress and dislocation length at each rolling depth.

Run IDs 194, 189 and 193 correspond to depths of 2.0, 2.5 and 3.0 nm, respectively. In Figures 6a and 6d, each workbook contains 147 `#VALUE!` entries marking missing samples. Preserve the distance coordinates and exclude these entries from numerical calculations.

## Simulation inputs

The [code](data%20and%20code/code/) directory contains two LAMMPS input scripts.

- **RELAX.txt** builds a body-centered cubic Fe workpiece, replaces approximately 5% of the Fe atoms with Cr, minimizes the energy and equilibrates the system at 300 K. It writes the binary restart file `restart33.xyz`.

- **ROLLING.txt** reads the restart file, creates a diamond roller and simulates 25 nm of rolling followed by unloading and relaxation.

## Changing the rolling depth

The same rolling script can be used for all three nominal depths. The supplied `ROLLING.txt` is configured for 2.5 nm. To prepare another case, change only the roller center's z-coordinate in the following line before running the simulation.

```text
region roller cylinder y 370.9825 178.325 60 51.6625 91.6625 units box
```

Replace 178.325 with the value for the desired depth. Keep the roller radius and all other simulation parameters unchanged.

| Nominal rolling depth (nm) | Roller center z (Å) |
| --- | --- |
| 2.0 | 183.325 |
| 2.5 | 178.325 |
| 3.0 | 173.325 |

These coordinates follow from the nominal workpiece surface at 143.325 Å and the roller radius of 60 Å. Lowering the center by 5 Å increases the nominal rolling depth by 0.5 nm.

## Running the simulations

Use a LAMMPS build that supports eam/cd, tersoff, morse and voronoi/atom. Both scripts use metal units and a 1 fs time step.

1. Place the scripts and the original `FeCr.cdeam` and `SiC.tersoff` potential files in a working directory. The potential files must be obtained separately.

2. Run `lmp -in RELAX.txt` to prepare the equilibrated workpiece.

3. Create a separate directory for each depth. Copy `restart33.xyz`, both potential files and `ROLLING.txt` into each directory.

4. Set the roller center as described above and run `lmp -in ROLLING.txt` in each directory using the same LAMMPS build.

Separate directories prevent output files from being overwritten. The script uses fixed names such as `189rcf.txt` and `dump.189189.*` even when the depth changes.

## Data notes

The standard deviation sheets in Figure 6e retain their source numbers because the force component assignments have not been verified. Figures 7 and 17 use the Origin plotting series, which differ from some source spreadsheet values. Figure 20 retains the plotted stress units and dislocation lengths. Check the length definition and stress units before comparing these values with the endpoints in Figure 11.

The package excludes full atomic trajectories and post-processing scripts. The alternative roller positions were calculated from the input geometry. The simulations have not been rerun to verify the resulting curves.
