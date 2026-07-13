This walks through the wired pipeline using the example data already bundled with the repo (`sim_data/maxij1820_simulation/`), which includes both the PLUTO output and the precomputed blob-position file `simulation-luminosity` needs (see [Simulation Luminosity](Simulation-Luminosity) if you're bringing your own data instead).

Make sure you've completed [Installation](Installation) first.

## 1. Estimate luminosity from the simulation

`configs/default_simulation.yaml` already points at the bundled example (`system_name: maxij1820_simulation`), so you can just run:

```sh
blobrender.simulation-luminosity
```

Watch for a line like:

```
Cropping frame around position ... (timestep 1, from disp_array_maxij1820_simulation.npy)
```

confirming it found the position file and is cropping around the blob correctly. When it finishes, check `sim_data/` for a new `pixel_lum_maxij1820_simulation_1_1.28GHz.npy` file, and `plots/maxij1820_simulation/` for the diagnostic plots.

## 2. Convert to FITS

Point `fits-conversion` at the `.npy` file you just produced by setting `image_filename` (either edit `configs/default_simulation.yaml`, or pass it on the command line):

```sh
blobrender.fits-conversion --image_filename pixel_lum_maxij1820_simulation_1_1.28GHz.npy
```

You'll be asked to confirm the setup (pass `--interactive false` to skip this in a non-interactive shell). Once it finishes, check `sim_data/` for the new FITS file, and `configs/default_prediction.yaml` — `fitsfile_name`, `xpix`, `ypix`, and `scale` should now be populated automatically.

## 3. Generate a measurement set

Pick a telescope and observing setup in `configs/default_MSbuilder.yaml`, or override on the command line:

```sh
blobrender.make-ms --telescopename MeerKAT
```

Requires the `casa` extra installed (`pip install -e '.[casa]'`) — see [Requirements](Requirements) if this fails to import `casatools`.

## 4. Set up a container

```sh
blobrender.setup-container --filetype singularity --local-file
```

(use `--filetype docker` if you're not on Linux/HPC). See [Prediction Stage](Prediction-Stage#setup-container) for all the options.

## 5. Pad the FITS image if needed

```sh
blobrender.pad-fits
```

This checks your image against the measurement set's baselines and pads it if the field of view is too small.

## 6. Predict

```sh
blobrender.predict
```

This is the heaviest step — for the bundled example it should still be quick, but for anything beyond a small test, consider running this on a cluster. Output lands in `results/`.

---

At this point you have a full simulated observation: a measurement set with predicted visibilities from your simulation, imaged with `wsclean`. From here, the usual next step is to inspect the imaged output in `results/` with your FITS viewer of choice.
