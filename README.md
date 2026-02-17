# 💧 Water Quality Analysis & Potability Prediction

This project explores the factors affecting water potability and builds machine learning models to predict whether water is safe for drinking.

---

## 📌 Project Overview

Access to safe drinking water is essential for public health.  
In this project:

- Exploratory Data Analysis (EDA) was performed.
- Missing values were handled.
- Features were analyzed visually.
- Machine learning models were trained to predict potability.

---

## 📊 Dataset

- Dataset: Water Potability Dataset
- Target Variable: `Potability`
  - 0 → Not Potable
  - 1 → Potable

### Features:
- pH
- Hardness
- Solids
- Chloramines
- Sulfate
- Conductivity
- Organic Carbon
- Trihalomethanes
- Turbidity

---

## 🔍 Exploratory Data Analysis (EDA)

The following analyses were performed:

- Distribution of features by potability class
- KDE plots for comparison
- Missing value visualization
- Correlation analysis

Key Observations:
- The dataset contains missing values in `ph`, `Sulfate`, and `Trihalomethanes`.
- Some features show distribution differences between potable and non-potable water.

---

## 🛠 Data Preprocessing

- Missing values were filled using mean imputation.
- Data was split into train and test sets.
- (Optional) Normalization applied.

```python
df["ph"] = df["ph"].fillna(df["ph"].mean())
df["Sulfate"] = df["Sulfate"].fillna(df["Sulfate"].mean())
df["Trihalomethanes"] = df["Trihalomethanes"].fillna(df["Trihalomethanes"].mean())
