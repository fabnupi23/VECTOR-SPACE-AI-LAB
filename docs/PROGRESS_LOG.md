# Progress log

## 2026-12-11
* Workspace inspected: no `vector-*` repositories existed; GitHub CLI authenticated (fabnupi23); Docker not installed locally (validated in CI); pandoc and Typst installed.
* Dataset investigation: original C-MAPSS catalogue entry unavailable; official `CMAPSSData.zip` obtained from the "CMAPSS Jet Engine Simulated Data" entry and pinned (SHA-256 74bef434...). N-CMAPSS official download returned HTTP 403 (blocker for E8).
* LandViewer: API access is sales-only (paid). Project 7 renamed `vector-geospatial-intelligence`, LandViewer kept as a manual-import provider (decision approved by owner).
* Project 1 design approved by owner.

## 2026-12-12
* Project 1 implemented: sources, contract, pipeline, lineage, fault injection, engine/storage benchmarks, experiments E1-E8, API, dashboard, tests, CI, Docker.
* Real-data findings (E1): every line has trailing whitespace; readme swaps FD004 unit counts (248/249) and lists "sensor measurement 26" while there are 21 sensors.
* Preliminary execution of E1-E8 (before the project had a git history). Two problems found and fixed:
  * **Byte-level non-determinism (E5):** the `gold` Parquet file differed between runs (6/7 artifacts byte-identical) although its values were identical; row-group boundaries followed Polars' in-memory chunk layout. Fixed with rechunk + fixed `row_group_size`; 7/7 byte-identical afterwards.
  * **Power-state confound:** some runs were ~2.5x slower in every stage because the laptop was on battery. Power state is now recorded in every `experiment.json`; only AC-powered runs from a clean commit are reported.
* Analysis of the E6 lineage overhead showed that stage inputs were fingerprinted a second time; fixed (8 instead of 11 fingerprints per run).
* Project 1 put under git. Reported results re-executed from a clean committed tree on AC power (commit recorded in each result); preliminary results kept and labelled in `experiments/results/README.md`.
* Author name confirmed by the owner: Fabián Núñez Pinzón.
* A batch on a later commit (f540a5d) was disturbed by a background application (about 2.5 cores busy, 4.7 GB free RAM); its timings were discarded. The machine load is now recorded with every execution (commit 8e0daa9).

## 2026-12-13
* Final batch on commit 8e0daa9 with a clean tree. The charger disconnected when E3 started, so E3, E4, E6 and E7 were re-run on AC power with a check for AC power before each experiment. The first E3 re-run showed a transient bimodal pandas slowdown (hybrid CPU, battery recharging from 8%) and was repeated. All discarded executions are kept, with the reason for each, in the project's `experiments/results/README.md`.
* Manuscript completed (EN/ES): discussion, conclusions, abstracts and acknowledgments. Built to PDF, DOCX and TeX; PDF text extraction checked. Status: DRAFT, pending owner review. Nothing submitted.
* Quality gates: ruff, strict mypy, 110 tests (94% coverage); a fresh clone passes; secret scan clean; no data tracked.
* Project 1 published as a public GitHub repository: https://github.com/fabnupi23/vector-space-data-engineering
* Institutional documents added: `docs/FINAL_IMPLEMENTATION_REPORT.md`, `docs/SCIENTIFIC_PUBLICATION_STATUS.md`.
* CI on `main` (be2a707) green: lint/types/tests/audit, Docker smoke test, and real-data reproducibility on Linux. The first attempt failed when the download from data.nasa.gov timed out; the re-run passed, and the archive is now cached in Actions by its SHA-256. Two Linux runs produced artifacts byte-identical to the Windows E5 reference (CI run 49056267265; not part of the paper's reported results).
* Tag `v0.1.0` and GitHub release created: https://github.com/fabnupi23/vector-space-data-engineering/releases/tag/v0.1.0
* The lab is linked from software-engineering-portfolio under "Related work" (outside `portfolio.json`).
