 # 🚲Bike Rental Demand Prediction
📌 Project Overview

This project aims to analyze and predict bike rental demand using the Seoul Bike Sharing dataset. The objective is to understand how environmental, seasonal, and time-based factors influence rental patterns and to build machine learning models to accurately predict the number of rented bikes.

The final model is optimized using hyperparameter tuning and saved for deployment purposes.

🎯 Business Problem

Bike-sharing companies must:

Predict rental demand accurately

Ensure optimal bike availability

Improve customer satisfaction

This project helps stakeholders understand demand drivers and build predictive models for better planning.

📂 Dataset Description

The dataset used: Seoul Bike Sharing Data

It contains historical rental data along with environmental and seasonal information.

🔹 Key Features:
Date,
Hour,
Temperature,
Humidity,
Wind Speed,
Visibility,
Solar Radiation,
Rainfall,
Snowfall,
Seasons,
Holiday,
Functioning Day,
Rented Bike Count (Target Variable).

🔍 Step-by-Step Project Workflow

1️⃣ Data Loading & Initial Inspection

Imported required libraries (Pandas, NumPy, Matplotlib, Seaborn)

Loaded dataset using pd.read_csv()

Checked:

.head() and .tail()

.info()

.describe()

Missing values

Unique values

Data types

2️⃣ Data Cleaning & Preprocessing

Converted Date column to datetime format

Extracted:

Day

Month

Year

Weekday

Dropped original Date column

Checked null values (no major missing data)

Dropped low-correlation column:

Dew point temperature(°C)

3️⃣ Exploratory Data Analysis (EDA)

🔹 Univariate Analysis

Distribution of Rented Bike Count

Checked skewness

Applied square root transformation for better distribution

🔹 Time-Based Analysis

Grouped rentals by:

Day

Month

Year

Hour

📌 Found strong hourly and seasonal patterns.

🔹 Categorical Analysis

Analyzed rentals by:

Holiday

Seasons

Functioning Day

📌 Insight:

On non-functioning days, rentals are 0.

Rentals vary significantly by season.

🔹 Correlation Analysis

Generated correlation heatmap

Identified strong relationships between:

Temperature & Rentals

Season & Rentals

Checked skewness of numerical features

4️⃣ Feature Engineering

Created time-based features

Encoded categorical variables:

Label Encoding → Holiday, Functioning Day

One-Hot Encoding → Seasons, WeekDay

Converted boolean columns to integers

Renamed encoded columns for clarity

5️⃣ Data Splitting & Scaling

Split dataset into:

80% Training

20% Testing

Applied StandardScaler to normalize features

🤖 Model Building

Trained and evaluated multiple regression models:

Linear Regression

Ridge Regression

Lasso Regression

Decision Tree Regressor

Random Forest Regressor

XGBoost Regressor

📊 Model Evaluation Metrics

Used:

RMSE (Root Mean Squared Error)

R² Score

Created comparison table for all models.

📌 Random Forest and XGBoost performed best.

⚙ Hyperparameter Tuning

Used GridSearchCV to optimize XGBoost parameters:

n_estimators

max_depth

learning_rate

colsample_bytree

gamma

Selected best model based on R² score.

💾 Model Deployment Preparation

Saved final tuned model using pickle

File saved as: bike_pred.sav

This allows future deployment without retraining.

📈 Key Insights

🔹 Rental demand increases during warmer seasons.

🔹 Temperature strongly impacts rental count.

🔹 Rentals peak during specific hours of the day.

🔹 Non-functioning days show zero rentals.

🔹 Registered patterns vary across weekdays.

🔹 Random Forest and XGBoost outperform linear models.

🛠 Tools & Technologies Used :
Python,
Pandas,
NumPy,
Matplotlib,
Seaborn,
Scikit-learn,
XGBoost,
GridSearchCV,
Pickle.
