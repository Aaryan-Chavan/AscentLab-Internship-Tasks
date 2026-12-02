# Flower Species Classifier (Iris Dataset)

This folder contains my work for **Task 2** of the **Ascent Labs Data Science Internship**. The goal of this project is to explore the classic Iris dataset (150 flowers across three species), split the data cleanly into training and test sets, train a baseline classification model using Python and Scikit-learn, and inspect where the model gets predictions right and where it slips.

**Google Colab Notebook:** [View Public Notebook](https://colab.research.google.com/drive/166ToIId1GIMitjB2Ff3q_8jZMNHh0-3S?usp=sharing)

## Dataset Overview

The dataset is loaded directly from `scikit-learn` (`load_iris(as_frame=True)`) and contains **150 rows and 4 measurement columns** (`sepal length (cm)`, `sepal width (cm)`, `petal length (cm)`, and `petal width (cm)`), along with the species label.

Before splitting or training any model, I checked the structure and balance of the data:

* There are **0 missing values** across all columns.

* The three species are evenly balanced, with exactly **50 `setosa`**, **50 `versicolor`**, and **50 `virginica`** rows.

* Every feature is already numeric and measured in centimetres, so no encoding or cleaning was needed before modelling.

## Key Observations

### 1. Feature Separation Across Species

* Looking at the summary stats and pairplot, **petal measurements** separate the three species far more clearly than sepal measurements.

* **`setosa`** sits completely apart from the other two species. Its petal length stays between **1.0 and 1.9 cm** (mean **1.46 cm**) and its petal width stays between **0.1 and 0.6 cm** (mean **0.25 cm**), with zero overlap against `versicolor` or `virginica`.

* **`versicolor`** and **`virginica`** sit close together and overlap at the edges. `versicolor` has petal length **3.0–5.1 cm** (mean **4.26 cm**) and petal width **1.0–1.8 cm** (mean **1.33 cm**), while `virginica` has petal length **4.5–6.9 cm** (mean **5.55 cm**) and petal width **1.4–2.5 cm** (mean **2.03 cm**).

* **Sepal length** (`4.3–5.8`, `4.9–7.0`, `4.9–7.9 cm`) and **sepal width** (`2.3–4.4`, `2.0–3.4`, `2.2–3.8 cm`) overlap heavily across all three species, making them much weaker separators on their own.

### 2. Train/Test Split Setup

* I used an **80/20 split** (`test_size=0.2`, `random_state=42`, `stratify=y`), giving **120 flowers for training** and **30 flowers held out for testing**.

* Using `stratify=y` kept the exact class balance in both splits—**40 of each species in training** and **10 of each species in testing**—instead of letting random chance skew the small 30-row test set.

### 3. Baseline Model Performance and Error Analysis

* I trained **`LogisticRegression(max_iter=200)`** strictly on the 120 training rows and evaluated it on the 30 unseen test rows, reaching **96.67% accuracy (29 out of 30 correct)**.

* From the confusion matrix, the model classified all **10 `setosa`** and all **10 `virginica`** test flowers correctly.

* The single mistake was **1 `versicolor` flower (row index 77)** predicted as `virginica`. Checking that flower's measurements (`sepal length = 6.7 cm`, `sepal width = 3.0 cm`, `petal length = 5.0 cm`, `petal width = 1.7 cm`) shows its petal length and petal width fall right inside the overlap zone between `versicolor` and `virginica` spotted during exploration.

### 4. Stretch Analysis: Model Comparison and Split Sensitivity

* On the same split (`random_state=42`), **`KNeighborsClassifier(n_neighbors=5)`** scored **100.00% (30 out of 30)** compared to Logistic Regression's **96.67% (29 out of 30)**.

* Because the test set only has 30 rows, **every single flower shifts accuracy by 3.33% (1/30)**. The jump from 96.67% to 100.00% comes down to just one border flower (row 77), which is too small a difference to call one model clearly better.

* Testing both models across five different `random_state` splits (`0, 7, 15, 21, 42`) confirms how much a single score can move: **Logistic Regression** ranged from **93.33% (28/30) to 100.00% (30/30)**, and **KNN (`k=5`)** ranged from **96.67% (29/30) to 100.00% (30/30)**. Both models tied on three of the five splits (`0`, `7`, and `21`), and KNN was ahead by 1 flower on the other two (`15` and `42`).

* Because this dataset only has 150 rows total (30 in test) and 4 clean numeric columns, these results show how the two models behave on this specific split of three species, not how they would hold up on larger or noisier data.

## Tools Used

* Python 3

* Google Colaboratory

* Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn