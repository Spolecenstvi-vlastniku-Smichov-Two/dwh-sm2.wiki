## Files
- [sm2_public_dataset.parquet.gz](https://drive.google.com/file/d/1d63xnMfv4FU57Cx_1bxfMiqDChP--Hrd/view?usp=drive_link)
- [sm2_public_dataset.csv](https://drive.google.com/file/d/1FVo-pERBMlVw47_uisiKfgfE1a8asoG6/view?usp=drive_link)

## Schema
Columns:
- `time` – UTC ISO timestamp (hourly)
- `location` – normalized (e.g. `1PP-S1`, `5NP-S9`)
- `source` – original source (ThermoPro, Atrea, …)
- `measurement` – additive / nonadditive
- `data_key` – metric name (e.g. temp_indoor)
- `data_value` – numeric value

## Refresh Policy
- Updated weekly or on demand (manual GitHub workflow).  
- Contains only the **latest version** with all history merged.

## Citation
If you use this dataset, please cite:  
Blog [horkovsm2.blogspot.com](https://horkovsm2.blogspot.com/)  
Repo [Spolecenstvi-vlastniku-Smichov-Two/dwh-sm2](https://github.com/Spolecenstvi-vlastniku-Smichov-Two/dwh-sm2)

## License
**CC BY 4.0** — free use with attribution.