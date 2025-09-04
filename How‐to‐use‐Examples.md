## Google Colab / Jupyter Notebook
### Connect the public dataset and load it into pandas data frame
```python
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
```

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/SM2_public_dataset_demo.ipynb)

[Show code In Github](https://colab.research.google.com/github/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/SM2_public_dataset_demo.ipynb)
