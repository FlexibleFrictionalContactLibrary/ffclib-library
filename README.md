# ffclib-library — problems of the Flexible Frictional Contact Library

## An open collection of frictional contact problems with compliant bilateral constraints

<div align="center">
  <img height="200px" src="./Global/CardilloCxx/cardhouse/cardhouse_hardest.png" alt="cardhouse" title="cardhouse">
  <img height="200px" src="./Global/CardilloCxx/chain_fountain/chain_fountain_hardest.png" alt="chain_fountain" title="chain_fountain">
  <img height="200px" src="./Global/CardilloCxx/chute/chute_hardest.png" alt="chute" title="chute"><br/>
  <img height="200px" src="./Global/CardilloCxx/cilia_walker/cilia_walker_hardest.png" alt="cilia_walker" title="cilia_walker">
  <img height="200px" src="./Global/CardilloCxx/domino/domino_hardest.png" alt="domino" title="domino">
  <img height="200px" src="./Global/CardilloCxx/domino_cube/domino_cube_hardest.png" alt="domino_cube" title="domino_cube"><br/>
  <img height="200px" src="./Global/CardilloCxx/leaning_tower/leaning_tower_hardest.png" alt="leaning_tower" title="leaning_tower">
  <img height="200px" src="./Global/CardilloCxx/net_detailed/net_detailed_hardest.png" alt="net_detailed" title="net_detailed">
  <img height="200px" src="./Global/CardilloCxx/net_wires/net_wires_hardest.png" alt="net_wires" title="net_wires"><br/>
  <img height="200px" src="./Global/CardilloCxx/printer3d/printer3d_hardest.png" alt="printer3d" title="printer3d">
  <img height="200px" src="./Global/CardilloCxx/rubber_band/rubber_band_hardest.png" alt="rubber_band" title="rubber_band">
  <img height="200px" src="./Global/CardilloCxx/slinky/slinky_hardest.png" alt="slinky" title="slinky"><br/>
  <img height="200px" src="./Global/CardilloCxx/stacked_spheres/stacked_spheres_hardest.png" alt="stacked_spheres" title="stacked_spheres">
  <img height="200px" src="./Global/CardilloCxx/strandbeest/strandbeest_hardest.png" alt="strandbeest" title="strandbeest">
</div>

This repository holds the problem files of [ffclib](https://github.com/FlexibleFrictionalContactLibrary/ffclib):
discrete 3D **global frictional contact problems with compliant bilateral constraints**, one HDF5 file per problem.
Each problem is one time step of a multibody or finite element system, in velocities and percussions. It is
fclib's global problem plus a compliance matrix `C` of the bilateral rows (`FORMAT.md` of ffclib):

```
M v = f + H r + G λ                    balance
Gᵀ v + b + C λ = 0                     bilateral rows; C = 0: fclib's perfect constraints
u = Hᵀ v + w                           contact velocities
K*_μc ∋ û_c ⊥ r_c ∈ K_μc               contact law, each contact c (Coulomb: û_c = u_c + (μ_c ‖u_T,c‖, 0, 0))
```

Every file is also an fclib file. fclib readers ignore `/fclib_global/C` and see the rigid problem, which the
stored solution then does not satisfy. Files with compliance say so in `/fclib_global/info/math_info`, and their
`nnz_C` in `manifest.csv` is nonzero. The code (reader, writer, error measures, solvers) is in
[ffclib](https://github.com/FlexibleFrictionalContactLibrary/ffclib). This repository is the counterpart of fclib's
[fclib-library](https://github.com/FrictionalContactLibrary/fclib-library).

## Getting the files

The problem files (`*.hdf5`) are stored with [Git LFS](https://git-lfs.com).

```bash
git lfs install                                   # once per machine
git clone git@github.com:FlexibleFrictionalContactLibrary/ffclib-library.git
# only some families:
GIT_LFS_SKIP_SMUDGE=1 git clone git@github.com:FlexibleFrictionalContactLibrary/ffclib-library.git
cd ffclib-library && git lfs pull --include "Global/CardilloCxx/slinky/*"
```

## Layout

As in fclib-library, the files are under `Global/<producer>/<family>/`. Each family directory holds

| file | content |
|---|---|
| `<family>_<step>.hdf5` | one problem: time step `step` of the run, from t to t + h, with the producer's solution (`/solution`) and its warm start (`/guesses/1`) |
| `manifest.csv` | one row per file: step, time, h, θ, sizes (`nv`, `nc`, `nb`, nonzeros of `M`, `H`, `G`, `C`), file size, and the producer's solver, law, iterations, solve time and residuals |
| `run.cfg` | the producer's configuration of the run, with the overrides of the export at its end |
| `<family>_hardest.png` | the run at one of its hardest moments, its caption names the step or time: bodies colored by speed, contact percussions as arrows |

The 50 files of a family are the 50 steps of the run with the most solver iterations.

## Problems

All families come from [CardilloCxx](https://github.com/CardilloCxx/CardilloCxx), a nonsmooth multibody engine
(rigid bodies, Cosserat rods, Moreau-θ time stepping). Rods are chains of rigid nodes, so `M` is diagonal; their
elasticity is in the compliant bilateral rows.

| family | description | steps | velocities `nv` | contacts `nc` | bilateral rows `nb` | compliant rows | h, θ | size |
|---|---|---|---|---|---|---|---|---|
| `cardhouse` | house of playing cards (A-frames with roof cards) knocked down by a rolling ball | 492–1,787 | 924 | 389–804 | 0 | – | 5e-4 s, 1 | 10 MB |
| `chain_fountain` | chain fountain: a coiled bead chain leaving its box | 23,740–66,039 | 4,776 | 11–1,020 | 795 | 0 | 2e-5 s, 0.6 | 16 MB |
| `chute` | cubes, spheres, cylinders and cones sliding down a chute into a tray | 22,041–61,346 | 13,800–37,200 | 2,376–16,318 | 0 | – | 2.5e-5 s, 0.6 | 163 MB |
| `cilia_walker` | ciliary walkers on flexible cilia (rods) on a vertically vibrated plate | 551–19,769 | 1,962 | 109–201 | 3,756 | 3,600 | 1e-4 s, 0.6 | 15 MB |
| `domino` | collapsing domino tower, 1,696 rigid bodies | 1,295–2,880 | 10,176 | 7,126–11,133 | 0 | – | 1e-3 s, 1 | 122 MB |
| `domino_cube` | collapsing block of dominoes, 27,136 rigid bodies | 94, 1,831–2,163 | 162,816 | 115,801–216,281 | 0 | – | 1e-3 s, 0.5 | 1.7 GB |
| `leaning_tower` | two towers of slender blocks stacked with a lateral offset | 2–2,606 | 276 | 106–250 | 0 | – | 5e-4 s, 1 | 5 MB |
| `net_detailed` | pull test on five rockfall net rings, every wire a Cosserat rod | 584–4,489 | 18,360 | 2,097–3,429 | 18,360 | all | 1e-4 s, 1 | 153 MB |
| `net_wires` | an 850 kg rock and 25 smaller ones dropped on a rockfall ring net (10 × 10 + 9 × 9 rings), every wire a Cosserat rod | 2,025–3,348 | 670,458 | 65,949–82,183 | 669,016 | all | 1e-4 s, 1 | 4.4 GB |
| `printer3d` | CoreXY 3D printer, belts as Cosserat rods | 2–39,980 | 12,744 | 128–177 | 12,746 | 12,516 | 1e-4 s, 0.8 | 53 MB |
| `rubber_band` | rubber bands (Cosserat rods) with self-contact | 1,935–3,107 | 5,760 | 76–246 | 5,760 | all | 1e-4 s, 0.6 | 29 MB |
| `slinky` | slinky on a staircase, a Cosserat rod of 825 elements with self-contact | 27–1,465 | 4,956 | 3,009–7,155 | 4,950 | all | 5e-4 s, 0.6 | 154 MB |
| `stacked_spheres` | spheres stacked in a square tube on a driven cube | 105–1,995 | 114 | 39–57 | 0 | – | 5e-3 s, 0.5 | 3 MB |
| `strandbeest` | one Theo Jansen leg (Strandbeest linkage) of elastic links | 90–19,578 | 1,068 | 1–8 | 3,018 | 2,970 | 5e-4 s, 0.6 | 13 MB |

All families are under `Global/CardilloCxx/`. Ranges are over the 50 files of a family.

**Stored solutions.** CardilloCxx's condensed solver with Coulomb's law; `domino_cube`: projected Jacobi with
Coulomb's law; `strandbeest`: QOCO with the convexified law. `manifest.csv` lists, per file, the solver's iterations, its solve time and the natural map of the contact law
(`natural_map`, `natural_map_coulomb`; CardilloCxx's weighting) and the bilateral residual. These are the accuracies
of a time-stepping run, not reference solutions to high accuracy.

## Reading and checking

```bash
# ffclib: read a file, print the errors of the stored solution, solve it again (default: Schur Gauss–Seidel)
build/ffclib_solve Global/CardilloCxx/slinky/slinky_000027.hdf5
```

The C++ interface (`ffclib::read`, `ffclib::errors`, the solvers) is described in ffclib's README. Without ffclib,
any HDF5 reader works; the layout is fclib's (`/fclib_global/M`, `H`, `G`, `C` as CSparse matrix groups,
`/fclib_global/vectors/f`, `w`, `mu`, `b`, `/solution/v`, `r`, `l`, `u`).

Units are SI (m, kg, s, rad). Rigid body velocities are (v, ω), with ω in the body frame. `r` and `λ` are
percussions (N s). `/fclib_global/info/description` names the producer's version, the scene, the step and the
stored solution.

## License

Apache License 2.0 (`LICENSE`), as ffclib and fclib.
