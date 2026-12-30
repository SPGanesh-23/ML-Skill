# Machine Learning – Weekly Skill Tasks

A collection of weekly hands-on Machine Learning tasks, each in its own folder with a notebook, dataset and a short README. The repo grows one task at a time.

---

## Task Index

| Week | Task | Technique | Dataset | Folder |
|------|------|-----------|---------|--------|
| 1 | Sales Prediction | Simple Linear Regression (MAE, R²) | Superstore (Kaggle) | [Week-1-Sales-Prediction](./Week%201)|
| 2 | Customer Churn Prediction | Logistic Regression (Accuracy, Confusion Matrix) | Telco Customer Churn (Kaggle) | [Week-2-Customer-Churn-Prediction](./Week%202) |
| 3 | Customer Segmentation | K-Means Clustering (Elbow Method, Silhouette Score) | Mall Customers (Kaggle) | [Week-3-Customer-Segmentation](./Week%203) |
| 4 | EV Car Price Prediction | Ridge Regression (Alpha Tuning, MAE, RMSE, R²) | EV Cars in India | [Week-4-EV-Car-Price-Prediction](./Week%204) |

_New weeks will be added to this table as they are completed._

---

## Repository Structure

```
.
├── README.md                      # This file
├── Week-1-Sales-Prediction/
│   ├── README.md                  # Task-specific documentation
│   ├── Week1_Sales_Prediction.ipynb
│   └── Sample - Superstore.csv
├── Week-2-Customer-Churn-Prediction/
│   ├── README.md                  # Task-specific documentation
│   ├── Customer_Churn_Prediction.ipynb
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── Week-3-Customer-Segmentation/
│   ├── README.md                  # Task-specific documentation
│   ├── Week3_Customer_Segmentation.ipynb
│   └── Mall_Customers.csv
└── Week-4-EV-Car-Price-Prediction/
    ├── README.md                  # Task-specific documentation
    ├── Week4_EV_Car.ipynb
    └── ev_car_india_dataset.csv
```

Every week follows the same layout: one folder named `Week-N-Task-Name`, containing a notebook with outputs visible, the dataset, and its own README.

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```

2. **Install the common dependencies**
   ```bash
   pip install pandas numpy scikit-learn matplotlib jupyter
   ```

3. **Open a week's folder** and follow the steps in its README.

Individual weeks may need extra libraries, which are listed in that week's README.

---

## Tech Stack

Python 3 · pandas · NumPy · scikit-learn · Matplotlib · Jupyter Notebook

---

## Adding a New Week

1. Create a folder named `Week-N-Task-Name`.
2. Add the notebook (run with outputs saved), the dataset and a README.
3. Add a row to the Task Index above.

---

## Author

**Ganesh** – First-year BCA student, Kamaraj College, Thoothukudi
