# linear-vs-polynomial-regression-mpg
Predict a car's fuel efficiency (MPG) based on vehicle weight using Linear Regression and Polynomial Regression, and compare the performance of both models.

# 🚗 Car MPG Prediction using Linear Regression and Polynomial Regression

## 📌 Project Overview

This project predicts a car's fuel efficiency (Miles Per Gallon - MPG) based on its weight using two machine learning algorithms:

- Linear Regression
- Polynomial Regression (Degree = 2)

The objective is to compare the performance of both models and determine which provides more accurate predictions.

---

## 📂 Dataset

The project uses the **MPG dataset** available in the Seaborn library.

**Target Variable**
- MPG (Miles Per Gallon)

**Feature Used**
- Weight

---

## 🎯 Objective

The main goals of this project are to:

- Explore the relationship between vehicle weight and fuel efficiency.
- Build a Linear Regression model.
- Build a Polynomial Regression model.
- Compare both models using evaluation metrics.
- Visualize the regression results.

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📊 Exploratory Data Analysis

The dataset was explored to:

- Check dataset structure
- Identify missing values
- Detect duplicate records
- Understand data types
- Analyze the relationship between weight and MPG

---

## 🤖 Machine Learning Workflow

1. Load the dataset
2. Perform Exploratory Data Analysis (EDA)
3. Select feature and target variable
4. Split data into training and testing sets
5. Train a Linear Regression model
6. Train a Polynomial Regression model
7. Evaluate both models
8. Compare model performance
9. Visualize the results

---

## 📈 Evaluation Metrics

The models were evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 📉 Visualizations

The project includes:

- Scatter Plot
- Linear Regression Line
- Polynomial Regression Curve
- Residual Plot
- Model Performance Comparison

---

## 📌 Results

The comparison showed that:

- Linear Regression captured the overall negative relationship between vehicle weight and MPG.
- Polynomial Regression captured the slight nonlinear trend more effectively.
- Polynomial Regression achieved lower prediction errors and a higher R² score than Linear Regression.

---

## 📁 Repository Structure

```
├── car_mpg_prediction.ipynb
├── README.md
├── requirements.txt
└── images/
```

---

## 🚀 Future Improvements

Potential enhancements include:

- Using additional features such as horsepower, cylinders, and displacement.
- Testing higher-degree polynomial models.
- Comparing with Decision Tree Regression and Random Forest Regression.
- Performing cross-validation for more robust evaluation.

---

## 👤 Author

**Nazia Parveen**

Aspiring Data Analyst | Machine Learning Enthusiast

