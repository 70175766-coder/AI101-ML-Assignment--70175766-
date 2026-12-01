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

## Graded Tasks Attempted

| Pool | Task ID & Title | Status | Notebook | 2-Page Report PDF |
|---|---|---|---|---|
| **Pool A (Numerical)** | **A1 — Breast Cancer Diagnosis** | Completed | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70175766_A1_Report.pdf](A1_Breast_Cancer/report/70175766_A1_Report.pdf) |
| **Pool B (Numerical + Text)** | **B3 — Clothing Review Star Ratings** | Completed | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70175766_B3_Report.pdf](B3_Clothing_Reviews/report/70175766_B3_Report.pdf) |
| **Pool C (Seq2Seq)** | TBD | Pending | — | — |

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
└── B3_Clothing_Reviews/
    ├── B3_notebook.ipynb
    ├── data/README.md
    ├── figures/*.png
    └── report/
        ├── 70175766_B3_Report.pdf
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
3. Run each task notebook from top to bottom (`A1_Breast_Cancer/A1_notebook.ipynb`, `B3_Clothing_Reviews/B3_notebook.ipynb`). Dataset acquisition notes are in each task's `data/README.md`.

---

## Key Results Summary

### Task A1 — Breast Cancer Diagnosis (Numerical)
- **Best Model (Test Set, `t = 0.50`):** **SVM (RBF)** (`C=10.0, gamma=0.01`) achieved Accuracy **0.9825**, Precision **1.0000**, Recall **0.9524**, F1 **0.9756**, and ROC-AUC **0.9960**.
- **Threshold Study (Training OOF CV):** Lowering threshold from `0.50` to `0.23` raised test malignant recall from **0.9524 → 0.9762** (FN: `2 → 1`) at a precision cost of **0.0238**.

### Task B3 — Clothing Review Star Ratings (Mixed: Numerical + Text)
- **Dataset & Leakage Rule:** 22,641 cleaned reviews (`845` empty texts dropped); `Recommended IND` strictly excluded to avoid target leakage; stratified 70/15/15 split (`15,848 / 3,396 / 3,397`).
- **Best 5-Class Model:** **Logistic Regression (`class_weight='balanced'`, `C=1.0`)** achieved highest validation Macro-F1 (**0.4986**) and test Macro-F1 (**0.4873**, Weighted-F1 **0.6449**, Accuracy **0.6353**, Ordinal MAE **0.4492**).
- **Ablation (Test Set):** Structured-only Macro-F1 **0.2000** vs. Text-only **0.4874** vs. Combined **0.4873**.
- **3-Class Re-Framing (`Negative 1–2`, `Neutral 3`, `Positive 4–5`):** Accuracy **0.8116**, Macro-F1 **0.6504**, Weighted-F1 **0.8267**.
