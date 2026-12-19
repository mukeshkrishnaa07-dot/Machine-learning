# Student Final Marks Prediction using Linear Regression

## Overview
This project predicts a student's final marks using three input features: study hours, attendance, and assignment marks. It uses a Linear Regression model from Scikit-learn.

## Dataset
The notebook creates a sample dataset using a Python dictionary and converts it into a Pandas DataFrame.

| Feature | Description |
|---|---|
| `Study_Hours` | Number of hours spent studying |
| `Attendance` | Student attendance percentage |
| `Assignment_Marks` | Marks scored in assignments |
| `Final_Marks` | Target variable to be predicted |

## Workflow
1. Import NumPy, Pandas, and the required Scikit-learn modules.
2. Create the sample student dataset.
3. Select `Study_Hours`, `Attendance`, and `Assignment_Marks` as input features (`X`).
4. Select `Final_Marks` as the target (`y`).
5. Split the data into training and testing sets using an 80:20 split.
6. Train a Linear Regression model.
7. Predict final marks for the test data.
8. Evaluate the model using MAE, MSE, RMSE, and R² score.
9. Predict the final marks for a new student.

## Libraries Used
- NumPy
- Pandas
- Scikit-learn

## Model
**Linear Regression**

## Evaluation Metrics
- **MAE:** Mean Absolute Error
- **MSE:** Mean Squared Error
- **RMSE:** Root Mean Squared Error
- **R² Score:** Coefficient of determination

## How to Run
1. Open `lab 2.ipynb` in Jupyter Notebook or Google Colab.
2. Run the cells in order.
3. View the model evaluation results and the predicted final marks for the new student.

## Note
This notebook uses a small, manually created sample dataset for learning and demonstration. Its predictions should not be treated as real academic assessments.
