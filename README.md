# Titanic Survival Prediction 🚢

## Overview
Built a machine learning model to predict passenger survival on the Titanic
using the Kaggle Titanic dataset (891 passengers, 12 features).

## What I Did
- Performed Exploratory Data Analysis (EDA) to understand survival patterns
- Cleaned missing data - filled Age with median, dropped Cabin (77% missing)
- Applied Label Encoding on categorical features (Sex, Embarked)
- Split data 80/20 into training and testing sets
- Trained a Random Forest Classifier (100 estimators)
- Achieved **82.68% accuracy** on unseen test data

## Technologies Used
- Python
- Pandas, NumPy (data manipulation)
- Scikit-learn (RandomForestClassifier, train_test_split)
- Matplotlib, Seaborn (data visualization)

## Key Findings
The three most important survival predictors were:
1. **Fare** - Wealthier passengers had better lifeboat access
2. **Sex** - Women were prioritized in evacuation
3. **Age** - Children had higher survival probability

## Dataset
Kaggle Titanic Dataset: https://www.kaggle.com/competitions/titanic
