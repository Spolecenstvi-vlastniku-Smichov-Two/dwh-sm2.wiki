## Live Files (updated weekly)
- [sm2_public_dataset.parquet](https://drive.google.com/file/d/1gLPWgUGtRb371Gpv5O8t5j95lthNjELg/view?usp=drive_link)
- [sm2_public_dataset.csv.gz](https://drive.google.com/file/d/1eLOAOZ13--EKE63GZhmerjmY9zkeJcyd/view?usp=drive_link)

## Schema
Columns:
- `time` – UTC ISO timestamp (hourly)
- `location` – normalized location code (e.g. `1PP-S1`, `5NP-S9`)
- `source` – original source system (ThermoPro, Atrea, …)
- `measurement` – additive / nonadditive
- `data_key` – metric name (e.g. `temp_indoor`)
- `data_value` – numeric value

## source and data_key
There are currently two data sources:

1. **VZT data = `Atrea`**  
   - data_key: `temp_indoor`, `temp_fresh`, `temp_waste`, `temp_intake`, `temp_ambient`

2. **Indoor data = `ThermoPro`**  
   - data_key: `temp_indoor`, `humidity_indoor`

### VZT (Atrea) data_key mapping

| data_key        | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| **`temp_intake`**  | Temperature of outdoor air at the intake (before entering the unit).        |
| **`temp_fresh`**   | Temperature of fresh supply air delivered to the apartments (after exchanger/heater). |
| **`temp_indoor`**  | Temperature of indoor air extracted from the apartments into the unit.      |
| **`temp_waste`**   | Temperature of exhaust air discharged outside after passing through the exchanger. |
| **`temp_ambient`** | Ambient outdoor temperature measured by a reference sensor (usually on the facade). |

### Indoor (ThermoPro) data_key mapping

| data_key           | Description                                    |
|--------------------|------------------------------------------------|
| **`temp_indoor`**   | Temperature measured indoors (room sensor).     |
| **`humidity_indoor`** | Relative indoor humidity (room sensor, in %). |

## source and location
- **VZT data `Atrea`**: always aggregated for the whole section (building block) of SM2.  
  Locations: `sm2_01`, `sm2_02`, `sm2_03`, `sm2_04`, `sm2_05`, `sm2_06`, `sm2_07`, `sm2_08`, `sm2_09`

- **Indoor data `ThermoPro`**: collected per floor and section.  
  - `NP` = above ground (nadzemní podlaží)  
  - `PP` = underground (podzemní podlaží)  
  Location codes are concatenation of floor and section.  
  Current values:  
  `3PP-S5`, `3PP-S7`, `3PP-S9`,  
  `2PP-S1`, `2PP-S5`, `2PP-S9`,  
  `1PP-S1`, `1PP-S5`, `1PP-S9`,  
  `1NP-S1`, `1NP-S2`, `1NP-S3`, `1NP-S4`, `1NP-S5`, `1NP-S6`, `1NP-S7`, `1NP-S8`, `1NP-S9`

## data_value and Unit of Measure
- **Temperature** (`temp_*`) is always in **°C**  
- **Humidity** (`humidity_*`) is always in **%**

## Refresh Policy
- Updated **weekly** or **on demand** (manual GitHub workflow).  
- Dataset always contains the **latest merged version** with full history.
- Atrea data - history from November 2023
- ThermoPro data - sensors installed during summer 2025

## Raw Source Data
- Archive of raw source data available in a [public Google Drive folder](https://drive.google.com/drive/folders/1X38-7byP8QlO4EYF1VG31uhuIeTiZpgD?usp=sharing)

## Citation
If you use this dataset, please cite:  
- Blog: [horkovsm2.blogspot.com](https://horkovsm2.blogspot.com/)  
- Repo: [Spolecenstvi-vlastniku-Smichov-Two/dwh-sm2](https://github.com/Spolecenstvi-vlastniku-Smichov-Two/dwh-sm2)

## License
**CC BY 4.0** — free use with attribution.
