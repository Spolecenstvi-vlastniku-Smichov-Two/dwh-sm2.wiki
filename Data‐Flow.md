# Data Flow

The SM2 data pipeline ingests measurements from multiple sources, normalizes them in **InfluxDB**, and publishes aggregated monthly data.

```mermaid
flowchart LR
  %% =========== INPUTS ===========
  subgraph inputs[Data sources]
    A1[VZT data (Atrea)]
    A2[Indoor data (ThermoPro)]
    A3[Mapping seeds]
  end

  %% =========== WORKFLOW 1: refresh.yml ===========
  subgraph wf1[Workflow: refresh.yml]
    R1[indoor_merge_all_sensors.sh]
    R2[gdrive/all_sensors_merged.csv]
  end

  A1 --> R1
  A2 --> R1
  R1 --> R2

  %% =========== WORKFLOW 2: influx_import_workflow.yml ===========
  subgraph wf2[Workflow: influx_import_workflow.yml]
    P1[prepare_annotated_csv.py]
    P2[months_to_process.json]
    P3[check_and_import_previous_exports.py]
    P4[(InfluxDB)]
    P5[influx write]
    P6[export_raw_by_month.py]
    P7[export_aggregated_to_csv.py]
  end

  R2 --> P1
  A3 --> P1
  P1 --> P2
  P2 --> P3
  P3 --> P4
  P1 --> P5
  P5 --> P4
  P4 --> P6
  P4 --> P7

  %% =========== WORKFLOW 3: publish_public_dataset.yml ===========
  subgraph wf3[Workflow: publish_public_dataset.yml]
    U1[build_public_dataset.py]
    U2[public_dataset.csv.gz]
    U3[public_dataset.parquet.gz]
    U4[README.md]
    U5[schema.json]
    U6[LICENSE CC BY 4.0]
  end

  P7 --> U1
  A3 --> U1
  U1 --> U2
  U1 --> U3
  U1 --> U4
  U1 --> U5
  U6 -. copied .-> U4

  %% =========== PUBLISH ===========
  subgraph publish[Publish]
    G1[Google Drive: Influx (raw)]
    G2[Google Drive: Normalized (aggregated)]
    G3[Google Drive: Public]
  end

  P6 --> G1
  P7 --> G2
  U2 --> G3
  U3 --> G3
  U4 --> G3
  U5 --> G3
  U6 --> G3

```

Workflows are orchestrated in GitHub Actions (`influx_import_workflow.yml` and `publish_public_dataset.yml`).  
InfluxDB is used as a **temporary engine** for normalization & aggregation, not as long‑term storage.

There is also [DBT docs generated](https://spolecenstvi-vlastniku-smichov-two.github.io/dwh-sm2/)
