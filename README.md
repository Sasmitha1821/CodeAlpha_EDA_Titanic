# Titanic Survival: Exploratory Data Analysis

## Overview
Exploratory data analysis of the Titanic dataset to understand which factors affected passenger survival.

## Dataset
Titanic `train.csv` from Kaggle (891 rows, 12 columns).

## Questions Explored
1. How many passengers survived overall?
2. Did gender affect survival?
3. Did passenger class affect survival?
4. Did age matter?
5. Does Fare contain outliers?
6. Hypothesis: women had a higher survival rate than men.

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy

## Key Findings
- About 38.4% of passengers survived.
- 74.2% of women survived compared with 18.9% of men.
- Survival by class: 63.0% (1st), 47.3% (2nd), 24.2% (3rd).
- Children (0-12) had the highest survival rate (58.0%).
- Fare and Pclass are negatively correlated (-0.55).
- Chi-square test gave p = 1.2e-58, so gender and survival are not independent.

## Data Issues Fixed
- Age: 177 missing values, filled with the median.
- Embarked: 2 missing values, filled with the mode.
- Cabin: 77% missing, dropped.
- No duplicate rows found.
- Fare outliers (116) kept because they are genuine first-class fares.

## How to Run
Open `Task2_EDA_Titanic.ipynb` in Google Colab, upload `train.csv`, and run all cells.

## Author
Sasmitha | LinkedIn: your profile link
