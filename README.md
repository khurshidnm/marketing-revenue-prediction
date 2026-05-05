# Supervised Learning for Marketing Revenue Prediction

**Dataset:** [Marketing and Product Performance Dataset](https://www.kaggle.com/datasets/imranalishahh/marketing-and-product-performance-dataset)  
**Task:** Regression – predicting Revenue from marketing campaign and product features  
**Platform:** Kaggle Notebooks

---

## Project Overview

This project applies supervised learning techniques to predict **Revenue** from the Marketing and Product Performance Dataset. Seven research questions (RQ1–RQ7) are investigated, each in a dedicated Jupyter notebook.

| Notebook | Research Question |
|---|---|
| `RQ1_Baseline_Performance.ipynb` | How effectively do baseline models solve the prediction problem? |
| `RQ2_Model_Comparison.ipynb` | Which model achieves the best predictive performance? |
| `RQ3_Preprocessing_Effects.ipynb` | How do preprocessing strategies affect performance? |
| `RQ4_Feature_Importance.ipynb` | Which features contribute most to predictions? |
| `RQ5_Metric_Sensitivity.ipynb` | How do model rankings change across evaluation metrics? |
| `RQ6_Robustness.ipynb` | How robust is the best model under varying conditions? |
| `RQ7_Final_Recommendation.ipynb` | Which model is most practically useful for deployment? |

---

## How to Run (Kaggle)

1. Go to [Kaggle](https://www.kaggle.com) and create a new notebook.
2. Add the dataset: **Marketing and Product Performance Dataset** as input.
3. Upload any of the `.ipynb` files and click **Run All**.
4. Each notebook:
   - Loads the dataset automatically from `/kaggle/input/marketing-and-product-performance-dataset/`
   - Saves all figures as `.pdf` files
   - Saves all tables as `.csv` files

---

## Models Used

- Linear Regression (baseline)
- Decision Tree Regressor
- k-Nearest Neighbours Regressor
- Random Forest Regressor
- XGBoost Regressor (with GradientBoosting fallback)
- Support Vector Regressor (SVR)

## Evaluation Metrics

- **MAE** – Mean Absolute Error
- **RMSE** – Root Mean Squared Error
- **R²** – Coefficient of Determination

---

## Requirements

```
numpy
pandas
matplotlib
seaborn
scikit-learn
xgboost
openpyxl
nbformat
```

Install via: `pip install -r requirements.txt`

---

## Outputs

Each notebook produces:
- One publication-ready **figure** saved as `.pdf`
- One results **table** saved as `.csv`

---

## Dataset

- **Source:** Kaggle – [Marketing and Product Performance Dataset](https://www.kaggle.com/datasets/imranalishahh/marketing-and-product-performance-dataset)
- **Format:** Excel (`.xlsx`)
- **Content:** Synthetic marketing campaign and product performance data
- **Target Variable:** Revenue
