# Data Flow

The SM2 data pipeline ingests measurements from multiple sources, normalizes them in **InfluxDB**, and publishes aggregated monthly data.

```mermaid
flowchart TB
  %% ========== SOURCES ==========
  subgraph GDrive[Google Drive sources]
    A["Vzduchotechnika/Model/*.csv"]
    B["Indoor/Model/*.csv"]
    M["seeds/mapping_sources.csv"]
  end

  %% ========== INGEST & RAW (GitHub Actions) ==========
  subgraph GH[GitHub Actions: influx_import_workflow]
    C["prepare_annotated_csv.py\n→ nonadditive_combined.annotated.csv"]
    D["check_and_import_previous_exports.py\nmonths_to_process.json"]
    E["rclone copy\nprevious raw monthly exports"]
    F["influx write → sensor_data"]
    G["export_raw_by_month.py\n→ nonadditive_YYYY-MM.annotated.csv"]
    H["Influx aggregateWindow 1h\nmean (nonadditive), sum (additive)"]
    I["export_aggregated_to_csv.py\n→ nonadditive_YYYY-MM.hourly.csv\n→ additive_YYYY-MM.hourly.csv"]
    J["rclone upload → Drive\nInflux/ a Normalized/"]
  end

  %% ========== PUBLISH (weekly/manual) ==========
  subgraph Pub[Publish weekly: publish_public_dataset]
    K["download monthly hourly CSVs"]
    L["build_public_dataset.py\nlocation mapping, merge months,\nCSV + Parquet, README, schema.json, LICENSE"]
    N["rclone upload → Drive/Public"]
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
