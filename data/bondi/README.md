# General Relativistic Bondi Accretion

This directory contains simulation outputs from relativistic Bondi accretion models evolved using Athena++ to investigate the dynamics of matter accreting onto black holes.

## Simulation Models

| Dataset | Spin Parameter | Black Hole Model |
|---|---:|---|
| [spin_0.00](spin_0.00/) | 0.00 | Nonrotating (Schwarzschild) |
| [spin_0.40](spin_0.40/) | 0.40 | Rotating (Kerr) |
| [spin_0.95](spin_0.95/) | 0.95 | Rapidly rotating (Kerr) |

## File Formats

- `.athdf` — Athena++ HDF5 simulation outputs containing numerical grid data and physical quantities.
- `.athdf.xdmf` — Associated metadata files supporting scientific visualization of HDF5 datasets.

Original simulation filenames and snapshot indices are preserved.

## Analysis and Visualization

- [Black Hole Spin Comparison](../notebooks/M87_Spin_Comparison.ipynb)
- [Analysis Notebooks](../notebooks/)
- [Simulation Animations](../animations/)

Each directory contains recovered simulation snapshots, retaining the original Athena++ output filenames and simulation run identifiers
