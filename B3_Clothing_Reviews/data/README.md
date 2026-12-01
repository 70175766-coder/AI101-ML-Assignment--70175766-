# Dataset Instructions — Task B3 (Women's E-Commerce Clothing Reviews)

No raw dataset files are committed to this repository in accordance with course submission rules.

## Dataset Details
- **Name:** Women's E-Commerce Clothing Reviews
- **Source:** Kaggle (`nicapotato/womens-ecommerce-clothing-reviews`)
- **URL:** https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
- **Size:** 23,486 reviews × 10 columns (`22,641` rows after dropping reviews with empty `Review Text`)
- **Target:** `Rating` (1 to 5 stars)

## Leakage Rule
The column `Recommended IND` is strictly excluded from all model inputs because customers submit it simultaneously with the star rating (`Rating`), so it would not be available at inference time.

## How to Download
Using the Kaggle CLI (requires a Kaggle API token in `~/.kaggle/kaggle.json`):

```bash
kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip -p data/
```

Alternatively, `B3_notebook.ipynb` automatically loads `data/Womens Clothing E-Commerce Reviews.csv` if present or downloads it from the public mirror if missing.
