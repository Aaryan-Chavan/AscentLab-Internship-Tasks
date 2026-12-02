# Car Price Predictor (Used Cars Dataset)

This folder contains my work for **Task 3** of the **Ascent Labs Data Science Internship**. The goal of this project is to explore a dataset of 2,400 used car listings, clean missing values, train regression models using Python and Scikit-learn, and measure how close the predicted prices are in rupees.

**Google Colab Notebook:** [View Public Notebook](https://colab.research.google.com/drive/1SLDLqPubflW1IjPM5e4Zwjc6AKmrhCh2?usp=sharing)

## Dataset Overview

The dataset (`used_cars.csv`) has **2,400 rows and 13 columns** covering car listings from 2012 to 2025, with `price_inr` as the target column.

Before training any model, I checked the data quality and price spread:

* There are **0 duplicate rows**, and **323 rows (13.5%)** have at least one missing value across three columns: `mileage_kmpl` (**169 missing**), `horsepower` (**126 missing**), and `owners` (**51 missing**).

* Car prices are heavily right-skewed (**skewness = 3.15**), ranging from **₹1,60,000** to **₹60,75,000**. The median price is **₹7,15,000**, while a small group of luxury cars pulls the average up to **₹9,18,808**.

* To avoid losing 13.5% of the data, I filled missing numbers with the **median** and used **One-Hot Encoding** for text columns (`brand`, `model`, `fuel`, `transmission`) inside a Scikit-learn pipeline after an **80/20 train-test split** (**1,920 train / 480 test**).

## Key Observations

### 1. What Affects Car Price Most

* **Engine power and size** have the strongest positive link with price: `horsepower` (**r = +0.721**) and `engine_cc` (**r = +0.639**).

* **Newer cars** cost more (`year`: **r = +0.349**), while higher usage lowers value (`km_driven`: **r = -0.275**, `owners`: **r = -0.188**).

* Interestingly, `mileage_kmpl` has a negative correlation (**r = -0.466**) because fuel-efficient hatchbacks and CNG cars are budget models, while heavy SUVs and luxury cars give lower mileage at much higher prices.

* **Brand and transmission** create clear price tiers—luxury brands like Mercedes-Benz, BMW, and Audi sit far above mass-market brands like Maruti Suzuki, and Automatic cars sell for more than Manual ones.

### 2. Model Comparison on Test Data (480 Cars)

I trained and compared three regression models on the exact same test set:

* **Gradient Boosting Regressor (Best):** MAE = **₹91,110** | Median Error = **₹59,980** | RMSE = **₹1,52,973** | R² = **0.9617**

* **Random Forest Regressor:** MAE = **₹95,203** | Median Error = **₹55,962** | RMSE = **₹1,86,931** | R² = **0.9428**

* **Linear Regression:** MAE = **₹1,60,564** | Median Error = **₹92,251** | RMSE = **₹3,11,516** | R² = **0.8411**

Linear Regression struggled with non-linear depreciation and even predicted **negative prices for 12 out of 480 test cars** (older, high-mileage listings). Tree-based models handled these patterns much better.

### 3. Where Errors Happen

* For **mass-market cars under ₹20 lakh** (**447 test cars**), Gradient Boosting is very accurate, with an average error of **₹71,837** and a median error of just **₹53,828**.

* For **luxury cars at ₹20 lakh and above** (**33 test cars**), average error rises to **₹3,52,178** (median **₹2,73,762**) because there are far fewer luxury examples to learn from and their prices vary widely.

### 4. Top Features & Sample Prediction

* In the Gradient Boosting model, five features drive over **91%** of the predictions: `horsepower` (**29.75%**), `engine_cc` (**22.10%**), `brand` (**18.49%**), `year` (**13.66%**), and `km_driven` (**7.90%**).

* Testing a made-up **2019 Hyundai Creta (Diesel, Automatic, 45,000 km, 1st Owner)**:

  * **Gradient Boosting:** **₹8,90,912** (₹8.91 lakh)

  * **Random Forest:** **₹9,05,900** (₹9.06 lakh)

  * **Linear Regression:** **₹11,36,815** (₹11.37 lakh)

## Tools Used

* Python 3

* Google Colaboratory

* Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn