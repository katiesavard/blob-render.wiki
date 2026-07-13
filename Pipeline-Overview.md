blobrender takes you from raw simulation output to predicted radio-telescope visibilities. This page maps the whole chain; each stage has its own page with more detail.

## The wired chain

```
simulation-luminosity  →  fits-conversion  →  make-ms ⟍
                                                        ⟩ →  setup-container  →  pad-fits  →  predict
                          (own image/npy) ↗            ⟋
```

1. **[simulation-luminosity](Simulation-Luminosity)** — converts raw PLUTO simulation output into an estimate of optically-thin radio luminosity per pixel (in Jy), saved as a `.npy` array. *Currently specific to PLUTO `.dbl`/`.flt` cylindrical-axisymmetric output, and requires a precomputed blob-position file — see that page for details. You can skip this step entirely if you already have your own image, as long as its units are emissivity (Jy) per pixel.*

2. **[fits-conversion](Fits-Conversion)** — takes either that `.npy` output (set `image_filename` to point at it) or your own image file, and wraps it into a proper FITS file, checking/adjusting shape along the way. Writes the resulting `fitsfile_name`/`xpix`/`ypix`/`scale` into `default_prediction.yaml`, ready for the prediction stage.

3. **[make-ms](Prediction-Stage#make-ms)** — independent of steps 1–2. Generates a measurement set for your chosen telescope and observing setup (currently eMERLIN, MeerKAT, or SKA-Mid).

4. **[setup-container](Prediction-Stage#setup-container)** — builds or pulls the Docker/Singularity container that the prediction step runs `wsclean` inside.

5. **[pad-fits](Prediction-Stage#pad-fits)** — checks your FITS image's pixel size and field of view are appropriate for the measurement set's baselines, and pads the image if needed.

6. **[predict](Prediction-Stage#predict)** — the "beefiest" step: predicts visibilities for your FITS image against the measurement set, optionally adds noise, and images the result with `wsclean`. Recommended to run on a cluster/HPC rather than a laptop for anything beyond small test cases.

## Not part of the wired chain

**`resize-fits`** is a separate, specialized script for one particular EHT-scale rendering case (extreme luminosity scaling, proper-motion projection onto a specific real source's sky position). It expects inputs that nothing in the current pipeline produces automatically, and several of its parameters are still being generalized. Treat it as experimental/author-specific for now rather than a general-purpose alternative to `fits-conversion`.
