## Python (Colab / local Pandas)

```python
# --- Colab-ready starter: download, quick profile, trends, plot ---
import gdown
import pandas as pd
import matplotlib.pyplot as plt

# Google Drive ID for the Parquet file
file_id = "1gLPWgUGtRb371Gpv5O8t5j95lthNjELg"
url = f"https://drive.google.com/uc?id={file_id}"
output = "sm2_public_dataset.parquet"

# Download
gdown.download(url, output, quiet=False)

# Load
df = pd.read_parquet(output)

# Types & basic info
print("Shape:", df.shape)
print(df.info())
df["time"] = pd.to_datetime(df["time"], utc=True)
print("Time range:", df["time"].min(), "→", df["time"].max())