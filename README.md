# Employee Performance Prediction Using Machine Learning

## 1. Project Overview

This project focuses on predicting employee performance categories using Machine Learning classification algorithms. The model analyzes employee-related information and classifies employees into three performance categories:

- High Performer
- Average Performer
- Low Performer

The objective is to build a classification model that can predict employee performance based on available employee attributes.

## 2. Problem Statement

Organizations need to understand employee performance to support workforce planning and performance analysis. This project uses historical employee data to develop a Machine Learning model that predicts employee performance categories.

## 3. Dataset Description

The project uses two datasets:

| Dataset | Records | Columns |
|---|---:|---:|
| Training Dataset | 2,000 | 22 |
| Testing Dataset | 500 | 21 |

**Target Variable:** `Performance_Category`

**Features include:**
- Age and Experience Years
- Monthly Salary
- Projects Completed
- Training Hours
- Certifications
- Work-Life Balance
- Job Satisfaction
- Manager Rating
- Overtime Hours
- Department and Education Level
- City and Gender

## 4. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## 5. Project Workflow

1. Loading training and testing datasets.
2. Separating features, target variable and Employee IDs.
3. Identifying numerical and categorical variables.
4. Checking missing values.
5. Splitting training data into training and validation sets.
6. Handling missing values using SimpleImputer.
7. Applying One-Hot Encoding to categorical features.
8. Training and evaluating classification models.
9. Visualizing the confusion matrix.
10. Performing feature importance analysis.
11. Generating predictions for the test dataset.
12. Exporting predictions into a CSV file.

## 6. Machine Learning Algorithms

The following classification algorithms were implemented:

- Decision Tree Classifier
- Random Forest Classifier
- Balanced Random Forest Classifier
- Balanced Decision Tree Classifier

## 7. Model Evaluation

The initial model comparison was performed using an 80:20 training-validation split.

| Algorithm | Validation Accuracy |
|---|---:|
| Decision Tree | 82.50% |
| Random Forest | 87.00% |

Additional evaluation metrics include:
- Precision
- Recall
- F1-score
- Confusion Matrix

## 8. Feature Importance

The Decision Tree feature importance analysis identified the following important features:

1. Projects Completed
2. Experience Years
3. Manager Rating
4. Monthly Salary
5. Commute Time

## 9. Final Predictions

The balanced Random Forest model was trained using the complete labeled training dataset and used to generate predictions for 500 test records.

The final prediction CSV contains:

- Employee_ID
- Performance_Category

All 500 test records received predictions, with no missing values or duplicate employee IDs.

## 10. Repository Structure

```text
employee-performance-prediction/
│
├── Employee_Performance_Prediction.ipynb
├── perf_train.csv
├── perf_test.csv
├── employee_performance_predictions.csv
└── README.md
```

## 11. Conclusion

This project demonstrates how Machine Learning classification algorithms can be used to predict employee performance categories. It includes data preprocessing, missing-value handling, categorical encoding, model comparison, feature importance analysis and final prediction generation.

---

**Author:** Gnaneswar  
**Domain:** Data Science & Machine Learning  
**Language:** Python
