blobrender is configured through YAML files in `configs/`, plus a small path-override system. This page explains both.

## The YAML config files

| File | Used by |
|---|---|
| `configs/default_simulation.yaml` | `simulation-luminosity`, `fits-conversion`, `resize-fits` |
| `configs/default_MSbuilder.yaml` | `make-ms` |
| `configs/default_prediction.yaml` | `pad-fits`, `predict` (and written to by `fits-conversion`, `make-ms`, `setup-container`) |

Each tool loads its defaults from one of these files, and every key in the file automatically becomes an overridable command-line flag — e.g. `system_name: maxij1820_simulation` in the YAML becomes `--system_name` on the command line. Whatever you pass on the command line wins for that run, **and gets written back into the YAML file** so it becomes the new default for next time.

```sh
blobrender.simulation-luminosity --system_name my_other_sim --image_timestep 12
```

You can also point at a completely different config file instead of the default one:

```sh
blobrender.simulation-luminosity --config /path/to/my_config.yaml
```

### Why a tool might not expose every key in its YAML

`default_simulation.yaml` is shared by three different tools that each only care about a subset of its keys (e.g. `fits-conversion` doesn't use `kappa`/`theta`/`alpha`, which are specific to `simulation-luminosity`'s physics). Where this has been cleaned up, each tool declares a `RELEVANT_KEYS` list and only exposes/reads those — so running `--help` on a given tool only shows flags that actually do something for it, and setting an irrelevant key has no effect.

This whitelisting is currently only applied to `simulation-luminosity`, `fits-conversion`, and `resize-fits`. `make-ms`, `pad-fits`, and `predict` still expose every key from their YAML file as a flag, including some that aren't used by that particular script — this is a known gap, not a bug you need to work around, just something to be aware of if a flag doesn't seem to do anything.

### ⚠️ Known limitation: config files live inside the installed package

Because the YAML files above live in `configs/` next to the installed code, writing back CLI overrides requires that location to be writable. This works fine for a normal local/editable install, but will fail with a permissions error if blobrender is installed somewhere you don't own (e.g. a shared module tree on a cluster). This is a known limitation, flagged for a future fix — for now, use an install location you have write access to.

## Overriding data/output locations

Three directories are **not** part of the YAML system above, since they're about *where files live* rather than simulation parameters: `sim_data/`, `plots/`, `results/` (referred to internally as `SIM_DAT`, `PLOTS`, `RESULTS`).

By default they sit next to the installed package. To point them elsewhere — e.g. scratch storage on a cluster — edit `configs/paths.yaml`:

```yaml
sim_dat: /scratch/yourname/blobrender_data
plots: null
results: /scratch/yourname/blobrender_results
```

Leave a value as `null` to keep the default. You can also override any of them per-invocation with an environment variable, which takes priority over `paths.yaml`:

```sh
BLOBRENDER_SIM_DAT=/scratch/yourname/blobrender_data blobrender.simulation-luminosity
```

Precedence: **environment variable → `configs/paths.yaml` → in-repo default**. Whichever directories are in effect get created automatically (`os.makedirs`) the first time you run any blobrender command.

Because `configs/paths.yaml` is checked into the repository, it's meant to stay at its default all-`null` state in version control — if you set real machine-specific paths in it, avoid committing that change, or you'll push your local paths to everyone who pulls the repo.
