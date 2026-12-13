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
    DE -- gold tables, provenance model --> TA
    DE -- contract + manifest patterns --> EO
    EO -- raster/AOI modules --> GI
    TA -- anomaly detectors --> S1
    TA -- detectors --> TV
    DE -. reference verification .-> RA
```

Reusable modules expected to move into shared packages once a second consumer exists: hashing/fingerprints, run manifests, the measurement worker.
