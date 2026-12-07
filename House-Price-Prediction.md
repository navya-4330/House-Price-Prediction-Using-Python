# House Price Prediction Using Python

## Project Overview

House Price Prediction Using Python is a Machine Learning project that predicts house prices based on various housing features.

This project uses the **XGBoost Regression** algorithm to train a model and estimate house prices. It also analyzes feature importance, evaluates model performance, and predicts future house prices from 2026 to 2030.

## Objectives

- Predict house prices using Machine Learning.
- Analyze the relationship between housing features and prices.
- Train and evaluate an XGBoost Regression model.
- Identify important features affecting house prices.
- Predict future house prices for the years 2026–2030.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Jupyter Notebook

## Dataset Description

The project uses the dataset `house_prices_dataset.csv`.

The dataset contains house-related information, including the following features:

| Feature | Description |
|---|---|
| Year | Year of the house record |
| Bedrooms | Number of bedrooms |
| Bathrooms | Number of bathrooms |
| LivingRooms | Number of living rooms |
| Area_sqft | House area in square feet |
| Floors | Number of floors |
| Parking | Parking availability or capacity |
| Age_of_House | Age of the house |
| Distance_to_City_km | Distance from the city in kilometers |
| School_Rating | Rating of nearby schools |
| Crime_Rate | Crime rate in the area |
| Garden | Garden availability |
| Price | Target variable – house price |

The `Garden` feature is converted into numerical values:

- Yes = 1
- No = 0

## Project Workflow

1. Import the required Python libraries.
2. Load the house price dataset.
3. Convert categorical data into numerical values.
4. Separate features (X) and target (y).
5. Split the dataset into training and testing data.
6. Train the XGBoost Regression model.
7. Predict house prices.
8. Evaluate the model using R² Score, MAE, and RMSE.
9. Visualize feature importance.
10. Analyze actual house prices using a bar graph.
11. Predict future house prices from 2026 to 2030.
12. Visualize actual and future predicted prices.

## Machine Learning Algorithm

### XGBoost Regression

XGBoost is a Machine Learning algorithm used for regression and classification problems.

In this project, XGBoost Regression is used to predict house prices based on the selected housing features.

## Model Evaluation

The model is evaluated using the following metrics:

- **R² Score:** Measures how well the model explains the variation in house prices.
- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted prices.
- **RMSE (Root Mean Squared Error):** Measures prediction error while giving more importance to larger errors.

## Visualizations

This project includes:

- Top 10 Feature Importance Graph
- Bar Graph of Actual House Prices
- Future House Price Prediction Graph (2026–2030)
- Actual vs. Future Predicted House Prices Comparison

## Future Price Prediction

The trained model predicts future house prices for the following years:

- 2026
- 2027
- 2028
- 2029
- 2030

The future predictions are generated using the average values of the other input features and the selected future years.

**Note:** These are model-based estimates, not guaranteed actual market prices.

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/navya-4330/House-Price-Prediction-Using-Python.git
```

### Step 2: Open the Project Folder

```bash
cd House-Price-Prediction-Using-Python
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn xgboost
```

### Step 4: Add the Dataset

Make sure `house_prices_dataset.csv` is available in the project folder.

### Step 5: Run the Notebook

Open the Jupyter Notebook and execute the code cells in order.

## Learning Outcomes

- Gained practical knowledge of Python for Machine Learning.
- Learned data preprocessing and feature selection.
- Understood training and testing data splitting.
- Learned how to train an XGBoost Regression model.
- Practiced model evaluation using regression metrics.
- Learned feature importance visualization.
- Understood how to generate future price predictions.

## Author

**Navyanjali Surisetty**

B.Tech – Computer Science and Engineering (Artificial Intelligence)

## License

This project is developed for educational and learning purposes.
