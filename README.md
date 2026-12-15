# Employee-attrition-prediction--ML-AI
A Machine Learning &amp; AI project focused on predicting employee attrition using HR analytics. Includes data preprocessing, exploratory data analysis, feature engineering, and classification models such as Logistic Regression, Balanced Logistic Regression, and Decision Tree to identify employees at risk of leaving an organization.


# Employee Attrition Prediction Using Machine Learning

## Project Overview

Employee attrition is one of the major challenges faced by organizations. Hiring and training new employees require significant time, effort, and financial resources.

The objective of this project is to develop a Machine Learning model that predicts whether an employee is likely to leave an organization based on various HR-related factors.

Using employee data, this project performs data preprocessing, exploratory data analysis (EDA), feature engineering, model training, and evaluation to identify employees who are at a higher risk of leaving.

## Objectives

- Analyze employee data to understand the factors affecting employee attrition.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Identify important features influencing employee turnover.
- Build and evaluate Machine Learning classification models.
- Predict the probability of employee attrition.
- Select the best-performing model based on recall.

## Dataset Description

The project uses an HR employee dataset containing **1,470 employee records** and information about different aspects of employees.

Some important features include:

- Age
- BusinessTravel
- Department
- DistanceFromHome
- Education
- EnvironmentSatisfaction
- JobInvolvement
- JobLevel
- JobRole
- JobSatisfaction
- MonthlyIncome
- NumCompaniesWorked
- OverTime
- TotalWorkingYears
- WorkLifeBalance
- YearsAtCompany

**Target Variable:** `Attrition`

- 0 – Employee stayed
- 1 – Employee left

The dataset contains 1,233 employees who stayed and 237 employees who left.

## Technologies and Libraries Used

**Programming Language:**
- Python

**Libraries:**
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

**Environment:**
- Jupyter Notebook
- Google Colab 

## Project Workflow

### 1. Data Collection
- Load the HR dataset using Pandas.
- Understand the dataset structure and dimensions.

### 2. Data Preprocessing
- Check data types.
- Identify missing values.
- Check duplicate records.
- Identify constant columns.
- Remove unnecessary columns.
- Encode the target variable.
- Analyze numerical and categorical features.

### 3. Exploratory Data Analysis (EDA)
- Analyze employee attrition distribution.
- Explore attrition against satisfaction and rating features.
- Analyze categorical and numerical variables.
- Perform correlation analysis.
- Identify patterns associated with employee turnover.

### 4. Feature Engineering
- Separate independent variables (X) and dependent variable (y).
- Apply One-Hot Encoding to categorical variables.
- Split data into training and testing sets.
- Apply StandardScaler for feature scaling where required.

### 5. Model Building

Three Machine Learning classification models were developed:

1. Logistic Regression
2. Logistic Regression with Balanced Class Weights
3. Decision Tree Classifier

### 6. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

Recall was considered particularly important because the objective is to identify as many employees at risk of leaving as possible.

## Model Performance

The following results were obtained from the test dataset:

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 86.05% | 61.54% | 34.04% | 43.84% |
| Balanced Logistic Regression | 74.83% | 34.12% | 61.70% | 43.94% |
| Decision Tree | 84.01% | 50.00% | 23.40% | 31.88% |

### Best Model: Balanced Logistic Regression

Balanced Logistic Regression was selected as the final model because it achieved the highest recall of **61.70%**.

Although its accuracy is lower than standard Logistic Regression, it identifies a greater proportion of employees who actually leave.

This makes it more suitable for the project's objective of identifying employees at risk of attrition.

## Important Factors Affecting Employee Attrition

Based on the coefficients of the Balanced Logistic Regression model, some factors associated with an increased likelihood of attrition include:

- Laboratory Technician job role
- Overtime
- Frequent business travel
- Job Level
- Sales Representative job role

Some factors associated with a decreased likelihood of attrition include:

- Higher Environment Satisfaction
- Medical Education Field
- Years with Current Manager
- Life Sciences Education Field
- Total Working Years

These are model-derived associations and should not be interpreted as proof of causation.

## Key Results

- Total employees analyzed: 1,470
- Employees who stayed: 1,233
- Employees who left: 237
- Overall attrition rate: 16.12%
- Best selected model: Balanced Logistic Regression
- Best recall: 61.70%

The project also predicts the probability of leaving for individual employees, helping identify employees with comparatively higher predicted attrition risk.

## Repository Structure

```text
employee-attrition-prediction-ml/
│
├── HR_ML_Proj.ipynb
├── Human_Resources.csv
└── README.md
```

Note: Add `Human_Resources.csv` to the repository if you have permission to share the dataset.

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/your-username/employee-attrition-prediction-ml.git
```

2. Navigate to the project directory:

```bash
cd employee-attrition-prediction-ml
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `HR_ML_Proj.ipynb` and run the cells sequentially.

Ensure that `Human_Resources.csv` is available in the expected working directory.

## Conclusion

This project demonstrates how Machine Learning can be used in HR analytics to predict employee attrition.

By comparing Logistic Regression, Balanced Logistic Regression, and Decision Tree models, Balanced Logistic Regression was selected based on its higher recall.

The results can help HR teams identify employees who may be at risk of leaving and support data-driven employee retention strategies.

---

## Author

**Sushant Mehta**

Machine Learning | Python | Data Analytics | HR Analytics | AI

## Acknowledgement

This project was developed for learning and practical implementation of Machine Learning concepts, including classification, exploratory data analysis, feature engineering, and model evaluation.
