```sh
blobrender.simulation-luminosity
```

Converts raw PLUTO simulation output into an estimate of the optically-thin radio luminosity per pixel, in Jy, accounting for relativistic Doppler boosting. Config: `configs/default_simulation.yaml`.

⚠️ **Currently specific to PLUTO simulations**: cylindrical, axisymmetric, `.dbl`/`.flt` format. If you already have your own image (any format, or a `.npy` array) with units of emissivity (Jy) per pixel, you don't need this step at all — start at [fits-conversion](Fits-Conversion) instead.

## What it needs

1. **PLUTO simulation output**, placed in `sim_data/<system_name>/` (i.e. under `SIM_DAT`, see [Configuration](Configuration)). This needs to be a complete PLUTO output directory (`grid.out`, `flt.out`/`dbl.out`, and the field files like `prs.NNNN.flt`, `rho.NNNN.flt`, etc.) — not just the raw field files on their own.

2. **A precomputed blob-position file**, `disp_array_<system_name>.npy`, in the same directory. This is specific to this analysis pipeline — it is **not** a standard PLUTO output, and nothing in blobrender currently generates it for you. It's a per-timestep array of the blob's position, used purely to crop the (potentially huge) simulation grid down to a small window around the blob before doing the expensive interpolation step, since the blob moves outward over time. If this file is missing, the script raises a clear error telling you what's expected rather than an opaque stack trace. When it runs, it also prints which position it cropped around and which file that came from, e.g.:

   ```
   Cropping frame around position 812.4 (timestep 3, from disp_array_maxij1820_simulation.npy)
   ```

   If you're bringing your own simulation and don't have this file, you have two options: precompute one in the same format, or adapt the script to use `find_limits()` (already present in the code, currently unused) which detects the blob's position from the emissivity data directly instead of relying on a precomputed lookup.

## Relevant config keys (`default_simulation.yaml`)

| Key | Meaning |
|---|---|
| `system_name` | subfolder of `sim_data/` your PLUTO output lives in |
| `image_timestep` | which timestep to process |
| `dtype` | `flt` or `dbl`, matching your PLUTO output format |
| `kappa` | pseudo-emissivity scaling exponent input |
| `theta` | viewing angle (degrees) |
| `alpha` | spectral index |
| `P_sim`, `L_sim` | simulation-to-physical-unit scaling factors |
| `distance_in_pc` | distance to the source, for flux calculation |
| `nu_observe` | observing frequency |
| `eta` | radiative efficiency parameter |
| `yresolution` | used both as an output-image resolution value and, in this script, as a grid-to-pixel-index conversion factor for the position-based crop — the same key does double duty, worth knowing if you're tuning it for one purpose and see an effect on the other |
| `load_interp` | if `true`, load a previously-computed interpolation instead of recomputing it |

## Outputs

- `sim_data/pixel_lum_<system_name>_<image_timestep>_<freq>GHz.npy` — the final flux-per-pixel array (Jy), ready to feed into [fits-conversion](Fits-Conversion) via its `image_filename` key.
- Several diagnostic plots in `plots/<system_name>/`: the cropped pseudo-emissivity, an interpolation-slice sanity check, the integrated/rotated frame, and the final radio image.
