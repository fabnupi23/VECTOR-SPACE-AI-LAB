# Research roadmap

| Phase | Project | Exit criterion | Status |
|---|---|---|---|
| 1 | vector-space-data-engineering | software + tests + experiments E1-E7 executed + paper draft + public repo | done for v0.1.0 (E8 blocked by data access) |
| 2 | vector-space-telemetry-ai | RUL baselines vs. sequence models on the project-1 pipeline; sensitivity to protocol and preparation choices; calibrated uncertainty; experiments E1-E7 executed + paper draft + public repo | done for v0.1.0 |
| 3 | vector-earth-observation | Sentinel-2 L2A ingestion + indices for a configurable AOI, provenance per scene | planned |
| 4 | vector-geospatial-intelligence | provider abstraction (Copernicus, Landsat; LandViewer by manual import), change detection with uncertainty | planned |
| 5 | vector-thermal-vision | radiometric dataset with documented licence; no temperature inference from RGB | planned |
| 6 | vector-research-assistant | citation verification (DOI/Crossref) with source traceability | planned |
| 7 | vector-sat-1 | simulated telemetry + MQTT + edge inference, clearly educational | planned |

Scope change in phase 2: anomaly detection was dropped because the owner's Master's thesis (in progress) covers it on turbofan data; the rationale is in the project's `docs/DESIGN.md`.

Open items carried from phase 2: test operating-condition shift (only fault-mode shift was tested) and confirm the post-hoc normalized conformal method prospectively.

Open item carried from phase 1: run experiment E8 when N-CMAPSS becomes downloadable from its official source.
