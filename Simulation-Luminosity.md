```sh
blobrender.simulation-luminosity
```

Converts raw PLUTO simulation output into an estimate of the optically-thin radio luminosity per pixel, in Jy, accounting for relativistic Doppler boosting. Config: `configs/default_simulation.yaml`.

⚠️ **Currently specific to PLUTO simulations**: cylindrical, axisymmetric, `.dbl`/`.flt` format. If you already have your own image (any format, or a `.npy` array) with units of emissivity (Jy) per pixel, you don't need this step at all — start at [fits-conversion](Fits-Conversion) instead.

## What it needs

1. **PLUTO simulation output**, placed in `sim_data/<system_name>/` (i.e. under `SIM_DAT`, see [Configuration](Configuration)). This needs to be a complete PLUTO output directory (`grid.out`, `flt.out`/`dbl.out`, and the field files like `prs.NNNN.flt`, `rho.NNNN.flt`, etc.) — not just the raw field files on their own.

2. **A crop strategy**, set via `crop_mode`. Before the expensive interpolation step, the script crops the (potentially huge) simulation grid down to a smaller window — how it decides that window is now a real, configurable choice rather than one fixed behavior:

   - `crop_mode: position` (default) — crops a window centred on a precomputed per-timestep blob-position file, `disp_array_<system_name>.npy`, in the same directory as your PLUTO output. This file is specific to this analysis pipeline — it is **not** a standard PLUTO output, and nothing in blobrender generates it for you. If it's missing, the script raises a clear error explaining what's expected. When it runs, it prints which position it cropped around and which file that came from:

     ```
     Cropping frame around position 812.4 (timestep 3, from disp_array_maxij1820_simulation.npy)
     ```

     Window size is controlled by `crop_size_r` (radial axis, a flat truncation from the start of the axis — not centred) and `crop_size_z` (vertical axis, centred on the blob position).

   - `crop_mode: detect` — no position file needed. Detects where there's emission in the data directly and crops around it with a `crop_buffer_size` margin, falling back to a minimum window size `crop_min_size` if the detected region is smaller than that. Its detection threshold is a fixed assumption too, so it may not suit every simulation's flux scale — worth checking the crop it picks looks sensible for your data.

   - `crop_mode: none` — no cropping, processes the full domain. Always correct regardless of your simulation's setup, but slower and more memory-hungry, and the larger frame carries through `fits-conversion`/`pad-fits`/`predict` too.

   If you're bringing your own simulation and don't have a position file, use `crop_mode: detect` or `crop_mode: none` instead of `position`.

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
| `crop_mode` | `position` (default), `detect`, or `none` — see above |
| `crop_size_r`, `crop_size_z` | crop window size in pixels, used when `crop_mode: position` |
| `crop_buffer_size`, `crop_min_size` | padding and minimum window size in pixels, used when `crop_mode: detect` |

## Outputs

- `sim_data/pixel_lum_<system_name>_<image_timestep>_<freq>GHz.npy` — the final flux-per-pixel array (Jy), ready to feed into [fits-conversion](Fits-Conversion) via its `image_filename` key.
- Several diagnostic plots in `plots/<system_name>/`: the cropped pseudo-emissivity, an interpolation-slice sanity check, the integrated/rotated frame, and the final radio image.
