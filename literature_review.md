# Literature Review: Heart Disease Detection Using AI

1. **Renuga Devi et al. (2023) – "Heart disease prediction using random forest classifier"**
   This study applies a Random Forest classifier to the UCI Cleveland Heart Disease dataset and reports accuracies reaching up to 98%. While it highlights the strong predictive capability of tree-based ensemble models on tabular clinical data, such high headline accuracy raises concerns about evaluation rigor and potential data leakage if preprocessing or resampling steps are not strictly isolated inside cross-validation.

2. **Parthasarathy et al. (2023) – "Predicting heart failure using SMOTE-ENN-XGBoost"**
   The authors address class imbalance in heart failure data by combining SMOTE-ENN resampling with an XGBoost classifier, achieving 97% reported accuracy. Although the study demonstrates the value of oversampling and boosting on clinical records, the exact placement of resampling relative to the train/test split is critical to avoid leaking synthetic minority samples into the test set.

3. **Philip et al. (2025) – "Heart disease prediction using machine learning based voting ensemble"**
   This work proposes a voting ensemble combining Random Forest and Convolutional Neural Network (CNN) architectures for heart disease prediction, reporting 92.3% accuracy. It supports the broader trend that ensemble approaches consistently yield competitive performance (around 91–92%) on cardiac datasets compared to single standalone models.

4. **Jackson et al. (2025) – "Evaluating the impact of feature selection on ensemble models for multiclass heart disease prediction"**
   Focusing on multiclass heart disease prediction rather than binary classification, this study evaluates Random Forest and XGBoost alongside SHAP explainability, reporting an accuracy of 57.1%. It demonstrates that reported accuracies in the literature (57% to 98%) are heavily driven by task complexity and dataset choices, underscoring the need for transparent, standardized evaluation protocols.

5. **Zhu et al. (2018) – "Class weights random forest algorithm for processing class imbalanced medical data"**
   This paper explores cost-sensitive learning using class-weighted Random Forest as an alternative to synthetic resampling for imbalanced medical datasets. It reinforces that addressing class imbalance is essential in clinical triage, where missing a diseased patient (false negative) carries far greater risk than a false positive.
```[cite: 1]

---
