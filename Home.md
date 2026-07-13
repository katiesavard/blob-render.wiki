Welcome to the blobrender wiki!

**blobrender** turns simulation outputs into realistic radio images: from raw simulation data, through FITS conversion, to predicted visibilities for a chosen radio telescope.

⚠️ **This project is under active development.** The core pipeline below (`simulation-luminosity` → `fits-conversion` → `make-ms` → `setup-container` → `pad-fits` → `predict`) is the intended, working path. Some tools (noted where relevant) are still specific to the author's own setup and not yet general-use.

## Where to start

* **New here?** Read [Requirements](Requirements) and [Installation](Installation), then follow the [Tutorial](Tutorial).
* **Setting up config values?** See [Configuration](Configuration) for how the YAML config files and path overrides work.
* **Want to understand a specific pipeline stage?** See [Pipeline Overview](Pipeline-Overview), or jump straight to [Simulation Luminosity](Simulation-Luminosity), [Fits Conversion](Fits-Conversion), or [Prediction Stage](Prediction-Stage) (make-ms, setup-container, pad-fits, predict).

## Archived

The DART ray-tracing/GUI module has been moved out of this repository and is no longer distributed with blobrender. See [DART](DART) for details.
