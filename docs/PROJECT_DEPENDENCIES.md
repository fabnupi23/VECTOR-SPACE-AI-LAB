# Project dependency map

```mermaid
flowchart TD
    DE[1 vector-space-data-engineering<br/>contracts, manifests, gold tables]
    TA[2 vector-space-telemetry-ai]
    EO[3 vector-earth-observation]
    GI[7 vector-geospatial-intelligence]
    TV[4 vector-thermal-vision]
    RA[5 vector-research-assistant]
    S1[6 vector-sat-1]
    DE -- pipeline + silver layer, hashing, manifests, run provenance --> TA
    DE -- contract + manifest patterns --> EO
    EO -- raster/AOI modules --> GI
    TA -- RUL models, conformal intervals, signed bundles --> S1
    TA -. calibration methods .-> TV
    DE -. reference verification .-> RA
```

Project 2 is the first consumer of project 1: it pins `vector-space-data-engineering` v0.1.0 and imports its pipeline, hashing, run manifests and provenance helpers (power state, machine load, hardware) directly. Its CI checks that the silver layer it builds is identical to project 1's (fingerprint test).

Dashed edges are expected reuse, not yet implemented. Project 2 no longer provides anomaly detectors (scope change, see the roadmap).

Reusable modules expected to move into shared packages once a third consumer exists: hashing/fingerprints, run manifests, the measurement worker.
