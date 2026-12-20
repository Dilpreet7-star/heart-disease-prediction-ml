# Heart Disease Prediction – Machine Learning Pipeline

An end-to-end classification project that predicts whether a patient has
heart disease from 11 clinical features.

## Dataset
1,190 patient records with 11 features (age, sex, chest pain type,
resting blood pressure, cholesterol, fasting blood sugar, resting ECG,
max heart rate, exercise angina, oldpeak, ST slope). Target: 0 = no heart
disease, 1 = heart disease. Source: [https://www.kaggle.com/].
After removing 218 duplicates, 972 records remained.

## Approach
1. Cleaning: median imputation for missing values, duplicate removal,
   IQR-based outlier capping
2. EDA: target distribution, age distribution, correlation heatmap,
   cholesterol and chest pain vs. target, age vs. max heart rate
3. Models: Logistic Regression, Decision Tree, Random Forest, KNN
4. Tuning: GridSearchCV with 5-fold cross-validation (80/20 stratified split)
5. Evaluation: accuracy, precision, recall, F1, ROC-AUC, confusion matrices

## Results
| Model               | Accuracy | ROC-AUC |
|---------------------|----------|---------|
| Random Forest       | 90.77%   | 93.91%  |
| Logistic Regression | 83.08%   | 89.11%  |
| Decision Tree       | 79.49%   | 79.42%  |
| KNN                 | 74.87%   | 80.39%  |

Most important features (Random Forest): ST slope, chest pain type,
cholesterol, oldpeak, max heart rate.

## Tools
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn

## Note
This is a learning project, not a medical tool.
