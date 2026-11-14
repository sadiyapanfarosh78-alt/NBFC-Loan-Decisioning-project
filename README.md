# Retail Loan Decisioning for an NBFC | Capstone Project

This repository contains the complete codebase, data pipeline, machine learning models, and executive decision assets for the **Retail Loan Decisioning** capstone project at a mid-sized Non-Banking Financial Company (NBFC).

## Project Overview
The project addresses two critical retail lending challenges:
1. **Track A (Offer Sizing):** Consistently quoting appropriate loan amounts (`loan_amount_inr`) to applicants within minutes using regression models.
2. **Track B (Default Risk):** Predicting whether a retail loan will become 90+ days past due (`default_flag`) within 12 months using classification models.
3. **Decision & Policy:** Establishing a profit-maximizing, cost-based approval threshold derived from business margins and default losses.

---

## Repository Structure
```text
├── NBFC_Loan_Capstone.ipynb          # End-to-end Jupyter Notebook (Stages 1 to 7)
├── nbfc_loan_capstone_dataset.csv     # Raw dataset (10,000 rows, 26 columns)
├── nbfc_loan_clean.csv                # Cleaned dataset with imputed values & corrected outliers
├── requirements.txt                   # Python package dependencies
└── README.md                          # Project documentation and execution guide
```

---

## Key Findings & Summary of Results

### 1. Track A: Loan Amount Sizing (Regression)
* **Model Selected:** Tuned Decision Tree Regressor (`min_samples_leaf=10` / Max Depth 10).
* **Performance:** Test $R^2$ of **0.912** (vs. 0.740 for Linear Regression) with a Mean Absolute Error (MAE) of **INR 80,785** (13.7% of average loan).
* **Key Insight:** Captures non-linear interactions between monthly income, employment type, and loan tenure that a linear straight-line model misses.

### 2. Track B: Default Risk Prediction (Classification)
* **Model Selected:** Logistic Regression with plain (unbalanced) probabilities.
* **Performance:** Test ROC-AUC of **0.798** (vs. 0.760 for the best shallow tree). Well-calibrated average predicted risk (12.6%) matching the actual default rate (12.0%).
* **Key Insight:** Unbalanced probabilities preserve risk calibration necessary for financial cost-benefit analysis. A shallow Depth-4 tree (16 leaf nodes) is retained separately for generating plain-language adverse action reasons.

### 3. Business Recommendation & Profitability (Stage 7)
* **Cost-Based Threshold Formula:** 
  $$	ext{Cut-off} = rac{	ext{Margin}}{	ext{Margin} + 	ext{Loss}} = rac{0.08}{0.08 + 0.35} = 0.186 \quad (18.6\%)$$
* **Financial Impact (1,992 Test Loans, 8% margin / 35% loss):**
  * **Approve Everyone (Baseline):** INR 4.71 crore net profit.
  * **Reject at Standard 0.5 Cut-off:** INR 4.91 crore (+INR 0.20 crore lift).
  * **Reject at Cost-Based 0.186 Cut-off:** **INR 5.72 crore** (**+INR 1.01 crore / +21% profit gain** over baseline, rejecting 21.8% of loans and catching 77.0% of defaulters).

---

## How to Run the Project

### Prerequisites
Ensure you have **Python 3.9+** and **Jupyter** installed on your system.

### 1. Clone or Download Repository
Place all repository files (`NBFC_Loan_Capstone.ipynb`, `nbfc_loan_capstone_dataset.csv`, `requirements.txt`) into a working directory.

### 2. Install Dependencies
Open your terminal or command prompt and install the required Python packages:
```bash
pip install -r requirements.txt
```

### 3. Run the Jupyter Notebook
Launch Jupyter Notebook and execute the pipeline sequentially from top to bottom:
```bash
jupyter notebook NBFC_Loan_Capstone.ipynb
```
*Note:* The notebook runs cleanly from Stage 1 (Data Audit & Cleaning) through Exploratory Data Analysis, Track A regression, Track B classification, Complexity & Overfitting control, Fairness audits, to Stage 7 Business Recommendations.
