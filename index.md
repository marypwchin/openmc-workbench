# OpenMC Workbench

```{image} assets/logo.png
:alt: A colorful die, particle-like trajectories, and research books above a wooden workbench
:width: 300px
:align: center
```

<!-- shared:introduction -->

This workbench is an expression of the joy of experimentation — running simulations in the laboratory of computers. Starting from a first installation of [OpenMC](https://openmc.org/), a radiation-transport enthusiast explores.

It emphasizes hands-on investigation, computational workflows, and practical understanding.

By Mary P. W. Chin
<!-- /shared:introduction -->

[**Source repository →**](https://github.com/marypwchin/openmc-workbench)

## Status

<!-- shared:status -->

v1.0.0 is a snapshot of the workbench as of December 2026, run with OpenMC 0.16.0.

The repository is public in the spirit of open-source collaboration and scientific exchange. Alongside the Jupyter notebooks and C++ programs, it documents what goes on behind the scenes — data preparation, configuration, and computational environment — for transparency and reproducibility.

Rather than a polished end-user tutorial, the workbench is a record of exploration. Comments, corrections, and peer review are welcome.
<!-- /shared:status -->

## Nuts and bolts

<!-- generated:exploration-notes -->
### Python and C++

OpenMC's transport kernel is written in C++, but much of its user-facing API is in Python. Most explorations here therefore use Python, particularly for model construction, calculations, and analysis. C++ is used selectively, where it is useful to examine data formats, underlying structures, or aspects of OpenMC's implementation more directly.

### Programmatic approach

Throughout the Workbench, I draw on practices from data science where practical. I organize nuclear data, model specifications, and simulation results in pandas DataFrames, and process them programmatically.

For instance, an OpenMC material is typically defined by calling `openmc.Material.add_element()` separately for each element, passing numerical values directly as arguments:

```python
breeder_material = openmc.Material()
breeder_material.add_element('Pb', 84.2, percent_type='ao')
breeder_material.add_element('Li', 15.8, percent_type='ao', enrichment=90., enrichment_target='Li6', enrichment_type='ao')
```

In contrast, [2_0_ways_to_define_materials.ipynb](2_materials/2_0_ways_to_define_materials.ipynb) organizes material compositions, including isotopic enrichment specifications, in a DataFrame:

```python
mats_df.loc[len(mats_df)] = ['PbLi_manual', 'Pb', 84.2, 'ao'] + 3 * [None]
mats_df.loc[len(mats_df)] = ['PbLi_manual', 'Li', 15.8, 'ao', 90., 'Li6', 'ao']
```

A common loop then constructs the OpenMC materials:

```python
mats = {}
for name, dat in mats_df.groupby('name'):
    mats[name] = openmc.Material(name=name)

    for _, row in dat.drop(columns='name').iterrows():
        mats[name].add_element(**row.dropna().to_dict())
```

This separation of input data from model-construction logic minimizes repetitive code, reduces the risk of inconsistencies, and makes the examples easier to explore, modify, and validate.

### Plotting style

The Workbench uses a common Matplotlib style, [`workbench.mplstyle`](workbench.mplstyle), for consistent typography, colors, markers, and plot formatting.

The color choices follow [Matplotlib's guidance on colormaps](https://matplotlib.org/stable/users/explain/colors/colormaps.html), emphasizing perceptual uniformity and accessibility across different forms of color vision.

The default continuous colormap is `inferno_r`, a perceptually uniform sequential colormap. For categorical plots, the Workbench uses [Paul Tol Bright](https://sronpersonalpages.nl/~pault/), a color-blind-safe qualitative palette, complemented by distinct markers to improve readability.

For comparisons relative to a reference value, the Workbench uses the diverging colormap `RdBu`. This is useful, for example, when plotting FOM ratios between variance-reduction techniques, where unity represents parity. A logarithmic scale places unity at the center, treating reciprocal ratios symmetrically.

Load the style in a notebook with:

```python
from pathlib import Path
import matplotlib.pyplot as plt
import openmc_workbench_config

plt.style.use(Path(openmc_workbench_config.__file__).with_name('workbench.mplstyle'))
```
<!-- /generated:exploration-notes -->

## The workbench at a glance

Start with the [setup notebook](0_nuclear_data/0_0_set_up_nuclear_data.ipynb)
if you wish to reproduce the examples locally. Otherwise, go directly to
the [ENDF/B-VIII.1 exploration notebook](0_nuclear_data/0_1_explore_endf_b81.ipynb).

<!-- generated:gallery -->
::::{grid} 1 1 2 3
:gutter: 2

:::{grid-item}
[![exploring endf](0_nuclear_data/exploring_endf.svg)](0_nuclear_data/0_0_set_up_nuclear_data.ipynb)
:::

:::{grid-item}
[![ways to plot](1_cross_sections/ways_to_plot.svg)](1_cross_sections/1_0_ways_to_plot.ipynb)
:::

:::{grid-item}
[![material definition methods](2_materials/material_definition_methods.svg)](2_materials/2_0_ways_to_define_materials.ipynb)
:::

:::{grid-item}
[![pacman map to geometries](3_geometry/pacman_map_to_geometries.svg)](3_geometry/3_0_ways_to_build_pacman_maze.ipynb)
:::

:::{grid-item}
[![tritium breeding context](4_run/tritium_breeding_context.svg)](4_run/4_0_breeder_tritium_neutron_maps.ipynb)
:::

:::{grid-item}
[![OpenMC computing platforms](5_MPI_OpenMP_Slurm/openmc_computing_platforms.svg)](5_MPI_OpenMP_Slurm/5_1_runtime_metrics_from_multisystems_runs.ipynb)
:::

:::{grid-item}
[![OpenMC runtime extraction](5_MPI_OpenMP_Slurm/openmc_runtime_extraction.svg)](5_MPI_OpenMP_Slurm/5_1_runtime_metrics_from_multisystems_runs.ipynb)
:::

::::
<!-- /generated:gallery -->

<!-- generated:notebooks -->
### Nuclear data

| File | What it covers | OpenMC API |
| --- | --- | --- |
| [`0_0_set_up_nuclear_data.ipynb`](0_nuclear_data/0_0_set_up_nuclear_data.ipynb) | Install nuclear-data libraries, windowed multipole data, and depletion chains; check the resulting file layout. | [`DataLibrary.export_to_xml()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.data.DataLibrary.html#openmc.data.DataLibrary.export_to_xml), [`DataLibrary.register_file()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.data.DataLibrary.html#openmc.data.DataLibrary.register_file), [`IncidentNeutron.export_to_hdf5()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.data.IncidentNeutron.html#openmc.data.IncidentNeutron.export_to_hdf5), [`IncidentNeutron.from_ace()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.data.IncidentNeutron.html#openmc.data.IncidentNeutron.from_ace) |
| [`0_0_set_up_nuclear_data.py`](https://github.com/marypwchin/openmc-workbench/blob/main/0_nuclear_data/0_0_set_up_nuclear_data.py) | Install nuclear-data libraries, windowed multipole data, and depletion chains; check the resulting file layout. | [`DataLibrary.export_to_xml()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.data.DataLibrary.html#openmc.data.DataLibrary.export_to_xml), [`DataLibrary.register_file()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.data.DataLibrary.html#openmc.data.DataLibrary.register_file), [`IncidentNeutron.export_to_hdf5()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.data.IncidentNeutron.html#openmc.data.IncidentNeutron.export_to_hdf5), [`IncidentNeutron.from_ace()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.data.IncidentNeutron.html#openmc.data.IncidentNeutron.from_ace) |
| [`0_1_explore_endf_b81.ipynb`](0_nuclear_data/0_1_explore_endf_b81.ipynb) | Explore `cross_section.xml` and HDF5 data from ENDF/B-VIII.1, comparing direct XML/HDF5 inspection with the OpenMC Python API. | [`DataLibrary.from_xml()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.data.DataLibrary.html#openmc.data.DataLibrary.from_xml), [`DataLibrary.get_by_material()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.data.DataLibrary.html#openmc.data.DataLibrary.get_by_material), [`IncidentNeutron.from_hdf5()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.data.IncidentNeutron.html#openmc.data.IncidentNeutron.from_hdf5) |
| [`0_2_catalog_nuclear_data_libraries.ipynb`](0_nuclear_data/0_2_catalog_nuclear_data_libraries.ipynb) | Build a reference DataFrame cataloging material, MT numbers, and nuclear-data libraries. | — |
| [`0_3_revisit_HDF5_extract_temperatures.ipynb`](0_nuclear_data/0_3_revisit_HDF5_extract_temperatures.ipynb) | Explore the structure of OpenMC neutron HDF5 files, inspect groups and attributes, extract temperatures, and compare temperature availability across nuclear-data libraries. | — |
| [`0_4_cross_sections_xml_pugixml.cpp`](https://github.com/marypwchin/openmc-workbench/blob/main/0_nuclear_data/0_4_cross_sections_xml_pugixml.cpp) | Read and explore `cross_sections.xml` in C++ using pugixml. Display the XML elements and their attributes, with an option to choose a nuclear-data library other than the default ENDF/B-VIII.1. | — |
| [`0_5_inspect_hdf5_reactions.cpp`](https://github.com/marypwchin/openmc-workbench/blob/main/0_nuclear_data/0_5_inspect_hdf5_reactions.cpp) | Inspect reaction groups in an OpenMC neutron HDF5 file. | — |

### Cross sections

| File | What it covers | OpenMC API |
| --- | --- | --- |
| [`1_0_ways_to_plot.ipynb`](1_cross_sections/1_0_ways_to_plot.ipynb) | Survey three ways to plot continuous-energy cross sections in OpenMC: `plot_xs()`, `calculate_cexs()`, and direct access to HDF5 data. | [`DataLibrary.from_xml()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.data.DataLibrary.html#openmc.data.DataLibrary.from_xml), [`DataLibrary.get_by_material()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.data.DataLibrary.html#openmc.data.DataLibrary.get_by_material), [`IncidentNeutron.from_hdf5()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.data.IncidentNeutron.html#openmc.data.IncidentNeutron.from_hdf5), [`plot_xs()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.plot_xs.html), [`plotter.calculate_cexs()`](https://docs.openmc.org/en/stable/_modules/openmc/plotter.html#calculate_cexs) |
| [`1_1_ways_to_convert_to_multigroup.ipynb`](1_cross_sections/1_1_ways_to_convert_to_multigroup.ipynb) | Compare three OpenMC multigroup cross-section (MGXS) generation methods for the Pac-Man maze: `material_wise`, `stochastic_slab`, and `infinite_medium`. | [`Geometry.get_all_cells()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Geometry.html#openmc.Geometry.get_all_cells), [`IndependentSource()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.IndependentSource.html), [`Material()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Material.html), [`Material.add_element()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Material.html#openmc.Material.add_element), [`Material.set_density()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Material.html#openmc.Material.set_density), [`Materials()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Materials.html), [`MeshFilter()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.MeshFilter.html), [`RegularMesh()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.RegularMesh.html), [`Settings()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Settings.html), [`Tallies()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Tallies.html), [`Tally()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Tally.html), [`Model()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.model.Model.html), [`plot_xs()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.plot_xs.html), [`Discrete()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.stats.Discrete.html), [`Isotropic()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.stats.Isotropic.html), [`Point()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.stats.Point.html) |

### Materials

| File | What it covers | OpenMC API |
| --- | --- | --- |
| [`2_0_ways_to_define_materials.ipynb`](2_materials/2_0_ways_to_define_materials.ipynb) | Explore four ways to define multi-element materials in OpenMC. | [`Material()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Material.html), [`Material.add_element()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Material.html#openmc.Material.add_element), [`Material.set_density()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Material.html#openmc.Material.set_density), [`Materials()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Materials.html), [`plot_xs()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.plot_xs.html) |

### Geometry

| File | What it covers | OpenMC API |
| --- | --- | --- |
| [`3_0_ways_to_build_pacman_maze.ipynb`](3_geometry/3_0_ways_to_build_pacman_maze.ipynb) | Build the classic [Pac-Man](https://en.wikipedia.org/wiki/Pac-Man) maze from a simple 28 × 31 character map, using CSG and `RectLattice`. Export both geometries for reuse in future variance reduction notebooks. | [`Cell()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Cell.html), [`Geometry()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Geometry.html), [`Geometry.export_to_xml()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Geometry.html#openmc.Geometry.export_to_xml), [`Geometry.get_all_cells()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Geometry.html#openmc.Geometry.get_all_cells), [`Materials()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Materials.html), [`Plots()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Plots.html), [`Universe()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Universe.html), [`XPlane()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.XPlane.html), [`YPlane()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.YPlane.html), [`ZPlane()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.ZPlane.html), [`Model()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.model.Model.html) |

### Run

| File | What it covers | OpenMC API |
| --- | --- | --- |
| [`4_0_breeder_tritium_neutron_maps.ipynb`](4_run/4_0_breeder_tritium_neutron_maps.ipynb) | Map tritium production and neutron spectra in a concentric-spheres model. | [`Cell()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Cell.html), [`CellFilter()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.CellFilter.html), [`EnergyFilter()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.EnergyFilter.html), [`Geometry()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Geometry.html), [`IndependentSource()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.IndependentSource.html), [`Material()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Material.html), [`Material.add_element()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Material.html#openmc.Material.add_element), [`Material.get_nuclides()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Material.html#openmc.Material.get_nuclides), [`Material.mean_free_path()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Material.html#openmc.Material.mean_free_path), [`Material.set_density()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Material.html#openmc.Material.set_density), [`Materials()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Materials.html), [`MeshFilter()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.MeshFilter.html), [`Region.from_expression()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Region.html#openmc.Region.from_expression), [`Settings()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Settings.html), [`Sphere()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Sphere.html), [`StatePoint()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.StatePoint.html), [`Tallies()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Tallies.html), [`Tally()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.Tally.html), [`Model()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.model.Model.html), [`Model.plot()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.model.Model.html#openmc.model.Model.plot), [`Model.run()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.model.Model.html#openmc.model.Model.run), [`plot_xs()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.plot_xs.html), [`plotter.calculate_cexs()`](https://docs.openmc.org/en/stable/_modules/openmc/plotter.html#calculate_cexs), [`Discrete()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.stats.Discrete.html), [`Isotropic()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.stats.Isotropic.html), [`Point()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.stats.Point.html) |
| [`4_1_ways_to_run_and_post_process.ipynb`](4_run/4_1_ways_to_run_and_post_process.ipynb) | Explore different ways to run an OpenMC model, continue simulations, and retrieve tally results. | [`StatePoint()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.StatePoint.html), [`Model.from_model_xml()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.model.Model.html#openmc.model.Model.from_model_xml) |

### MPI OpenMP Slurm

| File | What it covers | OpenMC API |
| --- | --- | --- |
| [`5_0_test_mpi.cpp`](https://github.com/marypwchin/openmc-workbench/blob/main/5_MPI_OpenMP_Slurm/5_0_test_mpi.cpp) | A minimal MPI program that verifies initialization and communication between processes by summing values across them, independently of OpenMC. | — |
| [`5_1_runtime_metrics_from_multisystems_runs.ipynb`](5_MPI_OpenMP_Slurm/5_1_runtime_metrics_from_multisystems_runs.ipynb) | Collect OpenMC runtimes from six different computing systems. To gain familiarity with the OpenMC ecosystem, extract runtime data in three ways: from stdout logs, through `openmc.StatePoint`, and directly from HDF5 files using `h5py`. | [`StatePoint()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.StatePoint.html) |
| [`5_2_combine_tallies_from_multisystems_runs.ipynb`](5_MPI_OpenMP_Slurm/5_2_combine_tallies_from_multisystems_runs.ipynb) | Combine OpenMC statepoints from multiple computing systems and plot neutron fluence and standard-error maps. | [`StatePoint()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.StatePoint.html), [`StatePoint.get_tally()`](https://docs.openmc.org/en/stable/pythonapi/generated/openmc.StatePoint.html#openmc.StatePoint.get_tally) |
<!-- /generated:notebooks -->

## Nuclear-data paths

<!-- shared:data -->
Scripts can break when files are not found at their expected locations. To minimize this problem, OpenMC Workbench keeps nuclear-data paths in one place, rather than requiring them to be specified in each notebook or program.

The nuclear-data libraries reside outside the repository, and the location needs to be specified only once.

### Optional: Install nuclear-data libraries

If you already have the required nuclear-data libraries, you can skip their installation.

Otherwise, see [0_nuclear_data/README.md](0_nuclear_data/README.md).

### Set up nuclear-data paths

From the repository root:

1. **Set the data location.** Copy `data_root.example.txt` to `data_root.txt`, then edit it to specify the path to your nuclear-data directory.

2. **Set up Python.** In the Python environment used by your Jupyter kernel, run:

   ```bash
   python -m pip install -e .
   ```

   Alternatively, run the following directly in a notebook, using the absolute path to your repository:

   ```python
   %pip install -e /absolute/path/to/openmc-workbench
   ```

3. **Set up C++.** From the repository root, run:

   ```bash
   python openmc_workbench_config.py
   ```

Step 2 makes `openmc_workbench_config` importable in Python. The notebooks can then access nuclear-data paths through statements such as:

```python
from openmc_workbench_config import ENDF_B81
```

Step 3 generates `openmc_workbench_config.hpp`, providing the same paths to C++ programs through:

```cpp
#include "openmc_workbench_config.hpp"
```

### Configuration files

| File | Purpose |
|---|---|
| `data_root.txt` | Created and edited by the user; specifies the nuclear-data directory. |
| `openmc_workbench_config.py` | Provided with the repository; discovers nuclear-data directories and makes their paths available to Python. |
| `openmc_workbench_config.hpp` | Generated by Step 3; makes the same paths available to C++. |

Library names such as `ENDF_B80`, `ENDF_B81`, and `FENDL_32C` are generated automatically from existing directory names. If new library directories are added, rerun Step 3 to update the C++ header.

This arrangement allows Python notebooks and C++ programs to use the same nuclear-data paths without maintaining separate path settings.
<!-- /shared:data -->

## Compilers and libraries

<!-- shared:compilers -->
See [docs/compilers_and_libraries.md](docs/compilers_and_libraries.md).
<!-- /shared:compilers -->
