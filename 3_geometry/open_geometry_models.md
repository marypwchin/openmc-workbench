# Open geometry models

Before building a geometry from scratch, it is worth asking who has already built one. OpenMC models sit in tutorials, benchmark suites and fusion workshops, spread over many repositories. This page gathers them in one place: what each looks like, what it is good for, and where the source lives.

The links and models were checked on 24 December 2026, against OpenMC 0.16.0.

## Look up by construct

| To see | Open |
|---|---|
| `RectLattice`, the plain case | PWR fuel assembly |
| `RectLattice` inside `RectLattice` | nested lattice, PWR core, OPR1000 |
| `RectLattice` in three dimensions | C5G7, three-region cube, Tinkertoy II |
| `HexLattice` and its orientation | hexagonal lattice; SFR, VHTR and VVER |
| Pins in rings, with no lattice at all | CANDU bundle |
| Randomly packed spheres | TRISO box |
| Cells subdivided for random ray | random-ray pin cell |
| A cavity cut out with `~` | concrete sphere with a steel pocket, spherical blanket |
| Labyrinths, casks and hot cells | the shielding section |
| CAD-based geometry through DAGMC | Paramak, CAD notebook, stellarator, MSRE |

In the reactor slices, reds, yellows and purples are fuel, pale blue is water, white is void or gas. Each picture carries its own legend.

## Small enough to read in one sitting

| Model | What it shows | Source |
|---|---|---|
| PWR pin cell | Fuel, cladding, water: the smallest reactor there is | [`pwr_pin_cell()`](https://github.com/openmc-dev/openmc/blob/v0.16.0/openmc/examples.py) |
| PWR fuel assembly | 17 × 17 pins with 25 guide-tube positions | [`pwr_assembly()`](https://github.com/openmc-dev/openmc/blob/v0.16.0/openmc/examples.py) |
| PWR core | 241 identical assemblies in a vessel; the OECD/NEA Monte Carlo Performance benchmark | [`pwr_core()`](https://github.com/openmc-dev/openmc/blob/v0.16.0/openmc/examples.py) |
| Random-ray pin cell and 2 × 2 lattice | Rings and sectors that become source regions | [`random_ray_pin_cell()`, `random_ray_lattice()`](https://github.com/openmc-dev/openmc/blob/v0.16.0/openmc/examples.py) |
| Multigroup slab | A single slab, 929.45 cm thick, or as many layers as you ask for | [`slab_mg()`](https://github.com/openmc-dev/openmc/blob/v0.16.0/openmc/examples.py) |
| Nested lattice | A lattice as the fill of another | [examples/lattice/nested](https://github.com/openmc-dev/openmc/blob/v0.16.0/examples/lattice/nested/build_xml.py) |
| Hexagonal lattice in three layers | A `HexLattice` that changes along z | [examples/lattice/hexagonal](https://github.com/openmc-dev/openmc/blob/v0.16.0/examples/lattice/hexagonal/build_xml.py) |
| Hexagonal lattice, two orientations | `orientation = 'x'` against `'y'` | [hexagonal-lattice.ipynb](https://github.com/openmc-dev/openmc-notebooks/blob/main/hexagonal-lattice.ipynb) |
| CANDU bundle | 37 elements placed ring by ring with `translation` | [candu.ipynb](https://github.com/openmc-dev/openmc-notebooks/blob/main/candu.ipynb) |
| TRISO box | Coated particles packed to 30% by volume | [triso.ipynb](https://github.com/openmc-dev/openmc-notebooks/blob/main/triso.ipynb) |
| CAD fuel pin and teapot | Loading a ready-made DAGMC file | [cad-based-geometry.ipynb](https://github.com/openmc-dev/openmc-notebooks/blob/main/cad-based-geometry.ipynb) |

The functions are part of the OpenMC Python package, one import away:

```python
import openmc.examples

model = openmc.examples.pwr_assembly()
model.plot()
```

<p>
  <img src="open_models/pwr_pin_cell.png" alt="PWR pin cell: a fuel disk in a cladding ring in water" width="400">
  <img src="open_models/pwr_assembly.png" alt="17 by 17 PWR fuel assembly with guide tubes" width="400">
  <img src="open_models/pwr_core.png" alt="PWR core with 241 assemblies, horizontal and vertical slices" width="400">
  <img src="open_models/random_ray_pins.png" alt="Random-ray pin cell and 2 by 2 lattice, showing rings and sectors" width="400">
  <img src="open_models/nested_lattice.png" alt="Pins of three sizes in a nested square lattice" width="400">
  <img src="open_models/hexagonal_lattice_3d.png" alt="Hexagonal lattice with iron above and below the fuel" width="400">
  <img src="open_models/hexagonal_lattice.png" alt="The same hexagonal lattice in y and x orientation" width="400">
  <img src="open_models/candu_bundle.png" alt="37-element CANDU bundle inside pressure and calandria tubes" width="400">
  <img src="open_models/triso_box.png" alt="Slice through a box of randomly packed TRISO particles" width="400">
</p>

## Something to get through

Deep penetration, streaming and a detector on the far side: these are the geometries to try when comparing variance-reduction methods.

| Model | What it shows | Source |
|---|---|---|
| Concrete sphere with a steel pocket | Nearly a meter of concrete between source cavity and detector; new in OpenMC 0.16.0 | [`sphere_with_shielded_pocket()`](https://github.com/openmc-dev/openmc/blob/v0.16.0/openmc/examples.py) |
| Three-region cube | Source, void and absorber; a second version adds two detectors outside | [`random_ray_three_region_cube()`, `random_ray_three_region_cube_with_detectors()`](https://github.com/openmc-dev/openmc/blob/v0.16.0/openmc/examples.py) |
| Shielded room | A 5 m × 13 m room behind 1 m of concrete, with a corridor to stream along | [5_shielded_room_fw_cadis.ipynb](https://github.com/fusion-energy/neutronics-workshop/blob/main/tasks/task_14_variance_reduction/5_shielded_room_fw_cadis.ipynb) |
| Lead-shielded cask | Nested cylinders, the lead split into layers for weight windows | [7_cask_photon_global_fw_cadis.ipynb](https://github.com/fusion-energy/neutronics-workshop/blob/main/tasks/task_14_variance_reduction/7_cask_photon_global_fw_cadis.ipynb) |
| Hot cell | A square lead box, layered in the same way | [8_hot_cell_photon_local_fw_cadis.ipynb](https://github.com/fusion-energy/neutronics-workshop/blob/main/tasks/task_14_variance_reduction/8_hot_cell_photon_local_fw_cadis.ipynb) |

<p>
  <img src="open_models/shielded_pocket.png" alt="Concrete sphere with an air cavity on the left and a steel pocket on the right" width="400">
  <img src="open_models/three_region_cubes.png" alt="Three-region cube without and with external detectors" width="400">
  <img src="open_models/shielded_room.png" alt="Plan and elevation of a concrete room with a corridor" width="400">
  <img src="open_models/cask_and_hot_cell.png" alt="Cross sections of a lead-shielded cask and a lead hot cell" width="400">
</p>

## Models with a reference answer

A geometry is more useful when there is something to compare the result with.

| Model | What it shows | Source |
|---|---|---|
| BEAVRS | A full PWR: three enrichments, burnable absorbers, grid spacers, neutron shield panels, and measured data | [mit-crpg/BEAVRS](https://github.com/mit-crpg/BEAVRS/tree/master/models/openmc) |
| C5G7 | UO₂ and MOX assemblies, in 2D and 3D, with control rods in and out | [c5g7](https://github.com/mit-crpg/benchmarks/tree/master/c5g7/openmc) |
| OPR1000 | 177 assemblies, four enrichments and gadolinium rods | [opr](https://github.com/mit-crpg/benchmarks/tree/master/opr/openmc) |
| Source-convergence suite | Checkerboard fuel storage, irradiated fuel pins, three thick slabs, an array of spheres | [source-convergence](https://github.com/mit-crpg/benchmarks/tree/master/source-convergence) |
| ICSBEP criticality cases | 115 benchmarks, from bare spheres to water-moderated lattices | [icsbep](https://github.com/mit-crpg/benchmarks/tree/master/icsbep) |
| B&W critical lattice | LEU-COMP-THERM-008: thousands of low-enriched rods in borated water | [leu-comp-therm-008](https://github.com/mit-crpg/benchmarks/tree/master/icsbep/leu-comp-therm-008/openmc) |
| ZEUS | HEU-MET-INTER-006: thin plates between graphite, in a copper reflector | [heu-met-inter-006](https://github.com/mit-crpg/benchmarks/tree/master/icsbep/heu-met-inter-006/openmc) |
| Tinkertoy II | HEU-MET-FAST-026: a small box in a very large concrete room, so the room matters | [heu-met-fast-026](https://github.com/mit-crpg/benchmarks/tree/master/icsbep/heu-met-fast-026/openmc) |

<p>
  <img src="open_models/beavrs.png" alt="BEAVRS core and a zoom on its fuel pins" width="400">
  <img src="open_models/c5g7.png" alt="C5G7 quarter core, plan view and rodded vertical slice" width="400">
  <img src="open_models/opr1000.png" alt="One quarter of the OPR1000 core" width="400">
  <img src="open_models/checkerboard_storage.png" alt="Checkerboard of fuel assemblies and water cells beside concrete walls" width="400">
  <img src="open_models/interacting_spheres.png" alt="Five by five array of metal spheres in air" width="400">
  <img src="open_models/leu_comp_therm_008.png" alt="B and W critical lattice in a water tank" width="400">
  <img src="open_models/heu_met_inter_006.png" alt="ZEUS assembly: thin plates in graphite inside a copper reflector" width="400">
  <img src="open_models/heu_met_fast_026.png" alt="Tinkertoy II box, close up and inside its concrete room" width="400">
</p>

## Tokamaks, and a gentle way in

| Model | What it shows | Source |
|---|---|---|
| Spherical blanket with a center column | The simplest fusion-like geometry: two shells and a cylinder | [2_intermediate_csg_geometry.ipynb](https://github.com/fusion-energy/neutronics-workshop/blob/main/tasks/task_03_making_CSG_geometry/2_intermediate_csg_geometry.ipynb) |
| Paramak tokamak and spherical tokamak | CAD built from a list of layer thicknesses | [Paramak examples](https://github.com/fusion-energy/paramak/tree/main/examples) |
| SPARC, ITER, EU DEMO and ARC | Simplified reactors read off published figures, also in Paramak | [reactors_from_papers.py](https://github.com/fusion-energy/paramak/blob/main/examples/reactors_from_papers.py) |

Paramak makes CAD, not CSG. Its models reach OpenMC through DAGMC; the [neutronics workshop](https://github.com/fusion-energy/neutronics-workshop/tree/main/tasks/task_16_converting_CAD_geometry_to_DAGMC) walks through the conversion.

<p>
  <img src="open_models/sphere_with_center_column.png" alt="Spherical blanket and first wall around a center column" width="400">
  <img src="open_models/paramak_tokamaks.png" alt="Cutaway CAD of a tokamak and a spherical tokamak" width="400">
  <img src="open_models/paramak_paper_reactors.png" alt="Cutaway CAD of SPARC, ITER, EU DEMO and ARC" width="400">
</p>

## Worth the click

No pictures for these: their repositories either state no license or use a copyleft one (GPL, LGPL), which does not mix easily with this page's CC BY figures.

| Model | What it shows | Source | License |
|---|---|---|---|
| BWR, RBMK, SFR, TRIGA, VHTR, VVER | Notional reactors, one notebook each | [BWR](https://github.com/mit-crpg/openmc-reactor-examples/blob/main/BWR.ipynb), [RBMK](https://github.com/mit-crpg/openmc-reactor-examples/blob/main/RBMK.ipynb), [SFR](https://github.com/mit-crpg/openmc-reactor-examples/blob/main/SFR.ipynb), [TRIGA](https://github.com/mit-crpg/openmc-reactor-examples/blob/main/TRIGA.ipynb), [VHTR](https://github.com/mit-crpg/openmc-reactor-examples/blob/main/VHTR.ipynb), [VVER](https://github.com/mit-crpg/openmc-reactor-examples/blob/main/VVER.ipynb) | none stated |
| Simple tokamak, twice | A simplified tokamak, once in CSG and once in DAGMC | [CSG](https://github.com/openmc-dev/openmc-performance-bench/blob/main/benchmarks/models/simple_tokamak_csg.py), [DAGMC](https://github.com/openmc-dev/openmc-performance-bench/blob/main/benchmarks/models/simple_tokamak_dagmc.py) | none stated |
| Jetson 2D | JET reduced to concentric cylinders in a 40 m room with a 2.5 m concrete shield; run analog, with weight windows and with random ray | [_jetson2d.py](https://github.com/openmc-dev/openmc-performance-bench/blob/main/benchmarks/models/_jetson2d.py) | none stated |
| Eos stellarator | A neutron-source stellarator in DAGMC; the mesh downloads separately | [stellarator.py](https://github.com/openmc-dev/openmc-performance-bench/blob/main/benchmarks/models/stellarator.py) | none stated |
| AP1000, ACR-700 and VVER-1000 assemblies | Plain XML from the OpenMC 0.8.0 days | [OpenMCProject](https://github.com/ahmedkmadani/OpenMCProject) | none stated |
| Tokamak for multiphysics | First wall, breeder, multiplier, divertor and vessel, coupled to MOOSE | [tokamak](https://github.com/neams-th-coe/cardinal/tree/devel/tutorials/tokamak) | LGPL 2.1 |
| Fast-reactor and gas-reactor assemblies | More geometries to take from Cardinal's coupled tutorials | [openmc_subchannel](https://github.com/neams-th-coe/cardinal/tree/devel/tutorials/openmc_subchannel), [gas_assembly](https://github.com/neams-th-coe/cardinal/tree/devel/tutorials/gas_assembly) | LGPL 2.1 |
| Molten-Salt Reactor Experiment | Detailed CAD of the 1960s Oak Ridge reactor | [openmsr/msre](https://github.com/openmsr/msre) | GPL 3.0 |

For what comes next, the [OpenMC Ecosystem](https://github.com/openmc-dev/openmc-ecosystem) list is the place to watch.

## How the pictures were made

The slices are drawn from the models themselves, not redrawn by eye: each geometry was built from its source with the OpenMC 0.16.0 Python API and sampled on a grid. As a check, 7,080 random points across these models and a few of their neighbors were also looked up with OpenMC's own `Geometry.find()`, and every one agreed.

The CANDU, hexagonal-lattice and TRISO slices come from the notebooks as they shipped with OpenMC 0.12.0, under its MIT license. In the current notebooks the hexagonal lattice has gained a ring and the TRISO particles use a different random seed.

The Paramak pictures are stills from its documentation, © 2024 Fusion Energy and Paramak contributors, [MIT license](https://github.com/fusion-energy/paramak/blob/main/LICENSE). The other pictured models are also MIT-licensed: [OpenMC](https://github.com/openmc-dev/openmc/blob/v0.16.0/LICENSE), [MIT CRPG benchmarks](https://github.com/mit-crpg/benchmarks/blob/master/LICENSE), [BEAVRS](https://github.com/mit-crpg/BEAVRS/blob/master/LICENSE) and the [neutronics workshop](https://github.com/fusion-energy/neutronics-workshop/blob/main/LICENSE).
