# Credit Scoring Model

## Project Overview
This project uses Machine Learning classification algorithms to predict the likelihood of a customer experiencing serious financial difficulty within two years.

## Dataset
- File: `cs-training.csv`
- Records: 150,000
- Features: 11 input features
- Target variable: `SeriousDlqin2yrs`

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

## Machine Learning Algorithms
1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## Model Performance

| Metric | Logistic Regression | Decision Tree | Random Forest |
|---|---:|---:|---:|
| Accuracy | 77.63% | 78.65% | 84.76% |
| Precision | 18.17% | 20.20% | 25.44% |
| Recall | 66.98% | 74.36% | 66.33% |
| F1 Score | 28.58% | 31.76% | 36.78% |
| ROC-AUC | 0.8021 | 0.8190 | 0.8593 |

## Project Files
- `CodeAlpha_Credit_Scoring_Model.ipynb` – Complete notebook and implementation.
- `cs-training.csv` – Dataset.
- `credit_scoring_random_forest.pkl` – Saved Random Forest model.
- `README.md` – Project documentation.

## Conclusion
Among the three models, Random Forest achieved the highest accuracy and ROC-AUC score in this experiment.

This project helped me understand data preprocessing, exploratory data analysis, classification algorithms, and model evaluation.

**Project completed as part of the CodeAlpha Machine Learning Internship.**
