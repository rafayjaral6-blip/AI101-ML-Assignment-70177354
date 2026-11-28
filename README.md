# AI101-ML-Assignment-70177354

| Field | Value |
|---|---|
| **Student Name** | Abdullah Jaral |
| **Roll Number** | 70177354 |
| **Course** | AI-101 Introduction to Artificial Intelligence (Fall 2026) |
| **Instructor** | Dr. Muhammad Awais, AI Architect |
| **Institution** | Department of Intelligent Systems, The University of Lahore |

---

## Graded Tasks (One Per Pool)

| Pool | Task ID & Title | Dataset | Learning Setting | Notebook | Report PDF |
|---|---|---|---|---|---|
| **A (Numerical)** | **A1** — Breast Cancer Diagnosis | Breast Cancer Wisconsin (Diagnostic) | Binary Classification | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70177354_A1_Report.pdf](A1_Breast_Cancer/report/70177354_A1_Report.pdf) |
| **B (Mixed: Num + Text)** | **B3** — Clothing Review Star Rating | Women's E-Commerce Clothing Reviews | 5-Class Ordinal Classification | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70177354_B3_Report.pdf](B3_Clothing_Reviews/report/70177354_B3_Report.pdf) |
| **C (Seq2Seq)** | **C1** — English → Urdu Translation | OPUS-100 (`en-ur`) | Neural Machine Translation | [C1_notebook.ipynb](C1_EN_UR_Translation/C1_notebook.ipynb) | [70177354_C1_Report.pdf](C1_EN_UR_Translation/report/70177354_C1_Report.pdf) |

---

## Repository Structure

```text
AI101-ML-Assignment-70177354/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
├── A1_Breast_Cancer/
│   ├── A1_notebook.ipynb
│   ├── data/README.md
│   ├── figures/
│   └── report/
│       ├── 70177354_A1_Report.pdf
│       └── source/
├── B3_Clothing_Reviews/
│   ├── B3_notebook.ipynb
│   ├── data/README.md
│   ├── figures/
│   └── report/
│       ├── 70177354_B3_Report.pdf
│       └── source/
└── C1_EN_UR_Translation/
    ├── C1_notebook.ipynb
    ├── data/README.md
    ├── figures/
    └── report/
        ├── 70177354_C1_Report.pdf
        └── source/
```

---

## How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/rafayjaral6-blip/AI101-ML-Assignment-70177354.git
   cd AI101-ML-Assignment-70177354
   ```

2. **Create a Python 3.11+ environment and install dependencies:**
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Run any notebook top-to-bottom:**
   - **A1:** Loads directly from `sklearn.datasets.load_breast_cancer()` (no external download required).
   - **B3:** Loads from Hugging Face mirror `chibifire/kaggle-womens-ecom-clothing-reviews` (or Kaggle CSV; see `B3_Clothing_Reviews/data/README.md`).
   - **C1:** Loads `Helsinki-NLP/opus-100` (`en-ur`) and `Helsinki-NLP/opus-mt-en-ur` via Hugging Face `datasets` and `transformers`.
