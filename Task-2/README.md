# Task 2: Feature Scaling & Model Comparison

## Project Overview
This project extends the California Housing Price Prediction task by comparing three regression algorithms using the same training and testing dataset.

## Dataset
- Dataset: California Housing Dataset
- Total Records: 20,640
- Target Variable: `median_house_value`
- Input Features: 13 after preprocessing
- Missing values handled using median imputation.

## Workflow
1. Data preprocessing and feature preparation.
2. Train-test split (80:20).
3. Feature scaling using StandardScaler.
4. Training three regression models:
   - Linear Regression
   - Ridge Regression
   - Decision Tree Regressor
5. Evaluation using RMSE and R².
6. Actual vs Predicted visualization.

## Model Performance

| Model | RMSE | R² |
|---|---:|---:|
| Linear Regression | 70,060.52 | 0.6254 |
| Ridge Regression | 70,057.43 | 0.6255 |
| Decision Tree | 61,227.53 | 0.7139 |

## Best Baseline Model
Decision Tree Regressor performed best among the three tested models, achieving the lowest RMSE and highest R² on the current test split.

## Future Improvements
- Hyperparameter tuning
- Overfitting analysis
- Model optimization
- Improving generalization performance

## Files
- `AI_ML_Task2_Model_Comparison.ipynb` — Jupyter Notebook
- `Task2_Model_Comparison_Report_2_Pages.docx` — Project Report
