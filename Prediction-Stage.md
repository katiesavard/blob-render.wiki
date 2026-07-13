This page covers the four tools that take a FITS image (from [fits-conversion](Fits-Conversion)) all the way to predicted, imaged visibilities for a real telescope.

## make-ms

```sh
blobrender.make-ms
```

Independent of the FITS-conversion side of the pipeline — generates a measurement set for a chosen telescope and observing setup. Config: `configs/default_MSbuilder.yaml`.

Requires the `casa` optional extra (`pip install -e '.[casa]'`) — `casatools` is only imported when this command actually runs, so installing blobrender without that extra won't break other tools, but this one needs it.

Currently supported telescopes: **eMERLIN**, **MeerKAT**, **SKA-Mid** (SKA-Mid uses MeerKAT's location as a reference, since CASA knows about MeerKAT but not yet SKA-Mid directly). Antenna layouts live in `telescope_info/<telescope>.txt`.

If CASA's measures data isn't populated yet, you'll get a runtime error suggesting you rerun with `--fix_casa_data true`, which runs `casaconfig`'s data update before continuing (this can download a sizeable data bundle, so it's opt-in rather than automatic).

Writes `ms_name` and `telescopename` into `default_prediction.yaml` when done.

## setup-container

```sh
blobrender.setup-container --filetype singularity --local-file
```

Builds or pulls the Docker/Singularity container the `predict` step runs `wsclean` inside. Not driven by a YAML file like the other tools — plain command-line flags only:

| Flag | Meaning |
|---|---|
| `--filetype` | `docker` or `singularity` (required unless `--nocontainer`) |
| `--nocontainer` | skip containers entirely; assumes `wsclean` is installed locally |
| `--local-file` | build from the definition files in `containers/` instead of pulling a prebuilt image from DockerHub |
| `--remote-build` | use Sylabs' remote builder for Singularity (requires `singularity remote login` first; not available for Docker) |

Singularity is generally preferred for HPC environments (better support for running without root); Docker is the fallback since Singularity isn't available on macOS.

Writes `container_name`/`container_type` into `default_prediction.yaml`.

## pad-fits

```sh
blobrender.pad-fits
```

Checks whether your FITS image's pixel size and field of view are appropriate for the measurement set's baselines (given the telescope/observing setup from `make-ms`), and pads the image if the field of view is too small. Config: `configs/default_prediction.yaml`.

Note this reads the same `default_prediction.yaml` as `predict` below, and (unlike `simulation-luminosity`/`fits-conversion`) currently exposes every key in that file as a flag, not just the ones it uses — a known gap, see [Configuration](Configuration).

## predict

```sh
blobrender.predict
```

The most resource-intensive step: predicts what your FITS image would look like observed with the given telescope/measurement set, optionally adds thermal noise, then images the result with `wsclean`. Config: `configs/default_prediction.yaml`.

Runs inside whatever container `setup-container` configured. Output files (predicted model, cleaned image, summed image) go into `results/` (`RESULTS`, see [Configuration](Configuration)) — this directory is bind-mounted into the container automatically alongside your current working directory, so containerized runs can read/write it regardless of where `RESULTS` is actually pointed.

Noise addition (`--add_noise true`) uses an SEFD (system equivalent flux density) config file per telescope, in `telescope_info/<telescope>_SEFD.yaml` — currently only provided for **e-MERLIN**. Recommended to run this step on a cluster/HPC rather than a laptop for anything beyond small test cases, given RAM requirements scale with measurement set size.
