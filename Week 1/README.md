# Week 1 – Sales Prediction (Simple Linear Regression)

Predicts **Sales** from **Quantity** and **Discount** on the Superstore dataset, evaluated with **MAE** and **R²**.

[← Back to main README](../README.md)

---

## Contents

| File | Description |
|------|-------------|
| `Week1_Sales_Prediction.ipynb` | Full analysis with outputs visible |
| `Sample - Superstore.csv` | Dataset (Kaggle) |
| `README.md` | This file |

---

## Objective

Build a baseline regression model that estimates the sales value of an order line.

| Role | Column | Meaning |
|------|--------|---------|
| Feature | `Quantity` | Units in the order line |
| Feature | `Discount` | Discount applied (0.0 – 0.8) |
| Target | `Sales` | Sales amount in USD |

## Dataset

- 9,994 rows × 21 columns, no missing values
- Orders from January 2014 to December 2017 (United States, 4 regions)
- Load with `encoding="latin-1"`, because the file is not UTF-8

## Approach

1. Load and inspect the data (shape, types, summary statistics)
2. Select `X = [Quantity, Discount]` and `y = Sales`
3. Split into train and test sets (80/20, fixed `random_state`)
4. Train `LinearRegression` from scikit-learn
5. Predict on the test set
6. Evaluate with:
   - **MAE:** average prediction error in dollars (lower is better)
   - **R²:** share of variance in `Sales` explained by the model (1 = perfect, 0 = no better than the mean)

## Results

| Metric | Value |
|--------|-------|
| MAE | _add from notebook_ |
| R² | _add from notebook_ |
| Intercept | _add from notebook_ |
| Coef. (`Quantity`) | _add from notebook_ |
| Coef. (`Discount`) | _add from notebook_ |

**Interpretation:** `Sales` correlates only weakly with `Quantity` (about 0.20) and `Discount` (about -0.03), so a low R² is expected. Sales also depend on product price, category and segment, which this baseline does not use.

## Run

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
jupyter notebook Week1_Sales_Prediction.ipynb
```

## Possible Improvements

- Add encoded `Category`, `Sub-Category`, `Segment` and `Region`
- Log-transform the skewed `Sales` target
- Try Random Forest or Gradient Boosting
- Use cross-validation
