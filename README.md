# BCG X Data Science Job Simulation – Customer Churn Analysis

## Project Overview

This project was completed as part of the **BCG X Data Science Job Simulation on Forage**. The objective was to investigate customer churn for PowerCo, a gas and electricity utility company, and explore how data analysis and machine learning could help identify customers at risk of leaving.

The project involved exploratory data analysis, feature engineering, machine learning model development, performance evaluation, and communicating findings through an executive summary.

## Business Problem

PowerCo wanted to better understand the factors associated with customer churn and investigate whether price sensitivity could help explain why customers leave.

The main objective was to analyze customer and pricing data, identify potentially useful patterns, and develop a machine learning model to predict customer churn.

## Tools and Technologies

- **Python** – Programming and data analysis
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Scikit-learn** – Machine learning and model evaluation
- **Jupyter Notebook** – Interactive development and analysis

## Project Tasks

### Exploratory Data Analysis (EDA)

- Explored customer and pricing datasets.
- Investigated customer characteristics and consumption patterns.
- Analyzed relationships between customer features, pricing variables, and churn.
- Used data visualization to identify patterns and potential churn indicators.

### Feature Engineering

- Analyzed monthly energy and power pricing data.
- Created new features measuring the difference between December and January off-peak prices.
- Explored additional features to improve the information available for churn prediction.

### Machine Learning

- Prepared the dataset for model training.
- Developed a Random Forest Classifier using Scikit-learn.
- Evaluated model performance using accuracy, precision, recall, F1-score, and a confusion matrix.

## Model Evaluation and Results

The Random Forest Classifier achieved the following results:

| Metric | Non-churn (0) | Churn (1) |
|---|---:|---:|
| Precision | 0.90 | 0.78 |
| Recall | 1.00 | 0.05 |
| F1-score | 0.95 | 0.09 |
| Support | 3,286 | 366 |

**Overall Accuracy: 90%**

### Performance Analysis

Although the model achieved 90% accuracy, it performed poorly in identifying customers who actually churned.

- Churn precision: 78%
- Churn recall: Approximately 5%
- Churn F1-score: 9%

The model identified only around 5% of actual churn customers, missing approximately 95% of them.

This demonstrates why accuracy alone is not sufficient for evaluating an imbalanced classification problem. The model would require further improvement before being considered reliable for customer retention decisions.

## Key Learning Outcomes

Through this simulation, I gained practical experience in:

- Performing exploratory data analysis on real-world business datasets.
- Working with customer and pricing data using Pandas and NumPy.
- Creating features to investigate potential relationships between pricing and customer churn.
- Developing and evaluating classification models using Scikit-learn.
- Understanding the challenges of imbalanced classification.
- Interpreting precision, recall, F1-score, and confusion matrices.
- Communicating technical findings and business recommendations through an executive summary.

## Conclusion

This project provided practical exposure to applying data science and machine learning techniques to a real-world business problem.

The Random Forest model established a starting point for churn prediction, but its low recall highlighted the need for further optimization, particularly in identifying the minority churn class.

The simulation strengthened my understanding of the complete data science workflow, from exploratory analysis and feature engineering to model evaluation and business communication.

## Acknowledgment

Completed as part of the **BCG X Data Science Job Simulation** on [Forage](https://www.theforage.com/).