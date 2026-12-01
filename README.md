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
| **Pool B (Numerical + Text)** | TBD | Pending | — | — |
| **Pool C (Seq2Seq)** | TBD | Pending | — | — |

---

## Repository Structure

```text
AI101-ML-Assignment--70175766-/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
└── A1_Breast_Cancer/
    ├── A1_notebook.ipynb
    ├── data/
    │   └── README.md
    ├── figures/
    │   ├── eda_overview.png
    │   ├── correlation_heatmap.png
    │   ├── confusion_matrices.png
    │   ├── roc_curves.png
    │   ├── results_overview.png
    │   └── feature_importances.png
    └── report/
        ├── 70175766_A1_Report.pdf
        └── source/
            └── Report.tex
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
3. Run `A1_Breast_Cancer/A1_notebook.ipynb` from top to bottom (dataset loads automatically via `sklearn.datasets.load_breast_cancer`; see [A1_Breast_Cancer/data/README.md](A1_Breast_Cancer/data/README.md) for details).

---

## Task A1 Summary Results

- **Dataset:** Breast Cancer Wisconsin (Diagnostic), 569 samples × 30 features (`357` Benign, `212` Malignant encoded as positive `1`).
- **Split & Pipelines:** Stratified 80/20 split (`455` train / `114` test, `random_state=42`); `StandardScaler` inside scikit-learn `Pipeline`; 5-fold `StratifiedKFold` `GridSearchCV` on training set only.
- **Best Model (Test Set, `t = 0.50`):** **SVM (RBF)** (`C=10.0, gamma=0.01`) achieved Accuracy **0.9825**, Precision **1.0000**, Recall **0.9524**, F1 **0.9756**, and ROC-AUC **0.9960** (CV F1 `0.9669 ± 0.0157`).
- **Threshold Study (OOF Training CV):** Lowering the SVM (RBF) threshold from `0.50` to `0.23` raised test malignant recall from **0.9524 → 0.9762** (reducing false negatives from `2` to `1`) at a precision cost of **0.0238** (`1.0000 → 0.9762`, `1` false positive).
- **Collinearity Ablation (`|r| > 0.90` on training set only):** Dropping 10 redundant features improved Logistic Regression test F1 (`0.9512 → 0.9756`), left SVM (RBF) unchanged (`0.9756`), and lowered Random Forest F1 (`0.9630 → 0.9250`).
