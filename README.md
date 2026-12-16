# VECTOR SPACE AI LAB

**Artificial Intelligence. Aerospace Engineering. Scientific Discovery.**

VECTOR SPACE AI LAB is an independent research and engineering initiative that develops reproducible software, data engineering architectures, artificial intelligence methods and geospatial intelligence systems for aerospace and scientific applications.

> **Independence notice.** VECTOR SPACE AI LAB is not affiliated with, endorsed by or sponsored by NASA, ESA, EOS Data Analytics or any other organisation. Public datasets from those organisations are used under their published terms and cited as requested.

## Mission

Build open, verifiable engineering work on aerospace and Earth-observation data: software that runs, experiments that can be repeated, and documents that state their limitations.

## Vision

A coherent portfolio in which every project reuses the data and tools of the previous ones, every published number traces back to a recorded execution, and every dataset is used within its licence.

## Principles

1. Reproducibility first: pinned data, versioned configuration, recorded environments.
2. No fabricated results: experiments not yet run are labelled **NOT YET EXECUTED**.
3. Licences respected: restricted data and imagery are never redistributed.
4. Methods justified by baselines, not by fashion.

## Research areas

Aerospace data engineering - aerospace telemetry and prognostics - machine learning and deep learning - computer vision - Earth observation and remote sensing - geospatial intelligence - scientific computing - research software engineering.

## Project catalogue

| # | Project | Focus | Status |
|---|---|---|---|
| 1 | [vector-space-data-engineering](https://github.com/fabnupi23/vector-space-data-engineering) | Reproducible, lineage-tracked pipeline for NASA C-MAPSS: data contracts, fault-injection evaluation, engine/storage benchmarks | **v0.1.0 - working software, experiments E1-E7 executed (E8 blocked by data access), paper draft pending owner review** |
| 2 | [vector-space-telemetry-ai](https://github.com/fabnupi23/vector-space-telemetry-ai) | Remaining-useful-life prediction on NASA C-MAPSS: sensitivity to protocol and preparation choices, leakage, and calibrated uncertainty (conformal prediction) | **v0.1.0 - working software, experiments E1-E7 executed, paper draft pending owner review** |
| 3 | vector-earth-observation | Sentinel-2 L2A multispectral workflows: indices, AOI processing, metadata | planned |
| 4 | vector-thermal-vision | Radiometric thermal imaging and anomaly detection | planned |
| 5 | vector-research-assistant | Citation verification and source-traceable literature search | planned |
| 6 | vector-sat-1 | Simulated small-satellite telemetry and edge-AI prototype (educational) | planned |
| 7 | vector-geospatial-intelligence | Multi-provider satellite imagery pipeline and change detection (Bucaramanga pilot AOI) | planned |

Projects are developed **sequentially**; a project starts only after the previous one is validated. Project dependency map: [docs/PROJECT_DEPENDENCIES.md](docs/PROJECT_DEPENDENCIES.md).

## Publications

See [research/PUBLICATIONS.md](research/PUBLICATIONS.md) and [docs/SCIENTIFIC_PUBLICATION_STATUS.md](docs/SCIENTIFIC_PUBLICATION_STATUS.md). Current state: two manuscript drafts (projects 1 and 2), **not submitted, not peer reviewed**.

Implementation status of every project: [docs/FINAL_IMPLEMENTATION_REPORT.md](docs/FINAL_IMPLEMENTATION_REPORT.md). Chronology: [docs/PROGRESS_LOG.md](docs/PROGRESS_LOG.md).

## Repository layout

```
VECTOR-SPACE-AI-LAB/        <- this repository (institutional)
  docs/                     roadmap, dependency map, progress log, publication status
  research/                 publication catalogue and research agenda
  projects/                 local workspace: each project is its own git repository (not tracked here)
```

## Contributing and governance

[CONTRIBUTING.md](CONTRIBUTING.md) - [GOVERNANCE.md](GOVERNANCE.md) - [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)

## Contact

GitHub: [@fabnupi23](https://github.com/fabnupi23). Use GitHub issues in the relevant project repository for technical questions.

## Licence

Documentation in this repository: [CC BY 4.0](LICENSE). Each project declares its own licence (code: MIT).
