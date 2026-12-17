# Simulation Analysis and Visualization

This directory contains Jupyter notebooks developed for the analysis and visualization of relativistic Bondi accretion simulations performed using Athena++. These notebooks explore the effects of black hole spin on accretion flow dynamics through hydrodynamic field extraction, radial profile analysis, and scientific visualization.

## Notebooks

| Notebook | Description |
|---|---|
| [M87_Spin_Comparison.ipynb](M87_Spin_Comparison.ipynb) | Comparative analysis of accretion flow properties for dimensionless black hole spin parameters of 0, 0.4, and 0.95. Includes hydrodynamic field extraction, physical unit conversions, and radial profile comparisons. |
| [Bondi_Density_and_Mass_Flux.ipynb](Bondi_Density_and_Mass_Flux.ipynb) | Analysis of density distributions and radial mass flux, including custom derived fields, spatial maps, and radial profiles. |
| [GR_Bondi_movie.ipynb](GR_Bondi_movie.ipynb) | Generation of time-dependent visualizations and animations from Athena++ simulation outputs. |

## Python Libraries

The analysis and visualization workflows primarily utilize:

- NumPy
- Matplotlib
- yt
- Astropy
- MoviePy

## Simulation Data and Reproducibility

The original simulations were performed using a modified version of [Athena++](https://github.com/PrincetonUniversity/athena) on a remote computing system.

These notebooks document the post-processing and visualization workflows developed during the research project. Some cells retain original file paths and require access to the corresponding Athena++ simulation outputs. The modified simulation source code is not currently available in this repository.

## Research Documentation

For additional scientific context, methodology, and research results, see the [main project README](../README.md) and the research poster and presentations available in the root directory.
