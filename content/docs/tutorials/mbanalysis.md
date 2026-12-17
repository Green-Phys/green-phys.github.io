---
title: Post-Processing with Green-MBTools (Pesto)
linkTitle: Pesto (Post-Processing)
weight: 3
math: true
---

The [Green-MBTools package](https://github.com/Green-Phys/green-mbtools) is a Python toolkit for initialization and post-processing of Green's function calculations in the Green Software Package.
It has two sub-modules:

* `mint` (Mean-field INput generation Toolkit) generates input files for the Green WeakCoupling and SEET solvers.
* `pesto` (Post-processing Evaluation Software TOols) provides post-processing tools such as analytic continuation, Wannier interpolation, orthogonalization schemes, Mulliken analysis, and Matsubara transformations.

This tutorial focuses on `pesto`.

{{< note >}}
`green_mbtools.pesto` was previously distributed as the standalone `mbanalysis` package. Existing scripts that do `from mbanalysis import mb` will keep working, since `mbanalysis` is kept as a compatibility alias for `green_mbtools.pesto`.
{{< /note >}}

For a complete guide and source-code documentation, see the [package website](https://green-phys.github.io/green-mbtools).
Several example Python scripts for the `pesto` module are provided in the [GitHub repository](https://github.com/Green-Phys/green-mbtools/tree/master/examples); the key components are walked through below.

## Installation

To install the `green-mbtools` binary package, run

```Shell
pip install green-mbtools
```

This is also covered in the [installation](/docs/installation/from_sources) and [input preparation](/docs/getting-started/preparing_input) guides.
For more detail, see the [Green-MBTools package website](https://green-phys.github.io/green-mbtools).

## Quickstart

Several [example scripts](https://github.com/Green-Phys/green-mbtools/tree/master/examples) covering post-processing of Green output are provided in the Green-MBTools repository.
For a detailed explanation of these scripts, see the [package website](https://green-phys.github.io/green-mbtools/examples.html).

A typical post-processing pipeline has four steps: initialize the post-processing class, interpolate onto a high-symmetry path, orthogonalize the basis, and analytically continue to the real axis.
The snippets below build on one another and share a single set of imports:

```python
from ase.spacegroup import crystal
from green_mbtools.pesto import mb, orth
import h5py
import matplotlib.pyplot as plt
import numpy as np
```

{{< tip >}}
Migrating an older script? Replace `from mbanalysis import mb` with `from green_mbtools.pesto import mb` -- the API is unchanged.
{{< /tip >}}

### Step 1: Initialize the post-processing class

To post-process `green-mbpt` output, initialize the `MB_post` class from the input, output, and Matsubara-grid (IR grid) files:

```python
# path to files
input_path = "path/to/input.h5"
output_path = "path/to/sim.h5"
ir_path = "path/to/ir/grid.h5"

my_mb = mb.initialize_MB_post(output_path, input_path, ir_path)

# green-mbtools <= 1.1.0 does not store the k-mesh in my_mb (Green-Phys/green-mbtools#82);
# set it from the input file before calling wannier_interpolation
with h5py.File(input_path, "r") as f:
    my_mb.kmesh = f["symmetry/k/mesh_scaled"][()]
```

### Step 2: Wannier interpolation

For solid-state calculations, quantities such as orbital occupancy and the spectral function are usually plotted along the
high-symmetry path connecting special _k_-points in the Brillouin zone. Simulations, however, run on an evenly sampled
_k_-point mesh, so interpolating results onto the high-symmetry path is a necessary post-processing step. The
`wannier_interpolation` member function handles this:

```python
# high-symmetry path, e.g. for silicon
a, b, c = 5.43, 5.43, 5.43  # angstroms
alpha, beta, gamma = 90, 90, 90  # angles
group = 227
cc = crystal(
    symbols=['Si', 'Si'],
    basis=[(0.0, 0.0, 0.0), (0.25, 0.25, 0.25)],
    spacegroup=group,
    cellpar=[a, b, c, alpha, beta, gamma], primitive_cell=True
)
path = cc.cell.bandpath('LGXKGK', npoints=100)
kpts_inter = path.kpts

G_tk_int, Sigma_tk_int, tau_mesh, Fk_int, Sk_int = my_mb.wannier_interpolation(kpts_inter, hermi=True)
```

`kpts_inter` gives the _k_-points onto which results are interpolated, and `hermi=True` tells the routine that the
interpolated quantities are Hermitian. The interpolation returns:

* `G_tk_int`: Green's function
* `Sigma_tk_int`: self-energy
* `tau_mesh`: imaginary-time grid
* `Fk_int`: Fock matrix (including the static part of the self-energy)
* `Sk_int`: overlap matrix

{{< tip >}}
Interpolation accuracy depends on the original Brillouin-zone grid. The
[spectral analysis script](#spectra-from-a-checkpoint) interpolates the Fock
matrix and dynamic self-energy. For atomic-orbital input it evaluates the
overlap directly on the path with PySCF. For input stored in an orthonormal
basis it uses the identity overlap.
{{< /tip >}}

#### Choosing an interpolation scheme

The example above uses Wannier interpolation. The command-line options in
[Green-MBTools PR #86](https://github.com/Green-Phys/green-mbtools/pull/86)
let you choose the scheme in `wannier_fock.py` and `nvnl_winter_analysis.py`.

* `--interpolation wannier` (default) uses the same rectangular set of lattice translations for all orbital pairs.
* `--interpolation ws` uses Wigner–Seitz (WS) distances to select the closest periodic images for each orbital pair.
  Equally close images contribute with equal weight.

The WS option follows the minimal-distance replica selection (MDRS) principle
used by [Wannier90's `use_ws_distance`](https://wannier90.readthedocs.io/en/latest/user_guide/wannier90/notes_interpolations/)
([Pizzi et al., 2020](https://doi.org/10.1088/1361-648X/ab51ff)).
The Green-MBTools scripts use atomic positions as orbital centers, an approximation
when orthogonalization mixes orbitals on different sites.

### Step 3: Orthogonalization

Simulations in _Green_ are performed in the atomic-orbital basis, which is non-orthogonal. The `green_mbtools.pesto.orth`
module transforms the output Green's function and self-energy into an orthonormal basis, which is better suited to
visualization and analysis.

Green-MBTools supports three orthogonalization schemes: symmetric atomic orbitals (AO), canonical AO, and molecular orbitals.
Here's an example using symmetric AOs:

```python
gtau_orth = orth.sao_orth(G_tk_int, Sk_int, type='g')
```

Orthogonalizing a Green's function or density matrix differs from orthogonalizing a Fock matrix or self-energy; the
`type` keyword tells `sao_orth` which case applies:

* `type='g'` for a Green's function or density matrix,
* `type='f'` for a Fock or self-energy matrix.

### Step 4: Analytic continuation

Green simulations run on the imaginary-time and Matsubara-frequency axes. To obtain the spectral function, these results
must be analytically continued to the real-frequency axis.

Green-MBTools supports four analytic continuation methods:

* Nevanlinna (default),
* Caratheodory,
* Pole estimation and semi-definite relaxation (PES), and
* Maxent.

Nevanlinna offers a good balance of accuracy and stability in our experience, so it's exposed as a default member
function of `MB_post`:

```python
# Nevanlinna continuation is applied to the orbital-diagonal elements only
gdiag_orth = np.diagonal(gtau_orth, axis1=-2, axis2=-1)

# Nevanlinna analytic continuation to get the spectral function on the real axis,
# with frequencies between -5 and 5 a.u. over 1001 grid points and a broadening of 0.01
freqs, Aw = my_mb.AC_nevanlinna(gtau_orth=gdiag_orth, n_real=1001, w_min=-5.0, w_max=5.0, eta=0.01)

# trace over spin, k-points, and orbitals
Aw_traced = np.einsum('wska -> w', Aw)

# plot the density of states
freqs_ev = freqs * 27.211  # convert frequency from a.u. to eV
plt.plot(freqs_ev, Aw_traced)
plt.show()
```

{{< callout type="info" >}}
`AC_nevanlinna` runs the continuation in parallel worker processes. On macOS and Windows, a script that calls it must keep its top-level code under `if __name__ == "__main__":`, as in the complete example below; otherwise Python stops with a `RuntimeError` about starting a new process before bootstrapping has finished.
{{< /callout >}}

### Putting it all together

```python
from ase.spacegroup import crystal
from green_mbtools.pesto import mb, orth
import h5py
import matplotlib.pyplot as plt
import numpy as np

if __name__ == "__main__":

    # Step 1: initialize
    input_path = "path/to/input.h5"
    output_path = "path/to/sim.h5"
    ir_path = "path/to/ir/grid.h5"
    my_mb = mb.initialize_MB_post(output_path, input_path, ir_path)
    with h5py.File(input_path, "r") as f:  # needed for green-mbtools <= 1.1.0
        my_mb.kmesh = f["symmetry/k/mesh_scaled"][()]

    # Step 2: Wannier interpolation (silicon high-symmetry path)
    a, b, c = 5.43, 5.43, 5.43
    alpha, beta, gamma = 90, 90, 90
    cc = crystal(
        symbols=['Si', 'Si'],
        basis=[(0.0, 0.0, 0.0), (0.25, 0.25, 0.25)],
        spacegroup=227,
        cellpar=[a, b, c, alpha, beta, gamma], primitive_cell=True
    )
    kpts_inter = cc.cell.bandpath('LGXKGK', npoints=100).kpts
    G_tk_int, Sigma_tk_int, tau_mesh, Fk_int, Sk_int = my_mb.wannier_interpolation(kpts_inter, hermi=True)

    # Step 3: orthogonalize to the symmetric-AO basis
    gtau_orth = orth.sao_orth(G_tk_int, Sk_int, type='g')

    # Step 4: analytically continue the orbital-diagonal elements and plot the density of states
    gdiag_orth = np.diagonal(gtau_orth, axis1=-2, axis2=-1)
    freqs, Aw = my_mb.AC_nevanlinna(gtau_orth=gdiag_orth, n_real=1001, w_min=-5.0, w_max=5.0, eta=0.01)
    Aw_traced = np.einsum('wska -> w', Aw)
    freqs_ev = freqs * 27.211

    plt.plot(freqs_ev, Aw_traced)
    plt.show()
```

## Spectra from a checkpoint

The [spectral analysis script](https://github.com/Green-Phys/green-mbtools/blob/master/examples/useful_scripts/nvnl_winter_analysis.py)
combines interpolation, Dyson reconstruction and Nevanlinna continuation.
Check the script's `--help` for your release. The options below apply to
versions that expose `--interpolation`.

For example, from a Green-MBTools checkout, use the matching GW checkpoint,
mean-field input and IR grid for a silicon band path.

```bash
python examples/useful_scripts/nvnl_winter_analysis.py \
  --input input.h5 --sim sim.h5 --ir_file grid.h5 --method gw \
  --interpolation wannier --bandpath L G X W K G --bandpts 100 \
  --orth sao --out bands.h5
```

The script reads the iteration selected by `/iter` unless you pass `--iter N`.
It writes orbital-resolved spectra to `bands.h5` and the sum over spin and
selected orbitals at each k-point to `traced_bands.h5`.

| Requested output | Options | Behavior |
| --- | --- | --- |
| Rectangular Wannier path | `--interpolation wannier` (default) | Uses a common rectangular set of lattice translations. |
| Wigner–Seitz path | `--interpolation ws` | Uses shortest periodic images for each orbital pair and averages ties. Requires a full uniform mesh after symmetry expansion. |
| Source mesh | `--wannier 0` | Skips path interpolation. Ignores `--interpolation`, `--bandpath` and `--bandpts`. The path coordinate is the source mesh index. |

The switch `--wannier 1` enables either path scheme and is on by default.
The spectral script interpolates in the stored orbital basis. See
[Choosing an interpolation scheme](#choosing-an-interpolation-scheme)
for how the two schemes handle orbital centers.

### Updating earlier spectral commands

* Supply the required `--ir_file` for the simulation. Add `--legacy-ir` only
  for the older IR grid format. This flag is independent of interpolation.
* The default inverse temperature changed from 100 to the last entry of
  `Selfenergy/mesh` in the selected iteration, falling back to `G_tau/mesh`.
  Pass a positive, finite `--beta` to override it, for example `--beta 100`
  if that matches the calculation.
* Optional `--method gw`, `--method gf2` or `--method seet` records a
  `method` attribute in both output files. It leaves the calculation unchanged.
* `--orth sao` (default) uses symmetric Löwdin orbitals, `--orth co` uses
  canonical Löwdin orbitals and `--orth mo` uses canonical molecular orbitals.
  With `mo`, `--mo_range START STOP` selects a zero-based, stop-exclusive
  slice for continuation. The default `0 -1` excludes the last orbital.
* Remove the deprecated `--celltype` option. The script ignores it and reads
  the cell geometry from the input file.

For publication, follow the [GREEN citation guidance](/docs/publications/)
and cite the methods used for the calculation and continuation.

## Other useful scripts

Practical scripts combining initialization, Wannier interpolation, orthogonalization, and analytic continuation are
available in the [examples/useful_scripts](https://github.com/Green-Phys/green-mbtools/tree/master/examples/useful_scripts)
directory:

* `nvnl_winter_analysis.py` supports various orthogonalization schemes and returns the full orbital-resolved spectral
  function and occupancies along a specified high-symmetry path.
* `nvnl_analysis_mol.py` provides the same functionality for molecules; `plot_dos_mol.py` plots the resulting molecular
  density of states.
* `wannier_fock.py` is a fast, inexpensive script that interpolates DFT results along the high-symmetry path to
  generate mean-field band structures.
* `wannier_occ.py` interpolates the density matrix and occupation numbers along the high-symmetry path.
