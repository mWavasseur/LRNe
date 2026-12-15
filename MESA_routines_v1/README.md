# AT2021biy — Progenitor modelling and common-envelope energetics

These Python/Jupyter notebooks investigate the binary progenitor of the luminous red nova AT2021biy using MESA stellar and binary evolution models. They combine pre-outburst observational constraints, mass-transfer instability diagnostics and common-envelope (CE) energy-budget calculations to constrain plausible progenitor configurations and envelope ejection.

## Notebooks

| Notebook | Description |
| --- | --- |
| `AT2021biy_grid.ipynb` | Explores a broad grid of binary configurations spanning donor masses, mass ratios and initial orbital separations. Selects progenitor candidates consistent with the observed region of the Hertzsprung–Russell (HR) diagram and visualizes the evolutionary tracks and instability diagnostics. |
| `AT2021biy_candidates.ipynb` | Examines selected progenitor candidates in greater detail. Compares their HR-diagram tracks with observational constraints and investigates the onset of mass-transfer instability, including outer-lobe overflow, quasi-adiabatic and dynamical diagnostics. Also examines the evolution of convective and radiative layers. |
| `AT2021biy_energy_budget.ipynb` | Evaluates the conventional CE energy formalism using MESA stellar profiles. Compares orbital energy release, envelope binding energy and ejecta kinetic energy to estimate lower and upper bounds on the ejected mass under different physical assumptions. Explores sensitivity to the adopted ejecta velocity and energy contributions. |
| `AT2021biy_EB_Method2.ipynb` | Implements an alternative, shell-by-shell treatment of the CE energy budget through the `run_onion` algorithm. Extends the standard formalism to allow non-local energy deposition, delayed energy conversion and non-zero ejecta kinetic energy. Estimates shell-dependent ejection and the cumulative ejected mass during inspiral. |

## Requirements and usage

The notebooks require Python 3, Jupyter, and the following packages:

```bash
pip install jupyter numpy scipy matplotlib pandas astropy mesa-reader tqdm
```

The local helper modules `functions_list.py`, `energetics_utils.py` and `algorithm_utils.py` must be available on the Python import path (for example, in the notebook directory). The notebooks also require the corresponding MESA history and stellar-profile data.

Update the input data paths (`dir_path`), any paths defined in the helper modules, and figure output paths before execution. Run the notebooks in the order listed above for the intended scientific workflow: grid exploration, candidate analysis, conventional energetics and the extended energy-budget method. The energy-budget notebooks use profiles from the selected progenitor models. If an external Qt plotting backend is unavailable, use `%matplotlib inline` instead.

The ejecta-mass estimates and instability classifications are conditional on the adopted physical prescriptions and observational constraints; they are not model-independent bounds.

## Acknowledgements

This README was drafted with the assistance of OpenAI's ChatGPT, based on the original notebooks and scientific descriptions provided by the author.
