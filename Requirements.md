## Python

Python 3.8+.

## Core dependencies

Installed automatically by `pip install .`: `numpy`, `pyyaml`, `matplotlib`, `astropy`, `scipy`, `pyPLUTO` (installed from its own git repository, see note below), `pyrap`, `pillow`.

## Optional dependencies

Two extras are **not** installed by default, since only specific tools need them:

| Extra | Installs | Needed for |
|---|---|---|
| `casa` | `casaconfig`, `casatools` | `blobrender.make-ms` |
| `plotting` | `aplpy` | optional plotting inside `blobrender.resize-fits` |

Install either with:

```sh
pip install -e '.[casa]'
pip install -e '.[plotting]'
```

or both at once: `pip install -e '.[casa,plotting]'`.

## Things worth knowing before you install

- **`pyPLUTO`** is installed directly from `git+https://gitlab.mpcdf.mpg.de/sdoetsch/pypluto.git` — you need `git` available and outbound network access to that host. If you're on a locked-down cluster login node, confirm this URL is reachable before running `pip install .`, or install PLUTO on an interactive/build node.
- **`casatools`** compatibility is sensitive to your OS/Python combination — see [this compatibility table in the CASA docs](https://casadocs.readthedocs.io/en/stable/notebooks/introduction.html#Compatibility) if `pip install -e '.[casa]'` fails.
- **`pyrap`** wants system `casacore` libraries underneath it and can be the trickiest part of a from-scratch install. It's only actually used by a handful of `blobrender/tools/` scripts invoked during the prediction stage (`add_MS_column.py`, `copy_MS_column.py`, `sum_MS_columns.py`, `add_noise_pyrap.py`) — if you only need `simulation-luminosity`/`fits-conversion` and `pyrap` is giving you trouble, you can still get a lot done before you need it working.
- For the prediction stage you'll also need [wsclean](https://gitlab.com/aroffringa/wsclean) — but this is expected to run inside a Docker or Singularity container (see [Prediction Stage](Prediction-Stage)), so you don't need it installed directly on the host.

## Bringing your own simulation data

`simulation-luminosity` currently only supports PLUTO simulation output (cylindrical, axisymmetric `.dbl`/`.flt` files) and additionally expects a precomputed per-timestep blob-position file — see [Simulation Luminosity](Simulation-Luminosity) for exactly what's required.
