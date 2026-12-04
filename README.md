# Retail Loan Decisioning for an NBFC | Capstone Project

Author: Sadiya Yalgar

This repository holds the notebook, data, decision memo and summary slides for a retail loan decisioning capstone. The data is **synthetic**, and the margin and loss figures are illustrative values from the case brief, so the results show a method and are not facts about any real lender.

## What the project answers

1. **Track A, offer sizing:** what loan amount (`loan_amount_inr`) should we quote an applicant? (regression)
2. **Track B, default risk:** will a loan go 90 or more days overdue within 12 months (`default_flag`)? (classification)
3. **Decision:** which approval policy earns the most rupees, given an 8% margin on a repaid loan and a 35% loss on a defaulted loan?

## Repository structure

```text
├── NBFC_Loan_Capstone.ipynb                  # End-to-end notebook (Stages 1 to 7)
├── data/
│   ├── raw/
│   │   └── nbfc_loan_capstone_dataset.csv    # Raw data (10,000 rows, 26 columns), never modified
│   └── clean/
│       └── nbfc_loan_clean.csv               # Clean data (9,960 rows, 29 columns), created by the notebook
├── Decision_Memo_CRO.pdf                     # One-page decision memo to the CRO
├── NBFC_Capstone_Summary_Slides.pdf          # Five summary slides
├── requirements.txt                          # Python packages
└── README.md                                 # This file
```

## What I did, stage by stage

1. **Data audit and cleaning:** removed 40 duplicate rows, fixed 15 incomes typed 10 times too high (confirmed by FOIR), replaced 10 impossible ages, standardised city, gender and employment labels, and handled missing values with flag columns where the reason was known (first-time borrowers have no credit score). A cleaning log explains every fix.
2. **Exploratory analysis:** five business questions, each with a chart and a finding, plus the class balance (88% repaid, 12% default).
3. **Track A:** Linear Regression against a Decision Tree. A leakage check fits the models once with EMI, interest rate and FOIR to show why those columns are excluded.
4. **Track B:** Logistic Regression against a Decision Tree, with and without `class_weight="balanced"`, compared with a "no default for everybody" baseline.
5. **Overfitting:** depth and minimum leaf size are chosen by 5-fold cross-validation on the training set only, and the test set is used once for a final check.
6. **Interpretation and fairness:** coefficients and odds ratios, the top levels of the tree, three rules for a credit manager, and a model rebuilt without `gender`.
7. **Business recommendation in rupees:** a cost-based cut-off, three policies, a sensitivity table, the effect of balanced weights, and an optional three-band policy.

## Key results (test set of 1,992 loans)

**Track A (loan amount):** a Decision Tree with `min_samples_leaf = 10`, chosen by cross-validation, reaches R² 0.912 against 0.740 for Linear Regression. Its average miss is INR 80,785 per quote (13.7% of the average loan), against INR 162,506 for Linear Regression. Adding EMI, rate and FOIR would lift R² to 0.998, but those columns are worked out from the loan amount (the EMI formula returns the amount to within INR 23), so a real quote could not use them.

**Track B (default risk):** the Logistic Regression with plain probabilities ranks risk best (ROC-AUC 0.798, against 0.772 for the best cross-validated tree). Its average predicted risk (12.6%) matches the real default rate (12.0%). A depth-4 tree is kept to give plain reasons to a rejected applicant. Removing `gender` leaves the ROC-AUC unchanged, but women still get a higher average predicted risk (13.4% against 12.2%) through other inputs.

**Approval policy:** reject a loan when its predicted default probability is at least the cost-based cut-off.

```text
Cut-off = margin / (margin + loss) = 0.08 / (0.08 + 0.35) = 0.186
```

| Policy | Net profit | Gain vs approving everyone |
|---|---|---|
| Approve everyone | INR 4.71 crore | none |
| Reject at 0.5 | INR 4.91 crore | +INR 0.20 crore |
| **Reject at 0.186** | **INR 5.72 crore** | **+INR 1.01 crore (+21%)** |

The 0.186 policy rejects 435 of 1,992 loans (21.8%) and catches 143 of the 239 defaulters (59.8%). It is the best policy in three of four sensitivity scenarios, and trails the 0.5 cut-off by only INR 0.02 crore in the fourth (12% margin, 25% loss).

## Risks and limits

- Synthetic data, illustrative margin and loss values, and one test set of 1,992 loans.
- Missing-value fill values (medians) were calculated before the train/test split. Only a small share of rows is affected.
- Never feed `class_weight="balanced"` probabilities into the cost cut-off. They are inflated (average 0.411 against a real 0.120) and earn only INR 2.60 crore.
- Results for a tree with no depth limit can differ in the third decimal between computers and library versions.

## How to run

1. Install Python. The notebook was run on Python 3.14.
2. Keep the folder layout above, with the raw CSV in `data/raw/`.
3. Install the packages:

```bash
pip install -r requirements.txt
```

4. Start Jupyter and run the notebook from top to bottom (Kernel, then Restart & Run All). It takes a few minutes because of the cross-validation cells, and it creates `data/clean/nbfc_loan_clean.csv`.

```bash
jupyter notebook NBFC_Loan_Capstone.ipynb
```

A fixed `random_state = 42` is used throughout, so the results can be reproduced.
