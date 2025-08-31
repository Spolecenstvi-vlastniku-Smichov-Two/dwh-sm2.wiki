## Live Files updated on weekly basis
- [sm2_public_dataset.parquet](https://drive.google.com/file/d/1gLPWgUGtRb371Gpv5O8t5j95lthNjELg/view?usp=drive_link)
- [sm2_public_dataset.csv.gz](https://drive.google.com/file/d/1eLOAOZ13--EKE63GZhmerjmY9zkeJcyd/view?usp=drive_link)

## Schema
Columns:
- `time` – UTC ISO timestamp (hourly)
- `location` – normalized (e.g. `1PP-S1`, `5NP-S9`)
- `source` – original source (ThermoPro, Atrea, …)
- `measurement` – additive / nonadditive
- `data_key` – metric name (e.g. temp_indoor)
- `data_value` – numeric value

## Data Source and Data key
There are two data sources so far:
- Exported VZT data (Atrea): temp_indoor, temp_fresh, temp_waste, temp_intake, temp_ambient     
- Exported Indoor data (ThermoPro): temp_indoor, humidity_indoor 

| VZT(Atrea) data_key         | Description                                                                 |
|----------------|-----------------------------------------------------------------------------|
| **temp_intake**  | Temperature of outdoor air at the intake (before entering the unit).         |
| **temp_fresh**   | Temperature of fresh supply air delivered to the apartments (after exchanger/heater). |
| **temp_indoor**  | Temperature of indoor air extracted from the apartments into the unit.       |
| **temp_waste**   | Temperature of exhaust air discharged outside after passing through the exchanger. |
| **temp_ambient** | Ambient outdoor temperature measured by a reference sensor (usually on the facade). |

## Data Sources and Location

## Data value and Unit of Measure
- **Temperature** (`temp_*`) is always in **°C**  
- **Humidity** (`humidity_*`) is always in **%**  

## Refresh Policy
- Updated weekly or on demand (manual GitHub workflow).  
- Contains only the **latest version** with all history merged.

## Citation
If you use this dataset, please cite:  
Blog [horkovsm2.blogspot.com](https://horkovsm2.blogspot.com/)  
Repo [Spolecenstvi-vlastniku-Smichov-Two/dwh-sm2](https://github.com/Spolecenstvi-vlastniku-Smichov-Two/dwh-sm2)

## License
**CC BY 4.0** — free use with attribution.