# CLAUDE.md

## What this is

GRACE (Sakaguchi, "GRACE: A Tunable Metric Unifying Accuracy and Efficiency for Robotics Evaluation", IROS 2026):
a weighted harmonic mean of success rate `A` and a time-efficiency term `T*(r)`, where `r` is runtime over a time
budget. `beta` balances accuracy against speed (`beta > 1` favours speed), `tau` sets how strict the deadline is.
Pure-Python package `grace_metric` with no dependencies. No ROS, no GPU, no training.

## Layout

- `src/grace_metric/core.py` - `t_star`, `grace`, `weights_to_params` (with range checks; `tau` must be finite).
- `src/grace_metric/baselines.py` - `sr_only`, `sr_over_time`, `weighted_sum`, `spl` (SR * min(1, 1/r)).
- `src/grace_metric/regimes.py` - `REGIMES` (permissive, moderate, strict) and `compute_all_metrics`.
- `tests/test_grace.py` - 17 pytest tests of properties and formulas; none uses the paper's numbers.
- `notebooks/parameter_explorer.ipynb` - ipywidgets explorer for `beta` and `tau`.

The README and `.gitignore` mention benchmark reproduction scripts (`benchmarks/`), but they are not in the
repository. `docker/reproduce_tables.py` fills that gap.

## Build / run (upstream)

`pip install -e .` fails at commit 53ce7ba: the `classifiers` list in `pyproject.toml` has no closing `]`.
After adding it, the package installs and `pytest` runs. `NOTICE` is referenced but missing (harmless).

## Docker (replication)

```bash
docker build -t osrr/tohoku-nlp__grace:demo .
docker run --rm osrr/tohoku-nlp__grace:demo
```

- `Dockerfile` - python:3.12-slim, pinned packages; closes the `classifiers` list inside the image only.
- `docker/run_demo.sh` - pytest, headless notebook (informational), tables; prints `[demo] RESULT: PASS|FAIL`.
- `docker/paper_data.py` - inputs from the source papers (SemNav, GravMAD, MoDE) and the values GRACE prints.
- `docker/reproduce_tables.py` - Tables I-III, Kendall correlations, calibration examples, Figs. 1-3. Set
  `OUTPUT_DIR` to keep the figures and `table2.csv`. "tau -> infinity" (Medical) is run with `tau = 1e6`.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/tohoku-nlp__grace:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/tohoku-nlp__grace:demo osrr/tohoku-nlp__grace:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
