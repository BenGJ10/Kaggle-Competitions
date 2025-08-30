# Bank Marketing Classification Project

## Overview
This project focuses on predicting whether a client will subscribe to a term deposit based on the **Bank Marketing Dataset**. It was developed as part of a Kaggle competition and demonstrates practical application of supervised machine learning for classification tasks.  

The dataset is highly imbalanced, with the majority of clients not subscribing. The challenge is to design a robust model that identifies potential subscribers without being misled by the dominant class.  

---

## Methodology

### 1. Exploratory Data Analysis (EDA)
- Distribution of categorical and numerical variables analyzed.  
- Class imbalance identified (~88% "no" vs ~12% "yes").  
- Feature correlations and multicollinearity checked.  

### 2. Data Preprocessing
- Missing values handled appropriately.  
- Categorical features encoded using OneHotEncoding and LabelEncoding.  
- Numerical features standardized using `StandardScaler`.  
- Outliers identified and treated where necessary.  

### 3. Feature Engineering
- Creation of interaction terms for campaign-related variables.  
- Binning of age groups to capture demographic patterns.  
- Transformation of skewed variables to stabilize variance.  

### 4. Model Development
- Baseline models: Logistic Regression, Decision Tree, Random Forest.  
- Advanced models: XGBoost, LightGBM.  
- Ensemble techniques: Voting Classifier and Stacking Classifier.  
- Cross-validation: Stratified K-Fold (k=5) to maintain class balance.  

### 5. Evaluation Metrics
- Accuracy, Precision, Recall, F1-score, ROC-AUC.  
- Given the imbalanced dataset, greater emphasis was placed on Recall and F1-score to reduce false negatives (i.e., missed subscribers).  

---

## Results

- **Best Performing Model**: Stacking Classifier (Logistic Regression, Random Forest, and XGBoost).  

- **Performance Metrics**:  
  - Accuracy: ~94%  
  - Precision: ~0.77  
  - Recall: ~0.68  
  - F1-score: ~0.72  
  - ROC-AUC: ~0.85  

**Key Insights**:  

- The dataset imbalance makes accuracy misleading; models must be evaluated on recall and F1.  
- Ensemble methods outperformed individual classifiers, particularly in improving recall.  
- Call duration was one of the most influential predictors.  

---

## Submission
The final model outputs predictions in the format required by Kaggle.

---

## Key Learnings

- Handling class imbalance requires appropriate metrics and strategies beyond accuracy.

- Feature engineering and preprocessing play a critical role in model performance.

- Ensemble methods such as stacking and boosting significantly improve generalization.

- Interpretability of models is essential when applying machine learning in financial domains.

## References

- UCI Machine Learning Repository: Bank Marketing Dataset

- Kaggle: Bank Marketing Competition

- Scikit-learn, XGBoost, LightGBM Documentation