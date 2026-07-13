```sh
blobrender.fits-conversion
```

Wraps a simulation-derived image (numpy array or picture file) into a FITS file suitable for the prediction stage, and updates `default_prediction.yaml` with the resulting pixel scale/dimensions/filename. Config: `configs/default_simulation.yaml` (same file `simulation-luminosity` uses).

## Input

Set `image_filename` (in `default_simulation.yaml`) to a file in `sim_data/`:

- a `.npy` array (e.g. the output of [simulation-luminosity](Simulation-Luminosity)) — loaded directly, or
- an image file (jpg/png/etc.) — converted to greyscale and used as-is.

## Confirmation prompt

By default this tool prints your current settings and asks:

```
Continue with current setup? (y/n) :
```

before doing anything. This is a useful sanity check on your own machine, but will hang (or fail with `EOFError`) in a non-interactive/batch job with no stdin. Disable it with:

```sh
blobrender.fits-conversion --interactive false
```

`interactive` is a real config key (like everything else here), so you can also set it permanently in `default_simulation.yaml`. Note this is a separate switch from `verbose` (which just controls how much gets printed) — turning off `verbose` does not skip the prompt.

## Reshaping

Two behaviours exist to make an image well-formed for the prediction stage, but neither is currently exposed as a config key or flag — they're hardcoded `False` inside the script:

- **`adjust_image`**: runs `deres_array_check`/`even_shape_check`, which de-resolution and pad the array to have square pixels and even dimensions (a requirement of the prediction stage). If your input image already satisfies this, you don't need it — but if it doesn't, there is currently no way to turn this on without editing `fits_conversion.py` directly.
- **`reflect_image`**: mirrors the image horizontally and concatenates it with itself. This looks like it's meant for simulation output that only covers one side of an axisymmetric jet (PLUTO cylindrical sims only compute `r ≥ 0`) — mirroring reconstructs the full two-sided image, the same way the diagnostic plots in `simulation-luminosity` do manually. If you're feeding in a full/already-complete image (like a real photo), you don't need this.

If you do turn either of these on by editing the source, note that the final saved FITS file and its reported dimensions always reflect whatever `reflect_image` decided, regardless of whether `adjust_image` is also on.

## Relevant config keys (`default_simulation.yaml`)

| Key | Meaning |
|---|---|
| `system_name` | used to name the output FITS file and log file |
| `image_filename` | input file, in `sim_data/` |
| `nu_observe`, `L_sim`, `distance_in_pc`, `xresolution`, `yresolution` | used to compute the real-world pixel scale (arcseconds) for wsclean |
| `interactive` | set `false` to skip the confirmation prompt |

## Outputs

- `sim_data/fits_<system_name>_<freq>GHz.fits` — the FITS file.
- `sim_data/fits_info_<system_name>.txt` — a log of what happened during conversion.
- Updates `default_prediction.yaml`: `fitsfile_name`, `xpix`, `ypix`, `scale` — ready for [pad-fits](Prediction-Stage#pad-fits) and [predict](Prediction-Stage#predict).
