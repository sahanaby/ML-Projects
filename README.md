# 🏠 House Price Prediction using Machine Learning (Regression)

## 📌 Project Overview

This project focuses on building a **Machine Learning Regression model** to predict house prices based on various housing features such as:

* House size
* Number of bedrooms
* Number of bathrooms
* Lot size
* Garage size
* Neighborhood quality
* Year the house was built

The project demonstrates the **complete Machine Learning workflow**, including:

* Data preprocessing
* Exploratory Data Analysis (EDA)
* Feature engineering
* Model training
* Model evaluation

This project is suitable for **Machine Learning, Data Science, and AI portfolios**.

---

## 🎯 Problem Statement

The real estate industry requires accurate estimation of property prices based on house characteristics. Manual estimation can be time-consuming and sometimes inaccurate.

The goal of this project is to develop a **Machine Learning regression model** that can predict house prices efficiently and accurately using historical housing data.

---

## 🎯 Objectives

* Understand and explore the housing dataset
* Handle missing values, duplicates, and outliers
* Perform Exploratory Data Analysis (EDA)
* Apply feature engineering techniques
* Train regression models
* Evaluate model performance
* Identify the best model for predicting house prices

---

## 🗂 Dataset Features

The dataset includes the following features:

| Feature Name         | Description                          |
| -------------------- | ------------------------------------ |
| House_Size           | Total area of the house              |
| Bedrooms             | Number of bedrooms                   |
| Bathrooms            | Number of bathrooms                  |
| Lot_Size             | Size of the land                     |
| Garage_Size          | Number of parking spaces             |
| Neighborhood_Quality | Quality rating of the neighborhood   |
| Year_Built           | Year the house was constructed       |
| House_Price          | Price of the house (Target Variable) |

---

## ⚙️ Technologies Used

* Python 🐍
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Google Colab

---

## 🔄 Machine Learning Workflow

The following steps were performed in this project:

1. Import Required Libraries
2. Load the Dataset
3. Check Dataset Structure
4. Handle Missing Values
5. Remove Duplicate Records
6. Perform Univariate Analysis
7. Perform Bivariate Analysis
8. Generate Correlation Heatmap
9. Detect and Handle Outliers
10. Apply Encoding
11. Apply Log Transformation
12. Separate Features and Target Variable
13. Perform Train-Test Split
14. Apply Feature Scaling
15. Train Regression Models
16. Evaluate Models

---

## 🤖 Machine Learning Models Used

### 1️⃣ Linear Regression

Linear Regression predicts house prices using a linear relationship between input features and the target variable.

### 2️⃣ K-Nearest Neighbors (KNN) Regression

KNN Regression predicts house prices based on the nearest similar houses in the dataset.

---

## 📊 Model Evaluation Metrics

The models were evaluated using the following performance metrics:

* MAE — Mean Absolute Error
* MSE — Mean Squared Error
* RMSE — Root Mean Squared Error
* MAPE — Mean Absolute Percentage Error
* R² Score
* Adjusted R² Score

These metrics help measure the accuracy and performance of the regression models.

---

## 📁 Project Structure

```
House-Price-Prediction
│
├── house_price_regression_dataset.csv
├── house_price_prediction.ipynb
├── README.md
├── requirements.txt
```

---

## ▶️ How to Run the Project

### Step 1 — Clone the Repository

```
git clone https://github.com/your-username/House-Price-Prediction.git
```

### Step 2 — Install Dependencies

```
pip install -r requirements.txt
```

### Step 3 — Run the Notebook

Open the notebook using:

* Jupyter Notebook
  OR
* Google Colab

---

## 📈 Sample Output

The model predicts house prices based on input features and evaluates performance using multiple regression metrics.

Example:

```
Linear Regression Results:
MAE: 0.12
MSE: 0.03
RMSE: 0.17
R2 Score: 0.89
```

---

## 💡 Key Learnings

* Data preprocessing techniques
* Handling missing values and outliers
* Exploratory Data Analysis (EDA)
* Feature scaling and transformation
* Regression model training
* Model evaluation and comparison

---

## 🚀 Future Improvements

* Add more advanced models (Random Forest, XGBoost)
* Build a Streamlit dashboard
* Deploy the model as a web application
* Use larger real-world datasets

---

## 👩‍💻 Author

**Sahana**
AI & Data Science Student

---

## ⭐ If you found this project useful

Please consider giving this repository a **star ⭐**
