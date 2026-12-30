# Week 4 – EV Car Price Prediction (Ridge Regression)

Predicts the **price** of electric cars sold in India using **Ridge Regression**. The model is trained on car specifications (brand, model, range, power and battery capacity), and the regularization strength (**alpha**) is tuned and evaluated with **MAE**, **RMSE** and **R²**.

[← Back to main README](../README.md)

---

## Contents

| File | Description |
|------|-------------|
| `Week4_EV_Car.ipynb` | Full analysis and code for the Ridge Regression model |
| `ev_car_india_dataset.csv` | Dataset of EV cars in India |
| `images/` | Screenshots of the notebook visualizations |
| `README.md` | This file |

---

## Objective

Build a regression model that estimates the price of an electric car from its specifications, and study how the Ridge regularization strength (alpha) changes the model's accuracy.

| Item | Description |
|------|-------------|
| Input features | `Brand`, `Model`, `Range`, `Power`, `Battery` |
| Target | `Price` (₹ lakh) |
| Model | Ridge Regression (linear regression with an L2 penalty on large coefficients) |

## Dataset

- 26 rows × 6 columns (`Brand`, `Model`, `Price`, `Range`, `Power`, `Battery`)
- No missing values and no duplicate records
- Price ranges from 3.25 to 75.00 (mean 28.77)
- Range ranges from 175 to 663 km (mean 443.42)
- Battery capacity ranges from 12.6 to 90 kWh (mean 52.68)
- The dataset is very small, so the results are sensitive to which cars fall in the test set

## Approach

1. Load the dataset and inspect it (shape, info, descriptive statistics)
2. Check for missing values and duplicate records
3. Encode the categorical columns `Brand` and `Model` with one-hot encoding (`drop_first=True`), which gives 39 input features
4. Separate the input features (`X`) from the target (`Price`)
5. Create an 80/20 train/test split with a fixed `random_state` (20 training and 6 test cars)
6. Scale the features with `StandardScaler`, fitted on the training data only
7. Train a `Ridge` model with `alpha = 1.0`
8. Predict the prices and evaluate the training performance
9. Tune alpha over `[0.01, 0.1, 1, 10, 100]` and compare the test results
10. Plot alpha against each metric and plot actual vs predicted prices
11. Select the alpha with the lowest error

Metrics used:
- **MAE:** average prediction error in ₹ lakh (lower is better)
- **RMSE:** like MAE, but it penalizes large errors more (lower is better)
- **R²:** variance explained by the model (1 = perfect, 0 = matches predicting the mean)

## Results

| Metric | Training (alpha = 1) | Test (best alpha = 1) |
|--------|----------------------|------------------------|
| MAE | 0.374 | 11.19 |
| RMSE | 0.490 | _fill in after re-running the fixed cell_ |
| R² | 0.9994 | 0.574 |

**Interpretation:** The model fits the training cars almost perfectly (R² of 0.999) but explains only about 57% of the price variation on unseen cars, which is a sign of **overfitting**. The dataset has only 26 cars, and the `Model` column creates a separate 0/1 column for almost every car, so the model can memorize the training prices instead of learning from range, power and battery. Ridge Regression helps by shrinking the coefficients, but it cannot fully fix such a small dataset.

## Visualizations

<!-- Save each plot from the notebook into the images/ folder using the file names below, and it will appear here. -->

**1. Alpha vs R² score**

<img width="710" height="567" alt="image" src="https://github.com/user-attachments/assets/1cacc313-47b0-461e-9dd8-1dfc44cd5065" />

**2. Alpha vs RMSE**

<img width="703" height="567" alt="image" src="https://github.com/user-attachments/assets/68d2b0e1-8eb6-468c-8926-71454d454664" />

**3. Alpha vs MAE**

<img width="698" height="567" alt="image" src="https://github.com/user-attachments/assets/b22d26b5-cbd8-4cd0-9346-6de5d9ae3079" />

**4. Actual vs predicted price**

<img width="697" height="562" alt="image" src="https://github.com/user-attachments/assets/e81855ef-1b9b-4ad0-8529-11cca4c5027b" />

---

## Run

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
jupyter notebook Week4_EV_Car.ipynb
```

Keep `ev_car_india_dataset.csv` in the same folder as the notebook.

## Possible Improvements

- Drop the `Model` column, so that the model learns from range, power, battery and brand instead of memorizing individual cars
- Choose alpha with cross-validation (`RidgeCV`) instead of the test set
- Collect more cars, because 26 rows is very small
- Compare with Lasso Regression or a Random Forest
