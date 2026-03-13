# Modeling Sales Business Case 📊📈

This project was developed for the **Big Data & Business Analytics** course during my Erasmus exchange program in Madrid. 

## 👥 Authors
* Lorenzo Triolo
* Flurin Pfalzgraf

## 🎯 Project Objectives
The objective of this business case is based on the "Acme" company sales data and focuses on answering two main business questions:

1. **Financial Performance Forecasting:** Provide a forecast of total sales and total profit for the last quarter (Q4) of 2024, illustrating the results both globally and broken down by product category.
2. **Purchase Propensity (Classification):** Build Machine Learning models to correctly classify and predict whether a customer will make a purchase when accessing the company's website.

## 🛠️ Technologies and Libraries Used
The project is entirely developed in **Python** (Jupyter Notebook) and relies on the main libraries for data analysis and machine learning:
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`
* **Statistics:** `scipy.stats`
* **Machine Learning:** `scikit-learn` (`LinearRegression`, `DecisionTreeClassifier`, `DecisionTreeRegressor`, scaling and accuracy metrics)

## 📂 The Data
The data was collected from two main sources (spanning from 2021 to 2024) which were then merged and cleaned for analysis:
* `acme_2021_2022.csv`
* `acme_2023_2024.json`
* `ACME_Customers.json`

Key variables include transactional information (*Order Date, Ship Date*), geographical and customer data (*Region, Postal Code*), as well as key metrics like *Sales, Quantity, Discount, Profit*. An additional metric for *Marginal Profit* was also computed during the analysis.

## 🚀 Project Phases
1. **Data Collection & Preprocessing:** Loading files (CSV and JSON), datetime conversions, dataframe merging, and feature engineering (extracting year, month, day of the month, and day of the week).
2. **Outlier Detection:** Identifying anomalies and inconsistent values through numerical analysis and boxplots.
3. **Exploratory Data Analysis (EDA):** Visualizing past trends to extract business insights.
4. **Machine Learning - Regression:** Building and training models to forecast sales and profits (Q4 2024).
5. **Machine Learning - Classification:** Developing models (e.g., Decision Trees) to predict future customer purchasing behaviors.
