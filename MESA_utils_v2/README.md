# MESA utilities v2 — parallel binary-evolution parameter sweeps

## Introduction

`mesa_sweep.py` automates the generation and execution of grids of binary stellar-evolution models using [MESA (Modules for Experiments in Stellar Astrophysics)](https://mesastar.org/). It was developed for studies of interacting binaries and luminous red nova progenitors, and can be adapted to other MESA binary calculations.

This second implementation extends the original `mesa_run.py` / `MESA_run.ipynb` workflow. Version 1 sequentially modified inlist values and rebuilt and executed MESA for each configuration. Version 2 separates compilation, grid configuration and execution, generates run-specific Fortran namelist overrides, and schedules independent MESA simulations concurrently. Each simulation has its own working directory, logs and outputs.

## Main features

- Parameter combinations generated programmatically with `itertools.product`.
- Small, automatically generated extra inlists instead of repeated string replacement in the base inlists.
- One build of the MESA binary executable for a grid with a common compiled configuration.
- Concurrent MESA subprocesses coordinated by `concurrent.futures.ThreadPoolExecutor`, with configurable OpenMP threads per subprocess.
- Separate working directories; symbolic links to the executable, module files and shared MESA cache to avoid unnecessary duplication.
- JSON manifest containing run names, physical parameters and namelist overrides.
- Individual terminal logs, exit codes, wall-clock durations and completion markers.
- Sweep-level resumption by skipping completed runs, and indexed execution suitable for Slurm arrays.

## Requirements

- A working MESA **binary** work directory with `clean`, `mk`, `src/`, the required inlists and all model input files. The script expects the executable to be named `binary` (configurable via `EXE`).
- MESA and a compatible MESA SDK/compiler environment. The original utilities used r11554 and r23.05.1; the current script's default template refers to r11554. Verify inlist syntax and physical controls for your installed release.
- Python 3.9 or later (Python 3.11 is recommended, consistent with the original workflow). Only Python standard-library modules are required; no NumPy or additional packages are needed for this script.
- Linux or another compatible POSIX environment supporting symbolic links and process-group signals. Slurm is optional for cluster execution.

Before running the script, initialize your MESA SDK and ensure that `MESA_DIR` is set, as you would for a normal MESA calculation.

## 1. Prepare the MESA template

The existing inlist organization can be retained. The original repository includes `inlist1` (stellar controls, star job and plotting settings), `inlist_extra_binary` (binary parameters) and `star_job_extra` (saved stellar model selection). These are examples rather than a complete standalone MESA work directory. Supply the main `inlist`, binary inlist, extra physics inlists, saved initial models, column lists, and any custom Fortran routines needed by your model.

Set the paths to the template and output directory using environment variables (absolute paths recommended):

```bash
export MESA_TEMPLATE=/path/to/mesa/binary/work
export MESA_SWEEP_OUT=/path/to/sweep_results
```

If `MESA_SWEEP_OUT` is omitted, the script uses `sensitivity_results` inside the template. The script's hard-coded default template is specific to the original developer's machine; set `MESA_TEMPLATE` explicitly on other systems.

### Connect the generated inlists

The script writes overrides to the following files, grouped by MESA namelist:

| Namelist | Generated file | Example controls |
| --- | --- | --- |
| `&binary_controls` | `inlist_sweep_binary` | `mass_transfer_beta`, `mass_transfer_delta`, `m2`, `initial_separation_in_Rsuns` |
| `&controls` | `inlist_sweep_controls` | `max_model_number`, `log_directory` |
| `&star_job` | `inlist_sweep_star_job` | `new_surface_rotation_v`, `saved_model_name` |

Add extra-inlist read directives once to the relevant template namelists, using a free slot that is read after the existing settings. Do not remove the original extra-inlist directives. For example, with the older numbered syntax used in r11554:

```fortran
! Inside the template's &binary_controls namelist:
! Example: slot 2, if slot 1 is already used and slot 2 is free.
read_extra_binary_controls_inlist2 = .true.
extra_binary_controls_inlist2_name = 'inlist_sweep_binary'
```

For optional stellar overrides, the supplied `inlist1` already uses star-job slot 1 and controls slots 1–4. If these slots are unchanged, the following are candidate additions inside their respective existing namelists:

```fortran
! Inside &star_job:
read_extra_star_job_inlist2 = .true.
extra_star_job_inlist2_name = 'inlist_sweep_star_job'

! Inside &controls:
read_extra_controls_inlist5 = .true.
extra_controls_inlist5_name = 'inlist_sweep_controls'
```

For r23.05.1, the extra-inlist settings use array-index syntax instead (see the [r23.05.1 changelog](https://docs.mesastar.org/en/23.05.1/changelog.html)). For example:

```fortran
read_extra_binary_controls_inlist(2) = .true.
extra_binary_controls_inlist_name(2) = 'inlist_sweep_binary'
```

Check the available slots and read order in the complete template and the defaults for your MESA release. Apply stellar hooks only to the star(s) intended to receive those overrides.

**Important:** The current example generates only `inlist_sweep_binary`, because `controls` and `star_job` are not active in `make_runs()`. Enable only the relevant hooks, or place valid empty namelist placeholders in the template for every enabled optional override, for example:

```fortran
&controls
/
```

Save this as `inlist_sweep_controls` if the controls hook is enabled. Similarly, use `&star_job` followed by `/` in `inlist_sweep_star_job`. The placeholders are copied and overwritten when a run supplies parameters. Make sure each enabled file exists, and verify that the generated values take precedence over the baseline controls.

### Input models and output paths

The setup routine copies top-level files and skips template subdirectories except those listed in `LINK_DIRS`. The original `star_job_extra`, for example, references a model in `ZAMS_AT2021biy/`. Use an accessible absolute path to the saved model, or explicitly link this read-only directory by adding its name to `LINK_DIRS`. Do the same for any additional required input directories. Do not share writable run-specific outputs.

The original inlist also contains parameter-dependent nested output paths (e.g. `LOGS/AT2021biy/18d0_4d0_400d0` and `png/18d0_4d0_400d0`). Version 2 already isolates simulations in different directories, so these labels are no longer necessary for distinguishing runs. Set output paths relative to each run directory (e.g. `LOGS`, `photos`, `png` and a relative final-model filename), or ensure that all required nested directories exist. Disable interactive PGSTAR displays for headless cluster runs as appropriate.

The setup creates `LOGS`, `png` and `photos`; additional paths required by your particular model are your responsibility. Also check custom `rn` scripts: version 2 launches `./binary` directly rather than invoking `./rn`, so any additional preparation previously performed by `rn` must be handled separately.

## 2. Define the parameter grid

Edit the `make_runs()` function in `mesa_sweep.py`. Each run is a dictionary containing a unique `name`, optional `meta` information and the parameter overrides grouped by namelist.

The supplied example explores mass-loss prescriptions using the accretion efficiency `eta` and the fraction `xi` of non-accreted material assigned to the delta mass-loss channel:

```python
eta_values = [0, 0.2, 0.5]
xi_values = [0.8, 1.0]
```

For each combination the script sets:

```python
'binary_controls': {
    'mass_transfer_beta': round((1 - eta) * (1 - xi), 8),
    'mass_transfer_delta': round((1 - eta) * xi, 8),
}
```

This gives six binary models with different mass-loss prescriptions. In MESA's usual alpha/beta/delta convention, beta is mass lost from the vicinity of the accretor and delta is mass lost to the circumbinary channel. Here beta + delta = 1 - eta; interpreting eta as the actual accreted fraction requires that other mass-loss fractions (e.g. alpha) and additional accretion limits be accounted for consistently. Check all relevant settings in the template.

The grid can be generalized to donor mass, initial mass ratio, separation, metallicity, rotation and other controls supported by your MESA release. For example, when using a saved donor model and defining `q = M_d/M_a`, the companion mass is `M_a = M_d/q`. Select the corresponding saved donor model as well as overriding `m2`; changing only the initial-mass control does not necessarily change a loaded stellar model.

The script converts Python booleans, integers, floats and strings to Fortran namelist literals, including double-precision notation. Use native Python values and ensure each parameter is placed in its correct namelist.

## 3. Build, prepare and execute

From the directory containing `mesa_sweep.py` (or use its absolute path):

```bash
python mesa_sweep.py build
python mesa_sweep.py setup
python mesa_sweep.py count
python mesa_sweep.py run -j 4 --omp 2
python mesa_sweep.py status
```

| Command | Purpose |
| --- | --- |
| `build` | Runs `./clean && ./mk` once in the template directory. |
| `setup` | Creates the run directories and `manifest.json`. Requires the compiled executable. |
| `count` | Prints the number of runs in the manifest. |
| `run -j 4 --omp 2` | Schedules up to four MESA processes, each with two OpenMP threads. |
| `run-one 3 --omp 8` | Executes the fourth manifest entry (zero-based indexing). |
| `status` | Lists completed, failed, pending, or running/interrupted runs. |

Rebuild if the compiled source or build configuration changes. For inlist-only changes, rebuilding is normally unnecessary. Use a fresh output directory for a changed physical grid or executable: `setup` does not clear old `DONE` markers, logs or unused overrides, and reusing a directory can mix results. Do not rebuild or edit a shared template while jobs are running.

## 4. Parallel execution and resource allocation

`--jobs` (`-j`) specifies the maximum number of concurrent MESA subprocesses; `--omp` sets `OMP_NUM_THREADS` for each one. The Python thread pool coordinates external processes rather than performing MESA's numerical calculations in Python threads.

A useful starting constraint is:

```text
concurrent jobs × OpenMP threads per job <= allocated CPU cores
```

For example, `-j 4 --omp 2` requests up to eight OpenMP threads in total. Adjust both settings to available CPU and RAM, and leave resources for other processes when running locally. Large models may be memory- or I/O-limited before all cores are occupied.

All runs share the template's `mesa_cache` directory. When it appears empty, the local `run` command executes the first pending model alone before starting the parallel pool to reduce initial cache-creation races. This is not a guarantee that every required cache entry is populated for all models; use separate caches or prepopulate them if different configurations generate additional cache files.

### Optional: Slurm job array

After building and setting up the grid on a shared filesystem, warm the cache serially using a representative model before submitting the array. Unlike `run`, `run-one` does not automatically warm the cache.

```bash
python mesa_sweep.py run-one 0 --omp 4
N=$(python mesa_sweep.py count)
```

Example `sweep.slurm` (adjust resources and initialize the MESA environment as required by your cluster):

```bash
#!/bin/bash
#SBATCH --job-name=mesa-sweep
#SBATCH --cpus-per-task=4
#SBATCH --mem=8G
#SBATCH --time=24:00:00
#SBATCH --output=mesa-%A_%a.log

set -euo pipefail
# Initialize the MESA SDK/environment here if required.
python /absolute/path/to/mesa_sweep.py run-one "$SLURM_ARRAY_TASK_ID" \
    --omp "$SLURM_CPUS_PER_TASK"
```

Submit from the initialized environment (provided `N > 0`):

```bash
sbatch --array="0-$((N-1))%10" sweep.slurm
```

This limits the array to ten concurrent tasks. The warm-up model is skipped if its `DONE` marker is present. Ensure all compute nodes can access the template, output directory and cache, and never run the same manifest entry concurrently. The Slurm script is an illustrative submission example, not a cluster-specific tested configuration.

## 5. Outputs and monitoring

Example directory layout after execution:

```text
sweep_results/
├── manifest.json
├── eta_0.0_xi_0.8/
│   ├── binary -> template/binary
│   ├── mesa_cache -> template/mesa_cache
│   ├── inlist_sweep_binary
│   ├── ... (copied template input files)
│   ├── LOGS/
│   ├── png/
│   ├── photos/
│   ├── terminal.log
│   ├── status.json
│   └── DONE
└── ... (other parameter combinations)
```

- `manifest.json` records the generated run names, metadata and overrides.
- `terminal.log` contains standard output and standard error for each run.
- `status.json` records the subprocess return code, elapsed minutes, finishing time and execution state.
- `DONE` is created when the MESA executable returns exit code zero.

Run `python mesa_sweep.py status` to inspect the sweep. Re-executing `run` skips directories containing `DONE` and attempts the others. This is **sweep-level resumption**, not automatic continuation from MESA photos/checkpoints. The `running/interrupted` state is inferred from the presence of a log without a final status; it is not live process monitoring. Logs are overwritten when a run is retried.

## 6. Validation, reproducibility and limitations

Before launching a large grid:

1. Run a small test configuration and verify the actual input parameters, required input paths and output directories.
2. Compare a representative version-2 run with the corresponding conventional MESA run using the same executable, inlists and physical configuration.
3. Check MESA termination reasons, history/profile files and relevant physical quantities. A zero exit code alone is not evidence that the desired physical endpoint was reached.
4. Check elapsed wall-clock time, memory usage and scientific agreement for sequential and parallel configurations before choosing production resource settings.
5. Archive the manifest, original inlists, MESA release, source revision, compiler/SDK version, initial stellar models and execution settings. The manifest alone does not capture the complete numerical environment.

The runner assumes that the same compiled executable is valid for all models in a sweep. It does not implement a physical instability criterion, modify MESA's numerical solver, validate stellar evolutionary outcomes, or automatically restart from checkpoints. These scientific capabilities depend on the underlying MESA configuration and custom Fortran routines.

The shared executable and cache reduce redundant builds and storage, while concurrency can reduce the total wall-clock time for independent simulations. Actual speedup depends on model runtimes, CPU allocation, memory and I/O; no measured performance gain is asserted here.

## Version history

- **Version 1:** Sequential automation through inlist string replacement, `mesa_run.py` and `MESA_run.ipynb`.
- **Version 2:** Structured namelist generation, isolated run directories, one-time compilation, configurable parallel execution, JSON run metadata and indexed execution for cluster job arrays.

The earlier implementation is retained for reproducibility. The common inlist organization is preserved, with extra-inlist hooks and run-relative output paths added as required for the new workflow.

## Author and scientific context

Maxime Wavasseur — This code has been developed in the context of research on mass transfer in interacting binaries and luminous red novae.

## Acknowledgements

This README was drafted with the assistance of OpenAI's ChatGPT,based on the original source code and technical information provided by the author. The scientific methodology, software
design and implementation are the author's own contributions.
