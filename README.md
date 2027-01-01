# Employee Burnout Analysis and Prediction Using Machine Learning

## Project Overview
Employee burnout is a workplace concern that can affect employee well-being and productivity. This project uses machine learning techniques to analyze factors associated with employee burnout and predict the Burn Rate.

## Objectives
- Analyze employee-related factors associated with burnout.
- Understand the relationship between mental fatigue and workload.
- Build machine learning regression models to predict Burn Rate.
- Compare models using evaluation metrics.
- Suggest practical employee wellness recommendations.

## Dataset
The dataset contains 22,750 records and 9 original columns, including:
- Gender
- Company Type
- WFH Setup Available
- Designation
- Resource Allocation
- Mental Fatigue Score
- Burn Rate
- Date of Joining
- Employee ID

After cleaning missing target values, 21,626 records remained.

## Technologies Used
- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Joblib

## Methodology
1. Data loading and exploration.
2. Data cleaning and preprocessing.
3. Exploratory Data Analysis (EDA).
4. Feature encoding and scaling.
5. Training and comparison of regression models.
6. Hyperparameter tuning.
7. Model evaluation using MAE, RMSE and R².
8. Feature importance analysis.

## Machine Learning Models
- Ridge Regression
- Random Forest Regressor
- Extra Trees Regressor
- Dummy Regressor (baseline)

The best-performing model was selected based on cross-validation results.

## Project Outcome
The model provides Burn Rate predictions and helps identify factors associated with employee burnout. The analysis can support organizations in planning employee wellness initiatives.

## Important Note
This project is intended for employee well-being support and analytical purposes. Predictions should not be used to diagnose, punish or rank employees.

## Project Files
- `Employee_Burnout_Analysis_and_Prediction.ipynb` – Complete analysis and machine learning workflow.
- `employee_burnout_model.pkl` – Trained model (if included).

## Author
**Bibek Panda**  
B.Tech – Computer Science and Engineering  
ITER, Siksha 'O' Anusandhan
