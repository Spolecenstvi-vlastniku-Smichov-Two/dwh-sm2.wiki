## Python (Pandas)
```python
import pandas as pd
df = pd.read_parquet("sm2_public_dataset.parquet.gz")
print(df.head())
```

## DuckDB / SQL
```sql
SELECT location, AVG(data_value)
FROM 'sm2_public_dataset.parquet.gz'
WHERE data_key = 'temp_indoor'
GROUP BY location;
```

## R
```r
library(arrow)
df <- read_parquet("sm2_public_dataset.parquet.gz")
summary(df)
```
