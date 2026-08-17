# Exploratory Data Analysis (EDA) - Titanic Dataset

## Project Overview

This project performs Exploratory Data Analysis (EDA) on the Titanic passenger dataset to identify patterns, trends, relationships, and factors associated with passenger survival.

The analysis uses statistical summaries and visualizations to understand the dataset and extract meaningful insights.

## Objectives

- Analyze the structure and characteristics of the dataset
- Identify missing values and duplicate records
- Perform statistical analysis
- Explore numerical and categorical variables
- Identify relationships between variables
- Analyze factors associated with passenger survival
- Perform correlation analysis
- Create meaningful data visualizations
- Present the findings in a structured format

## Dataset

**Dataset:** Titanic - Machine Learning from Disaster

**Source:** Kaggle

The dataset contains passenger information including:

- Passenger ID
- Survival status
- Passenger class
- Name
- Gender
- Age
- Number of siblings/spouses
- Number of parents/children
- Ticket
- Fare
- Cabin
- Embarkation port

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## EDA Process

The following steps were performed:

1. Dataset loading
2. Dataset inspection
3. Data type analysis
4. Missing value analysis
5. Duplicate value analysis
6. Statistical summary
7. Data cleaning
8. Feature creation
9. Univariate analysis
10. Bivariate analysis
11. Correlation analysis
12. Visualization
13. Key insight identification

## Data Cleaning

The dataset was examined for missing values and duplicates.

The following preprocessing operations were performed:

- Missing Age values were handled using the median.
- Missing Embarked values were handled using the mode.
- Cabin availability was converted into a separate indicator variable.
- Family size was calculated using the number of siblings/spouses and parents/children.
- Age groups were created for easier analysis.

## Statistical Analysis

Statistical summaries were generated for numerical and categorical variables.

The analysis included:

- Mean
- Standard deviation
- Minimum and maximum values
- Quartiles
- Frequency counts
- Unique value analysis
- Survival rates

## Visualizations

The following visualizations were created:

1. Survival Distribution
2. Survival by Gender
3. Survival by Passenger Class
4. Age Distribution
5. Fare Distribution
6. Survival by Age Group
7. Family Size vs Survival
8. Survival by Embarkation Port
9. Fare Distribution by Survival
10. Correlation Heatmap

## Correlation Analysis

A correlation matrix was created for the numerical variables.

The correlation heatmap was used to identify relationships between numerical features and passenger survival.

Correlation was used to identify associations between variables and was not interpreted as proof of causation.

## Key Findings

The EDA revealed several observable patterns in passenger survival.

- Survival rates differed between male and female passengers.
- Passenger class showed a noticeable relationship with survival.
- Age groups displayed different survival patterns.
- Fare distributions differed between passengers who survived and those who did not.
- Family size showed different survival patterns across passengers.
- Embarkation ports showed differences in survival rates.
- Correlation analysis helped identify numerical variables associated with survival.

## Project Structure

```text
Titanic EDA Week 3
│
├── data
│   └── train.csv
│
├── visualizations
│   ├── 01_survival_distribution.png
│   ├── 02_survival_by_gender.png
│   ├── 03_survival_by_class.png
│   ├── 04_age_distribution.png
│   ├── 05_fare_distribution.png
│   ├── 06_survival_by_age_group.png
│   ├── 07_family_size_vs_survival.png
│   ├── 08_survival_by_embarked.png
│   ├── 09_fare_vs_survival.png
│   ├── 10_correlation_heatmap.png
│   ├── correlation_matrix.csv
│   └── missing_value_analysis.csv
│
├── data_analysis.ipynb
└── README.md