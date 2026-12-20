# Customer Churn Prediction (Logistic Regression)

Predicts whether a telecom customer will **churn** (leave the company) using a **Logistic Regression** classifier on the Telco Customer Churn dataset. The model is evaluated with **accuracy**, a **confusion matrix** and a **classification report**.

[← Back to main README](../README.md)

---

## Contents

| File | Description |
|------|-------------|
| `Customer_Churn_Prediction.ipynb` | Full analysis and code for the churn model |
| `WA_Fn-UseC_-Telco-Customer-Churn.csv` | Dataset (Kaggle / IBM sample data) |
| `images/` | Screenshots of the notebook visualizations |
| `README.md` | This file |

---

## Objective

Build a baseline classification model that predicts whether a customer will leave, so that customers at risk can be identified early.

| Item | Description |
|------|-------------|
| Input features | Tenure, monthly charges, total charges, senior citizen flag, plus 15 categorical columns (contract, internet service, payment method, services used, and others) |
| Target | `Churn` (Yes = 1, No = 0) |
| Model | Logistic Regression |

## Dataset

- 7,043 rows × 21 columns
- 1,869 customers churned (about 26.5%) and 5,174 stayed, so the classes are imbalanced
- `TotalCharges` is stored as text, and 11 rows are blank (new customers with tenure 0)
- `customerID` is excluded because it only identifies a customer and has no predictive value

## Approach

1. Load and inspect the data (shape, types, missing values)
2. Clean `TotalCharges` by converting it to numbers and filling the 11 blanks with the median
3. Select 4 numeric and 15 categorical features, with `Churn` as the target (Yes → 1, No → 0)
4. Preprocess the categorical data with one-hot encoding (`drop_first=True`), which expands 19 features into 30 columns
5. Create an 80/20 train/test split with `stratify=y` and a fixed `random_state`, so both sets keep the same churn ratio
6. Scale the numeric features with `StandardScaler`, fitted on the training data only
7. Train a `LogisticRegression` model
8. Predict churn on the test set and evaluate with:
   - **Accuracy:** share of customers classified correctly
   - **Precision:** when the model predicts churn, how often it is right
   - **Recall:** how many of the customers who actually churned the model catches

## Results

| Metric | Value |
|--------|-------|
| Accuracy | 80.55% |
| Baseline accuracy (always predict "No churn") | 73.46% |
| Churn precision | 0.66 |
| Churn recall | 0.56 |
| Churn F1-score | 0.60 |
| Intercept | -1.5814 |

**Confusion matrix (1,409 test customers):**

| | Predicted No churn | Predicted Churn |
|---|---|---|
| **Actually stayed** | 926 | 109 |
| **Actually churned** | 165 | 209 |

**Strongest features:**

| Effect | Feature | Coefficient |
|--------|---------|-------------|
| Lowers churn | Two-year contract | -1.33 |
| Lowers churn | Tenure | -1.24 |
| Lowers churn | One-year contract | -0.69 |
| Raises churn | Fiber optic internet | +1.20 |
| Raises churn | Total charges | +0.51 |

**Interpretation:** The model beats the "always predict No churn" baseline by about 7 percentage points. It is better at spotting loyal customers than churners, because it catches only 56% of the customers who actually leave. Customers on longer contracts and with longer tenure are less likely to churn, while fiber optic customers are more likely to churn.

## Visualizations

<!-- Save each plot from the notebook into the images/ folder using the file names below, and it will appear here. -->

**1. Churn vs no churn customers**

<img width="580" height="455" alt="image" src="https://github.com/user-attachments/assets/9000cd9e-d6ad-4f52-a922-4bab3fc2cf73" />

**2. Tenure distribution (churned vs retained)**

<img width="571" height="455" alt="image" src="https://github.com/user-attachments/assets/274cc457-ed53-4c05-98ec-dce4082b21f0" />

**3. Monthly charges by churn status**

<img width="587" height="445" alt="image" src="https://github.com/user-attachments/assets/5b8168f3-f274-4a4a-ac8a-b9522a035ce4" />

**4. Churn by contract type**

<img width="580" height="455" alt="image" src="https://github.com/user-attachments/assets/659404a0-10fd-4296-ae0d-10242e126c63" />

**5. Actual vs predicted churn (test set)**

---

## Run

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
jupyter notebook Customer_Churn_Prediction.ipynb
```

Keep `WA_Fn-UseC_-Telco-Customer-Churn.csv` in the same folder as the notebook.

## Possible Improvements

- Use `class_weight="balanced"` to improve recall on the churn class
- Try Random Forest or Gradient Boosting
- Tune the decision threshold instead of using the default 0.5
- Use cross-validation
