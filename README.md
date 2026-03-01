**Student Score Prediction Based on Study Hours**
**Project Description**

This project predicts student scores based on the number of study hours using a Linear Regression model.
The goal is to help educators and platforms identify students who may need extra support before exams.

Dataset Info

Dataset: student_scores.csv

Columns:

Hours → Number of study hours

Scores → Student marks

The dataset contains numerical data representing students’ study hours and their corresponding scores.

Prediction Example:

study_hours = 4
predicted_score = model.predict(pd.DataFrame([[study_hours]], columns=["Hours"]))
print("Predicted Score for", study_hours, "study hours:", round(predicted_score[0], 2))

Output:

Predicted Score for 4 study hours: 75

Visualization:
The notebook also shows a scatter plot of actual scores vs study hours, with a regression line showing predicted scores.
