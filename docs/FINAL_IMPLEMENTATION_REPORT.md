# Final implementation report: VECTOR SPACE AI LAB

**Date:** 2026-12-15.

This report gives the implementation status of each project. The full report for each project lives in that project's repository, under `docs/FINAL_IMPLEMENTATION_REPORT.md`.

Projects are developed sequentially: a project starts only after the previous one is validated.

| # | Project | Status | Report |
|---|---|---|---|
| 1 | vector-space-data-engineering | **COMPLETED (v0.1.0)**. E8 is PENDING EXPERIMENTS because its data is not accessible. | [report](https://github.com/fabnupi23/vector-space-data-engineering/blob/main/docs/FINAL_IMPLEMENTATION_REPORT.md) |
| 2 | vector-space-telemetry-ai | **COMPLETED (v0.1.0)** | [report](https://github.com/fabnupi23/vector-space-telemetry-ai/blob/main/docs/FINAL_IMPLEMENTATION_REPORT.md) |
| 3 | vector-earth-observation | NOT STARTED (planned) | — |
| 4 | vector-geospatial-intelligence | NOT STARTED (planned) | — |
| 5 | vector-thermal-vision | NOT STARTED (planned) | — |
| 6 | vector-research-assistant | NOT STARTED (planned) | — |
| 7 | vector-sat-1 | NOT STARTED (planned) | — |

## Project 1: vector-space-data-engineering

**What it is.** A tested, reproducible data engineering pipeline for the NASA C-MAPSS simulated turbofan dataset. It has:

- a declarative row-level data contract with quarantine;
- run manifests that record a byte hash and a logical fingerprint for every artifact;
- train-only feature fitting;
- a read-only API and a dashboard;
- eight experiments.

**Quality gates (2026-12-13):**

- ruff and strict mypy pass.
- 110 tests pass, with 94% coverage.
- A fresh clone installs and passes 108 tests; the 2 tests that need the real archive are skipped.
- The secret scan finds nothing, and no restricted data is tracked.
- GitHub Actions CI runs on every push.

**Experiments.** E1–E7 executed, all from one clean commit; the timing experiments ran on AC power. E8 (real N-CMAPSS) is NOT YET EXECUTED: the official download returned HTTP 403.

**Main findings:**

- The C-MAPSS archive is clean at row level, but its readme swaps the FD004 unit counts.
- The contract detects 6 of 7 injected fault types, against 2 for typical ad hoc cleaning.
- Polars is the fastest of the three engines; DuckDB uses the least memory.
- Parquet zstd is the smallest storage format.
- After fixing the Parquet writer, every artifact is byte-identical across runs.
- Lineage capture costs 40% of a 2-second pipeline.

**Repository:** https://github.com/fabnupi23/vector-space-data-engineering (MIT).

**What carries over to project 2.** Project 2 starts from the gold tables and run manifests of project 1. It must keep the same rules: record experiment conditions, report only clean-commit executions, and keep discarded runs with the reason they were discarded.

## Project 2: vector-space-telemetry-ai

**What it is.** A study of remaining-useful-life (RUL) prediction on NASA C-MAPSS, which is simulated turbofan degradation data. It measures three things:

- how protocol and data-preparation choices change the reported results;
- how much leakage inflates them;
- whether prediction intervals keep their stated coverage.

It builds on the project-1 pipeline, pinned at v0.1.0. It has:

- five models: naive, ridge, gradient boosting, 1D-CNN and LSTM;
- five interval methods: split, normalized and quantile conformal, deep ensembles and MC dropout;
- signed model bundles, verified before loading;
- a FastAPI service, a CLI, a Docker image and seven experiments.

**Quality gates (2026-12-15):**

- ruff and mypy pass.
- 93 tests pass, with 91% coverage.
- A fresh clone passes 92 tests; the 1 test that needs the real archive is skipped.
- pip-audit finds no known vulnerabilities.
- The secret scan is clean, and no data is tracked.
- CI on GitHub Actions passes its quality, real-data and Docker jobs. The first CI run failed in two jobs (a Docker dependency resolution problem and a missing extra in the real-data job); both were fixed, and the fixes are documented in the project report.

**Experiments.** E1–E7 executed. The timing experiment (E6) was re-run until it ran on AC power on a quiet machine; two contaminated runs are kept and disclosed.

**Main findings:**

- Protocol choices move RMSE more than model choice does. Scoring every cycle instead of the last one inflates RMSE by ×2.2–5.9, and row-random validation is up to 2.6× too optimistic.
- The RUL cap explains most of the preparation-induced variance on three of the four subsets.
- Absolute split conformal is valid but wide. Normalized conformal reaches 0.94–0.99 coverage with intervals up to 30% narrower; it was added post hoc, and the paper says so. Deep ensembles and MC dropout under-cover.
- Under a fault-mode shift, coverage falls to 0.82. Recalibrating with 10–40 target units restores it to 0.90–0.94.
- Re-runs are bit-identical (8 of 8 cases).

**Scope change.** Anomaly detection was dropped because it overlaps with the owner's Master's thesis (in progress).

**Repository:** https://github.com/fabnupi23/vector-space-telemetry-ai (MIT). Release: https://github.com/fabnupi23/vector-space-telemetry-ai/releases/tag/v0.1.0

**What carries over to project 3.** Keep the same rules:

- an external gate on machine conditions before any timing run;
- every run kept, with its provenance;
- post-hoc changes disclosed in the paper.
