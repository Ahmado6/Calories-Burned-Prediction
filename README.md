# Calories Burned Prediction

**Student:** Ahmad Abu Mayyaleh  
**University:** University of Petra  
**Major:** Business Intelligence and Data Analytics

## Project Overview

This Machine Learning project analyzes exercise data using two supervised learning models:

- **Multiple Linear Regression:** Predicting calories burned during exercise.
- **Logistic Regression:** Classifying workouts based on whether calories burned exceed 500.

## Dataset

The dataset contains 973 workout records.

Input features:
- Age
- Weight
- Exercise Duration
- Heart Rate

## Model Performance

### Regression

| Metric | Result |
|---|---:|
| RMSE | 51.09 calories |
| R² | 0.9636 |

### Classification

| Metric | Result |
|---|---:|
| Accuracy | 97.95% |
| Precision | 97.81% |
| Recall | 100% |
| F1 Score | 98.90% |
| ROC-AUC | 0.9993 |

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code

## How to Run

Download the project files, open the notebook in VS Code, and run all cells.

## Conclusion

Both models demonstrated strong performance on the test dataset. Class imbalance was considered when evaluating the classification model.
