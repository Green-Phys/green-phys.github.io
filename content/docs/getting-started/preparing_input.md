---
title: Preparing Input (PySCF)
linkTitle: Preparing Input (PySCF)
weight : 1
---

The first step of any simulations with `Green` is the preparation of the input data, which includes the calculation of the Coulomb and one-body integrals as well as a starting density matrix out of geometry, atom, k-point, and basis information.
`Green` provides a convenient `python` package `green-mbtools` Currently we use an interface with [PySCF](https://pyscf.org/) to prepare input data.
If your python installation does not have `green-mbtools` available (type `python` and, in the python prompt, `import green_mbtools`), you will need to follow the instructions at [PyPI](https://pypi.org/project/green-mbtools) 
or execute `pip install green-mbtools`.

## Initial Mean Field solution

To generate input data a user has to call the `python/init_data_df.py` script located either in the source directory or in the installation directory (for a simple example see the [Si example](/docs/getting-started/examples/si)).
The following parameters are mandatory:

  - `--a`  the lattice vectors of the unit cell, one vector per line (see `a.dat` in the [Si example](/docs/getting-started/examples/si)).
  - `--atom`  the atoms in the unit cell, one `<element> <x> <y> <z>` line per atom (see `atom.dat` in the Si example).
  - `--nk`  number of the reciprocal space points in each direction.
  - `--basis`  Gaussian basis set. The basis set can be specified either as a single basis for every atom in the unit cell or for each atom individually.

Both `--a` and `--atom` accept either a path to a file or the geometry given directly as a string.

### Pseudopotentials

Some basis sets require to use effective potential for core electron that are removed from the calculation. For that reason `Green` allows to specify
psuedo potential using `--pseudo` keyword. 

By default, `init_data_df.py` generates [`input.h5`](/docs/components/data-formats/input-file/), which contains the system parameters, symmetry metadata, and initial mean-field solution needed by `green-mbpt`. In addition, the script generates two directories of density-fitted Coulomb integrals: `df_hf_int`, used for the mean-field (Hartree–Fock) part, and `df_int`, used for the correlated (GW/GF2) part, which includes the [finite-size correction](#finite-size-correction) described below.
The one-body integrals (overlap, core Hamiltonian, Fock matrix) are stored in `input.h5`. The directory names can be changed with `--hf_int_path` and `--int_path`.

### Mean-field convergence

The PySCF mean-field calculation that produces the initial solution can be controlled with:

  - `--max_iter`  maximum number of mean-field iterations (default `100`).
  - `--damping`  damping factor for the density matrix between iterations (default `0`, no damping).
  - `--diis_space`  number of DIIS vectors kept (default `16`).
  - `--diis_start_cycle`  iteration at which DIIS extrapolation starts (default `1`).
  - `--init_guess`  PySCF initial guess: `minao` (default), `atom`, or `hcore`. It is used only for a fresh start: a `tmp.chk` checkpoint in the working directory, or a density matrix given with `--dm0`, takes precedence.
  - `--smearing_method`  occupation smearing, `fermi` (Fermi–Dirac) or `gauss` (Gaussian); off by default. Requires `--smearing_sigma`, the smearing width in Hartree. Not available for molecular calculations with `--x2c 2`, which `green-mbtools` rejects; periodic `--x2c 2` calculations support smearing.

`--diis_space`, `--diis_start_cycle`, `--init_guess`, and the smearing options were added after `green-mbtools` 1.1.0; the defaults reproduce the earlier behavior.
Smearing changes the mean-field solution written to `input.h5`, not only its convergence: the stored Fock and density matrices are those of the smeared calculation. Report the method and width with any results obtained from it.

### High-symmetry path

After the simulation is performed, results (such as band structures) could be displayed along a high-symmetry path.
Before performing Green's function calculations, it helps to prepare the overlap matrix and one-electron integrals along this path in the Brillouin zone.
To obtain these quantities, we use `init_data_df.py` once again, but with the flag `--job sym_path`.
In addition to this option, one needs to specify the high-symmetry points on the path and the total number of points along the path by providing the two parameters `--high_symmetry_path` and `--high_symmetry_path_points`.
To see all available high-symmetry points for a chosen system, use theoption `--print_high_symmetry_points`.


### Finite size correction

The two-body finite-size correction is selected with `--finite_size_kind` (`ewald`, `gf2`, `gw`, `gw_s`, `coarse_grained`; default `ewald`). With the default, `df_int` contains Ewald-corrected integrals.
