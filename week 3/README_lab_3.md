# Linear and Polynomial Regression Comparison

## Overview
This project compares Linear Regression and Polynomial Regression using a small sample dataset. It evaluates both models and plots their fitted curves alongside the actual data points.

## Dataset
The notebook defines the input (`x`) and output (`y`) values directly as NumPy arrays.

- `x`: Input values from 1 to 10
- `y`: Corresponding output values

## Workflow
1. Import NumPy, Matplotlib, and the required Scikit-learn modules.
2. Create the input and output arrays.
3. Split the dataset into training and testing sets using an 80:20 split.
4. Train a Linear Regression model.
5. Transform the input features using `PolynomialFeatures` with degree 2.
6. Train a Linear Regression model on the polynomial features.
7. Generate predictions from both models.
8. Compare the models using MAE, MSE, and R² score.
9. Plot the actual data points and both regression curves.

## Libraries Used
- NumPy
- Matplotlib
- Scikit-learn

## Models Used
- **Linear Regression:** Fits a straight-line relationship between input and output.
- **Polynomial Regression (Degree 2):** Uses quadratic features to model a curved relationship.

## Evaluation Metrics
- **MAE:** Mean Absolute Error
- **MSE:** Mean Squared Error
- **R² Score:** Coefficient of determination

## Visualization
The notebook displays:
- Blue points for the actual data
- A red line for Linear Regression
- A green curve for Polynomial Regression

## How to Run
1. Open `lab 3.ipynb` in Jupyter Notebook or Google Colab.
2. Run the cells in order.
3. Check the printed evaluation metrics and the regression comparison graph.

## Note
This notebook uses a small, manually defined dataset for demonstration. The comparison illustrates how a degree-2 polynomial model can fit curved data differently from a straight-line linear model.
