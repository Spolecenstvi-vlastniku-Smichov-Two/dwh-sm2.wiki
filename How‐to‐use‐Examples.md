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

## SM2 Example notebooks

| Notebook | View on GitHub | Open in Colab | Download .ipynb |
|---|---|---|---|
| SM2_public_dataset_demo.ipynb | [View](https://github.com/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/SM2_public_dataset_demo.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/SM2_public_dataset_demo.ipynb) | [Download](https://raw.githubusercontent.com/Spolecenstvi-vlastniku-Smichov-Two/colab/main/SM2_public_dataset_demo.ipynb) |
| SM2_data_demography_template.ipynb | [View](https://github.com/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/SM2_data_demography_template.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/SM2_data_demography_template.ipynb) | [Download](https://raw.githubusercontent.com/Spolecenstvi-vlastniku-Smichov-Two/colab/main/SM2_data_demography_template.ipynb) |
| SM2_examples_public_dataset_en.ipynb | [View](https://github.com/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/SM2_examples_public_dataset_en.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/SM2_examples_public_dataset_en.ipynb) | [Download](https://raw.githubusercontent.com/Spolecenstvi-vlastniku-Smichov-Two/colab/main/SM2_examples_public_dataset_en.ipynb) |
| SM2_examples2_public_dataset_en.ipynb | [View](https://github.com/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/SM2_examples2_public_dataset_en.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/SM2_examples2_public_dataset_en.ipynb) | [Download](https://raw.githubusercontent.com/Spolecenstvi-vlastniku-Smichov-Two/colab/main/SM2_examples2_public_dataset_en.ipynb) |
| Teploty_SM2_public_adapted.ipynb | [View](https://github.com/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/Teploty_SM2_public_adapted.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/Teploty_SM2_public_adapted.ipynb) | [Download](https://raw.githubusercontent.com/Spolecenstvi-vlastniku-Smichov-Two/colab/main/Teploty_SM2_public_adapted.ipynb) |
| Teploty_vzduchu_SM2_public_adapted_v3.ipynb | [View](https://github.com/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/Teploty_vzduchu_SM2_public_adapted_v3.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/Teploty_vzduchu_SM2_public_adapted_v3.ipynb) | [Download](https://raw.githubusercontent.com/Spolecenstvi-vlastniku-Smichov-Two/colab/main/Teploty_vzduchu_SM2_public_adapted_v3.ipynb) |
| SM2_atrea_summer_boxplot_public_en.ipynb | [View](https://github.com/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/SM2_atrea_summer_boxplot_public_en.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/SM2_atrea_summer_boxplot_public_en.ipynb) | [Download](https://raw.githubusercontent.com/Spolecenstvi-vlastniku-Smichov-Two/colab/main/SM2_atrea_summer_boxplot_public_en.ipynb) |
| SM2_visual_storytelling.ipynb | [View](https://github.com/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/SM2_visual_storytelling.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/SM2_visual_storytelling.ipynb) | [Download](https://raw.githubusercontent.com/Spolecenstvi-vlastniku-Smichov-Two/colab/main/SM2_visual_storytelling.ipynb) |
| SM2_thermal_comfort_contest.ipynb | [View](https://github.com/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/SM2_thermal_comfort_contest.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Spolecenstvi-vlastniku-Smichov-Two/colab/blob/main/SM2_thermal_comfort_contest.ipynb) | [Download](https://raw.githubusercontent.com/Spolecenstvi-vlastniku-Smichov-Two/colab/main/SM2_thermal_comfort_contest.ipynb) |
