See [Requirements](Requirements) first, especially if you're installing on a shared/cluster machine.

## Standard install

```sh
git clone https://github.com/katiesavard/blob-render.git
cd blob-render
pip install .
```

## Editable/development install

If you plan to edit the code, or want changes to config files to take effect without reinstalling:

```sh
pip install -e .
```

## With optional extras

```sh
pip install -e '.[casa]'          # needed for blobrender.make-ms
pip install -e '.[plotting]'      # needed for aplpy-based plotting in blobrender.resize-fits
pip install -e '.[casa,plotting]' # both
```

## Virtual environment (recommended)

```sh
python3 -m venv myvenv
source myvenv/bin/activate
pip install -e .
```

## Verifying it worked

```sh
blobrender.simulation-luminosity --help
```

should print the tool's argument list without errors. If it fails to import, the traceback will tell you which dependency is missing — see [Requirements](Requirements) for the most likely culprits (`pyPLUTO`, `pyrap`, `casatools`).

## Where blobrender reads and writes data

By default, `blobrender` reads/writes simulation data, plots, and prediction results from directories living next to wherever the package is installed:

- `sim_data/`
- `plots/`
- `results/`

These are created automatically the first time you import anything from blobrender. If you're on shared/cluster storage and want this data somewhere else (e.g. scratch space), see [Configuration](Configuration) — you can override all three without touching any code.

## Installing on a cluster / HPC / supercomputer

A few things specific to this kind of environment:

- Confirm the login node (or wherever you run `pip install`) has outbound access to `gitlab.mpcdf.mpg.de` for the `pyPLUTO` dependency.
- If the package ends up installed somewhere you don't have write access to (e.g. a shared module tree), some scripts that read/write their own config YAML files in place will fail — this is a known limitation, tracked for a future fix. For now, an editable install into a directory you own avoids the issue.
- The prediction stage (`blobrender.predict`) is the most resource-intensive step and is the one we most recommend running on a cluster rather than a laptop — see [Prediction Stage](Prediction-Stage).
