# Data Flow

The SM2 data pipeline ingests measurements from multiple sources, normalizes them in **InfluxDB**, and publishes aggregated monthly data.

```mermaid
flowchart TD
    subgraph Sources
      A[Atrea VZT logs]
      B[ThermoPro sensors]
      C[Manual surveys]
    end

    subgraph Ingestion
      D[prepare_annotated_csv.py]
      E[check_and_import_previous_exports.py]
      F[export_raw_by_month.py]
    end

    subgraph InfluxDB
      G[Raw bucket]
      H[AggregateWindow (1h)]
    end

    subgraph Export
      I[export_aggregated_to_csv.py]
      J[Google Drive storage]
    end

    subgraph Public
      K[build_public_dataset.py]
      L[sm2_public_dataset.parquet.gz]
      M[sm2_public_dataset.csv.gz]
    end

    A --> D --> E --> F --> G --> H --> I --> J --> K --> L
    B --> D
    C --> D
    J --> M
```

Workflows are orchestrated in GitHub Actions (`influx_import_workflow.yml` and `publish_public_dataset.yml`).  
InfluxDB is used as a **temporary engine** for normalization & aggregation, not as long‑term storage.

There is also [DBT docs generated](https://spolecenstvi-vlastniku-smichov-two.github.io/dwh-sm2/)
