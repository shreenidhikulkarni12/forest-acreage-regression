# Predicting U.S. National Forest Acreage from Boundary Geometry

**CPSC 6300 Final Project · Clemson University**
**Author:** Shrinidhi Kulkarni

## Overview
This project predicts the acreage (`GIS_ACRES`) of 154 U.S. Forest Service proclaimed national forests using only boundary geometry: polygon area (`SHAPEAREA`) and boundary perimeter (`SHAPELEN`). It compares a baseline **Linear Regression** model with a **Random Forest Regressor**.

## Approach
1. **Data:** U.S. Forest Service *Proclaimed National Forests* dataset (154 forests, no missing values or duplicate rows).
2. **Target transform:** `GIS_ACRES` is heavily right-skewed, so the models predict `log(GIS_ACRES)`.
3. **Split:** 80% train / 20% test, `random_state=42`.
4. **Models:**
   - Baseline: `LinearRegression`
   - Alternative: `RandomForestRegressor(n_estimators=300, random_state=42)`
5. **Evaluation:** RMSE and R² on the log-transformed target, with predicted-vs-actual plots, residual plots, and feature importances.

## Results (test set, n = 31)

| Model             | RMSE (log) | R²    |
|-------------------|-----------:|------:|
| Linear Regression | 0.480      | 0.512 |
| Random Forest     | 0.127      | 0.966 |

Random Forest reduced RMSE by about 73% and captured nonlinear relationships between boundary geometry and acreage that the linear model missed.

**Limitation:** `SHAPEAREA` and `GIS_ACRES` both measure the forest's area, in different units, so the strong fit partly reflects that close relationship. Future work could use k-fold cross-validation, hyperparameter tuning, and features that aren't direct measures of area.

## Repository contents
| File | Description |
|------|-------------|
| `forest_acreage_regression.ipynb` | Full analysis notebook |
| `report.pdf` | Final project report |
| `requirements.txt` | Python dependencies |

## How to run
1. Download the **"FS National Forests Dataset (US Forest Service Proclaimed Forests)"** CSV from the U.S. Forest Service geospatial data portal and place it in the repo folder as:
   `FS_National_Forests_Dataset_(US_Forest_Service_Proclaimed_Forests).csv`
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open and run the notebook:
   ```bash
   jupyter notebook forest_acreage_regression.ipynb
   ```
The notebook saves trained models to `outputs/` and plots to `outputs/plots/`.
