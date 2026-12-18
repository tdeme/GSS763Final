# Recovering Randomized Benchmarking from Gate-Set Shadows

We adapted Quantum Machines’ single-qubit randomized benchmarking (RB) node `11a` into `gss_rb_v1.py` to omit the recovery gate and record Clifford sequences and measurement outcomes. We wrote `analysis/gss_RB_post.ipynb` to analyze those records.

- `analysis/` — Our notebook and hardware data (`arrays.npz`), plus the simulation notebook (`_GateSetShadowProtocol.ipynb`) and `GSS_tools.py` from Silva and Greplova’s *Hands-on Introduction to Randomized Benchmarking*.
- `data/` — Hardware results for readout calibration, standard RB, gate-set shadows, and interleaved RB, plus device configuration files.
- `figures/` — Experimental and simulated decay plots.
- `sources/` — Reference papers.
