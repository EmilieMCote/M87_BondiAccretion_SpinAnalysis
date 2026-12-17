# Investigating Black Hole Accretion with Relativistic Hydrodynamic Simulations

A computational astrophysics research project conducted through the **Undergraduate Laboratories at Berkeley (ULAB)** at the University of California, Berkeley.

**Research Team:** Cote, E., Will, C., Stewart, G., Ramos, V., Tantradi, A., Popoff, J.  
**Research Mentor:** James Sunseri

## Project Overview

This project investigates the dynamics of matter accreting onto black holes using general relativistic hydrodynamic simulations performed with [Athena++](https://github.com/PrincetonUniversity/athena), a high-performance astrophysical magnetohydrodynamics simulation framework.

Motivated by the study of the supermassive black hole M87*, the project explores how black hole rotation influences accretion dynamics through numerical simulations initialized using relativistic Bondi accretion models.

The analysis compares three black hole spin parameters, examining fluid density, velocity, mass flux, and the spatial and temporal evolution of hydrodynamic quantities.

## Research Objectives

- Investigate relativistic accretion dynamics around nonrotating and rotating black holes.
- Examine the influence of black hole spin on fluid density, velocity, and mass flux.
- Analyze the spatial and temporal evolution of hydrodynamic quantities.
- Develop Python-based computational workflows for processing, analyzing, and visualizing Athena++ simulation outputs.
- Explore hydrodynamic instabilities through complementary Kelvin–Helmholtz shear simulations.

## Research Poster

[View Research Poster (PDF)](GRMHD_Simulation_Athena.pdf)

![Research Poster](GRMHD_Simulation_Athena.jpg)

## Research Documents

| Document | Description |
|---|---|
| [Research Proposal](Investigating_Accretion_with_Relativistic_Hydrodynamic_Simulations.pdf) | Scientific motivation, theoretical background, and proposed numerical investigation. |
| [Mid-Semester Presentation](Mid-Semester-Presentation_Investigating_Accretion_with_RelativisticHydrodynamics.pdf) | Research methodology, simulation development, and preliminary analysis. |
| [Final Research Poster](GRMHD_Simulation_Athena.pdf) | Summary of the research objectives, numerical methods, and results. |

## Numerical Simulations

### General Relativistic Bondi Accretion

The Bondi accretion simulations investigate fluid dynamics in black hole spacetimes across three spin configurations.

| Spin Parameter | Black Hole Model | Simulation Data |
|---:|---|---|
| 0.00 | Nonrotating (Schwarzschild) | [Simulation Outputs](data/bondi/spin_0.00/) |
| 0.40 | Rotating (Kerr) | [Simulation Outputs](data/bondi/spin_0.40/) |
| 0.95 | Rapidly rotating (Kerr) | [Simulation Outputs](data/bondi/spin_0.95/) |

The simulation outputs are stored in Athena++ HDF5 format (`.athdf`) and are analyzed using Python-based scientific computing and visualization tools.

### Kelvin–Helmholtz Shear Instability

Complementary Kelvin–Helmholtz simulations explore the development of hydrodynamic instabilities arising from velocity shear between adjacent fluid layers.

The [Kelvin–Helmholtz dataset](data/kh_shear/) includes simulation input parameters, history diagnostics, HDF5 snapshots, and associated XDMF metadata.

## Computational Analysis

The [notebooks directory](notebooks/) contains the scientific analysis and visualization workflows developed throughout the project.

| Notebook | Description |
|---|---|
| [M87 Spin Comparison](notebooks/M87_Spin_Comparison.ipynb) | Comparative analysis of accretion properties across black hole spin configurations. |
| [Bondi Density and Mass Flux](notebooks/Bondi_Density_and_Mass_Flux.ipynb) | Analysis of radial density profiles, fluid velocities, and mass flux. |
| [GR Bondi Movie Generation](notebooks/GR_Bondi_movie.ipynb) | Generation of spatial velocity maps and time-dependent simulation animations. |
| [Bondi Spatial Visualization](notebooks/Bondi_Spatial_Visualization.ipynb) | Spatial visualization of density and energy distributions. |
| [Bondi Hydrodynamic Field Analysis](notebooks/Bondi_Hydrodynamic_Field_Analysis.ipynb) | Analysis of primitive and conserved hydrodynamic quantities, derived fields, and their temporal evolution. |

## Simulation Animations

Time-dependent visualizations illustrate the evolution of hydrodynamic quantities throughout the computational domain.

| Animation | Description |
|---|---|
| [Density Evolution](animations/GR_Bondi_Density_Evolution.mp4) | Evolution of conserved fluid density. |
| [Energy Evolution](animations/GR_Bondi_Energy_Evolution.mp4) | Evolution of conserved energy density. |
| [Radial Momentum Evolution](animations/GR_Bondi_Radial_Momentum_Evolution.mp4) | Evolution of radial momentum density. |
| [Velocity Evolution](animations/GR_Bondi_Velocity_Evolution.mp4) | Temporal evolution of a fluid velocity component. |
| [Extended Density Evolution](animations/GR_Bondi_Extended_Density_Evolution.mp4) | Extended visualization of density evolution. |
| [Compressed Extended Density Evolution](animations/GR_Bondi_Extended_Density_Evolution_GitHub.mp4) | Compressed version of the extended density animation. |
| [Additional Energy Visualization](animations/GR_Bondi_Template_Energy_Evolution.mp4) | Spatial and temporal visualization of fluid energy. |

Additional information is available in the [animations directory](animations/).

## Computational Tools and Methods

| Tool | Application |
|---|---|
| Athena++ | General relativistic hydrodynamic simulations |
| C++ | Underlying simulation framework and problem generators |
| Python | Numerical analysis and scientific visualization |
| yt | Simulation data processing, derived fields, and spatial projections |
| NumPy | Numerical computations and array operations |
| Matplotlib | Scientific plotting and visualization |
| MoviePy | Simulation animation generation |
| HDF5 | Numerical simulation data storage |
| Jupyter | Interactive computational analysis |

## Repository Structure

- [animations/](animations/) — Time-dependent visualizations of hydrodynamic quantities.
- [data/](data/) — Numerical simulation datasets and associated metadata.
  - [bondi/](data/bondi/) — General relativistic Bondi accretion simulations.
    - [spin_0.00/](data/bondi/spin_0.00/)
    - [spin_0.40/](data/bondi/spin_0.40/)
    - [spin_0.95/](data/bondi/spin_0.95/)
  - [kh_shear/](data/kh_shear/) — Kelvin–Helmholtz shear instability simulations.
- [notebooks/](notebooks/) — Computational analysis and visualization workflows.
- Research proposal, presentation, and final research poster.

## Acknowledgments

This research was conducted through the Undergraduate Laboratories at Berkeley (ULAB) at the University of California, Berkeley, under the mentorship of James Sunseri.

The numerical simulations utilize the Athena++ astrophysical simulation framework developed by James M. Stone and the Athena++ contributors.
