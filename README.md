# AI-101 Machine Learning Assignment — Three Data Modalities

**The University of Lahore | Department of Intelligent Systems | Fall 2026**  
**Course Instructor:** Dr. Muhammad Awais, AI Architect

## Student Information

| Field | Details |
|---|---|
| **Name** | Aman Ishfaq |
| **Roll No. / SAP ID** | 70175766 |
| **Section** | A |
| **GitHub Repository** | https://github.com/70175766-coder/AI101-ML-Assignment--70175766- |

---

## Graded Tasks Attempted (1 per Pool)

| Pool | Task ID & Title | Status | Notebook | 2-Page Report PDF |
|---|---|---|---|---|
| **Pool A (Numerical)** | **A1 — Breast Cancer Diagnosis** | Completed | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70175766_A1_Report.pdf](A1_Breast_Cancer/report/70175766_A1_Report.pdf) |
| **Pool B (Numerical + Text)** | **B3 — Clothing Review Star Ratings** | Completed | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70175766_B3_Report.pdf](B3_Clothing_Reviews/report/70175766_B3_Report.pdf) |
| **Pool C (Seq2Seq)** | **C3 — Flickr8k Image Captioning** | Completed | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70175766_C3_Report.pdf](C3_Image_Captioning/report/70175766_C3_Report.pdf) |

---

## Repository Structure

```text
AI101-ML-Assignment--70175766-/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
├── A1_Breast_Cancer/
│   ├── A1_notebook.ipynb
│   ├── data/README.md
│   ├── figures/*.png
│   └── report/
│       ├── 70175766_A1_Report.pdf
│       └── source/Report.tex
├── B3_Clothing_Reviews/
│   ├── B3_notebook.ipynb
│   ├── data/README.md
│   ├── figures/*.png
│   └── report/
│       ├── 70175766_B3_Report.pdf
│       └── source/Report.tex
└── C3_Image_Captioning/
    ├── C3_notebook.ipynb
    ├── data/README.md
    ├── figures/*.png
    └── report/
        ├── 70175766_C3_Report.pdf
        └── source/Report.tex
```

---

## How to Run the Code

1. Create and activate a Python 3.11 virtual environment:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
2. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```
3. Run any task notebook from top to bottom (`A1_notebook.ipynb`, `B3_notebook.ipynb`, `C3_notebook.ipynb`). Raw dataset acquisition steps are in each task's `data/README.md`.

---

## Key Results Summary

### Task A1 — Breast Cancer Diagnosis (Numerical)
- **Best Model (Test Set, `t = 0.50`):** **SVM (RBF)** (`C=10.0, gamma=0.01`) achieved Accuracy **0.9825**, Precision **1.0000**, Recall **0.9524**, F1 **0.9756**, and ROC-AUC **0.9960**.
- **Threshold Study (Training OOF CV):** Lowering threshold from `0.50` to `0.23` raised test malignant recall from **0.9524 → 0.9762** (FN: `2 → 1`) at a precision cost of **0.0238**.

### Task B3 — Clothing Review Star Ratings (Mixed: Numerical + Text)
- **Dataset & Leakage Rule:** 22,641 cleaned reviews (`845` empty texts dropped); `Recommended IND` strictly excluded; stratified 70/15/15 split (`15,848 / 3,396 / 3,397`).
- **Best 5-Class Model:** **Logistic Regression (`class_weight='balanced'`, `C=1.0`)** achieved highest validation Macro-F1 (**0.4986**) and test Macro-F1 (**0.4873**, Weighted-F1 **0.6449**, Accuracy **0.6353**, Ordinal MAE **0.4492**).
- **Ablation & 3-Class Framing:** Structured-only Macro-F1 **0.2000** vs. Text-only **0.4874** vs. Combined **0.4873**; 3-class re-framing (`Neg 1–2`, `Neu 3`, `Pos 4–5`) reached Accuracy **0.8116** and Macro-F1 **0.6504**.

### Task C3 — Image Captioning on Flickr8k (Unstructured Seq2Seq)
- **Dataset & Split:** 8,091 images × 5 captions (`40,455` captions), split strictly by image (`6,000` train / `1,000` val / `1,091` test); vocabulary `2,556` tokens (`min_freq=5` on training captions only).
- **Hardware & Runtime:** NVIDIA GeForce MX150 (2 GB VRAM, CUDA 12.4); Model 1 (`ResNet-50 Merge`, 16 epochs, `221.7s`) vs. Model 2 (`ResNet-34 Spatial Attention`, 18 epochs, `1104.7s`).
- **Test Corpus BLEU-1..4 (`1,091` test images):**
  - **Model 1 (`ResNet-50 Merge`, Beam `k=5`):** BLEU-1 **0.6265**, BLEU-2 **0.4464**, BLEU-3 **0.3127**, BLEU-4 **0.2193** (`318` distinct words; Greedy BLEU-4 `0.1900`, `321` distinct words).
  - **Model 2 (`ResNet-34 Spatial Attention`, Beam `k=5`):** BLEU-1 **0.6270**, BLEU-2 **0.4439**, BLEU-3 **0.3108**, BLEU-4 **0.2157** (`275` distinct words; Greedy BLEU-4 `0.1797`, `281` distinct words).
