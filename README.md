# House Price Prediction using Linear Regression

## Project Overview
This project builds a machine learning model to predict house prices using the California Housing dataset. The model is trained using Linear Regression and evaluated using standard regression metrics.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset
The California Housing dataset from scikit-learn is used in this project.

## Project Workflow
1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Data Preprocessing
4. Train-Test Split
5. Model Training (Linear Regression)
6. Model Evaluation (MAE, RMSE, R²)
7. Visualization
8. Model Saving using Pickle
9. Interactive Price Prediction

## Files in this Repository
- `task1_ml_linear_regression.ipynb` – Main notebook containing code and analysis
- `linear_regression_model.pkl` – Saved trained model
- `report.pdf` – Project report
- `predict_price.py` – Script to predict house price using the trained model

## Example Prediction
The model predicts house prices based on features such as income, house age, rooms, population, and location.

Example output:

Predicted House Price: $282,564

## Future Improvements
- Feature scaling
- Feature engineering
- Try advanced models like Random Forest or Gradient Boosting