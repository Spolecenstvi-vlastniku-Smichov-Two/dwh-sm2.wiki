# Data Flow

The SM2 data pipeline ingests measurements from multiple sources, normalizes them in **InfluxDB**, and publishes aggregated monthly data.

```mermaid
flowchart LR
  %% =========== VSTUPY ===========
  subgraph inputs[Data sources]
    A1[Google Drive: Vzduchotechnika/Model]
    A2[Google Drive: Indoor/Model]
    A3[Další CSV (ThermoPro, Atrea)]
  end

  %% =========== WORKFLOW 1: refresh.yml ===========
  subgraph wf1[Workflow: refresh.yml]
    R1[indoor_merge_all_sensors.sh\nsloučení senzoru]
    R2[gdrive/all_sensors_merged.csv]
  end

  A1 --> R1
  A2 --> R1
  A3 --> R1
  R1 --> R2

  %% =========== WORKFLOW 2: influx_import_workflow.yml ===========
  subgraph wf2[Workflow: influx_import_workflow.yml]
    P1[prepare_annotated_csv.py\nvytvoří nonadditive_combined.annotated.csv]
    P2[months_to_process.json\n(plovoucí časový rámec)]
    P3[check_and_import_previous_exports.py\nimport starých monthly annotated CSV]
    P4[[InfluxDB 2.x (service)]]
    P5[influx write\nzápis annotated CSV]
    P6[export_raw_by_month.py\nexport raw po měsících\nnonadditive_YYYY-MM.annotated.csv\nadditive_YYYY-MM.annotated.csv]
    P7[export_aggregated_to_csv.py\naggregateWindow 1h\nnonadditive_YYYY-MM.hourly.csv\nadditive_YYYY-MM.hourly.csv]
  end

  %% vstupy/mezivýstupy do wf2
  R2 --> P1
  P1 --> P2
  P2 --> P3
  P3 --> P4
  P1 --> P5
  P5 --> P4
  P4 --> P6
  P4 --> P7

  %% =========== WORKFLOW 3: publish_public_dataset.yml ===========
  subgraph wf3[Workflow: publish_public_dataset.yml]
    U1[seeds/location_map.csv]
    U2[build_public_dataset.py\nsloučení měsíčních hourly CSV]
    U3[public/sm2_public_dataset.csv.gz]
    U4[public/sm2_public_dataset.parquet.gz]
    U5[public/README.md]
    U6[public/schema.json]
    U7[LICENSE (CC BY 4.0)]
  end

  %% vazby z wf2 do wf3
  P7 --> U2
  U1 --> U2
  U2 --> U3
  U2 --> U4
  U2 --> U5
  U2 --> U6
  U7 -. kopírováno .-> U5

  %% =========== PUBLISH ===========
  subgraph publish[Publikace]
    G1[Upload na Google Drive\nsm2drive:Normalized\n(měsíční hourly CSV)]
    G2[Upload na Google Drive\nsm2drive:Public\n(dataset + metadata)]
  end

  P7 --> G1
  U3 --> G2
  U4 --> G2
  U5 --> G2
  U6 --> G2
  U7 --> G2

```

Workflows are orchestrated in GitHub Actions (`influx_import_workflow.yml` and `publish_public_dataset.yml`).  
InfluxDB is used as a **temporary engine** for normalization & aggregation, not as long‑term storage.

There is also [DBT docs generated](https://spolecenstvi-vlastniku-smichov-two.github.io/dwh-sm2/)
