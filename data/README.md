# Simulation Data

This directory contains numerical simulation outputs generated using [Athena++](https://github.com/PrincetonUniversity/athena) during investigations of relativistic accretion and hydrodynamic instabilities.

## Datasets

| Dataset | Description |
|---|---|
| [Bondi Accretion](bondi/) | General relativistic black hole accretion simulations. |
| [Kelvin–Helmholtz Shear Instability](kh_shear/) | Hydrodynamic shear instability simulations. |

## File Formats

- `.athdf` — Athena++ HDF5 simulation outputs containing numerical grid data and physical quantities.
- `.athdf.xdmf` — Associated metadata files supporting scientific visualization of HDF5 datasets.
- `.hst` — Simulation history and time-dependent diagnostics, where available.

The original simulation filenames and run identifiers are preserved for reference.

Analysis and visualization workflows are available in the [notebooks directory](../notebooks/).
