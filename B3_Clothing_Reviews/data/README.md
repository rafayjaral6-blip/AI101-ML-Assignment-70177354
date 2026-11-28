# Dataset Access — Task B3: Women's E-Commerce Clothing Reviews

- **Original Source:** Kaggle (`nicapotato/womens-ecommerce-clothing-reviews`)
- **URL:** https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
- **Hugging Face Mirror:** `chibifire/kaggle-womens-ecom-clothing-reviews`
- **Shape:** 23,486 reviews × 10 columns (target: `Rating` 1–5)

## How to Load
The notebook loads the dataset automatically from the Hugging Face mirror using `datasets`:
```python
from datasets import load_dataset
ds = load_dataset("chibifire/kaggle-womens-ecom-clothing-reviews", split="train")
```
Alternatively, if you have a Kaggle API token (`~/.kaggle/kaggle.json`), you can download the raw CSV via:
```bash
kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip -p data/
```
