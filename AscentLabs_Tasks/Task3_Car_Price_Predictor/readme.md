# Car Price Predictor - Task 3

This repository contains my work for Task 3 of the Ascent Labs Data Science Internship. The goal of this project is to predict the asking price of used cars (in INR) using regression models and measure how accurate those predictions are in real rupee terms.

## About the Dataset

The dataset (`used_cars.csv`) has **2,400 used car listings** from 2012 to 2025 across **13 columns**, including brand, model, year, fuel type, transmission, number of owners, kilometres driven, engine size, horsepower, mileage, seats, and asking price (`price_inr`).

A few quick things from exploring the data:

* **Missing values:** Only three columns had missing entries: `owners` (51), `horsepower` (126), and `mileage_kmpl` (169).
* **Price distribution:** Prices are heavily right-skewed. They range from ₹1.60 lakh up to ₹60.75 lakh, with a median of ₹7.15 lakh and a mean of ₹9.19 lakh. Most listings sit under ₹10 lakh, while a small number of luxury cars pull the average up.
* **Correlations:** `horsepower` (0.72) and `engine_cc` (0.64) had the strongest positive correlation with price, followed by `year` (0.35). Higher `km_driven` (-0.27) and more `owners` (-0.19) bring the price down. Interestingly, `mileage_kmpl` had a negative correlation (-0.47), mostly because budget hatchbacks and CNG cars give much higher mileage than expensive SUVs and luxury sedans.

## Data Preparation

* Dropped `car_id` since it is just an identifier, and separated `price_inr` as the target variable.
* Converted categorical columns (`brand`, `model`, `fuel`, `transmission`) into numeric features using `pd.get_dummies(..., drop_first=True)`, giving **50 features** in total.
* Split the data 80/20 into training (**1,920 rows**) and test (**480 rows**) sets with `random_state=42`.
* Filled missing values in `owners`, `horsepower`, and `mileage_kmpl` using the median calculated only from the training set to avoid data leakage.

## Models and Results

I trained a **Linear Regression** model as a baseline and compared it against a **Random Forest Regressor** (`random_state=42`) on the 480 test cars:

* **Linear Regression:** MAE = ₹1,60,564 | RMSE = ₹3,11,516 | R² = 0.841
* **Random Forest Regressor:** MAE = ₹95,418 | RMSE = ₹1,83,861 | R² = 0.945

Random Forest performed noticeably better. On average, its predictions are off by about ₹95,418, and it explains 94.5% of the variance in car prices. The higher RMSE (₹1,83,861) comes from larger misses on expensive luxury cars where there are fewer examples in the dataset.

## What Mattered Most

From the Random Forest feature importances, the top 5 drivers of price were:

1. `horsepower` (0.462)
2. `engine_cc` (0.122)
3. `year` (0.111)
4. `brand_Mahindra` (0.098)
5. `km_driven` (0.088)

As a sanity check, I also ran a prediction on a made-up listing (a 2020 Mahindra XUV, Petrol, Automatic, 1st owner, 4,500 km, 1582 cc, 250 hp, 23.5 kmpl, 8 seats). Random Forest predicted **₹13,34,800**, while Linear Regression predicted **₹23,50,804**.

## Limitations

* Predictions are much tighter for everyday mass-market cars under ₹20 lakh than for luxury cars above ₹20 lakh.
* The dataset only includes spec-sheet details, so the model cannot account for real-world factors like accident history, physical condition, service records, or city-level demand.

## How to Run

1. Open the notebook in Google Colab (or Jupyter Notebook).
2. Make sure `used_cars.csv` is in the same directory, or upload it when prompted in Step 0.
3. Run all cells from top to bottom.

**Libraries used:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`