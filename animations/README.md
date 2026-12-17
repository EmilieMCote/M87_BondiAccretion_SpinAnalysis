# Bondi Accretion Simulation Animations

This directory contains animations of the temporal evolution of hydrodynamic quantities obtained from relativistic Bondi accretion simulations performed using [Athena++](https://github.com/PrincetonUniversity/athena). These visualizations were generated using Python, yt, Matplotlib, and MoviePy to investigate the spatial structure and dynamics of accreting matter around black holes.

## Hydrodynamic Field Evolution

| Animation | Description |
|---|---|
| [Velocity Evolution](GR_Bondi_Run3_Velocity2_Evolution.mp4) | Temporal evolution of the second fluid velocity component in simulation run 3. |
| [Conserved Density Evolution](GR_Bondi_Density_Evolution.mp4) | Spatial and temporal evolution of the conserved fluid density. |
| [Conserved Energy Density Evolution](GR_Bondi_Energy_Evolution.mp4) | Evolution of the conserved energy density throughout the computational domain. |
| [Radial Momentum Density Evolution](GR_Bondi_Radial_Momentum_Evolution.mp4) | Evolution of the radial momentum density of the accreting fluid. |
| [Extended Density Evolution](GR_Bondi_Extended_Density_Evolution.mp4) | Extended visualization of fluid density evolution across 3,242 simulation frames. |

## Additional Spatial Visualizations

| Animation | Description |
|---|---|
| [Density Evolution](GR_Bondi_Template_Density_Evolution.mp4) | Spatial density evolution across 50 simulation frames. |
| [Energy Evolution](GR_Bondi_Template_Energy_Evolution.mp4) | Spatial energy evolution across 310 simulation frames. |

## Visualization and Analysis Notebooks

The computational workflows used to generate these visualizations are available in the [notebooks directory](../notebooks/):

- [GR Bondi Movie Generation](../notebooks/GR_Bondi_movie.ipynb) — generation of velocity maps and assembly of simulation animations.
- [Bondi Spatial Visualization](../notebooks/Bondi_Spatial_Visualization.ipynb) — spatial visualization of density and energy distributions.
- [Bondi Hydrodynamic Field Analysis](../notebooks/Bondi_Hydrodynamic_Field_Analysis.ipynb) — analysis and visualization of conserved hydrodynamic quantities and derived fields.

## Visualization Notes

The animations retain the original simulation plot sequences, including their axes, colorbars, and annotations. Playback rates are selected for visualization purposes and do not necessarily correspond to uniform intervals of physical simulation time. Colorbar limits may vary between frames.

For additional information about the research objectives, numerical methods, and simulation results, see the [main project README](../README.md).
