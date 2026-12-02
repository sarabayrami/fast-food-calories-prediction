# Fast Food Calories Prediction

## Overview

This project uses Machine Learning regression algorithms to predict the calorie content of fast food items based on their nutritional information.

The goal is to analyze nutritional features and compare different regression models to find the best-performing model.

## Dataset

The dataset contains nutritional information about fast food menu items from different companies.

Features include:
- Total Fat
- Saturated Fat
- Trans Fat
- Cholesterol
- Sodium
- Carbohydrates
- Fiber
- Sugars
- Protein
- Company

**Target Variable:** `Calories`

The dataset contains 1,148 records. After removing rows with missing calorie values, 1,133 records remained for modeling.

## Data Preprocessing

- Cleaning column names
- Converting numerical features to numeric data types
- Handling missing values using SimpleImputer
- Encoding categorical features using OneHotEncoder
- Scaling numerical features using StandardScaler
- Splitting the dataset into training and testing sets
- Using Scikit-learn Pipelines for preprocessing and modeling

## Exploratory Data Analysis

- Analyzing missing values
- Visualizing calorie distribution
- Comparing calorie content across companies
- Exploring correlations between numerical features

## Machine Learning Models

Three regression algorithms were implemented:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

## Model Evaluation

The models were evaluated using:

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

## Results

| Model | R² Score | MAE | RMSE |
|---|---:|---:|---:|
| Linear Regression | 98.30% | 19.05 | 30.83 |
| Decision Tree | 96.35% | 21.57 | 45.10 |
| Random Forest | **98.45%** | **14.86** | **29.39** |

Random Forest Regressor achieved the best performance among the tested models.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
fast-food-calories-prediction/
│
├── README.md
└── fastfood.ipynb
```

## How to Run

1. Clone this repository.
2. Install the required libraries.
3. Place the dataset file (`FastFoodNutritionMenuV2.csv`) in the project directory.
4. Open the notebook and run all cells.

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Author

**Sara Bayrami**

---

*This project is for educational purposes only.*