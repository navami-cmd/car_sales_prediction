# Car Selling Price Prediction

## Project Overview

This project uses Machine Learning to predict the selling prices of used cars based on features such as brand, manufacturing year, kilometres driven, fuel type, transmission and ownership history.

## Dataset

- **Dataset:** Car Details V4
- **Source:** Kaggle
- **Dataset Link:** https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho
- **File Used:** `car details v4.csv`
- **Records:** 2,059
- **Original Columns:** 20

Only the following features were used:

- Make
- Year
- Kilometer
- Fuel Type
- Transmission
- Owner

**Target Variable:** Price

No external datasets or additional data were used.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Methodology

1. Loaded and explored the dataset.
2. Checked for missing values and duplicate records.
3. Selected the relevant features.
4. Converted categorical data into numerical form using One-Hot Encoding.
5. Split the data into 80% training and 20% testing sets.
6. Trained Linear Regression and Random Forest Regression models.
7. Evaluated model performance using MAE, RMSE and R² Score.
8. Tested the Linear Regression model with new car details.

## Model Results

| Metric | Linear Regression | Random Forest |
|---|---:|---:|
| MAE | 761,886.79 | 609,142.35 |
| RMSE | 1,984,302.63 | 2,032,994.80 |
| R² Score | 0.4364 | 0.4084 |

Linear Regression achieved a better R² score and RMSE, while Random Forest had a lower MAE.

## Feature Importance

The Random Forest model identified the following as important features:

- Transmission
- Kilometres driven
- Manufacturing year
- Car brand

This provides a basic understanding of which features influence the model's predictions.

## Sample Prediction

A sample Honda car with the following details was tested:

- Year: 2017
- Kilometres: 50,000
- Fuel Type: Petrol
- Transmission: Manual
- Owner: First

**Predicted Price: ₹38,30,300.04**

This is a model-generated estimate, not a verified market price.

## Conclusion

The project demonstrates the use of regression models to predict used car prices. It also covers data preprocessing, exploratory data analysis, model evaluation and feature importance.

## Files

- `car details v4.csv` – Dataset
- `car_price_prediction.ipynb` – Project implementation
- `README.md` – Project documentation
