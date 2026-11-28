# MediBuddy Healthcare Insurance Data Analysis

## 1. Project Overview

This project analyzes healthcare insurance data using Python to understand the factors associated with insurance charges.

The analysis focuses on age, gender, BMI, smoking habits, number of children and geographical regions to identify patterns in insurance expenditure.

The project also applies Machine Learning algorithms to predict healthcare insurance charges.

## 2. Project Objectives

- Analyze healthcare insurance expenditure.
- Identify factors associated with higher insurance charges.
- Compare insurance charges across different demographic groups.
- Explore relationships between BMI, age and insurance expenditure.
- Build Machine Learning models to predict insurance charges.
- Compare model performance and identify the better-performing model.

## 3. Dataset Information

The project uses two Excel datasets:

1. Medibuddy Insurance Data Price.xlsx
2. Medibuddy insurance data personal details.xlsx

Both datasets are connected using the Policy number column.

The merged dataset contains:

- **1,338 records**
- **8 original columns**

### Dataset Columns

| Column | Description |
|---|---|
| Policy no. | Policy identification number |
| Age | Age of policyholder |
| Sex | Gender |
| BMI | Body Mass Index |
| Charges in INR | Insurance charges |
| Children | Number of children |
| Smoker | Smoking status |
| Region | Geographical region |

*The Excel datasets are not included in this repository. You must provide the source files locally before running the notebook.*

## 4. Tools and Technologies

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Machine Learning

## 5. Data Analysis Process

1. Imported Python libraries.
2. Loaded two Excel datasets.
3. Inspected dataset structure and columns.
4. Checked missing values and duplicate records.
5. Compared policy records.
6. Merged both datasets using Policy number.
7. Performed Exploratory Data Analysis (EDA).
8. Created charts and visualizations.
9. Performed correlation analysis.
10. Prepared data for Machine Learning.
11. Applied categorical encoding.
12. Performed train-test splitting.
13. Trained and evaluated regression models.
14. Applied hyperparameter tuning using GridSearchCV.

## 6. Business Questions and Findings

### Question 1: Does gender affect insurance charges?

Male policyholders have slightly higher average insurance charges than female policyholders.

However, median charges are almost identical. The dataset does not contain policy approval or rejection information, so gender-based approval decisions cannot be evaluated.

### Question 2: What is the average insurance expenditure?

- Total recorded insurance charges: ₹1,77,55,824.99
- Average insurance charges per policy: ₹13,270.42

### Question 3: Should insurance charges differ by geographical region?

- Southeast: ₹14,735.41 average
- Northeast: ₹13,406.38 average
- Northwest: ₹12,417.58 average
- Southwest: ₹12,346.94 average

The Southeast region has the highest average insurance charges.

### Question 4: Does the number of children influence insurance charges?

Policyholders with 2 and 3 children have higher average charges than those with 0 or 1 child. The relationship is not consistently increasing.

### Question 5: Is BMI related to insurance charges?

BMI has a weak positive correlation with insurance charges (0.1983).

BMI alone is not a strong indicator of insurance expenditure.

### Question 6: Does smoking status affect insurance expenditure?

- Non-smokers: approximately ₹8,434 average charges.
- Smokers: approximately ₹32,050 average charges.

Smokers have approximately 3.8 times higher average insurance charges than non-smokers.

### Question 7: Does age affect insurance expenditure?

Age has a weak positive correlation with insurance charges (0.2990).

Average insurance charges generally increase with age, although the relationship is not perfectly linear.

### Question 8: How do BMI categories relate to insurance charges?

- Underweight: ₹8,657.62
- Normal: ₹10,435.44
- Overweight: ₹10,997.80
- Obese: ₹15,560.93

The obese category has the highest average insurance charges.

## 7. Machine Learning Models

Two regression algorithms were trained and evaluated.

### Model 1: Linear Regression

| Evaluation Metric | Result |
|---|---:|
| MAE | 4,181.19 |
| MSE | 33,596,915.85 |
| RMSE | 5,796.28 |
| R² Score | 0.7836 |

### Model 2: Random Forest Regression

| Evaluation Metric | Result |
|---|---:|
| MAE | 2,543.98 |
| MSE | 20,864,569.51 |
| RMSE | 4,567.78 |
| R² Score | 0.8656 |

### 8. Hyperparameter Tuning

GridSearchCV was applied to improve Random Forest model performance.

Best parameters:

- n_estimators: 200
- max_depth: 5
- min_samples_split: 5

### Optimized Random Forest Results

| Evaluation Metric | Result |
|---|---:|
| MAE | 2,564.64 |
| MSE | 19,650,029.38 |
| RMSE | 4,432.84 |
| R² Score | 0.8734 |

The optimized Random Forest model achieved an R² score of approximately 87.34% on the test dataset.

## 9. Model Comparison

The optimized Random Forest model achieved the highest R² score among the three evaluated models.

It also achieved the lowest RMSE.

This indicates better prediction performance on the test dataset compared with the other models.

## 10. Key Business Insights

1. Smoking status shows a strong association with insurance charges.
2. Age has a positive relationship with insurance expenditure.
3. BMI has a relatively weak linear relationship with charges.
4. Regional differences exist in average insurance expenditure.
5. The optimized Random Forest model performed best among the evaluated models.

## 11. Conclusion

This project demonstrates how Python and Machine Learning can be used to analyze healthcare insurance data and understand patterns in insurance expenditure.

Exploratory Data Analysis helped identify relationships between insurance charges and customer characteristics.

Machine Learning models were developed to estimate insurance charges, with the optimized Random Forest model achieving an R² score of 87.34%.

The project provided practical experience in data cleaning, data analysis, visualization, feature encoding, regression modelling and model evaluation.

---

## 12. Author

**Aspiring Data Analyst**

Skills demonstrated: Python | Pandas | NumPy | EDA | Data Visualization | Machine Learning | Scikit-learn
## 5. Business Questions & Key Findings

### 1. Does age affect healthcare insurance charges?
**Finding:** Age has a positive correlation of approximately 0.30 with insurance charges. Average charges generally increase with age, although some fluctuations are observed.

### 2. Do males and females have different average insurance charges?
**Finding:**
- Male: ₹13,956.75
- Female: ₹12,569.58

Male customers have higher average insurance charges in this dataset.

### 3. Which geographical region has the highest average insurance charges?
**Finding:**
- Southeast: ₹14,735.41
- Northeast: ₹13,406.38
- Northwest: ₹12,417.58
- Southwest: ₹12,346.94

The Southeast region has the highest average insurance charges.

### 4. Does smoking affect healthcare insurance charges?
**Finding:**
- Smokers: ₹32,050.23
- Non-smokers: ₹8,434.27

Smokers have approximately 3.8 times higher average insurance charges than non-smokers.

### 5. Does BMI influence healthcare insurance charges?
**Finding:**
- Underweight: ₹8,657.62
- Normal: ₹10,435.44
- Overweight: ₹10,997.80
- Obese: ₹15,560.93

The obese BMI category has the highest average insurance charges.

### 6. Does the number of children affect insurance charges?
**Finding:** Customers with 3 children have the highest average insurance charges at ₹15,355.32. The correlation between the number of children and insurance charges is approximately 0.07.

### 7. Which numerical variable has the strongest correlation with insurance charges?
**Finding:**
- Age: 0.30
- BMI: 0.20
- Children: 0.07

Age has the strongest positive correlation with insurance charges among these numerical variables.

---

## 6. Overall Business Conclusion

The analysis indicates that smoking status is strongly associated with healthcare insurance charges. Age and BMI also show positive relationships with insurance expenditure.

The findings can help insurance businesses understand customer risk patterns, evaluate pricing factors and make data-driven business decisions.

**Note:** Correlation indicates association, not causation.

## 7. Key Findings & Insights

Based on the Exploratory Data Analysis (EDA), the following insights were identified:

### 1. Gender-wise Insurance Charges
- Average charges for males: ₹13,956.75
- Average charges for females: ₹12,569.58
- Male customers have higher average insurance charges.

### 2. Smoking Status Analysis
- Smokers: ₹32,050.23
- Non-smokers: ₹8,434.27
- Smokers have significantly higher average insurance charges.

### 3. Region-wise Insurance Charges
- Southeast: ₹14,735.41
- Northeast: ₹13,406.38
- Northwest: ₹12,417.58
- Southwest: ₹12,346.94
- Southeast has the highest average insurance charges.

### 4. BMI Category Analysis
- Underweight: ₹8,657.62
- Normal: ₹10,435.44
- Overweight: ₹10,997.80
- Obese: ₹15,560.93
- The obese category has the highest average insurance charges.

### 5. Number of Children Analysis
- 0 children: ₹12,365.98
- 1 child: ₹12,731.17
- 2 children: ₹15,073.56
- 3 children: ₹15,355.32
- 4 children: ₹13,850.66
- 5 children: ₹8,786.04

### 6. Age-wise Insurance Charges
- Insurance charges generally show an increasing trend with age.
- Older age groups tend to have higher average insurance charges.

### 7. Correlation Analysis
The correlation analysis identified the following relationships with insurance charges:

- Age: 0.30
- BMI: 0.20
- Number of children: 0.07

Age shows the strongest positive correlation with insurance charges among these three numerical variables.

### Overall Conclusion
The analysis indicates that smoking status, age, BMI and geographical region are important factors associated with healthcare insurance charges. Smoking status shows a particularly large difference in average insurance expenditure between smokers and non-smokers.

## 8. Project Visualizations

The following charts help explain the key patterns and insights identified during the healthcare insurance analysis.

### Visualization 1
![Visualization 1](visualizations/Screenshot%202026-11-28%20084746.png)

### Visualization 2
![Visualization 2](visualizations/Screenshot%202026-11-28%20084803.png)

### Visualization 3
![Visualization 3](visualizations/Screenshot%202026-11-28%20084829.png)

### Visualization 4
![Visualization 4](visualizations/Screenshot%202026-11-28%20084842.png)

### Visualization 5
![Visualization 5](visualizations/Screenshot%202026-11-28%20084854.png)

### Visualization 6
![Visualization 6](visualizations/Screenshot%202026-11-28%20084914.png)

### Visualization 7
![Visualization 7](visualizations/Screenshot%202026-11-28%20084942.png)

### Visualization 8
![Visualization 8](visualizations/Screenshot%202026-11-28%20150456.png)
