# Methodology: A Leakage-Free Random Forest + SMOTE Pipeline for Heart Disease Detection

## 1. Refined Research Question
How can a leakage-free machine learning pipeline—combining a stratified train/test split, training-only SMOTE resampling, and 5-fold cross-validation—improve diseased-class **recall** and **F1-score** on the UCI Cleveland Heart Disease dataset without introducing data leakage or collapsing precision?

## 2. Dataset Description
* **Source:** UCI Heart Disease (Cleveland) benchmark dataset (available via UCI/Kaggle).
* **Size:** 303 patient records and 13 clinical input attributes (303 × 13).
* **Features:** Routine clinical measurements including age, sex, chest pain type, resting blood pressure, cholesterol, fasting blood sugar, resting ECG, maximum heart rate, exercise-induced angina, ST depression, slope, number of major vessels, and thalassemia.
* **Target Variable:** Binarized diagnosis label — `0` = absence of heart disease, `1` = presence of heart disease (originally grades ≥1).
* **Class Balance & Limitations:** Approximately 45.5% absence / 54.5% presence. Limitations include the small sample size (303 records), a few missing values (notably in vessel count and thalassemia), and single-cohort data which limits external generalization.

## 3. Data Cleaning Plan
* Load and validate the 303 × 13 dataset and binarize the target variable (`0` vs. `≥1`).
* Handle missing values using **median imputation** for numerical attributes, fitted **exclusively on the training fold** inside the pipeline to prevent data leakage.

## 4. Feature Engineering Plan
* **One-hot encoding** for categorical clinical attributes (e.g., chest pain type, resting ECG, slope, thalassemia).
* **Standardization** (`StandardScaler`) for numerical features so that distance-based calculations inside SMOTE behave appropriately.
* All preprocessing transformations are bundled inside an `imblearn.pipeline.Pipeline` so they are refit inside every cross-validation fold.

## 5. Models & Why
At least two models are trained and compared:
1. **Baseline Random Forest (200 trees, no resampling):** Tree-based ensembles dominate tabular clinical data, train in seconds on a standard CPU, and provide interpretable feature importances. Training without SMOTE establishes a clean baseline to quantify the impact of class imbalance.
2. **SMOTE + Random Forest (200 trees, train-only resampling):** Applies Synthetic Minority Oversampling Technique (SMOTE) strictly to the training partition inside each fold to rebalance the dataset and boost sensitivity to diseased cases.

## 6. Evaluation Metrics & Why
* **Primary Metrics:** **Recall** and **F1-Score** for the diseased class. In clinical screening/triage, a **false negative** (missing a sick patient) is the costliest error, so accuracy alone is misleading.
* **Secondary Metrics:** **Accuracy**, **Precision**, and **ROC-AUC** to ensure that improved recall does not come at the expense of a collapse in precision.
* **Validation Protocol:** Stratified 80/20 train/test split performed **before** any resampling, paired with **5-fold stratified cross-validation** reporting `mean ± std`.
