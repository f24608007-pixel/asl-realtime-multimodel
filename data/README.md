# Dataset Documentation & Download Instructions

## Source
* **Dataset Name:** American Sign Language Dataset
* **Author:** Ayush Thakur (`ayuraj`)
* **URL:** https://kaggle.com
* **Classes:** 36 static hand-gesture classes (`0–9` digits and `a–z` alphabet letters)
* **Total Size:** 2,515 RGB `.jpeg` images (~70 images per class)

## Local Setup Instructions
Raw images are excluded from this Git repository via `.gitignore` to keep the repository lightweight. To reproduce our audit and EDA locally:

1. Download and extract the dataset from the Kaggle URL above.
2. Place the 36 class folders (`0`–`9`, `a`–`z`) inside:
   ```text
   data/raw/asl_dataset/
   ```
3. Alternatively, run `notebooks/01_eda_and_quality_audit.ipynb` in Google Colab, which downloads the dataset automatically via `kagglehub`.
