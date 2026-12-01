\# Texas Government Employee Salary Prediction



\## Project Overview

This project analyzes Texas government employee salary data and develops machine learning models to predict annual salaries.



The objective is to understand salary patterns, identify salary outliers, analyze differences between manager-designated roles and other employees, and build a predictive model.



\## Project Objectives



\### Task 1: Data Analysis

\- Explore the dataset and understand its structure.

\- Handle missing values and unnecessary columns.

\- Analyze salary distributions and patterns.

\- Identify salary outliers using the IQR method.

\- Visualize important findings.



\### Task 2: Machine Learning Models

The following regression algorithms were implemented and evaluated:



\- Linear Regression

\- Decision Tree Regressor

\- Random Forest Regressor

\- XGBoost Regressor



\### Task 3: Business Analysis

\- Identify employees with unusually high salaries.

\- Analyze salary differences between manager-designated roles and other employees.

\- Examine employee records and average salaries by employment year.



\## Model Performance



| Model | MAE | RMSE | R² |

|---|---:|---:|---:|

| Linear Regression | 3320.89 | 6880.83 | 0.9263 |

| Decision Tree | 10392.58 | 17147.25 | 0.5422 |

| Random Forest | 10401.42 | 16821.25 | 0.5595 |

| XGBoost | 9098.13 | 13764.94 | 0.7050 |



\*\*Best initial model:\*\* Linear Regression, based on the current test-set results. Further validation is required before production deployment.



\## Technologies Used

\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Scikit-learn

\- XGBoost

\- Jupyter Notebook



\## Project Files



\- `Texas\_Salary\_Prediction (1).ipynb` – Project notebook containing data analysis, preprocessing, visualizations, and machine learning models.

\- `salary.csv` – Dataset used for analysis and prediction.



\## How to Run the Project



1\. Clone this repository.

2\. Install the required Python libraries.

3\. Open the Jupyter Notebook.

4\. Run the notebook cells in order.



\## Key Learnings

\- Data cleaning and preprocessing

\- Exploratory Data Analysis

\- Feature engineering

\- Outlier detection using IQR

\- Categorical encoding and numerical scaling

\- Regression model development and evaluation

\- Business insights from employee salary data



\## Conclusion

Linear Regression achieved the best initial performance among the four evaluated models. The project demonstrates the application of data analysis and machine learning techniques to government employee salary data.



Further validation is necessary before production use.

