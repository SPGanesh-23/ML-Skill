# Week 1 – Sales Prediction (Separate Linear Regressions)

Predicts **Sales** using two separate simple linear regression models on the Superstore dataset: one using **Quantity** and one using **Discount**. Both models are evaluated with **MAE** and **R²**.

[← Back to main README](../README.md)

---

## Contents

| File | Description |
|------|-------------|
| `Week1_Sales_Prediction.ipynb` | Full analysis and code for both regression models |
| `Sample - Superstore.csv` | Dataset (Kaggle) |
| `images/` | Screenshots of the notebook visualizations |
| `README.md` | This file |

---

## Objective

Build a baseline regression model that estimates the sales value of an order line.

| Model | Input feature | Target |
|-------|---------------|--------|
| Quantity-only regression | `Quantity` (units in the order line) | `Sales` (USD) |
| Discount-only regression | `Discount` (0.0 – 0.8) | `Sales` (USD) |

## Dataset

- 9,994 rows × 21 columns, no missing values
- Orders from January 2014 to December 2017 (United States, 4 regions)
- Load with `encoding="latin-1"`, because the file is not UTF-8

## Approach

1. Load and inspect the data (shape, types, summary statistics)
2. Select `Quantity` and `Discount` as separate one-column feature sets, with `Sales` as the target
3. Create a shared 80/20 train/test split (fixed `random_state`) so both models use the same rows
4. Train one `LinearRegression` model per feature
5. Generate separate predictions on the shared test set
6. Evaluate each model with:
   - **MAE:** average prediction error in dollars (lower is better)
   - **R²:** variance explained by the model (1 = perfect, 0 = matches predicting the mean, below 0 = worse than predicting the mean)

## Results

| Metric | Quantity-only model | Discount-only model |
|--------|----------------------|----------------------|
| MAE | $274.37 | $286.23 |
| R² | 0.0387 | -0.0034 |
| Intercept | 26.93 | 245.51 |
| Coefficient | 52.6983 | -126.7518 |

**Interpretation:** The quantity-only model explains about 3.9% of the variation in `Sales`; the discount-only model performs slightly worse than predicting the mean. `Sales` also depends on product price, category and segment, which these single-feature baselines do not use.

## Visualizations

<!-- Save each plot from the notebook into the images/ folder using the file names below, and it will appear here. -->

**1. Distribution of Sales**

<img width="1166" height="925" alt="image" src="https://github.com/user-attachments/assets/8ae8d78d-95f2-4c91-93d5-e0a000c6a464" />

**2. Sales vs Quantity (with regression line)**

<img width="1183" height="925" alt="image" src="https://github.com/user-attachments/assets/94fb589e-430a-438a-a06b-46d21c76497b" />

**3. Sales vs Discount (with regression line)**

<img width="1183" height="925" alt="image" src="https://github.com/user-attachments/assets/e0d78a05-f496-4e73-876f-63a46287cb14" />

**4. R² score comparison**

<img width="1155" height="881" alt="image" src="https://github.com/user-attachments/assets/d000983e-48f4-4f2d-a110-a0c75965db3f" />

---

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
