# Dataset Instructions — Task C3 (Flickr8k Image Captioning)

No raw dataset images, archives, or large model checkpoints (>50 MB) are committed to this repository in accordance with course submission rules.

## Dataset Details
- **Name:** Flickr8k
- **Source:** Kaggle (`adityajn105/flickr8k`) / Jason Brownlee Flickr8k Mirror
- **URL:** https://www.kaggle.com/datasets/adityajn105/flickr8k
- **Size:** 8,091 images × 5 reference captions each (40,455 captions)
- **Split:** 6,000 train / 1,000 validation / 1,091 test images (split strictly by image so all 5 captions of an image stay in the same partition)

## How to Download
1. Using the Kaggle CLI:
   ```bash
   kaggle datasets download -d adityajn105/flickr8k --unzip -p data/
   ```
2. Or download the archives directly into `data/` and extract:
   - `https://github.com/jbrownlee/Datasets/releases/download/Flickr8k/Flickr8k_Dataset.zip`
   - `https://github.com/jbrownlee/Datasets/releases/download/Flickr8k/Flickr8k_text.zip`

`C3_notebook.ipynb` automatically detects either the extracted `Flicker8k_Dataset/` + `Flickr8k.token.txt` layout or the Kaggle `Images/` + `captions.txt` layout.
