# Student Performance Prediction

## Part A: Regression

I used Linear Regression to predict students' final examination scores using study hours, attendance, previous scores and assignments completed.

The model achieved:
- MAE: 4.13
- RMSE: 5.09
- R²: 0.756

The MAE means that the predicted scores differ from actual scores by approximately 4.13 marks on average.

Assignments completed had the highest coefficient of approximately 1.505.

A student who studies 10 hours, has 85% attendance, scored 60 previously and completed 8 assignments is predicted to score approximately 59.49 marks.

## Part B: Classification

I trained three classification models:
1. Logistic Regression
2. Decision Tree
3. Random Forest

I evaluated the models using accuracy, precision, recall and F1 score.

Logistic Regression achieved the highest accuracy of 88.3% and F1 score of 0.851.

## Final Conclusion

Logistic Regression performed best among the three classification models on this test dataset.

The models can help schools identify students who may need additional academic support before examinations.

The predictions should be used as an early-warning tool, not as a final judgment about a student's ability.
