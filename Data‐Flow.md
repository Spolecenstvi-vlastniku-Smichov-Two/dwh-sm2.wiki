# Data Flow

The SM2 data pipeline ingests measurements from multiple sources, normalizes them in **InfluxDB**, and publishes aggregated monthly data.

```mermaid
flowchart TB
  %% ========== SOURCES ==========
  subgraph GDrive[Google Drive sources]
    A[Vzduchotechnika/Model/*.csv]
    B[Indoor/Model/*.csv]
    M[seeds/mapping_sources.csv]
  end

  %% ========== INGEST & RAW (GitHub Actions) ==========
  subgraph GH[GitHub Actions: influx_import_workflow]
    C[prepare_annotated_csv.py → nonadditive_combined.annotated.csv]
    D[check_and_import_previous_exports.py<br/>(months_to_process.json)]
    E[rclone copy<br/>previous raw monthly exports]
    F[influx write → bucket: sensor_data]
    G[export_raw_by_month.py → nonadditive_YYYY-MM.annotated.csv]
    H[Influx aggregateWindow 1h<br/>(mean for nonadditive, sum for additive)]
    I[export_aggregated_to_csv.py →<br/>nonadditive_YYYY-MM.hourly.csv<br/>additive_YYYY-MM.hourly.csv]
    J[rclone upload → Drive (Influx/, Normalized/)]
  end

  %% ========== PUBLISH (weekly/manual) ==========
  subgraph Pub[Publish weekly: publish_public_dataset]
    K[download monthly hourly CSVs]
    L[build_public_dataset.py:<br/>location mapping, merge months,<br/>CSV+Parquet, README, schema.json, LICENSE]
    N[rclone upload → Drive/Public]
  end

  %% ========== EDGES ==========
  A --> C
  B --> C
  M --> C
  C --> D
  D --> E
  E --> F
  C --> F
  F --> G
  F --> H
  H --> I
  G --> J
  I --> J
  I --> K
  K --> L
  L --> N

```

Workflows are orchestrated in GitHub Actions (`influx_import_workflow.yml` and `publish_public_dataset.yml`).  
InfluxDB is used as a **temporary engine** for normalization & aggregation, not as long‑term storage.

There is also [DBT docs generated](https://spolecenstvi-vlastniku-smichov-two.github.io/dwh-sm2/)
