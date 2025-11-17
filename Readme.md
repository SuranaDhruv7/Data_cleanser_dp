# 🩺 Patient Health Risk Dataset – Data Cleaning & Preprocessing Report

## 📘 Overview
This project focuses on cleaning and preparing a **synthetic healthcare dataset** containing 1,000 patients. It is designed for practicing real-world data preprocessing including missing value handling, outlier detection, multiple imputation techniques, and ML-ready dataset creation.

# 📸 Screenshot Placeholder 1 (Dataset Preview)
![Screenshot](Image/ss.png)

---

## 📂 Dataset Files Included
| File | Description |
|------|-------------|
| `patient_health_dataset.csv` | Raw dataset with missing values & outliers |
| `final_clean_dataset.csv` | Cleaned and fully processed dataset |
| `patients.ipynb` | Notebook performing all cleaning operations |

---


# 🧩 Part A: Handling Missing Values

## 🔍 1. Missing Value Identification
- Generated a summary table showing **missing count** and **missing percentage** per column.
- Helps select suitable imputation techniques.

---

## 🛠️ 2. Imputation Techniques Applied

### 🔹 Simple Imputer (Numerical – BMI)
- Mean Imputation  
- Median Imputation  

### 🔹 Simple Imputer (Categorical – Region)
- Missing region values filled using **Mode (most frequent value)**

### 🔹 Most Frequent Imputation (Gender)
- Used mode-based replacement

### 🔹 Missing Indicator + Random Sample Imputation
- Added missing indicator columns like `age_missing_ind`  
- Filled missing values with **random sampling**

### 🔹 KNN Imputer
- Used nearest-neighbor similarity for smart imputation

### 🔹 MICE (Multiple Imputation by Chained Equations)
- Regression-based chained imputation  
- Most accurate multivariate imputation method

---

# 📉 Part B: Outlier Detection & Treatment

## 🧪 3. Outlier Detection Methods
### ⚡ Z-Score Method (Cholesterol & Glucose)
- Flags values where **|z| > 3**

### 📦 IQR Method (BMI)
- Detects values outside **Q1 − 1.5×IQR** to **Q3 + 1.5×IQR**

### 🎯 Percentile Method
- Capped extreme values outside **1st–99th percentile**

---

## 🛡️ 4. Winsorization
- Caps extreme outliers instead of removing them  
- Preserves dataset size and stability

---

## 📊 5. Before vs After Comparison  
- Recorded dataset shape changes  
- Compared mean, median, distribution ranges  
- Ensured realistic, stable values

---

# 🧼 Part C: Final Clean Dataset

## 🧹 6. Final Cleaning Strategy
Final cleaned dataset created using:
- **MICE Imputation**
- **Winsorization (1%–99%)**
- Verified no missing values remain  
- Fully machine-learning ready

---

## 📑 7. Final Summary Report

### ⭐ Best Imputation Method
- **MICE** → Best accuracy & preserves relationships  
- KNN → Strong but slower  
- Mean/Median → Good for simple fixes

### ⭐ Best Outlier Method
- **Winsorization** → Preserves dataset size  
- Percentile Capping → Robust for skewed features  
- IQR → Sometimes removes too many rows

### ⭐ Improvements After Cleaning
- Stable distributions  
- Less noise  
- Better model performance expected  
- More reliable dataset for ML

---

# 🙌 Credits
This project demonstrates:
- Missing value imputation  
- Outlier detection  
- Winsorization  
- KNN + MICE imputation  
- ML-ready dataset preparation  