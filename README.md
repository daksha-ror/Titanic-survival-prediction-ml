# Titanic-survival-prediction-ml

Predicts whether a Titanic passenger survived, using Logistic Regression and Random Forest. Built in Google Colab with Python, Pandas, NumPy and scikit-learn.

## What I did
- Cleaned the data: filled missing Age (median) Fare(median of Pclass) and Embarked (most common value), dropped unused columns
- Encoded categorical columns (Sex, Embarked)
- Split the data 80/20 and scaled features for Logistic Regression
- Trained and compared two models

## Results
| Model | Test accuracy |

|---|---|

| Logistic Regression | ~79% |
| Random Forest | ~84% |
Both models predicted deaths better then survivals
Random Forest did better mainly because it made fewer wrong "survived" predictions (precision for survivors 0.83 vs 0.72).

## Files
-  [TitanicSurvivalPredictionProject.ipynb](TitanicSurvivalPredictionProject.ipynb): the full notebook

## Next steps
- Add features like FamilySize and Title
