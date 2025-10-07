# Car Fuel Efficiency Prediction

## Overview

This project aims to **predict the fuel efficiency (MPG)** of cars using machine learning models based on their technical specifications. The repository includes data preprocessing, feature engineering, model training, and evaluation steps to determine the most accurate predictive model.

## Dataset Description

The dataset contains details of various car models such as:

* Cylinders
* Displacement
* Horsepower
* Weight
* Acceleration
* Model Year
* Origin

The target variable is **Miles per Gallon (MPG)**, representing the car’s fuel efficiency. The dataset may include missing values or categorical data that require cleaning and encoding before model training.

## Key Steps and Workflow

1. **Exploratory Data Analysis (EDA)**

   * Visualized distributions, relationships, and correlations between features and MPG.
   * Identified and handled missing values and outliers.

2. **Preprocessing & Feature Engineering**

   * Cleaned and standardized data.
   * Encoded categorical features (e.g., car origin).
   * Created new derived features where applicable.
   * Split data into training and test sets.

3. **Modeling**

   * Trained and compared multiple regression models such as:

     * Linear Regression
     * Ridge and Lasso Regression
     * Decision Tree Regressor
     * Random Forest Regressor
     * XGBoost Regressor
   * Performed hyperparameter tuning using GridSearchCV or RandomizedSearchCV.

4. **Evaluation**

   * Metrics used: **MAE**, **MSE**, **RMSE**, **R² score**.
   * Visual comparison of predicted vs actual MPG values.
   * Selected the best model based on performance and generalization.

## How to Run

1. **Clone the Repository**

   ```bash
   git clone https://github.com/suvancodes/Car_Fuel_Efficiency_Prediction.git
   cd Car_Fuel_Efficiency_Prediction
   ```

2. **Install Dependencies**

   ```bash
   pip install numpy pandas scikit-learn matplotlib seaborn xgboost
   ```

3. **Run Notebooks or Scripts**

   ```bash
   jupyter notebook
   ```

   * Start with the preprocessing notebook.
   * Proceed to model training and evaluation.

## Results

* The best-performing models achieved high accuracy with low RMSE and MAE scores.
* Random Forest and XGBoost generally performed better than linear models.
* Feature importance analysis revealed that **weight, horsepower, and displacement** had the strongest impact on fuel efficiency.

## Future Enhancements

* Add deep learning models like ANN or LSTM for advanced prediction.
* Deploy the model as a **Flask or Streamlit web app** for real-time user interaction.
* Expand the dataset to include more recent or global car data for better generalization.

## License

MIT License

## Contact

For any questions, issues, or contributions, please contact the repository owner:
**GitHub:** [@suvancodes](https://github.com/suvancodes)
